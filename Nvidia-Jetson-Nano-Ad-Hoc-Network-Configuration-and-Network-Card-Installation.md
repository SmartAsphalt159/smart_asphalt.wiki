## Equipment Utilized
* Nvidia Jetson Nano Rev2 or 4GB varient
* Intel Wireless AC8265 NIC
* Antenna

## Card Installation

To install the card, it does not require any driver installation. First be sure to attach the antennas to the card, this does require placing a large amount of pressure to get the antenna ends to fit in their slots on the card. Once that is done, simply remove the heat sink from the Nvidia Jetson Nano and below it you will see an area to insert the card. You will need to unscrew the holder screw to install the card and secure it after. Once all of this is done the card will be installed and be able to detect the local networks.

This link will show a video of how to install the card [Card Installation Youtube Video](https://youtu.be/faPB9ZhFFGg)

## Ad-Hoc Network Configuration

To configure an Ad-Hoc network on the Nvidia Jetson Nano, its quite simple and follows the debian configuration setup as well. Below is the set of instructions to follow and that were used by our team.

1. Open up a terminal and type `sudo vi /etc/network/interfaces`, this should open up a almost empty file. (note you can use any text editor to open the file)
2. Interfaces is where we will configure the network behavior at startup, its suggested to comment out any existing configuration to not interfere with the new changes.
3. Add to the configuration a series of lines like this to enable Ad-hoc
```
auto wlan0
iface wlan0 inet static
    address 100.100.1.2
    netmask 255.255.255.0
    wireless-channel 1
    wireless-essid carnet
    wireless-mode ad-hoc
```
stuff
