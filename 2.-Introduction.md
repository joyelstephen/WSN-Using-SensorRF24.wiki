
![WSN-Figure](https://github.com/joyelstephen/WSN-Using-SensorRF24/blob/master/wsn-api/images/WSN_figure.jpg)

### Figure 1: HIGH LEVEL ARCHITECTURE


The above figure is a high level representation of the framework we developed to store data from the Raspberry Pi (RPi) in the cloud and be exposed over REST API by End users. The highlights of the architecture are as follows: 


## 1. Raspberry Pi (RPi) as a Local Server
The Raspberry Pi utilized in the project is a “Raspberry Pi 2 Model B+”. It will be connected to the local area network through a Wi-Fi module. 

The data flowing from the arduinos will be stored temporarily using a structured database locally using Postgres. As data flows into the database, last row of data will be deleted to compromise the lack of storage capacity in the RPi. Upon a HTTP request from the WSN Web Service, data will be continuously updated to cloud. For this purpose a Linux, Apache, PHP and Postgres web server framework will be implemented. https://github.com/joyelstephen/WSN-Using-SensorRF24/wiki/Rasberry-Pi. The web application will be developed using the Apache HTTP web server and the server side web services are programmed in PHP. 


In our design we have integrated the gateway node of the WSN, i.e., the RPi along with a database and web application for several reasons. The data coming into the RPi, will be managed in an organized manner in the RPI itself. When a Sensor node needs to be added or removed from the network, administrator can manage the nodes and decide to make it private or share it public with data consumers from the WSN Client. Finally, to improvise security measures with sensor nodes and RPi.  


## 2. WSN Web Service 
The WSN Web Service forms the core of the system. It implements the web service's framework using REpresentational State Transfer (REST) Application Program Interface (API).https://github.com/joyelstephen/WSN-Using-SensorRF24/wiki/WSN-Web-Service-API. These Rest API forms the interface for the both the administrator and end user to access data from the database. Thereby enables users to use the resources managed by the web service through REST request messages. Furthermore, all user’s who request API keys are allocated and managed by the administrator through WSN API portal http://turing.une.edu.au/~jsteph32/wsn-api/. Through the WSN – API portal,  users are able to acquire an API key.  


## 3. WSN Client

The design implements another portal for data consumers to view temperature readings and request API keys from WSN client portal. Users can register to the system remotely thorugh the WSN-API frontend in the cloud, which generates anAPI key for the user. Thereby users can add, modify and remove a WSN node. Furthermore, users can also request data from the cloud based on the requirements accessed through the REST API.    






