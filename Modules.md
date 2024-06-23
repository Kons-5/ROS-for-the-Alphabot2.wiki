# Introduction

Welcome to the Modules section of the ROS for the Alphabot2 Wiki. This section provides detailed information about the various modules available for the Alphabot2, including their functionalities, installation instructions, and usage guides.

- **[Web Control](#web-control):** A ROS node that enables moving, and pan and tilt functionalities via a web interface.
- *(More modules will be added as they are developed.)*

# Web Control

The Web Control module is a ROS node that provides moving, and pan and tilt functionalities to the Alphabot2. It allows users to control the robot via a web interface.

## Installation

To use the Web Control module, you can clone just the `web_control` folder within this repository into your `catkin_ws/src` using `svn`:
```bash
cd ~/catkin_ws/src
svn checkout https://github.com/Kons-5/ROS-for-the-Alphabot2/trunk/web_control
```
Alternatively, you can clone the entire repository and then copy the `web_control` folder:
```bash
cd ~
git clone https://github.com/Kons-5/ROS-for-the-Alphabot2
cp -rf ROS-for-the-Alphabot2/web_control ~/catkin_ws/src
```

## Launching the ROS node

```bash
cd ~/catkin_ws
source devel/setup.bash
roslaunch web_control web_control.launch
```

## Configuration

# (...) future modules...
