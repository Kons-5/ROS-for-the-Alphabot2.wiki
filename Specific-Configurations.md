# Content
- [Camera Calibration](https://github.com/Kons-5/ROS-for-the-Alphabot2/wiki/Specific-Configurations#camera-calibration)


# Camera Calibration

Camera calibration is a crucial step in ensuring accurate perception and interaction of the AlphaBot2 with its environment. This process involves adjusting the camera's parameters to reduce distortion and enhance the precision of visual data used for navigation and object detection.

More detailed information on the general process can be found in the [ROS Monocular Calibration Tutorial](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration). This tutorial will follow those guidelines, tailoring the instructions specifically for the AlphaBot2.

### Calibration Setup

As mentioned in the [ROS Monocular Calibration Tutorial](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration), we will need the following items and setup to perform the calibration:

1. **Checkerboard with Known Dimensions**:
    - **Standard Checkerboard**: A large checkerboard as provided [here](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration?action=AttachFile&do=view&target=check-108.pdf). This tutorial uses an 8x6 checkerboard configuration. Calibration uses the interior vertex points of the checkerboard, so an "9x7" board translates to using the interior vertex parameter "8x6".
    - **Alternative Checkerboards**: If printing a large checkerboard in A1 format is challenging, you may use A3 or A4 paper. Ensure to measure the size of the squares accurately, as this is a crucial input for the calibration program. **For A3 paper, use 0.035m squares, and for A4, use 0.025m squares.**

2. **Calibration Area**:
    - A well-lit 5m x 5m area that is clear of obstructions and checkboard patterns to facilitate smooth calibration.

### Compiling 
To compile the calibration node for the AlphaBot2, follow the exact steps provided in the [ROS Monocular Calibration Tutorial](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration#Compiling).

### Running the Calibration Node