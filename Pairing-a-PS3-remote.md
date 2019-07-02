# Raspian Buster

example below was run on a Pi3B+

Original Source: https://www.piborg.org/blog/rpi-ps3-help


### Install dependencies and reboot
```
sudo apt-get -y install libusb-dev joystick python-pygame
cd ~
wget http://www.pabr.org/sixlinux/sixpair.c
gcc -o sixpair sixpair.c -lusb
sudo reboot
```

### Tell controller to connect to Pi
The Dualshock 3 tries to establish a connection to the pi, rather than the pi establishing a connection to the controller.  So we have to tell the controller which bluetooth controller it needs to establish that connection to.
```
sudo ~/sixpair

Current Bluetooth master: 00:15:83:0c:bf:eb
Setting master bd_addr to 00:15:83:0c:bf:eb
```

### Enter the bluetooth control, and make the Pi Discoverable so the controller can connect
```sudo bluetoothctl
discoverable on
agent on
```


### Unplug the controller and push the PS button
```