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
2) [Download and install Google Chrome](https://www.google.com/chrome/)
3) [Download and install GO for windows](https://go.dev/dl/)
4) Set RJ-45 Ethernet Interface to a STATIC IP of:
	* IPv4:		10.0.100.5
	* SUBNET: 	255.255.255.0  or /24  or 24 (dependent on windows OS version and formatting)
	* Gateway/Router	10.0.100.1
	* DNS Server:	8.8.8.8
	* Alternate DNS:	0.0.0.0

5) Click on the CODE button and download the zip from the 537 Cheesy Arena repository

<img src="https://github.com/user-attachments/assets/89d2ba99-5894-49a2-9e06-505ce51eb523" width="480">

6) Open your downloads folder and unzip the code to the desktop

<img src="https://github.com/user-attachments/assets/922c9908-2c15-4e6a-9801-34dfa7c6415f" width="480">

7) Open a terminal (CMD or PowerShell)

<img src="https://github.com/user-attachments/assets/5580ff59-5c43-413c-a9ee-439663fc2db5" width="480">

8) [Proceed to Setting Up Cheesy Arena/Starting The Event](https://github.com/Team537/cheesy-arena/wiki/Starting-the-Event#display-configuration)
