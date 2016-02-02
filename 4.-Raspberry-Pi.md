 
The Raspberry Pi (RPi) has been utilised as a dedicated Local server which would hold the readings from arduinos temporarily and upon HTTP request would update the master database on turing. The default operating system for the RPi is Linux (Raspbian) and it can also run Apache, as the web server; Postgres as a database; and PHP, for server-side scripting.The following are the installation process.


## Steps used in installing LAPP (LinuxApachePhpPostgres) in RPi:

## 1. Preparation
The IP address of the RPi noted as 10.10.2.2 which would be useful in  order to access the server once installation is complete.

Pre-reqs

 * Enabled SSH to allow a remote connection

``
sudo /boot/boot_enable_ssh.rc``


* Make sure Raspberry Pi running Raspbian OS is up to date:

``
sudo apt-get update
sudo apt-get upgrade``





## 2. Install Apache
Install using the following command; This will install Apache 2.4, which is the web server that responds to HTTP requests:

``
sudo apt-get install apache2 ``

Technically, this is all we need to do to run a very basic web server from our Raspberry Pi. Once that has completed, start the server using the following command
 
``
sudo service apache2 restart``





## 3. Install PHP

By install the following commands, php will be installed along with PDO with the PostgreSQL drivers


``
apt-get install php5
apt-get install php5-pgsql
service apache2 restart``


## 4. Install Postgres

``
apt-get install postgresql``

restart the postgresql service


``
service postgresql restart``



***

A Similar database installed in the Web Services will be installed in the RPi so that the data from here will be sent over HTTP request in JSON format to the master database by means of RESTful API. 
