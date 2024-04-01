## Overview
## Temperature and Humidity Monitoring System

Description:
The Temperature and Humidity Monitoring System is designed to ensure efficient and errorless current/power transmission through busbars by continuously monitoring the temperature and humidity of the environment surrounding the busbar conductors. The system utilizes a contactless temperature sensor and a humidity sensor to collect real-time data. This data is then communicated to a client device, such as a laptop, through a client-server model. The server, implemented on a Raspberry Pi board, interfaces with the sensors and communicates the collected data to the client via socket communication.

The primary goal of the project is to establish a robust monitoring system for busbar temperature and humidity. It involves, Implementing a contactless temperature sensor and a humidity sensor for real-time data collection.
Developing drivers for I2C and GPIO to interface with the sensors.
Configuring a Raspberry Pi board to act as a server, collecting data from the sensors and transmitting it to the client.
Implementing a client application on a laptop to receive and display the temperature and humidity data.
Ensuring seamless communication between the server and the client via socket communication.
Providing timely alerts or notifications to indicate any abnormal temperature or humidity levels, which could indicate potential issues such as overheating or positive corona discharge.

The motivation behind the Temperature and Humidity Monitoring System is to apply the concepts learned in ECEN 5713-Advanced Embedded Software Development to real-world hardware. By utilizing buildroot for building a Linux-based system image and configuring drivers for sensor interfacing, the project aims to demonstrate practical embedded software development skills. Additionally, the project addresses the critical need for monitoring conditions to prevent electrical failures and ensure the reliability of power transmission systems.

![image](https://github.com/cu-ecen-aeld/final-project-sane5805/assets/112284209/b5a1ef11-969d-4360-8d64-fbe9a8a9f146)


## Target Build System
For this project, our target build system will be Buildroot.

## Hardware Platform
* The hardware platform that would be supported for this project is the RPi.
* Humidity and temperature sensor.

## Open Source Projects Used
* https://abyz.me.uk/rpi/pigpio/cif.html
* https://buildroot.org/downloads/manual/manual.html

## Previously Discussed Content
* Buildroot lectures and code related to Assignment 4

## New Content
The new content we plan to cover include:
* GPIO driver development
* I2C Driver development
* Socket communication with RPi

## Shared Material
N/A

## Source Code Organization
All the code components are [here](https://github.com/cu-ecen-aeld/final-project-sane5805)

## Group Overview
Saurav Negi 

## Schedule Page
https://github.com/cu-ecen-aeld/final-project-sane5805/wiki/Project-Schedule
