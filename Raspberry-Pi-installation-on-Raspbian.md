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

The following instructions mostly come from the OpenCV documentation. See http://docs.opencv.org/doc/tutorials/introduction/linux_install/linux_install.html for more background information.

The compilation takes about 1 hour with 4 jobs in the compilation command as shown here:
```Shell
sudo apt-get update
sudo apt-get install wget unzip build-essential cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev
wget http://sourceforge.net/projects/opencvlibrary/files/opencv-unix/2.4.9/opencv-2.4.9.zip/download -O opencv-2.4.9.zip
unzip opencv-2.4.9.zip
cd opencv-2.4.9
mkdir release
cd release
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local ..
make -j 4
sudo make -j 4 install
sudo ldconfig
```

### Install ant
Ant is required for the compilation of VisiCam.

```Shell
sudo apt-get install ant
```

### Compile javacv / javacpp

This step is optional, but it is highly recommended. Otherwise the compile script will use a fallback to use precompiled javacv / javacpp binaries for Raspbian. This might cause runtime errors.

The compilation of javacv and javacpp does not run with all versions of Java (such as Oracle JDK 8). It runs correctly with OpenJDK 7, which needs to be installed temporarily for this purpose. There might be multiple versions of Java installed. It needs to be ensured that OpenJDK 7 is the default selected Java version.

Install OpenJDK 7 and select OpenJDK 7 as default Java version:
```Shell
sudo apt-get install openjdk-7-jdk
sudo update-alternatives --config java
sudo update-alternatives --config javac
```

For javacv / javacpp Maven is needed. The sources are downloaded with git. Reset the sources to the old version 0.7 of javacv and javacpp since they are the recent working ones for our purpose. Two modifications to the source files need to be performed to run on the Raspberry Pi and these will be done with a sed command. Afterwards the compilation can be started.

Run the following commands:
```Shell
sudo apt-get install maven sed
git clone https://github.com/bytedeco/javacv.git
git clone https://github.com/bytedeco/javacpp.git
git --git-dir javacv/.git --work-tree=javacv reset --hard f3bb7aa577c0b427a88f927a2cea8ec505c31e22
git --git-dir javacpp/.git --work-tree=javacpp reset --hard 1104907b29ff7b42b562c5495672a51f9a46af7c
sed -r -i 's/link="opencv_core@.2.4", preload="tbb"\),/link="opencv_core@.2.4"\),/g' javacv/src/main/java/com/googlecode/javacv/cpp/opencv_core.java
sed -r -i 's/-mfloat-abi=softfp/-mfloat-abi=hard/g' javacpp/src/main/resources/com/googlecode/javacpp/properties/linux-arm.properties
mvn clean install -f javacpp/pom.xml -Dplatform.name=linux-arm
mvn clean install -f javacv/pom.xml -Dplatform.name=linux-arm
```

Now the installation of OpenJDK 7 can be optionally removed again:
```Shell
sudo apt-get purge openjdk-7-jdk
sudo apt-get purge openjdk-7-jre
sudo apt-get purge openjdk-7-jre-headless
sudo apt-get autoremove
```

### Install Oracle JDK 8
There are notable differences regarding the performance of Java implementations. For VisiCam the Oracle JDK 8 showed the best performance.

Install Oracle JDK 8 and select Oracle JDK 8 as default Java version:
```Shell
sudo apt-get install oracle-java8-jdk
sudo update-alternatives --config java
sudo update-alternatives --config javac
```

### Install the Camera module
See: http://www.raspberrypi.org/camera

### Install VisiCam
Compile VisiCam, asks for the path of manually compiled javacv / javacpp binaries. If this path is not specified, it uses a fallback and uses precompiled Raspbian binaries instead.

Run the following commands:
```
git clone https://github.com/t-oster/VisiCam.git
cd VisiCam
./compile_raspbian.sh
```

Start VisiCam:
``` 
./start_raspbian.sh
```

Stop VisiCam:
``` 
./stop_raspbian.sh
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

Creates a service in /etc/init.d and asks for required values to create it correctly:

```
./setup_service_raspbian.sh
```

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