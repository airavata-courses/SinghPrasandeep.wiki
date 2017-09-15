# Architecture and Flow  
![](https://github.com/airavata-courses/SinghPrasandeep/blob/master/Assignment2/design.png)  

# Design Flow

## RabbitMQ Messaging With Microservices  
A user can send messages to a RabbitMQ queue(s) using the API server. User Interface runs on a SimpleHTTPServer which allows users to send custom messages to a queue in RabbitMQ. Sent Acknowledgement is displayed to the user. To receive the sent message from a queue, the user needs to click on the receive button. The message will be fetched from the corresponding queue in RabbitMQ and displayed to the user.  

* Can send message from one microservice and fetch the same message from another microservice  
* Can send multiple messages from Python microservices and Node Microservices.  
* Can receive all messages in a queue one by one by clicking Python's receive button more than once. (Will show nothing if the queue is empty)  
  
You can confirm with RabbitMQ by going to localhost:15672, logging as a guest and verifying the "queues" tab. You will see updations under queues tab for each click of send/receive button on the API server.

# Instructions  
For the project to work, install Docker on your local machine and then execute mentioned commands from terminal

## Docker Installation
## Ubuntu
Link -> https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04

## Mac OS
Link -> https://docs.docker.com/docker-for-mac/install/#where-to-go-next

## Windows 10
Link -> https://docs.docker.com/docker-for-windows/install/#download-docker-for-windows  
Open and Run the file.  
Follow instructions. You might have to sign out and Restart your windows for docker to start

### Enable Hyper -V on your machine  
Run powershell as admin and enter the below command  
Enable-WindowsOptionalFeature -Online -FeatureName:Microsoft-Hyper-V -All  
Link -> https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v

### Enable Virtualisation in BIOS  
Reboot your windows and go to BIOS  
Enable Virtualisation   
Link -> http://www.sysprobs.com/disable-enable-virtualization-technology-bios

# Commands To Run
### RabbitMQ server
```sudo docker run -d --hostname rabbitRabbit --name rabRabbit -p 15672:15672 -p 5672:5672 -p 5671:5671 rabbitmq:3-management```  
Go to localhost:15672 and log in as guest to the RabbitMQ server

### API server
```sudo docker run -d -p 8000:8000  singhprasandeep/api-server python server_ui.py```

### Python microservice
```sudo docker run -d -p 5000:5000 --link rabRabbit:rabbitRabbit --name=msp singhprasandeep/python-dockerized python3 api.py```
  
### Node microservice  
```sudo docker run -d -p 3000:3000 --link rabRabbit:rabbitRabbit --name=msn singhprasandeep/node-dockerized npm start```  
  
Once all the images are pulled and the services are up, go to [localhost:8000](http://localhost:8000/) to run the application  
*Note : If on clicking SEND, you do not see any output, click on the RECEIVE button. Both sent and received messages will get displayed