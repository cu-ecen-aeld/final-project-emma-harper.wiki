This page provide's an overview of Kenneth's contribution to the AESD Final Project.

# Video Outline
See [Sense Hat Live - Producer Demo](https://drive.google.com/file/d/1fMOgebl5HFixd3Z34QjP_qrLuM3SSpnC/view?usp=sharing)

The video demonstrates:

* Automatic start of the sense hat live application with LED indicators
* RabbitMQ server
* Publishing of message from the sense hat live application
* Shutdown of the application
* Manipulation the sense hat sensor values

# Challenges
My most difficult challenge when implementing this project were:

* Determining which buildroot packages are required to have the desired functionality
* Building python packages that are not standard python packages (i.e. setup.py not included in root packages directory) 

# Lessons Learned
The most important topics I learned from this project were:

* Working with buildroot to create custom packages (specifically with python)
* Setting up WIFI on a raspberry pi using buildroot and command line
* Understanding buildroot log output.  The output logs are bit verbose; however, they provide good detail to build issues
* Setting up and managing a RabbitMQ server
* Understanding Cloud4Rpi's platform and MQTT API.
* Using pika to create a robust RabbitMQ producer and consumer driver