use https://developer.nvidia.com/embedded/jetson-nano-developer-kit for fast images brrrrrrrr


## Camera FOV

Microsoft Lifecam 3000 HD:
* Diagonal FOV is 68.5 degrees
* Calculate horz. and vert. FOV using http://vrguy.blogspot.com/2013/04/converting-diagonal-field-of-view-and.html
* Aspect ratio 4:3
* Horz = 57.15 degrees
* Vert = 44.44 degrees

Results: If camera is rotated 90 degrees so the horizontal becomes the vertical, the camera can remain fixed and still have the hub in its FOV throughout the entire distance range.

## Helpful links:

https://towardsdatascience.com/getting-started-nvidia-jetson-nano-object-detection-and-classification-161ad566d594

https://automaticaddison.com/how-to-set-up-a-camera-for-nvidia-jetson-nano/

https://forums.developer.nvidia.com/t/opencv-videocapture-doesnt-work/160486

http://icrobotics.org/cms/index.php/first/177-nvidia-jetson-nano-image-pipeline-development-and-integration-with-frc-robot

[PDF] https://www.chiefdelphi.com/uploads/default/original/3X/0/6/065b0069b2d82c8a6f0873632cce6b426076d7eb.pdf

[The Incomplete Guide to Using the TX1 for FRC] https://docs.google.com/document/d/13AoeIFF3kKoX3-IzGBw2naoREyNXJA3SDAEPcFOD_VM/edit#

[ZebraVision Paper] https://drive.google.com/file/d/0B8hPVHrmVeDgUWtLbDVmbFV3Y3M/edit?resourcekey=0-um3pQqwNAqqzq7uVZA1U2A

https://elinux.org/Jetson/FRC_Setup#Step_6:_Installing_GStreamer

## seTUP
1. Flash SD card
2. Set up with username and password
3. Configure static IP (netplan)
4. Install v4l2 via apt (libcanberra something)
5. Set up udev files (add custom .rules file under /etc/udev)
6. Change default SCP port number to 5804
7. Add in crontab for startup.sh (NO CRLF Windows line endings!!!)

Reboot and check
- static IP using ifconfig
- does the code run?

## General Jetson Stuff

Copy code:

`scp -r .git grt192@10.1.92.94:~/GRT2022Vision`

Check USB camera resolutions:
`v4l2-ctl -d /dev/video0 --list-formats-ext`

Check USB camera camera settings (ex. exposure range)
`v4l2-ctl -d /dev/video0 --list-ctrls`

Exposure doesn't work (setting via OpenCV):
https://github.com/opencv/opencv/issues/9738

## Checking bandwidth

https://docs.wpilib.org/en/stable/docs/networking/networking-introduction/measuring-bandwidth-usage.html

## Installing cscore

For some reason `apt get` didn't work to download cscore. Instead download the binary package and install the Debian file.

https://software.opensuse.org/download.html?project=home%3Aauscompgeek%3Arobotpy&package=python3-cscore

`sudo apt install ./python3-cscore_2021.0.2-1_arm64.deb`

## Streaming to ShuffleBoard

Requires installing cscore on the jetson: https://robotpy.readthedocs.io/en/stable/install/cscore.html
* Oddly, installing via the CLI didn't work. I had to manually install the `.deb` file.

Example w/ opencv: https://github.com/robotpy/robotpy-cscore/blob/main/examples/dual_cameraserver.py

## Obtaining world coordinates of target for robot navigation

1. Calibrate camera (does not need to occur on Jetson). Obtain camera matrices
2. Using camera matrices, undistort the images from the camera
3. Generate a vision pipeline for specific target to obtain camera xyz coordinates
4. Obtain camera coordinates using the pipeline
5. Send values over NetworkTables
6. On robot code: calculate world coordinates using formulas. You should be able to obtain the angle to the target using the focal length, frame size, camera coordinates, etc. If you want distance as well, find a known object (eg. the target's bounding box) and scale based on its pixel dimensions and real-life dimensions. (Or for distance, use trig! And known angles!)
7. Account for latency

## Latency

### Reducing latency

https://firstmncsa.org/2019/04/04/frc-2019-camera-best-practices/

* Reduce resolution
* Increase compression

### Measuring latency

https://www.youtube.com/watch?v=gMj7ojyvqUc

### Accounting for latency when visual servo-ing
1. Measure the physical latency of the USB camera (https://www.youtube.com/watch?v=gMj7ojyvqUc), vision processing latency, and the latency to transmit data from the Jetson to the robot code
    * `NetworkTable.setUpdateRate(0.01)` Default refresh rate is 10Hz, this sets it to 100Hz
2. Keep a running history of the robot's pose: pose and timestamp
3. Continuously process frames on the Jetson, and transmit the processed data (eg. target coordinates) and the image timestamp
4. Consider the latency measured in part 1, and adjust the proposed shooting vector by the difference in pose from when the image was taken and the pose now

## gstreamer

2020 robot Jetson: `gst-launch-1.0 -v v4l2src ! image/jpeg ! jpegdec ! 'video/x-raw, width=1280, height=720' ! videoconvert ! xvimagesink`

Attempted but failed: `gst-launch-1.0 -v v4l2src ! image/jpeg ! jpegdec ! 'video/x-raw, width=1280, height=720, exposure_auto=1, exposure_absolute=50' ! videoconvert ! xvimagesink`

## Failing to get camera stream

* Check USB connection:
`ls /dev/video0`
* Install video utils `v4l2src`
* `sudo apt-get install libcanberra-gtk-module`

## Using udev to name cameras

```
SUBSYSTEM=="video4linux", ATTRS{idVendor}=="045e", ATTRS{idProduct}=="0779", SYMLINK+="cam/turret"

SUBSYSTEM=="video4linux", ATTRS{idVendor}=="045e", ATTRS{idProduct}=="0810", SYMLINK+="cam/intake"
```

## Jetson static IP

https://linux.m2osw.com/setup-static-network-jetson-tx2

or

https://elinux.org/Jetson/FRC_Setup#Step_3:_Configuring_Jetpack_Networking

`interfaces`
```
auto eth0
iface eth0 inet static
address 192.168.55.1 
netmask 255.255.255.0
gateway 192.168.55.100
network 192.168.55.0
broadcast 192.168.55.255
dns-nameservers 8.8.8.8 8.8.8.4
dns-search google.com
```

`interfaces.net`
```
auto eth0
iface eth0 inet static
address 192.168.55.1
netmask 255.255.255.0
gateway 192.168.55.100
network 192.168.55.0
broadcast 192.168.55.255
dns-nameservers 8.8.8.8 8.8.8.4
dns-search google.com
```

`interfaces.robot`
```
auto eth0
iface eth0 inet static
address 10.1.92.12
netmask 255.0.0.0
gateway 10.1.92.1
network 10.0.0.0
broadcast 10.1.92.255
dns-nameservers 8.8.8.8 8.8.8.4
```

## Upgrading Python

https://docs.python-guide.org/starting/install3/linux/

## Rebuilding OpenCV

https://jkjung-avt.github.io/opencv-on-nano/

https://stackoverflow.com/questions/62429798/how-to-use-cmake-to-build-opencv-with-python-3-instead-of-python-2

https://stackoverflow.com/questions/38051220/when-build-opencv-could-not-find-the-file-cv2-so

https://docs.opencv.org/4.x/d7/d9f/tutorial_linux_install.html

https://stackoverflow.com/questions/36201282/install-opencv-for-python3

## Steps for new Jetson

* Flash using Jetpack and SD card https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit#write
* Install packages: `tmux` (https://unix.stackexchange.com/a/362117)
* Config static IP for Jetson (10.1.92.XXX)
* Clone repo / or SSH files and run code
* During testing/comp: run `tmux` then the python script so that putty doesn't close


## TODOs

* What is the smallest image resolution we can use without sacrificing processing quality? (4'' of tape should be at least 2 pixels)
    * https://docs.wpilib.org/en/stable/docs/software/vision-processing/axis-camera/camera-settings.html
* https://unix.stackexchange.com/questions/602518/ssh-connection-client-loop-send-disconnect-broken-pipe-or-connection-reset
