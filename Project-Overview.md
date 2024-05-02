# Overview

The project, titled "Speed Limit Assist," aims to develop a prototype system to help drivers maintain appropriate speeds on highways. It utilizes the pytesseract which is an open-sorce Python wrapper for Tesseract OCR (Optical Character Recognition) engine to process static PNG images on a server Raspberry Pi to extract speed data from the sign board. This data is then sent over a socket to the client Raspberry Pi. The client Raspberry Pi receives the speed data, which, combined with the position of a switch, is used to notify the driver. A warning message is displayed if the speed limit is exceeded or if the speed is significantly lower than the limit. There are also LED indicators for further assistance.

# Block Diagram

![BlockDiagram](https://github.com/cu-ecen-aeld/final-project-Suhas-Reddy-S/assets/143859218/426cd8f5-def1-43ce-a4a3-55c0520dbb61)

# Motivation

The motivation for this project is driven by our interest in exploring Advanced Driver Assistance Systems (ADAS) that enhance the safety of drivers and passengers. This project focuses on employing Embedded Linux, providing an opportunity to learn how to build images using Buildroot and develop custom driver modules. These modules will support various components such as I2C displays, GPIO-based motors and switches, and socket server and client communication. Additionally, the project allows for the exploration of OpenCV and the integration of different modules, aiming to deepen our understanding and proficiency in these advanced technologies.

# Goals

* Build custom images for Raspberry Pi 3 model B using Buildroot target build system.
* Develop a socket server client application to establish communication between the server and client raspberry Pis.
* Utilize OpenCv on Sever Raspberry Pi for feature extraction from the sign board and send the value over socket to the client.
* Process the received speed on Client to Warn and intimate the driver.
* Develop custom I2C driver to interface the display for warning signal. 
* Interfacing LED, switch, and motor with client Raspberry pi using GPIO.
* Explore Gstreamer and configure it while building buildroot image.

# Stretched Goal

* Use Yocto to Build image for Client Raspberry Pi

# Target Build System

* Buildroot

# Hardware Platform

### Components to be used
* 2 x Raspberry Pi 3 model B for server and client.
* I2C display
* DC motor
* LED
* Switch

# Open Source Projects

* [Buildroot - BusyBox](https://git.busybox.net/buildroot/?h=2022.02.x)
* [G-Streamer](https://github.com/buildroot/buildroot/tree/2022.02.x/package/gstreamer1)
* [Cameradriver](https://www.linuxtv.org/downloads/legacy/video4linux/v4l2dwgNew.html)
* [pytesseract](https://pypi.org/project/pytesseract/)
* [I2Cdriver](https://www.kernel.org/doc/html/latest/i2c/writing-clients.html)

# Previously Discussed Content

* Buildroot Bringup
* Socket server application
* Linux Device Driver

# New Content

* Building custom image for Raspberry Pi using Buildroot.
* Custom I2C driver
* Implementing Socket Client
* GPIO for LED, Switch and Motor
* Gstreamer

# Shared Material

NA

# Source Code Organization

* [Server](https://github.com/cu-ecen-aeld/final-project-krishnasuhagiya29)
* [Client](https://github.com/cu-ecen-aeld/final-project-Suhas-Reddy-S)
* [Driver](https://github.com/krishnasuhagiya29/final-project-assignment-krishna-suhas)

# Group Overview

* Project will be done by group of 2

## Team project members

* Krishna Suhagiya [Demo Video](https://github.com/cu-ecen-aeld/final-project-krishnasuhagiya29/wiki/Krishna-Suhagiya's-Contribution-to-Speed-Limit-Assist)
- Server Raspberry Pi 3B Bring-up.
- Socket Sever Application.
- OpenCv application for feature extraction.
- [Explore G-Streamer](https://github.com/cu-ecen-aeld/final-project-krishnasuhagiya29/wiki/GStreamer-setup-for-Raspberry-Pi-3B) 

* Suhas Srinivasa Reddy [Demo Video](https://github.com/cu-ecen-aeld/final-project-Suhas-Reddy-S/wiki/Suhas-Srinivasa-Reddys's-Final-Project-Video)
- Client Raspberry Pi 3B Bring-up.
- Interfacing OLED display via I2C.
- Interfacing motor, switch and LED.
- Socket Client Application. 



# Schedule Page

[Project Schedule](https://github.com/users/krishnasuhagiya29/projects/1/views/1)

# Student Video Demos
[Krishna Suhagiya's Final Project Video](https://github.com/krishnasuhagiya29/final-project-assignment-krishna-suhas/wiki/Krishna-Suhagiya's-Final-Project-Video)

[Suhas Srinivasa Reddy's Final Project Video](https://github.com/krishnasuhagiya29/final-project-assignment-krishna-suhas/wiki/Suhas-Srinivasa-Reddys's-Final-Project-Video)

