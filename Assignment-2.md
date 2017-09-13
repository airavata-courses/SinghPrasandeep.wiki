# Architecture and Flow  
![](https://github.com/airavata-courses/SinghPrasandeep/blob/master/Assignment2/design.png)  

# Design Flow

## RabbitMQ Messaging With Microservices  
A user can send messages to a RabbitMQ queue(s) using the API server. User Interface runs on a SimpleHTTPServer which allows users to send custom messages to a queue in RabbitMQ. Sent Acknowledgement is displayed to the user. To receive the sent message from a queue, the user needs to click on the receive button. The message will be fetched from the corresponding queue in RabbitMQ and displayed to the user.  
You can confirm with RabbitMQ by going to localhost:15672, logging as a guest and verifying the "queues" tab. You will see updations under queues tab for each click of send/receive button on the API server.

# Instructions  
Clone Master Repository to your machine  

## Install RabbitMQ server
Install [RabbitMQ](https://www.rabbitmq.com/download.html) server on your local machine and make sure its up and running  
If on ubuntu: use the command :   
```sudo server rabbitmq-server start```  
Go to localhost:15672 and log in as guest to the RabbitMQ server

## Start server for node microservice
Install npm, express, cors  
Navigate to Assignment2/node-microservice  
(Optional) To install npm modules
```
npm install
```
Run command `npm start` from  terminal  
Server should be up listening at localhost:3000/api/sayhello

## Start server for python microservice
Install python 2.7, flask, flask_cors, requests, pika  
Navigate to Assignment2/python-microservice  
Run command `python api.py` from  terminal  
Server should be up listening at localhost:5000/greeting  
  
## Start API server for User Interface
Navigate to Assignment2/UI  
Run command `python server_ui.py`  
Go to `localhost:8000` to access the application