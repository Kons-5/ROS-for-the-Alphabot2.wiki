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

## Running the Calibration Node

To run the calibration node for the AlphaBot2 camera, again, follow the exact steps provided in the [Calibration Tutorial](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration). Below is a summary of the steps:

### 1. **Launch the Calibration Node**:

Open a terminal and launch the calibration node using the following command:
```bash
rosrun camera_calibration cameracalibrator.py --size [SIZE] --square [SQUARE] image:=/camera/image_raw camera:=/camera
```
Adjust the parameters `--size` and `--square` based on your checkerboard dimensions. The checkboard provided above has a size of 8x6 and the squares depend on the size of the paper that it has been printed on (once again, for A3 paper, use 0.035m squares, and for A4, use 0.025m squares.)

You should see the following image:
<p align="center">
   <img src="https://github.com/Kons-5/ROS-for-the-Alphabot2/assets/80886847/22a61c80-4a46-4943-a648-9cd6b3ac53b0"/>
</p>

### 2. **Moving the Checkerboard**:

Move the checkerboard around within the camera’s view to different positions and angles to ensure the camera captures images from various perspectives. Aim to cover:

- Top-left, top-right, bottom-left, bottom-right
- Center, angled views, and rotated views

### 3. **Calibration Results**:

- After capturing enough images, click on the "CALIBRATE" button to start the calibration process. The results will be displayed on the screen.    
- After calibration, click "SAVE" to save the calibration data, which will provide a .zip with a .yaml file.

## Inserting calibration results into alphabot2

When you launch the raspicam node you should see the following:
<p align="center">
   <img src="https://github.com/user-attachments/assets/c3f0fe4c-86d0-409c-95ee-49fef21fe2ff"/>
</p>

The line in yellow shows that the calibration file needs to be placed in the following directory:
```
/home/alphabot2/.ros/camera_info/
```

Copy the calibration file to the `camera_info` directory. Replace `<path_to_calibration_file>` with the actual path to your calibration file.
```bash
cp <path_to_calibration_file>/camerav2_[YOUR RESOLUTION].yaml /home/alphabot2/.ros/camera_info/
```
Finally, ensure that the calibration file is correctly placed by listing the contents of the `camera_info` directory:
```bash
ls /home/alphabot2/.ros/camera_info/
```
You should see the `camerav2_[YOUR RESOLUTION].yaml` file listed.




