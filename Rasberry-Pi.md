 
The Raspberry Pi (RPi) has been utilised as a dedicated Local server which would hold the readings from arduinos temporarily and upon HTTP request would update the master database on turing. 


# Steps used in installing LAPP (LinuxApachePhpPostgres) in RPi:

## 1. Preparation
The IP address of the RPi noted as 10.10.2.2 which would be useful in  order to access the server once installation is complete.

Pre-reqs

 * Enabled SSH to allow a remote connection

``
sudo /boot/boot_enable_ssh.rc``


* Make sure Raspberry Pi running Raspbian OS is uptodate:
``
sudo apt-get update
sudo apt-get upgrade``


