# Overview
This project aims to develop a software (driver and a daemon) that will allow to communicate with other boards or MCUs via GFSK provided by nrf24l01 radio-modules, and create a ready solution which could be easily deployed to a SBC (like RaspberryPi or OrangePi) by using Buildroot. The motivation behind this solution sources from desire to learn more about embedded Linux drivers development, as well as to create a useful solution, which can be used for home-automation projects or similar, where some long range wireless communication required.

![FInal_project_chart](https://github.com/cu-ecen-aeld/final-project-CeSiumUA/assets/46378315/11289243-9685-410b-a6f3-022fd5d4b737)


# Target Build System
Buildroot will be used as a build system for this project, do to it flexibility, better documentation and much faster build time (compared to Yocto)

# Hardware Platform
OrangePi Zero (Provided by myself).
+ 2x nrf24l01 for radio communication (1 for testing with MCU, 1 for the project itself)
+ 1 MCU (STM32F411RET6) for testing
+ LCD display

# Open Source Projects Used
Buildroot, [MQTT-C](https://github.com/LiamBindle/MQTT-C)

# Previously Discussed Content
This project will use code from aesdchar driver with ioctl from Assignment 9 as a starting point, and used as a reference/modified according to project goal

# New Content
This project will uncover some new areas, as: SPI/I2C drivers development, working with peripheral devices in embedded linux, advanced embedded linux networking, interaction with MQTT

# Shared Material
This project builds on the next component of the previous courses: [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki)

# Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Group Overview
TBD: Fill in this section for group projects, delete it for individual projects

## Team project members:

TBD: list members.  List high level role in the project for each member

# Schedule Page
TBD: Include link to shared schedule wiki page below.