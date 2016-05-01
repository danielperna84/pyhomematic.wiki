### Requirements
For pyhomematic to work, you need an existing and working Homematic setup. This can either be done using the CCU as the central device for pairing or by using a Homegear server with some sort of wireless interface (e.g. HM-CFG-LAN) to communicate with the devices. For more information about Homegear visit the repository [here](https://github.com/Homegear/Homegear).  
pyhomematic itself only requires some sort of computer with Python 3 installed. It has been tested with Debian Linux 8, Raspbian Linux on the Raspberry Pi, Windows 7 and Windows 10. Mac OS X should work as well. Probably every machine capable of running Python 3 will do the job.

### Installation
When Python 3 is properly configured, just execute the following command on your shell:  
`pip3 install pyhomematic`  
If you want to upgrade an existing installation, execute:  
`pip3 install --upgrade pyhomematic`