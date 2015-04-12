These instructions are work in progress.  
Currently receiving a image in VisiCut takes about 33 seconds, which is long, help is appreciated, see the following issue for more on that:
https://github.com/t-oster/VisiCam/issues/7

## Needed
* Raspberry Pi 
* 8GB Memory card (4GB is not enough because of OpenCV compilation step)
* Camera module
* [Raspberry Pi Camera extension kit](
http://www.bitwizard.nl/catalog/product_info.php?products_id=146&osCsid=brs89thhj79r9mvuh6jjnpgr46)
* Ethernet cable / wifi dongle
* USB micro power cable
* [Mount](http://www.thingiverse.com/thing:208947)

## Copy image
An image of a 8GB SD card that contains VisiCam out of the box.   
http://fablabamersfoort.nl/downloads/visicam-pi-image.dmg

## Manual Installation
### Raspbian
Install Raspbian, I can really recommend the NOOBS install method
http://www.raspberrypi.org/downloads

### Compiling OpenCV
This is the most tricky part. Simply installing opencv-dev from the debian repositories (apt-get) doesn't work. This version is to old. (Removing links after trying to install from repositories is very tricky, so be ready to start over when this doesn't work)
Until at least OpenCV version 2.4.3 is in the repositories we need to compile OpenCV ourselves. 

The following instructions mostly come from the following tutorial. See this tutorial for more background information. 
http://salaboy.com/2013/06/14/using-javacv-in-the-raspberry-pi-linux-arm/
Run the following commands: 
```
sudo apt-get update
sudo apt-get install build-essential cmake pkg-config libpng12-0 libpng12-dev libpng++-dev libpng3 libpnglite-dev zlib1g-dbg zlib1g zlib1g-dev pngtools libtiff4-dev libtiff4 libtiffxx0c2 libtiff-tools libjpeg8 libjpeg8-dev libjpeg8-dbg libjpeg-progs ffmpeg libavcodec-dev libavformat-dev libgstreamer0.10-0-dbg libgstreamer0.10-0  libgstreamer0.10-dev libxine1-ffmpeg  libxine-dev libxine1-bin libunicap2 libunicap2-dev libdc1394-22-dev libdc1394-22 libdc1394-utils swig libv4l-0 libv4l-dev libavcodec53 libavformat53
wget http://sourceforge.net/projects/opencvlibrary/files/latest/download
mv download opencv-2.4.7.tar.gz
tar -xvzf opencv-2.4.7.tar.gz
cd opencv-2.4.5
mkdir release
cd release
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D BUILD_PYTHON_SUPPORT=OFF -D BUILD_EXAMPLES=OFF ..
```
Next we start the compilation, this will take (> 3hr) hours. 
```
make
sudo make install
sudo ldconfig
```

### Install Java and ant 
```
sudo apt-get install ant
sudo apt-get install openjdk-7-jdk
```
Select the right java (not sure if needed), run: 
```
sudo update-alternatives --config java
```
select: "/usr/lib/jvm/java-7-openjdk-armhf/jre/bin/java"

### Compile JavaCV
Run the following commands:
```
sudo apt-get install maven
cd ~
git clone https://github.com/bytedeco/javacv.git
git clone https://github.com/bytedeco/javacpp.git
```
We then need to modify some files
```
nano javacv/src/main/java/com/googlecode/javacv/cpp/opencv_core.java
```
Using `ctrl+W` and `ctrl+T` navigate to line 124 and replace the following line:
```
@Platform(includepath=genericIncludepath, linkpath=genericLinkpath,
 include={"<opencv2/core/core.hpp>", "opencv_adapters.h"}, link="opencv_core@.2.4", preload="tbb"),
```
For: 
```
@Platform(includepath=genericIncludepath, linkpath=genericLinkpath,
 include={"<opencv2/core/core.hpp>", "opencv_adapters.h"}, link="opencv_core@.2.4"),
```
Compile and finish up using:
```
cd javacv
mvn clean install -Dplatform.name=linux-arm
sudo ln -s /usr/lib/jvm/java-6-openjdk-armhf/jre/lib/arm/server/libjvm.so libjvm.so.0
```

### Install the Camera module
See: http://www.raspberrypi.org/camera

### Install VisiCam
Run the following commands:
```
cd ~
git clone https://github.com/t-oster/VisiCam.git
cd VisiCam
ant jar
cp ~/javacv/target/javacv-linux-arm.jar ~/VisiCam/dist/lib/
cp ~/javacv/target/javacv.jar ~/VisiCam/dist/lib/
cp ~/javacv/target/javacpp.jar ~/VisiCam/dist/lib/
```
Start VisiCam:
``` 
cd ~/VisiCam/
java -jar dist/VisiCam.jar
```

### Configure VisiCam to use Raspberry Pi camera
Goto: localhost:8080/configPage.html
Use the following values:
* InputWidth: 720
* InputHeight: 576
* OutputWidth: 720
* OutputHeight: 576
* Check "CustomCapture"
* CaptureCommand: raspistill -t 500 -n -w %w -h %h -o %f -vf -hf
* CaptureResult: /run/shm/capture.jpg  
If you need to flip the camera image you can add _-vf_ and/or _-hf_.  

### Autostart
```
sudo cp ~/VisiCam/autostart.sh /etc/init.d/visicam
sudo chmod +x /etc/init.d/visicam 
sudo update-rc.d visicam defaults
```
More info:  
https://github.com/foosel/OctoPrint/wiki/Setup-on-a-Raspberry-Pi-running-Raspbian  
http://jonathonhill.net/2009-04-23/auto-start-a-shell-script-on-ubuntu-server  

## Mount Camera in lasercutter
https://github.com/t-oster/VisiCam/wiki/Raspberry-Pi-camera-mount

## Final VisiCam configuration
1. Print the visicam-marker.pdf file
1. Place the 4 Markers (Circles within circles) at the corners of you laser-bed
1. Go to you webbrowser and enter the VisiCam URL (is printed on the Command Line after starting)
1. Click on "Get image from your webcam" to check if the camera is working and the markers are visible
1. Click on "Show Configuration". Here you can specify the resolutions and more important:
1. For each Marker-Position (top-left...) select a rectangle on the image, where VisiCam should search the marker
1. Save the configuration
1. In VisiCut go to Preferences->Manage Lasercutters->Edit and enter the CameraURL, which is the VisiCam URL with /image at the end. If you have the latest version, you can just click "search" and all VisiCam instances in your Network should appear.
1. Goto `Edit` > `Calibrate Camera...`. 
1. Select your regular cutting profile.
1. Lay something big under the lasercutter, like paper. 
1. Lasercut the calibration page.
1. Take a new capture.
1. Drag the crosses over the lasercut crosses.
1. Press ok. Next time you take a capture it should be the right size and position. 