# SSH Over Ethernet
Windows computers are able to use PuTTY to ssh into the Jetson, and can likely stop reading. Ubuntu computers will need some more settings.

The Jetson currently has a manual static IP set for it's ethernet interface (192.168.1.11). A ubuntu computer was successfully connected to it by manually setting the ethernet interface to use a static ip as follows:

* Address: 192.168.1.10 [address that is not the jetson]
* Netmask: 255.255.255.0 [copied from jetson ifconfig]
* Gateway: 192.168.1.1 [possibly just by default]

# Useful Command Line Tools

## Connect to Network Over Command Line
```sudo nmtui```