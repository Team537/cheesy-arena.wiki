# HHS Cart TV's:

HHS Cart TV's are being used for various audience displays according the Sussex Scrimmage technology map/layout. The devices are not connecting to the field electronics wireless network, but staying connected to the schools network and performing their respective duties (streaming the live-stream from youtube, displaying a menu from a flash-drive or website, FRC Nexus Queuing webpage, pit announcments webpage, etc...).

Mentors or Advisors with school user accounts will log into these displays with portable keyboards/mouse and bring up the relevant page from [Event Staff Links](https://github.com/Team537/cheesy-arena/wiki/Event-Staff-Links), leaving the display up/active and moving onto the next TV Cart.


## Physical setup:

0) Enlist the help of a custodian with room keys for the following steps: (valuing the custodians time 1 person should go with hem from room to room performing steps 1-3, while a different person or the first person after steps 1-3 are complete, relocates the TV Carts to the correct location in the subsequent steps)

1) Following the map/table of of HHS TV locations, go around and label each TV on the back with its laminated identification sheet and painters tape.
2) Turn off and disconnect the TV from the home room. Wrap up the cables nicely on the cart for transport
3) Pull the TV and cart out into the hallway in front of its home room
4) Have an assistant move the labeled TV's from the hallway to the correct mapped location for Sussex Scrimmage use
5) All TV Displays should be plugged in and turned on so that an advisor or mentor can go around logging-in to devices without additional setup (they will bring their own keyboard/mouse)



# RPi Setup:

This visual work instruction is tailored to WINDOWS implementation - Linux/max OS may have more direct and quicker methods via the Command Line Interface to download and flash the RPi OS.

## Selecting an RPi:

### Minimum Requirements

1) An RPi
2) HDMI video output
3) 2A capable 5V Power Supply (phone wall charger), and cable appropriate for the Pi and Power Supply
4) HDMI cable appropriate for the Pi and full size HDMI on one end for the TV Digital Display
5) Windows 10+ PC with Micro SD card or SD card port and adapter
5) USB Keyboard and Mouse for standard setup
OR
6) Windows10+ PC on the same local network as the Pi and CLI experience for advanced setup


### Recommended Requirements

1) RPi5
2) 5V 5A Power Supply and USBC cable appropriate for the Pi/Charger
3) Wireless network and RJ45 network cable
4) HDMI cable appropriate for the Pi and full size HDMI on one end for the TV Digital Display
5) USB Keyboard and Mouse
6) Windows11 PC with Micro SD Card or SD Card port and adapter


## Windows Setup:

1) Follow the installation instructions for Raspberry Pi's; installing FullPage OS. This will include downloading flash writing software on the Windows PC, formatting the standard or Micro SD card, and downloading FULLPAGEOS.
2) Fully connect the RPi to your keyboard/mouse, monitor/TV, wired network if applicable, and insert and boot the RPi
3) When FULLPAGEOS has fully booted, follow the setup instructions
	*Note: FullPageOS is designed to operate as a "Kiosk" - displaying a fullpage WEBPAGE or cycle through a limited number of pictures from local attached or local network storage
4) Direct FullPage OS to the correct webpage per the IP addresses page for the particular display you are trying to setup, or the correct image files to be displayed
5) Ensure the RPi is connected to the field or school network and can reach and display the designated images/webpage
6) shutdown the Pi and store for event use