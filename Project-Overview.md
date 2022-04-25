# Overview

The goal of our project is to implement a buildroot image on two RaspberryPi 3b boards, and create a producer-consumer model to transfer on board and external sensor data from one Pi to another and to cloud platform. We will be coding our new modules in Python and will be using a RabbitMQ broker to hold various sensor data. This will allow the producer application to push data onto the RabbitMQ server periodically, and for the consumer application to then grab a specific sensor data.  The consumer will display magnetometer, gyroscope, accelerometer data on the LED display and push temperature, pressure and humidity data onto a cloud network, which for our project we are choosing to push to a free cloud server called Cloud4RPi. The various sensors mentioned will be coming from a raspberryPi sensor hat that attaches to the raspberryPi and has a wide range of sensors such as temperature, humidity, pressure, magnetometer, gyroscope, accelerometer, and a 8x8 array of LEDs. 

![system_diagram](https://user-images.githubusercontent.com/86031233/160261490-3cbb0065-841f-4ac6-9197-5f7d652ae66f.png)


# Target Build System

We will be using Buildroot as a target build system for both raspberry Pis, or in other words, for both the producer and consumer.

# Hardware Platform

We plan to source the following hardware for our project independent from the departments supply 
* 2x - Raspberry Pi 3b 
* 1x - Raspberry Pi Sense Hat 
* 1x - RabbitMQ Server (hosted)
* 1x - Cloud Platform (hosted)

# Open Source Projects Used

Reference [Pika](https://pika.readthedocs.io/en/stable/index.html) (AMQP 0-9-1 protocol) for RabbitMQ server communication.

Reference [Cloud4RPi Python library](https://github.com/cloud4rpi/cloud4rpi) (MQTT protocol) for Cloud4RPi server communication.

Reference [Sense HAT](https://pythonhosted.org/sense-hat/) for interfacing with sensors.

# Previously Discussed Content

* Cross compilation of code for Buildroot
* Build scripts for Buildroot
* Daemon start/stop/restart scripts
* Buildroot from assignment-8

# New Content

* Creating a buildroot image for the Raspberry Pi
* Interfacing with temperature, humidity, pressure, magnetometer, gyroscope, and accelerometers sensors using I2C
* Interfacing with 8x8 LED display using SPI
* Communication with RabbitMQ server using REST API over TCP/IP communication
* Communication with Cloud4RPi server using MQTT over TCP/IP communication
* Development of Consumer Application
* Development Producer Application

# Shared Material

* Utilizing RabbitMQ knowledge from Embedded Interface Design, Spring 2022. Code developed in EID was done by the same team as this group project. 

# Source Code Organization

Consumer application code and relative buildroot image [Consumer Repository](https://github.com/cu-ecen-aeld/final-project-emma-harper)

Producer application code and relative buildroot image [Producer Repository](https://github.com/cu-ecen-aeld/final-project-kejo1166)

We do not need any additional repositories. 

# Group Overview

## Team project members:
Emma Harper:
* Create an image for consumer raspberry pi
* Setup Cloud4RPi 
* Create Cloud4RPi dashboard
* Develop consumer application
* Consume messages from RabbitMQ server
* Publish temperature, humidity and pressure to Cloud4RPi
* Display information on LED display

Kenneth Jones:
* Create an image for producer raspberry pi
* Setup RabbitMQ server
* Create Cloud4RPi dashboard
* Develop producer application
* Push messages to RabbitMQ server
* Interface with temperature sensor
* Interface with humidity sensor
* Interface with pressure sensor
* Interface with magnetometer sensor
* Interface with gyroscope sensor
* Interface with accelerometer sensor

# Schedule Page
[Schedule Overview](https://github.com/cu-ecen-aeld/final-project-emma-harper/wiki/Schedule-Overview)

# Student Video Demos
[Emma’s Demo](https://github.com/cu-ecen-aeld/final-project-emma-harper/wiki/Emma's-Final-Project-Video)

[Kenneth’s Demo](https://github.com/cu-ecen-aeld/final-project-emma-harper/wiki/Kenneth's-Final-Project-Video)