# Overview
This project aims to develop a software (driver and a daemon) that will allow to communicate with other boards or MCUs via GFSK provided by nrf24l01 radio-modules, and create a ready solution which could be easily deployed to a SBC (like RaspberryPi or OrangePi) by using Buildroot. The motivation behind this solution sources from desire to learn more about embedded Linux drivers development, as well as to create a useful solution, which can be used for home-automation projects or similar, where some long range wireless communication required.

![Final_project_chart](https://github.com/cu-ecen-aeld/final-project-CeSiumUA/assets/46378315/1dad97b5-6b6b-4812-ba35-f66c9a63764f)

# Target Build System
Buildroot will be used as a build system for this project, due to it flexibility, better documentation and much faster build time (compared to Yocto)

# Hardware Platform
OrangePi Zero (Provided by myself).

Buildroot support for OrangePi Zero: https://github.com/buildroot/buildroot/tree/master/board/orangepi/orangepi-zero

+ 2x nrf24l01 for radio communication (1 for testing with MCU, 1 for the project itself)
+ 1 MCU (STM32F411RET6) for testing

# Open Source Projects Used
Buildroot, [MQTT-C](https://github.com/LiamBindle/MQTT-C)

# Previously Discussed Content
This project will use code and scripts for Buildroot from Assignment 9 as a starting point, and used as a reference/modified according to project goal

# New Content
This project will uncover some new areas, as: SPI Linux drivers development, working with peripheral devices in embedded linux, advanced embedded linux networking, interaction with MQTT

# Shared Material
This project builds on the next component of the previous courses: [assignment 9 repo](https://github.com/cu-ecen-aeld/assignment-9-CeSiumUA), [assignment 3, tag assignmennt 9](https://github.com/cu-ecen-aeld/assignments-3-and-later-CeSiumUA/tree/assignment-9-complete)

# Source Code Organization
Buildroot: [final-project-CeSiumUA](https://github.com/CeSiumUA/final-project-CeSiumUA)

nrf24l01 linux driver code will be hosted in in a repository at [nrf24l01_linux_driver](https://github.com/CeSiumUA/nrf24l01_linux_driver)

retransmitter: [retransmitter](https://github.com/CeSiumUA/retransmitter)

test application for MCU: [tester app](https://github.com/CeSiumUA/stm32_nrf24l01)

## Team project members:

Fedir Katushonok

# Schedule Page
[Project Schedule](https://github.com/users/CeSiumUA/projects/5)

# Final Project Video
[Final-Project-Video](https://github.com/cu-ecen-aeld/final-project-CeSiumUA/wiki/Fedir's-Final-Project-Video)