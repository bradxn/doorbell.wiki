This is doorbell which is a doorbell. 

Doorbell runs on a [BeagleBone Black](http://beagleboard.org/BLACK) which is connected to a button, a USB Audio device, and a Russound whole-house audio system. When the button is pressed, the whole-house audio system's configuration is saved, changed to "doorbell mode", an audio file is played, and finally the audio system's configuration is restored.

The module of doorbell that controls the whole-house audio system is called rnet which is also the name of the serial protocol used by the Russound system. The rnet program may be used outside of the doorbell application. [Rnet documentation](rent)

# Construction

Here's how to wire this thing:

![](https://raw.githubusercontent.com/bradxn/doorbell/5fed5aca18aee1d74352acb8943f8fee67fc0237/docs/IMG_5219.jpg)

The push button is connected to an input pin on the BeagleBone through a simple low pass filter.

# Installation

To make the doorbell program start automatically when the BeagleBone is booted, perform these steps:
```
cp doorbell.sh /usr/bin
chmod u+x /usr/bin/doorbell.sh
cp doorbell.service /lib/systemd
cd /etc/systemd/system/ 
ln /lib/systemd/doorbell.service doorbell.service
systemctl daemon-reload 
systemctl start doorbell.service 
systemctl enable doorbell.service
```