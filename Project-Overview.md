## Temperature and Humidity Monitoring System


The Temperature and Humidity Monitoring System keeps an eye on how hot and damp it is around electrical components called busbars. It uses special sensors to constantly check the temperature and humidity in that area. These sensors don't need to touch anything to measure, so they're safe and accurate.

The main aim of this project is to make sure the temperature and humidity levels are always in the safe zone. Here's how it works:

1. We use special sensors to measure the temperature and humidity in real-time.
2. We make sure these sensors can talk to our computer system using something called I2C and GPIO.
3. We set up a small computer called a Raspberry Pi to collect all this data from the sensors.
4. Then, we make a program for our laptop to receive and show us the temperature and humidity readings.
5. The Raspberry Pi sends this data to our laptop using a special way of communicating called sockets.
6. If something goes wrong and the temperature or humidity gets too high, we get a notification so we can fix it before anything bad happens.

We're doing this project to put into practice what we've learned in our advanced software class. By using buildroot to create a special system and setting up drivers for the sensors, we're showing off our skills in making software for real-life gadgets. Plus, it's important to keep an eye on temperature and humidity to make sure our electrical systems stay safe and reliable.

![image](https://github.com/cu-ecen-aeld/final-project-sane5805/assets/112284209/58668a68-342b-46bd-b8a8-9da8ca3421fc)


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
