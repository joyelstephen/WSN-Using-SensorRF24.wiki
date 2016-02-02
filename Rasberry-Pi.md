 
The Raspberry Pi (RPi) has been utilised as a dedicated Local server which would hold the readings from arduinos temporarily and upon HTTP request would update the master database on turing. 


# Steps used in installing LAPP (LinuxApachePhpPostgres) in RPi:

## 2. Preparation
The IP address of the RPi noted as 10.10.2.2 which would be useful in  order to access the server once installation is complete.

Pre-reqs

 * Enabled SSH to allow a remote connection

``
sudo /boot/boot_enable_ssh.rc``


* Make sure Raspberry Pi running Raspbian OS is up to date:

``
sudo apt-get update
sudo apt-get upgrade``


## 1. install Apache
Install using the following command; This will install Apache 2.4, which is the web server that responds to HTTP requests:

``
sudo apt-get install apache2 ``

Technically, this is all we need to do to run a very basic web server from our Raspberry Pi. Once that has completed, start the server using the following command
 
``
sudo service apache2 restart``




3. 