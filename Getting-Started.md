# Content
* [Before Starting](#before-starting)
* [Installation Guide](#installation-guide)

# Before Starting

The default operating system for Raspberry Pi is Raspberry Pi OS, which is based on Debian. Unfortunately, ROS is not supported on Debian. Therefore, we need to use **Ubuntu OS** for our purposes. Since we do not require a desktop environment, we can install Ubuntu Server instead of Ubuntu Desktop to save space and use fewer resources.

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




