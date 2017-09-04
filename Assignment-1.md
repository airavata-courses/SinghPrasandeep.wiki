# Architecture and Flow
![](https://github.com/airavata-courses/SinghPrasandeep/blob/master/Assignment1/Images/Assignment1.png)  

# Design Flow
User Interface runs on a SimpleHTTPServer which acts as a API server and routes requests to respective microservices. Clicking on individual buttons in the UI calls the respective microservices. Clicking on the Communication button places a request from the Python server(localhost:5000) to Java(localhost:8080) and Node(localhost:3000) servers. Their response is routed back to the client via the Python server

# Instructions  
Clone Repository to your machine  

## Start server for java microservice
Install java 1.8  
Navigate to /java-microservice  
Run command `java -jar target/gs-spring-boot-docker-0.1.0.jar` from  terminal  
Server should be up listening at localhost:8080/hi

## Start server for node microservice
Install npm, express, cors  
Navigate to /node-microservice  
(Optional) To install npm modules
```
npm install
```
Run command `npm start` from  terminal  
Server should be up listening at localhost:3000/api/sayhello

## Start server for python microservice
Install python 2.7, flask, flask_cors, requests  
Navigate to /python-microservice  
Run command `python api.py` from  terminal  
Server should be up listening at localhost:5000/greeting  
  
## Start API server for User Interface
Navigate to /UI  
Run command `python server_ui.py`  
Go to `localhost:8000` to access the application