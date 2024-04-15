## Temperature Monitoring System

This project encompasses the development of a sophisticated monitoring system tailored to track temperature and humidity levels within a designated area. Employing cutting-edge sensors, this system ensures continuous surveillance without the need for physical contact, thereby guaranteeing both safety and accuracy.

## Goals
The primary objective of this initiative is to maintain optimal temperature and humidity conditions within the monitored environment. The following steps outline the operational framework:

* Utilization of advanced sensors for real-time temperature and humidity measurements.
* Establishment of seamless communication between the sensors and our computer system through protocols like I2C.
* Configuration of a Raspberry Pi, acting as a central hub, to aggregate data from the sensors.
* Development of a bespoke software application to visualize temperature and humidity readings on a laptop.
* Implementation of socket-based communication to facilitate data transmission from the Raspberry Pi to the laptop.
* Integration of a notification mechanism to alert stakeholders promptly in case of abnormal temperature or humidity levels, enabling swift corrective action.

## Project Motivation
This project serves as a practical application of the principles learned in our advanced software class. By leveraging tools like buildroot for system customization and configuring sensor drivers, we demonstrate proficiency in crafting software solutions for tangible devices. Additionally, the significance of monitoring temperature and humidity cannot be overstated, as it plays a pivotal role in ensuring the reliability and safety of electrical systems.

## Block Diagram
![image](https://github.com/cu-ecen-aeld/final-project-sane5805/assets/112284209/59c40065-1630-411e-a2a3-7fbdd0f69c8c)

## Target Build System
For this project, the target build system will be Buildroot.

## Hardware Platform
* The hardware platform that would be supported for this project is the RPi.
* Temperature sensor.

## Open Source Projects Used
* https://olegkutkov.me/2017/08/10/mlx90614-raspberry/
* https://www.geeksforgeeks.org/tcp-server-client-implementation-in-c/
* https://learn.adafruit.com/using-melexis-mlx90614-non-contact-sensors/wiring-and-test
* https://www.youtube.com/watch?v=wJ9F0RhGyYI&ab_channel=EliArad
* https://unix.stackexchange.com/questions/185044/buildroot-missing-i2c-kernel-modules

## Previously Discussed Content
* Buildroot lectures and code related to Assignment 4

## New Content
The new content planned to cover:
* I2C Driver development
* Socket communication with RPi from windows pc

## Shared Material
N/A

## Source Code Organization
* All the Buildroot code is [here](https://github.com/sane5805/aesd_final_proj_code)
* All the sensor & socket code is [here](https://github.com/sane5805/final-project-aesd-utils)

## Group Overview
Saurav Negi - sane5805@colorado.edu
* RPi bring-up
* Sensor code development & testing
* Sensor interfacing
* Stablishing socket communication b/w server & client

## Schedule Page
The schedule page is [here](https://github.com/cu-ecen-aeld/final-project-sane5805/wiki/Project-Schedule)
