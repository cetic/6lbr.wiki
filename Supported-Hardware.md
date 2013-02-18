This page enumerates the known working hardware configurations for 6LBR.

* **RaspberryPi**
* **Econotag**
* **BeagleBone**
* **Other Linux Hosts**

## RaspberryPi

The [**RaspberryPi**](http://www.raspberrypi.org/faqs) (RPi) is a low-cost ARM based computer the size of a credit card. The RPi ships with a 100Mbit ethernet interface, and a 802.15.4 interface can be added in two ways: 

1. using a [**Nooliberry daughter board**](https://github.com/Noolitic/Nooliberry/wiki) by [**NooliTIC**](http://www.noolitic.com)
1. using a USB mote running the Contiki Slip-Radio Application.

6LBR requires running the Raspbian operating system, which is a Debian distribution for the RaspberryPi.

### The RPi + Nooliberry

The [**Nooliberry**](https://github.com/Noolitic/Nooliberry/wiki) is a RPi GPIO extension board equipped with an 802.15.4 radio, designed to fit neatly within commercially available RPi cases.

![The Nooliberry GPIO extension board](images/nooliberry-small.jpg)
![The Nooliberry on the RPi](images/rpi-nooliberry-small.jpg)

The Nooliberry ships with the Contiki Slip-Radio application built for the **nooliberry** target of Contiki. If you would like to reprogram the Slip-Radio application on the Nooliberry, the Contiki platform definitions for the Nooliberry target are [**available here**](https://github.com/Noolitic/Nooliberry) and instructions on how to integrate this platform in your Contiki tree are detailed in the [**nooliberry wiki**](https://github.com/Noolitic/Nooliberry/wiki).

### The RPi + Slip-Radio mote

A second way to add an 802.15.4 interface to the RPi is using a USB mote, such as TelosB.

![A TelosB mote on the RPi](images/rpi-telosb.jpg)

## Econotag

The [**Econotag by Redwire**](http://www.redwirellc.com/store/node/1) with an attached ethernet chip development kit ([**ENC26J80-H**](https://www.olimex.com/Products/Modules/Ethernet/ENC28J60-H/))

[![Econotag and ENC28J60-H][2]][1]



## Other Linux Hosts

Any other Linux host with ethernet and USB interfaces, coupled with a USB mote running the Slip-Radio Contiki application.

TODO: photos

 [1]: images/econotag-enc28j60-large.jpg
 [2]: images/econotag-enc28j60-small.jpg