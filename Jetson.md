## Failing to get camera stream

Check USB connection:
`ls /dev/video0`

Had to install video utils v4l2src

Had to `sudo apt-get install libcanberra-gtk-module`

Helpful links:

https://towardsdatascience.com/getting-started-nvidia-jetson-nano-object-detection-and-classification-161ad566d594

https://automaticaddison.com/how-to-set-up-a-camera-for-nvidia-jetson-nano/

https://forums.developer.nvidia.com/t/opencv-videocapture-doesnt-work/160486