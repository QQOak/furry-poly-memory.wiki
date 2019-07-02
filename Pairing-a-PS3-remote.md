# Raspian Buster

example below was run on a Pi Zero W, running Buster Lite, over SSH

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

```console
pi@raspberrypi:~ $ sudo ./sixpair
Current Bluetooth master: b8:27:eb:70:16:e1
Setting master bd_addr to b8:27:eb:29:39:05
```

### Enter the bluetooth control, and make the Pi Discoverable so the controller can connect
```console
pi@raspberrypi:~ $ sudo bluetoothctl
Agent registered
[bluetooth]#

[bluetooth]# discoverable on
Changing discoverable on succeeded
[CHG] Controller B8:27:EB:29:39:05 Discoverable: yes
[bluetooth]#

```


### Unplug the controller and push the PS button
```console
[NEW] Device 38:C0:96:5C:C6:60 38-C0-96-5C-C6-60
[CHG] Device 38:C0:96:5C:C6:60 Connected: no
[DEL] Device 38:C0:96:5C:C6:60 38-C0-96-5C-C6-60
```

```
[00-1E-3D-2D-1A-5E]# connect 00:1E:3D:2D:1A:5E
Attempting to connect to 00:1E:3D:2D:1A:5E
[CHG] Device 00:1E:3D:2D:1A:5E Modalias: usb:v054Cp0268d0100
[CHG] Device 00:1E:3D:2D:1A:5E UUIDs: 00001124-0000-1000-8000-00805f9b34fb
[CHG] Device 00:1E:3D:2D:1A:5E UUIDs: 00001200-0000-1000-8000-00805f9b34fb
[CHG] Device 00:1E:3D:2D:1A:5E ServicesResolved: yes
Failed to connect: org.bluez.Error.Failed
```


```
[bluetooth]# trust 00:1E:3D:2D:1A:5E
[CHG] Device 00:1E:3D:2D:1A:5E Trusted: yes
Changing 00:1E:3D:2D:1A:5E trust succeeded
[CHG] Device 00:1E:3D:2D:1A:5E Connected: yes
[00-1E-3D-2D-1A-5E]#
```

turn controller back on

check controller now exists in joystics
```
$ ls /dev/input/js*
```