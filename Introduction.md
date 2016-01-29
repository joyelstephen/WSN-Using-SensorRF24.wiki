Based on SensorRF24 project (https://github.com/rickii/SensorRF24/wiki/What-is-this-project) our aim is to develop the server-side back-end for the sensor network. Some of the main tasks that are to be addressed are: 
+ Diverting traffic to the UNE based servers(turing)
+ Development of Database Management System (DBMS) (Postgres)
+ Front-end web applications 

**Database and Front End Application Development Overview**

<<image of the overall architecture>>


**The Overall Architecture of the project**
+ The Rasperry Pi that runs a lightweight HTTP server to collect data from the sensor nodes, needs to divert its traffic to UNE based server (turing). 
+ To manage these temperature sensor data, database management system will be developed using Postgres. 
+ Front-end web applications will manage the retrieval and manipulation of data along with the option to manage sensor nodes. 