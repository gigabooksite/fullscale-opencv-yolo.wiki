# Notes
- The utility app heavily references code from this OpenCV tutorial:
https://github.com/opencv/opencv/tree/master/samples/cpp/tutorial_code/calib3d/camera_calibration

- The data is located in CalibrateCam/data folder, which is just the calibration data for camera 1 and camera 6 of the SPIRODOUME dataset

# Instructions:
1. After successful compile and build, take the files from data folder to your build folder
2. Notice that images for each camera calibration is in its own folder. Any additional calibration images can be added via another separate folder
3. Each camera also has its own *Settings.xml and *.xml file. The *Settings.xml file will contain configuration for calibration and the *.xml file will contain the paths to the images
4. On a command prompt / terminal, use:
`CalibrateCam.exe <*Settings.xml>`