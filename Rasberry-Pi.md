 
The Raspberry Pi (RPi) has been utilised as a dedicated Local server which would hold the readings from arduinos temporarily and upon HTTP request would update the master database on turing. 


# Steps used in installing LAPP (LinuxApachePhpPostgres) in RPi:

## 1. Preparation
The IP address of the RPi noted as 10.10.2.2 which would be useful in  order to access the server once installation is complete.

Pre-reqs
•	Raspberry Pi running Raspbian OS
•	Enabled SSH to allow a remote connection

``
sudo /boot/boot_enable_ssh.rc``


•	Start your raspberry pi, login and run the following command from the prompt:
•	sudo raspi-config
•	and choose ssh and enable, then finish.
•	Static IP


