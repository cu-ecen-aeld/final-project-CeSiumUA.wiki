# Overview

This page provides an overview of Fedir's contribution to the AESD Final Project

# Video Outline

See [YouTube Link](https://youtu.be/nIeofR9zUPo?si=aXScPy1yBtC50lnn)

The video demonstrates:
* A project overview
* A project test setup
* Sending commands from a test application, receiving data back
* Periodic data sending functionality

# Challenges

My most difficult challenges when implementing this project were:
* working with device-tree overlays and boot config. OrangePi Zero is enormously unpopular compared to RaspberryPi or Beaglebone, and it's pretty hard to find some useful articles/videos regarding OrangePi Zero. Thus, needed to dive into and try to figure out a lot of aspects myself.
* Implementing nRF24 SPI driver for Linux. It just feels more complicated compared to STM32, although it was interesting experience to get
* Debugging

# Lessons Learned

The most important topics I learned from this project were:
* Building Linux for some real hardware
* Implementing a Device-Tree Overlays
* Developing a Linux drivers
* Debugging and deploying of custom Linux image