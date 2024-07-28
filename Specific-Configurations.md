# Content
- [Network Configuration](https://github.com/Kons-5/ROS-for-the-Alphabot2/wiki/Specific-Configurations#network-configuration-for-robot-and-host-computer)
- [Camera Calibration](https://github.com/Kons-5/ROS-for-the-Alphabot2/wiki/Specific-Configurations#camera-calibration)
- [Aruco Detection](https://github.com/Kons-5/ROS-for-the-Alphabot2/wiki/Specific-Configurations#aruco-detection-for-alphabot-using-aruco_detect)

# Network Configuration for Robot and Host Computer

First of all, for the Alphabot and the host computer to communicate effectively within the ROS environment, it is crucial to correctly configure the network settings. This configuration allows both devices to share data and operate under the same ROS master, enabling functionalities such as sensor data acquisition, command issuing, and monitoring.

### Essential Network Setup

1. **On the Robot:**
   - The robot acts as the ROS master, managing the ROS nodes and providing services and parameter settings to other devices on the network.

   ```bash
   # Setting the robot's hostname and IP
   export ROS_HOSTNAME=192.168.7.2

   # Setting the ROS_IP variable to the robot's IP
   export ROS_IP=$ROS_HOSTNAME

   # Defining the ROS master URI to point to the robot
   export ROS_MASTER_URI=http://192.168.7.2:11311
   ```

2. **On the Host Computer:**
   - The host computer (or laptop) is used to control the robot, process data, or visualize outputs. It needs to communicate with the ROS master on the robot.

   ```bash
   # Setting the host computer's hostname and IP
   export ROS_HOSTNAME=192.168.7.1

   # Setting the ROS_IP variable to the host computer's IP
   export ROS_IP=$ROS_HOSTNAME

   # Defining the ROS master URI to point to the robot's ROS master
   export ROS_MASTER_URI=http://192.168.7.2:11311
   ```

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


# Aruco Detection for Alphabot using `aruco_detect`

The **Alphabot** is equipped with a camera that plays a crucial role in its autonomous navigation system. The `aruco_detect` node detects Aruco markers in images and estimates their poses. It is particularly useful in projects requiring precise localization and navigation, such as those involving autonomous systems. The node publishes the detected markers' poses, which can be used for navigation, mapping, or other purposes.

#### Deployment on Host Computer

To optimize the Alphabot's resources, the `aruco_detect` node should be run on a host computer instead of on the robot itself. This offloading ensures that the computational load does not affect the robot's performance, particularly when handling complex tasks like visual SLAM.

### Configuration Changes for Running on Host Computer

To run `aruco_detect` on a host computer while the Alphabot operates, adjustments are needed in the launch file to correctly remap the camera topics and other parameters. Below are the original and modified versions of the launch file.

#### Original Launch File
```xml
<!-- Run the aruco_detect node -->
<launch>
  <!-- namespace for camera input -->
  <arg name="camera" default="/raspicam_node"/>
  <arg name="image" default="image"/>
  <arg name="transport" default="compressed"/>
  <arg name="fiducial_len" default="0.14"/>
  <arg name="dictionary" default="7"/>
  <arg name="do_pose_estimation" default="true"/>
  <!-- If vis_msgs set to true, pose estimation will be published with ROS standard vision_msgs -->
  <arg name="vis_msgs" default="false"/>
  <arg name="ignore_fiducials" default="" />
  <arg name="fiducial_len_override" default="" />
  <arg name="verbose" default="false"/>

  <node pkg="aruco_detect" name="aruco_detect"
    type="aruco_detect" output="screen" respawn="false">
    <param name="image_transport" value="$(arg transport)"/>
    <param name="publish_images" value="true" />
    <param name="fiducial_len" value="$(arg fiducial_len)"/>
    <param name="dictionary" value="$(arg dictionary)"/>
    <param name="do_pose_estimation" value="$(arg do_pose_estimation)"/>
    <param name="vis_msgs" value="$(arg vis_msgs)"/>
    <param name="ignore_fiducials" value="$(arg ignore_fiducials)"/>
    <param name="fiducial_len_override" value="$(arg fiducial_len_override)"/>
    <param name="verbose" value="$(arg verbose)"/>
    <remap from="camera/compressed" 
        to="$(arg camera)/$(arg image)/$(arg transport)"/>
    <remap from="camera_info" to="$(arg camera)/camera_info"/>
  </node>
</launch>
```

#### Modified Launch File for Host Computer
```xml
<launch>
  <!-- Define all necessary parameters -->
  <arg name="camera_namespace" default="/camera"/>
  <arg name="image" default="image"/>
  <arg name="transport" default="compressed"/>
  <arg name="fiducial_len" default="0.14"/>
  <arg name="dictionary" default="7"/>
  <arg name="do_pose_estimation" default="true"/>
  <arg name="vis_msgs" default="false"/>
  <arg name="ignore_fiducials" default=""/>
  <arg name="fiducial_len_override" default=""/>
  <arg name="verbose" default="false"/>

  <!-- aruco_detect node configuration -->
  <node pkg="aruco_detect" name="aruco_detect" type="aruco_detect" output="screen">
    <param name="image_transport" value="$(arg transport)"/>
    <param name="publish_images" value="true"/>
    <param name="fiducial_len" value="$(arg fiducial_len)"/>
    <param name="dictionary" value="$(arg dictionary)"/>
    <param name="do_pose_estimation" value="true"/>
    <param name="vis_msgs" value="false"/>
    <param name="ignore_fiducials" value="$(arg ignore_fiducials)"/>
    <param name="fiducial_len_override" value="$(arg fiducial_len_override)"/>
    <param name="verbose" value="$(arg verbose)"/>
    
    <!-- Corrected remapping for camera topics -->
    <remap from="camera/compressed" to="$(arg camera_namespace)/image/$(arg transport)"/>
    <remap from="camera_info" to="$(arg camera_namespace)/camera_info"/>
  </node>
</launch>
```
By running `aruco_detect` on the host computer, the computational load is offloaded from the Alphabot.




