# Overview

This page provides an overview of Suhas's contribution to the AESD Final Project - Speed Limit Assist.

The project, titled "Speed Limit Assist," aims to develop a prototype system to help drivers maintain appropriate speeds on highways. Suhas worked on the Client Side of the project, where he built an image for Raspberry Pi 3B with i2c, GPIO, and PWM modules enabled. He developed a driver module that writes to a 1.3-inch i2c OLED and APIs to initialize the OLED and display uppercase alphabets, numbers, and a few special characters. He utilized pwmchip0 to send PWM signals to a motor and LED. For this, he wrote a shell script. He also utilized GPIOs to get input from a switch and control indicator LEDs. The system has been configured to simulate two speeds (60 and 80). A yellow LED lights up when the speed is low, and a red LED lights up when the speed is high. Additionally, Suhas developed a socket client module which has been integrated with motor and display modules. The client receives the extracted speed limit from the server and displays the current speed and received speed on the display. It also displays a warning message when there's a mismatch.

## Video outline

- [Demo video link](https://www.youtube.com/watch?v=bZ-KuQsORQE)

- Project Overview
- Project Block Diagram
- Project Contribution
- Hardware Setup
- Testing and Demonstration

## Challenges

- Getting the i2c display working was quite challenging. Buildroot required the selection of many configs, for which wiki pages were helpful, but there were a few more configs that needed to be enabled, for which I referred to online resources. Initializing the display took some time, which required reference to the datasheet and reference manual.
- The raspberry Pi wasn't able to drive the motor which required an external amplifier and took some effort to working. 

## Lessons Learned

In this project, I acquired a diverse set of valuable skills:

- Gained experience in building images for actual hardware using Buildroot target system. 
- Learnt more about developing Buildroot modules to install custom applications and scripts into the rootfs of the newly built image.
- Learnt how to use shell scripts to control peripherals and how to call them in the C program.
- Learnt how to interface i2c OLED display and load the module.
- Learnt how to develop socket Client program.

