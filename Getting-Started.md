# Content
* [Before Starting](#before-starting)
* [Installation Guide](#installation-guide)
  * [Prepare the SD Card](#prepare-the-sd-card)
  * [Connect remotely to your Raspberry Pi](#connect-remotely-to-your-raspberry-pi)
  * [Install ROS Noetic on Raspberry Pi](#install-ros-noetic-on-raspberry-pi)
  * [Optimizing ROS on Raspberry Pi](optimizing-ros-on-raspberry-pi)

# Before Starting

The [Waveshare Alphabot2-Pi](https://www.waveshare.com/wiki/AlphaBot2) robot comes equipped with a Raspberry Pi. The default operating system for Raspberry Pi is Raspberry Pi OS, which is based on Debian. Unfortunately, ROS is not supported on Debian. Therefore, we need to use **Ubuntu OS** for our purposes. Since we do not require a desktop environment, we can install Ubuntu Server instead of Ubuntu Desktop to save space and use fewer resources.

### Recommended OS Version
This guide uses Ubuntu 20.04.6 LTS Server for this setup. As previously mentioned, this is a headless installation, which means it does not include a graphical user interface.

# Installation Guide

This guide provides a brief overview of the installation process on a machine running Ubuntu. For detailed instructions, please refer to the [Official Ubuntu Guide](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#1-overview)

## 1. Prepare the SD Card

First, insert the microSD card into your computer. Then run:

```bash
sudo snap install rpi-imager
```

This will install the raspberry pi imager. Once this is done, start the Imager and click `CHOOSE DEVICE`:

<p align="center">
<image src="https://github.com/Kons-5/ROS-for-the-Alphabot2/assets/80886847/990f4c73-44f7-4374-96a2-32006f621a2f"/>
</p>

This will lead you to the following menu, where you will choose your device accordingly with the device you have. For this guide, we will choose **Raspberry Pi 4**.

<p align="center">
<image src="https://github.com/Kons-5/ROS-for-the-Alphabot2/assets/80886847/2b9e7d6d-60c9-4ca6-9ddd-55d6aeb92eec"/>
</p>

Afterwards, open the `CHOOSE OS` menu, scroll down the menu and click `Other general-purpose OS`. Here you you can select Ubuntu and see a list of download options. For this tutorial we will select **UBUNTU SERVER 20.0.4.5 LTS for 64 bit architectures**. As indicated in the imager this will work for the Raspberry Pi 3, 4 and 400.

<p align="center">
<image src="https://github.com/Kons-5/ROS-for-the-Alphabot2/assets/80886847/0d77dd29-9bdf-45d3-896d-5e43c3549de9"/>
</p>

Lastly, click the `Choose Storage` menu and select the microSD card you have inserted. Afterward, click `Next`, and you will be presented with the following menu:

<p align="center">
<image src="https://github.com/Kons-5/ROS-for-the-Alphabot2/assets/80886847/11d7e840-51f9-4943-aaf5-198e0e467db3"/>
</p>

The Advanced options menu allows you to preconfigure a variety of network settings that would previously have required manual editing after flashing the SD card. Click `Edit Settings` to set the Raspberry Pi's username, hostname, and configure a wireless network to connect automatically on startup. This step is crucial for enabling remote connection via SSH.

<p align="center">
<image src="https://github.com/Kons-5/ROS-for-the-Alphabot2/assets/80886847/a530b2a0-70eb-4c6c-af57-4ac95bb5ddc2"/>
</p>

Next, navigate to the Services section and enable SSH as shown below:


<p align="center">
<image src="https://github.com/Kons-5/ROS-for-the-Alphabot2/assets/80886847/19d89308-fe31-412d-8fff-f5f534c0c73b"/>
</p>

These instructions ensure that your Raspberry Pi is properly configured for remote access and ready for further setup. Once you have entered your details, click `Save` and then `Yes` to flash your SD card!

Eject your SD card and insert it into your Raspberry Pi to continue to the next step.

## 2. Connect remotely to your Raspberry Pi

To connect to your Raspberry Pi remotely, you need two things:

- Its IP address on the local network
- An SSH client (SSH is a communication protocol between machines)

This is essential if you are running your device headless, but it’s also useful for accessing your Pi from anywhere.

### Determining the Pi’s IP Address

The easiest way to find your Raspberry Pi’s IP address is by checking the connected devices list on your WiFi router’s dashboard. Look for the hostname you set during setup, which in our case is `Alphabot2-00`.

If you don’t have access to your router dashboard, you can temporarily connect a monitor and keyboard to your Raspberry Pi and run:

```bash
hostname -I
```

This command will return your device’s IP address.

### Connecting via SSH

Once you have the IP address, you can connect to your Raspberry Pi using an SSH client. For our setup, use the following command:

```bash
ssh alphabot2@<your IP>
```

Replace `<your IP>` with the IP address of your Raspberry Pi.

## 3. Install ROS Noetic on Raspberry Pi

To install ROS, you'll only need a terminal. Open a terminal  via SSH as shown in the previous step.

You can find the complete reference to install ROS on the [ROS Wiki](http://wiki.ros.org/). Here, we’ll cover the essential steps and packages needed to get started.

#### Configure Ubuntu Repositories

Enable the restricted, universe, and multiverse repositories (which will probably be enabled by default):

```bash
sudo add-apt-repository universe
sudo add-apt-repository restricted
sudo add-apt-repository multiverse
```

#### Setup Sources

Add the ROS repository to your sources list:

```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt install curl # if you haven't already installed curl
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
sudo apt update
```

#### Install ROS Core Packages

Install the base ROS packages:

```bash
sudo apt install ros-noetic-ros-base
```

This will install the essential packages required to create nodes using topics and services.

To install additional ROS packages, use:

```bash
sudo apt install ros-noetic-PACKAGE_NAME
```

For example, to install the Robot State Publisher package:

```bash
sudo apt install ros-noetic-robot-state-publisher
```

#### Install Additional Tools and Dependencies

To install tools and dependencies for building ROS packages, run:

```bash
sudo apt install python3-rosdep python3-rosinstall python3-rosinstall-generator python3-wstool build-essential
```

#### Setup rosdep

Install and initialize rosdep:

```bash
sudo apt install python3-rosdep
sudo rosdep init
rosdep update
```

#### Setup Your Environment

Before using ROS, set up your environment:

```bash
source /opt/ros/noetic/setup.bash
```

To avoid running this command in every new terminal session, add it to your `.bashrc`:

```bash
echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
```

#### Start Developing

Create a catkin workspace:

```bash
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws
catkin_make
```

Source your catkin workspace:

```bash
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
```

With this setup, you're ready to develop with ROS on your Raspberry Pi.

## 4. Optimizing ROS on Raspberry Pi
The Raspberry Pi, while versatile and powerful for its size, has limitations in terms of processing power, memory, and storage space. To ensure optimal performance when running ROS, it's important to follow best practices to minimize resource consumption and avoid performance bottlenecks. Here are some key practices to consider:

### Compile with Fewer Cores

Compiling large ROS packages can be resource-intensive. Use `catkin_make` with fewer cores to avoid overwhelming the Raspberry Pi's limited resources. For example:

```bash
catkin_make -j2 -l2
```
This uses only 2 cores, reducing the risk of crashes and freezes during compilation.

To make this the default command, you can create an alias in your `.bashrc` file. Open your `.bashrc` file with a text editor:

```bash
nano ~/.bashrc
```

Add the following line at the end of the file:

```bash
alias catkin_make='catkin_make -j2 -l2'
```

Save the file and reload the `.bashrc`:

```bash
source ~/.bashrc
```

Now, every time you run `catkin_make`, it will use only 2 cores by default.

### Externalize Heavy Computation Work

Offload heavy computation tasks to a more powerful machine. For instance, use the Raspberry Pi for real-time sensor data processing and a remote computer for intensive path planning. This can be done using ROS's multi-machine setup. We will recall this later in the modules section.

### Configuring a Swap Partition on the Raspberry Pi

When working with resource-intensive applications on the Raspberry Pi, you might encounter issues related to insufficient memory. One effective solution is to configure a swap partition. A swap partition provides additional virtual memory by using disk space, which can help prevent your system from running out of RAM.

##### Steps to Configure a Swap Partition

1. **Check Existing Swap Space:**

   Before creating a new swap file, check if swap is already configured:
   ```bash
   free -h
   ```

2. **Create a Swap File:**

   Create a swap file of your desired size. Here, we create a 2GB swap file:
   ```bash
   sudo fallocate -l 2G /swapfile
   ```

   If `fallocate` is not available, you can use `dd`:
   ```bash
   sudo dd if=/dev/zero of=/swapfile bs=1M count=2048
   ```

3. **Set the Correct Permissions:**

   Set the correct permissions for the swap file:
   ```bash
   sudo chmod 600 /swapfile
   ```

4. **Set Up the Swap Space:**

   Set up the swap space and enable it:
   ```bash
   sudo mkswap /swapfile
   sudo swapon /swapfile
   ```

5. **Verify the Swap Space:**

   Verify that the swap space is active:
   ```bash
   sudo swapon --show
   free -h
   ```

6. **Make the Swap File Permanent:**

   To make the swap file permanent, add it to `/etc/fstab`:
   ```bash
   echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
   ```

