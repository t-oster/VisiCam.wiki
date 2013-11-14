These instructions are work in progress.

## Needed
* Raspberry Pi 
* Memory card
* Camera module
* Ethernet cable / wifi dongle
* USB micro power cable
* Enclosure

## Installation
### Raspbian
Install Raspbian, I can really recommend the NOOBS install method
http://www.raspberrypi.org/downloads

### Install OpenCV
This is the tricky part. It has bin done this on Arch Linux through pacman, see:  
https://github.com/t-oster/VisiCam/wiki/Raspberry-Pi-installation-(Arch-Linux)  
Simply installing opencv-dev from the debian repositories (apt-get) doesn't work.  
You could try to compile opencv yourself, following the following tuturial.  
http://salaboy.com/2013/06/14/using-javacv-in-the-raspberry-pi-linux-arm/

### Install Java and ant 
```
sudo apt-get update
sudo apt-get install ant
sudo apt-get install openjdk-7-jdk
```
Select the right java (not sure if needed), run: 
```
sudo update-alternatives --config java
```
select: "/usr/lib/jvm/java-7-openjdk-armhf/jre/bin/java"

### Install the Camera module
See: http://www.raspberrypi.org/camera

### Install VisiCam
Run the following commands:
```
cd ~
git clone https://github.com/t-oster/VisiCam.git
cd VisiCam
ant jar
cp lib/javacv-pi/javacv.jar dist/lib/
cp lib/javacv-pi/javacv-linux-arm.jar dist/lib/
java -jar dist/VisiCam.jar
```

### Configure VisiCam to use Raspberry Pi
Goto: localhost:8080/configPage.html
Use the following values:
* InputWidth: 720
* InputHeight: 576
* OutputWidth: 720
* OutputHeight: 576
* Check "CustomCapture"
* CaptureCommand: raspistill -n -w %w -h %h -o %f
* CaptureResult: capture.jpg  
If you need to flip the camera image you can add _-vf_ and/or _-hf_.  

## Create enclusure
Lasercut an enclosure like: 
http://www.thingiverse.com/thing:178628

## Configure
1. Place 4 Markers (Circles within circles) at the corners of you laser-bed
1. Place a webcam over the laser-cutter, so that it's image contains all the markers
1. Connect the webcam to a PC running VisiCam
1. Go to you webbrowser and enter the VisiCam URL (is printed on the Command Line after starting)
1. Click on "Get image from your webcam" to check if the camera is working and the markers are visible
1. Click on "Show Configuration". Here you can specify the resolutions and more important:
1. For each Marker-Position (top-left...) select a rectangle on the image, where VisiCam should search the marker
1. Save the configuration
1. In VisiCut go to Preferences->Manage Lasercutters->Edit and enter the CameraURL, which is the VisiCam URL with /image at the end. If you have the latest version, you can just click "search" and all VisiCam instances in your Network should appear.