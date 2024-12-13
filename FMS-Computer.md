# FMS Computer Setup:

This is a visual work instruction on setting up the FMS computer. Currently Cheesy Arena can be built and run on Windows, Linux, or MacOS. This instruction set will focus on Windows with a Linux portion to be added in the future.



## Selecting an FMS Computer Minimum and Recommended specs:

### Minimum Requirements

1) An RJ-45 ethernet network interface to connect to the Field Electronics network
2) 2015+ CPU 2GHz or greater
3) 4GB RAM
4) SSD or flash based Hard Drive
5) Ability to install google GO packages/executables to build software
6) If "headless" (No screen/keyboard/mouse) - a 2ed HMI computer for interfacing with the FMS Server

### Recommended Requirements

1) Native RJ-45 ethernet port
2) Intel i3 8thgen+ or Ryzen 3+ 2.5GHz+ CPU
3) 8GB DDR3+ RAM
4) SSD or Flashed based Hard Drive
5) Ability to install google GO packages/executables to build software
6) 2 Screens to display Match Run and Audience Display simultaneously (among other views/webpages)
7) Keyboard and Mouse
8) Battery Backup or Internal Battery
9) 2ed identical machine to serve as a backup


## Windows Setup:

### Software

1) Ensure windows is up-to-date
2) Download and install Google Chrome
3) Download and install GO for windows
4) Set RJ-45 Ethernet Interface to a STATIC IP of:
	* IPv4:		10.0.100.5
	* SUBNET: 	255.255.255.0  or /24  or 24 (dependent on windows OS version and formatting)
	* Gateway/Router	10.0.100.1
	* DNS Server:	8.8.8.8
	* Alternate DNS:	0.0.0.0

5) Click on the CODE button and download the zip from the 537 Cheesy Arena repository
6) Open your downloads folder and unzip the code to the desktop
7) Open a terminal (CMD or PowerShell)
8) Proceed to setting up Setting Up Cheesy Arena