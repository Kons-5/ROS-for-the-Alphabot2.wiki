# Content

- [Introduction](https://github.com/Kons-5/ROS-for-the-Alphabot2/wiki/Modules#installing-all-modules)
- [Installing All Nodes](https://github.com/Kons-5/ROS-for-the-Alphabot2/wiki/Modules#installing-all-modules)
- [Alphabot Drivers](https://github.com/Kons-5/ROS-for-the-Alphabot2/wiki/Modules#alphabot-drivers)
- [Motor Drive Nodes](https://github.com/Kons-5/ROS-for-the-Alphabot2/wiki/Modules#motor-driver-node)
- [Raspicam Node](https://github.com/Kons-5/ROS-for-the-Alphabot2/wiki/Modules#raspicam-node)

# Introduction

Welcome to the [Modules](https://github.com/Kons-5/ROS-for-the-Alphabot2/wiki/Modules) section of the [ROS for the Alphabot2 Wiki](https://github.com/Kons-5/ROS-for-the-Alphabot2/wiki). This section provides detailed information about the various modules available for the Alphabot2, including their functionalities, installation instructions, and usage guides.

The modules can be installed as a pack inside a "super node" or they may be installed individually.

# Installing All Modules

To install all available modules for the Alphabot2, you can clone the entire repository into your `catkin_ws/src`:
```bash
cd ~/catkin_ws/src
git clone https://github.com/Kons-5/ROS-for-the-Alphabot2
```

### Launching the ROS node

This repository includes a "super node" setup, which allows you to launch all nodes within this repository using a single launch file called `launch_all.launch`:

```bash
cd ~/catkin_ws
source devel/setup.bash
roslaunch ROS-for-the-Alphabot2 launch_all.launch
```

The `launch_all.launch` file is designed to start all necessary nodes for the Alphabot2. Please inspect this file and tweak it to your needs if you have additional nodes or specific configurations. By default, the launch file runs the following nodes:
- `raspicam_node`
- `web_control`
- `...`

### Configuration

The configuration for the "super node" follows the same pattern as described in the individual module sections. Please refer to the respective sections for detailed configuration options.

Examples:
```
roslaunch ROS-for-the-Alphabot2 launch_all.launch enable_raw:=true base_link_diameter:=0.12 max_speed:=1.2
```

# AlphaBot Drivers

The `alphabot_drivers` package provides the necessary low-level drivers to interface with the AlphaBot2 hardware. This package includes the motor control, PWM control for servos, and other hardware interactions required by the AlphaBot2 robot.

### Features

- **Motor Control**: Provides functions to control the AlphaBot2 motors for movement.
- **Servo Control**: Interfaces with the PWM controller to manage servo positions for pan and tilt functionalities.
- **Sensor Integration**: Allows integration with various sensors mounted on the AlphaBot2.

### Usage

The `alphabot_drivers` package is used by higher-level control nodes, such as the `web_control` module, to interface with the hardware components of the AlphaBot2. There is no need for direct user interaction with this package under normal usage scenarios.

# Motor Driver Node

The `web_control` module is a ROS node that provides moving, and pan and tilt functionalities to the Alphabot2. It allows users to control the robot via a web interface.

### Installation

To install the Web Control module along with the required driver package, follow these steps:

#### Option 1: Install Individually Using `svn`

1. Navigate to your catkin workspace source directory:

   ```bash
   cd ~/catkin_ws/src
   ```

2. Checkout the `web_control` module using `svn`:

   ```bash
   svn checkout https://github.com/Kons-5/ROS-for-the-Alphabot2/trunk/web_control
   ```

3. Checkout the `alphabot_drivers` module using `svn`:

   ```bash
   svn checkout https://github.com/Kons-5/ROS-for-the-Alphabot2/trunk/alphabot_drivers
   ```

Alternatively, you can clone the entire repository outside of `catkin_ws/src` and then copy the `web_control` and the `alphabot_drivers` folder:
```bash
cd ~
git clone https://github.com/Kons-5/ROS-for-the-Alphabot2
cp -rf ROS-for-the-Alphabot2/web_control ~/catkin_ws/src
cp -rf ROS-for-the-Alphabot2/alphabot_drivers ~/catkin_ws/src
```

### Launching the ROS node

To launch the `web_control` node individually you can type:
```bash
cd ~/catkin_ws
source devel/setup.bash
roslaunch web_control web_control.launch
```

### Configuration

Different Alphabot2 models may have varying `base_link` diameters (the robot's main body diameter) and maximum speeds. These parameters can be set through the `roslaunch` command. By default, they take the values of 0.1 [m] for diameter and 1.5 [m/s] for maximum speed. You can modify these values as needed for your specific robot model.

Example:
```bash
roslaunch web_control web_control.launch base_link_diameter:=0.12 max_speed:=1.2
```
This command sets the `base_link_diameter` to 0.12 [m] and the `max_speed` to 1.2 [m/s].

Alternatively, the default values can be overwritten inside the `web_control.launch` file:
```bash
<!-- Default parameters -->
<arg name="base_link_diameter" default="0.1" />
<arg name="max_speed" default="1.5" />
```

### Usage

After connecting to the Alphabot2 via SSH and launching the node, simply type the Alphabot2's IP address in a web browser followed by the port 8000 to teleoperate the robot in your computer. This is,
```
https://[ALPHABOT'S IP]:8000/
```
This can be found through the router's user interface (instructions may vary with the model). 

Alternatively, one might use the Alphabot's local name:
```
https://Alphabot2-XX.local:8000/
```

### Troubleshooting Common Errors and Missing Modules

#### 1. Missing Python Modules

If you encounter errors indicating that specific Python modules are missing, you can usually resolve them by installing the required packages using `pip`. Below are some common errors and their solutions:

##### No module named 'bottle'
The `bottle` module is a lightweight WSGI micro web framework for Python.

**Solution:**
```bash
pip install bottle
```

##### No module named 'RPi'
The `RPi.GPIO` module is used to control the GPIO pins on the Raspberry Pi.

**Solution:**
```bash
pip install RPi.GPIO
```

##### No module named 'smbus'
The `smbus` module is used for I2C communication.

**Solution:**
```bash
pip install smbus
```

#### 2. RuntimeError: Not running on a RPi!
As explained [here](https://dev.to/admantium/raspberry-pi-tank-kit-assembly-installation-on-ubuntu-server-2004-21ok) this error is quite persistent and occurs when the `RPi.GPIO` module detects that it's not running on a Raspberry Pi. This might be due to improper environment settings or configurations.

**Solution:**
To solve it, first reinstall `rpi.gpio`.

```bash
sudo pip3 install rpi.gpio --upgrade
```

Second, create a new UDEV rule, a new system group, and add the user `pi` to this group:

```bash
sudo touch /etc/udev/rules.d/91-gpio.rules && echo 'KERNEL=="gpiomem", OWNER="root", GROUP="gpio"' | sudo tee /etc/udev/rules.d/91-gpio.rules
sudo groupadd -f --system gpio
sudo usermod -a -G gpio alphabot2
```

#### 3. No access to /dev/mem. Try running as root!
This error occurs when the script does not have the required permissions to access GPIO pins.

**Solution:**
Instead of running your script as root, you can grant the necessary permissions by adding your user to the `gpio` group and configuring udev rules:

1. Create a udev rule:
   ```bash
   sudo touch /etc/udev/rules.d/91-gpio.rules
   echo 'KERNEL=="gpiomem", OWNER="root", GROUP="gpio"' | sudo tee /etc/udev/rules.d/91-gpio.rules
   ```

2. Add the `gpio` group and add your user to it:
   ```bash
   sudo groupadd -f --system gpio
   sudo usermod -a -G gpio $(whoami)
   ```

3. Reboot your Raspberry Pi for the changes to take effect:
   ```bash
   sudo reboot
   ```

# Raspicam Node
### Camera Integration

For integrating the camera with the AlphaBot2, we are using the [raspicam_node](https://github.com/UbiquityRobotics/raspicam_node) developed by Ubiquity Robotics. This node provides an interface to the Raspberry Pi camera, allowing it to be used with ROS. However, to ensure compatibility with ROS Noetic, a few tweaks are necessary. Credits to the solution provided on [GitHub issue #112](https://github.com/UbiquityRobotics/raspicam_node/issues/112#issuecomment-982987227).

### Installing raspicam_node

To install the `raspicam_node` for ROS Noetic, follow these steps:

1. **Ensure the camera is working:**

   Make sure the camera works with the `raspistill` command. Edit the `/boot/firmware/config.txt` file and add the following lines below `[all]`:

   ```
   start_x=1
   gpu_mem=512
   ```

   Test the camera:

   ```bash
   raspistill -v -o test.jpg
   ```

2. **Clone the raspicam_node repository:**

   ```bash
   cd ~/catkin_ws/src
   git clone https://github.com/UbiquityRobotics/raspicam_node
   ```

3. **Install necessary libraries:**

   ```bash
   sudo apt install libraspberrypi-dev libraspberrypi0 libpigpiod-if-dev
   ```

4. **Install additional ROS dependencies:**

   ```bash
   sudo apt install ros-noetic-compressed-image-transport ros-noetic-camera-info-manager ros-noetic-diagnostic-updater
   ```

5. **Build the package:**

   ```bash
   cd ~/catkin_ws
   catkin_make
   ```
6. **Source your workspace:**

   ```bash
   source ~/catkin_ws/devel/setup.bash
   ```

7. **Running the raspicam_node:**

   ```bash
   roslaunch raspicam_node camerav2_1280x960.launch
   ```

8. **Testing the camera node:**

   On the Raspberry Pi, run the raspicam_node launch file:

   ```bash
   roslaunch raspicam_node camerav2_[RESOLUTION].launch
   ```
Where `[RESOLUTION]` is the resolution with which you wish the camera to work. More topics on this in [Known issues](https://github.com/Kons-5/ROS-for-the-Alphabot2/wiki/Known-Issues).

   On your PC, use `rqt_image_view` to view the camera feed:

   ```bash
   rqt_image_view
   ```
