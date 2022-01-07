## Failing to get camera stream

Check USB connection:
`ls /dev/video0`

Had to install video utils v4l2src

Had to `sudo apt-get install libcanberra-gtk-module`

Helpful links:

https://towardsdatascience.com/getting-started-nvidia-jetson-nano-object-detection-and-classification-161ad566d594

https://automaticaddison.com/how-to-set-up-a-camera-for-nvidia-jetson-nano/

https://forums.developer.nvidia.com/t/opencv-videocapture-doesnt-work/160486

http://icrobotics.org/cms/index.php/first/177-nvidia-jetson-nano-image-pipeline-development-and-integration-with-frc-robot

[PDF] https://www.chiefdelphi.com/uploads/default/original/3X/0/6/065b0069b2d82c8a6f0873632cce6b426076d7eb.pdf

## Obtaining world coordinates of target for robot navigation

1. Calibrate camera (does not need to occur on Jetson). Obtain camera matrices
2. Using camera matrices, undistort the images from the camera
3. Generate a vision pipeline for specific target to obtain camera xyz coordinates
4. Obtain camera coordinates using the pipeline
5. 

## TODO for 1/6
- **try connecting Jetson to radio through ethernet**. can also attempt to run python code from personal laptop whilst on robot radio wifi network
- test network tables connection (if it can even connect at all) https://www.youtube.com/watch?v=aLTKQZUc6gA
- test headless jetson nano setup https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit#setup-headless