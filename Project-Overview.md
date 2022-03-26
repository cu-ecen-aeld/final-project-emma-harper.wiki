# Overview
TBD: Add your project overview, including goals and motivation. Include at least one block diagram showing all hardware components and interactions.

The goal of our project is to implement a buildroot image on two RaspberryPi 3b boards, and create a producer-consumer model to transfer on board and external sensor data from one Pi to another. We will be coding our new modules in Python and will be using a RabbitMQ broker to hold various sensor data. This will allow the producer to push data onto the RabbitMQ server periodically, and for the consumer to then grab a specific sensors data and push that data onto a cloud network, which for our project we are choosing to push to a free cloud server called Cloud4RPi. The various sensors mentioned will be coming from a raspberryPi sensor hat that attaches to the raspberryPi and has a wide range of sensors such as temperature, humidity, an accelerometer, and a range of LEDs. 
# Target Build System

We will be using Buildroot as a target build system for both raspberryPis, or in other words, for both the producer and consumer.

# Hardware Platform
TBD: Mention hardware platform you plan to use. Include additional detail about how you plan to support with your build platform, including links to relevant documentation, if not in the list of currently Supported Hardware.

We plan to source the following hardware for our project independent from the departments supply 
* 2x - Raspberry Pi 3b 
* 1x - Raspberry Pi Sense Hat 
* 1x - Hosted RabbitMQ server

# Open Source Projects Used
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

# Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

* Cross compilation of code for Buildroot and Yocto
* Build scripts for Buildroot and Yocto
* Daemon server script

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

* Creating a buildroot image for the Raspberry Pi
* New sense hat driver
* Using Python in modules
* Connecting to a cloud server
* Using a messaging broker - RabbitMQ
* Using MQTT API

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using components from previous semesters by yourself or others.

* Utilizing RabbitMQ knowledge from Embedded Interface Design, Spring 2022. Code developed in EID was done by the same team as this group project. 

# Source Code Organization
TBD: Modify the content below:

Consumer application code and relative buildroot image [Consumer Repository](https://github.com/cu-ecen-aeld/final-project-emma-harper)

Producer application code and relative buildroot image [Producer Repository](https://github.com/cu-ecen-aeld/final-project-kejo1166)

We do not need any additional repositories. 

# Group Overview
TBD: Fill in this section for group projects, delete it for individual projects
TBD: list members. List high level role in the project for each member

## Team project members:
Emma Harper:
* create image for consumer and use raspberry pi to get sensor information from producer and push information to the cloud.
Kenneth Jones:
* create image for producer and use the raspberry pi sense hat to obtain sensor measurements. 

# Schedule Page
[Schedule Overview](https://github.com/cu-ecen-aeld/final-project-emma-harper/wiki/Schedule-Overview)