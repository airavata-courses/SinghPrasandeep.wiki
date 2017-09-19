# Architecture and Flow  
![](https://github.com/airavata-courses/SinghPrasandeep/blob/master/Assignment2/Design2.png)  

# Design Flow
## Virtual Machines  
There are 2 virtual machines used for this application. Microservices have been dockerized and separated out from the gateway. RabbitMQ and Jenkins reside on one VM. Interactions occur between the VMs through RabbitMQ

## RabbitMQ Messaging With Microservices  
A user can send messages to a RabbitMQ queue(s) using the API server. User Interface runs on a SimpleHTTPServer which allows users to send custom messages to a queue in RabbitMQ. Sent Acknowledgement is displayed to the user. To receive the sent message from a queue, the user needs to click on the receive button. The message will be fetched from the corresponding queue in RabbitMQ and displayed to the user.  

* Can send message from one microservice and fetch the same message from another microservice  
* Can send multiple messages from Python microservices and Node Microservices.  
* Can receive all messages in a queue one by one by clicking Python's receive button more than once. (Will show nothing if the queue is empty)  
  
You can confirm with RabbitMQ by going to http://149.165.156.204:15672, logging as a guest and verifying the "queues" tab. You will see updations under queues tab for each click of send/receive button on the API server.

# Instructions  
Go to [Run Application](http://149.165.156.204:8000/) to run the application  
*Note : If on clicking SEND, you do not see any output, click on the RECEIVE button. Both sent and received messages will get displayed