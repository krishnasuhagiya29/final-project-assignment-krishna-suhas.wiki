
# Overview
The project, titled "Speed Limit Assist," aims to develop a prototype system to help drivers maintain appropriate speeds on highways. It utilizes the pytesseract which is an open-sorce Python wrapper for Tesseract OCR (Optical Character Recognition) engine to process static PNG images on a server Raspberry Pi and Python Imaging Library (PIL) to extract speed data from the sign board. This data is then sent over a socket to the client Raspberry Pi. The client Raspberry Pi receives the speed data, which, combined with the position of a switch, is used to notify the driver. A warning message is displayed if the speed limit is exceeded or if the speed is significantly lower than the limit. There are also LED indicators for further assistance.

# Contribution
* Developed a python script to take 4 different speed limit board PNG images as inputs, extract speed limit number from them and call the server application every 10 seconds.
* Developed a server application to send the extracted speed number to the client over the socket.
* Additional activities: Enabled and verified the gstreamer in a client-server setup with two Raspberry Pi's. More information is available at [GStreamer setup for Raspberry Pi 3B+](https://github.com/cu-ecen-aeld/final-project-krishnasuhagiya29/wiki/GStreamer-setup-for-Raspberry-Pi-3B)

# Video Outline
The demo video is available at [video](https://o365coloradoedu-my.sharepoint.com/:v:/g/personal/krsu6520_colorado_edu/Eex_jOJwpUtDmk0Lp-O9UfkB36oXC1DEEr4BpKdIHtqm3g?e=T0qJl4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

The demo video demonstrates:
* The python script implementation using pytesseract and PIL (Python Imaging Library)
    * pytesseract is a Python wrapper for Tesseract OCR, which is an open-source optical character recognition engine. It allows us to extract text from images using Tesseract OCR directly from the Python code.
    * The Python Imaging Library (PIL) is a library for opening, manipulating, and saving many different image file formats. It provides a wide range of image processing capabilities, including resizing, cropping, rotating, filtering, and more.
* The server application implementation
* How to run the project demo with the above implementation and the [client](https://github.com/cu-ecen-aeld/final-project-Suhas-Reddy-S/wiki/Suhas-Srinivasa-Reddys's-Contribution-to-Speed-Limit-Assist) implementation

**Note:** 
* The following packages were enabled from the buildroot:
    * BR2_PACKAGE_PYTHON3=y
    * BR2_PACKAGE_PYTHON3_PY_PYC=y
    * BR2_PACKAGE_PYTHON_PILLOW=y
    * BR2_PACKAGE_PYTHON_PIP=y
* The user might need to change the system time using `sudo date MMDDhhmm[[CC]YY][.ss]`command
* Before running the speed-detect python script, it is required to install the pytesseract library using `sudo pip install pytesseract` command

# Challenges
* There were not enough references for enabling the gstreamer from buildroot configurations. So, it was required to go step by step as following:
    * Enable all basic gstreamer configurations: https://github.com/cu-ecen-aeld/final-project-krishnasuhagiya29/commit/06377bc79c204a1a02e8add810617abc6db69fe7
    * BR2_TARGET_ROOTFS_EXT2_SIZE was not enough to enable the gstreamer configurations. So, had to increase the ext2 filesystem from 120M to 250M.
    * UUID is required to be enabled as done in https://github.com/cu-ecen-aeld/final-project-krishnasuhagiya29/commit/e6eea2306f36b894ba8d6a37da579b54a82ffce9 to fix this error: 
        * ![uuid](https://github.com/cu-ecen-aeld/final-project-Suhas-Reddy-S/assets/144068129/2d6c95bf-271f-4a0b-b7fb-00fb4e3a7310)
    * Enable the graphics, display, utilities and dependent configurations: 
        * https://github.com/cu-ecen-aeld/final-project-krishnasuhagiya29/commit/e6eea2306f36b894ba8d6a37da579b54a82ffce9
        * https://github.com/cu-ecen-aeld/final-project-krishnasuhagiya29/commit/942b8b26024366447392374c1eed1faddabb7c3c
        * https://github.com/cu-ecen-aeld/final-project-krishnasuhagiya29/commit/c544c1bc0b8890f445331b1911d246c183fec63d
        * https://github.com/cu-ecen-aeld/final-project-krishnasuhagiya29/commit/67803ac0166ae7db9719fdf76216f70ae5dbbe6f
* Switch to using the OCR due to time crunch as enabling the gstreamer option took longer than expected. 
    * autovideosink (sink to the screen) option was not fully functional due to some missing display related configuration. Could have explored more about the other sink options.

# Lessons Learnt
* Explored a video streaming platform like gstreamer and its related configuration and types of streaming methods
* Explored and understood how the OCR engine can be used to extract the data from the images
* Developed a server application and used that to send the data from one real hardware to the another one

# References
* https://github.com/h/pytesseract
* https://gstreamer.freedesktop.org/