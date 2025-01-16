# Universal Robot Setup Guide
Overview
--------

This tutorial demonstrates how to setup the interface between a UR robot and a PC.

### Hardware

You need a UR robot, a PC, and an ethernet cable.

### Software

*   On robot side, PolyScope provides the interface to transfer data through TCP/IP, and to control the robot.
*   On PC side, build this ROS2 driver and launch the robot driver to control the robot.

Steps
-----

1.  Power on the robot, and initialize the robot according to the instructions displayed on screen.
2.  Setup robot network (refer to [this manual](https://www.universal-robots.com/media/1226290/weiss_wsg_interfacing_universal_robots.pdf) on page 5):
    *   Navigate to `Setup Robot → Setup Network`
    *   Check `Static Address`
    *   Input a reasonable IP address, e.g. `192.168.1.2`
    *   Input Netmask as `255.255.255.0`, Gateway and DNS server as `0.0.0.0`
3.  Install ROS2 on PC, and build this robot driver under your `colcon_ws`.
4.  Setup PC network:
    *   Choose static IP address, e.g `192.168.1.100`
    *   Input Netmask as `255.255.255.0`, Gateway and DNS server as `0.0.0.0`. On Linux/Mac, the setting should look like this:
<p align="center">
  <img src="https://github.com/user-attachments/assets/67acf1f9-8ced-419b-8f62-e150c36b1127" width="500">
</p>
5.  Connect the UR5 and PC using an Ethernet cable.
6.  Launch the robot driver using `ros2 launch ur_robot_driver ur5.launch.py robot_ip:=192.168.1.2`
7.  Done!

Notes
-----

*   If your PC has only one Ethernet port, and you would like to connect to UR5 and Internet at same time, then you have several choices:
    1.  Purchase an [Ethernet-to-USB adapter](https://www.amazon.com/s?k=Ethernet-to-USB+adapter&crid=X7SYB3A96JNN&sprefix=ethernet-to-usb+adapter%2Caps%2C84&ref=nb_sb_noss_1), and plug one of the Etherent cable in the USB slot.
    2.  Purchase a [network switch](https://www.amazon.com/s?k=network+switch&crid=FHMWTL2GHTON&sprefix=network+switch%2Caps%2C112&ref=nb_sb_noss_1), and connect both UR5 and PC to the switch.