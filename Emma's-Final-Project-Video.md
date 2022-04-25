This page provide's an overview of Emma Harper’s contribution to the AESD Final Project

# Video Outline
See [Emma’s demo video link](https://drive.google.com/file/d/10lp3KpNfh1FjO21v2WJxKY2a7fcdhITF/view?usp=drivesdk)

The video demonstrates:

* RabbitMQ hosted server for consumer
* Demo of sensehat on raspberry pi properly displaying data pulled from rabbitMQ on LEDs 
* Cloud4Rpi dashboard displaying the temperature, pressure, and humidity sent by the consumer code.

# Challenges
My most difficult challenge when implementing this project were:

* Figuring out why pip wouldnt work on the raspberry pi and working around package dependencies.
* Using python in the consumer code to pull from the rabbitMQ server.  

# Lessons Learned
The most important topics I learned from this project were:

* How to implement a python program with buildroot and externally install hosted python packages
* How to use web based servers, such as rabbitMQ and cloud4RPi to push and pull relative data
