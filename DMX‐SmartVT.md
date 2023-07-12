### OLA Trigger configuration to control Rigport SmartVT products with sockets/relays using DMX
How-to by [Johan Nilsson](https://gobo.ws)      
<br>
### Install OLA

First you need to install the software [OLA](https://www.openlighting.org/ola/) (Open Lighting Architecture)  
There are several guides depending on what operating system you are using.  
  
You can install it on Linux, Mac and Windows 10/11 using WSL (Windows Subsystem for Linux)  
<br>
In this guide we will show you how to install it on a Raspberry Pi with the operating system  
Raspberry Pi OS (Linux). You can compile the source code by yourself or install it using the easier way:  
Advanced Package Tool (APT)  
<br>
Open a terminal window and run the following commands:  

`sudo apt-get install ola`  
`sudo apt-get install curl`  
<br>
You can choose to start OLA at boot. The question is asked the first time you install it.  
If you chose 'No' you could change it with:  
<br>
`sudo dpkg-reconfigure ola`  
<br>
If you choose 'Yes', the init script will be active and you will get the advantages below.  
Control the olad process with:  
<br>
`sudo /etc/init.d/olad start`  
`sudo /etc/init.d/olad stop`  
`sudo /etc/init.d/olad restart`  
`sudo /etc/init.d/olad status`  
<br>
Now you should start OLA (olad)  
<br>
<br>
**Please note:** If there is a local firewall enabled on the device where you installed OLA, then inbound  
UDP packets must be allowed for Art-Net or sACN. Additionally, accept incoming TCP traffic on port  
9090 if you want to access OLA's web interface from another machine on your LAN.  
<br>
### Add a universe in OLA  
<br>
Open a web browser and visit If you are accessing OLA from a different machine,  
replace 'localhost' with the hostname or IP address of the machine running OLA.  
Look for the 'Add Universe' button and click on it.  
<br>




