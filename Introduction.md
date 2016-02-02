









### Figure 1: HIGH LEVEL ARCHITECTURE


The above figure is a high level representation of the framework we developed to store data from the Raspberry Pi (RPi) in the cloud and be exposed over REST API by End users. The highlights of the architecture are as follows: 


## 1. Raspberry Pi (RPi) as a Local Server
The data flowing from the arduinos will be stored temporarily using a structured database locally. As data flows into the database, last row of data will be deleted to compromise the lack of storage capacity in the RPi. Upon a HTTP request from the WSN Web Service, data will be continuously updated to cloud. For this purpose a Linux, Apache, PHP and Postgres web server framework will be implemented. https://github.com/joyelstephen/WSN-Using-SensorRF24/wiki/Rasberry-Pi
 
Data will be stored in the RPi temporary and 


## 2. WSN Web Service 





## 3. WSN Client








