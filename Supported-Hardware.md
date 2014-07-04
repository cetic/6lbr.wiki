This page enumerates the known working hardware configurations for 6LBR.

* **RaspberryPi**
* **Redwire IO**
* **Redwire Econotag**
* **TI CC2538DK**
* **BeagleBone**
* **Other Linux/MacOS-X Hosts**

## RaspberryPi

The [**RaspberryPi**](http://www.raspberrypi.org/faqs) (RPi) is a low-cost ARM based computer the size of a credit card. The RPi ships with a 100Mbit ethernet interface, and a 802.15.4 interface can be added in two ways: 

1. using a [**Nooliberry daughter board**](https://github.com/Noolitic/Nooliberry/wiki) by [**NooliTIC**](http://www.noolitic.com)
1. using a USB mote running the Contiki Slip-Radio Application.

6LBR requires running the Raspbian operating system, which is a Debian distribution for the RaspberryPi.


### The RPi + Nooliberry

The [**Nooliberry**](https://github.com/Noolitic/Nooliberry/wiki) is a RPi GPIO extension board equipped with an 802.15.4 radio, designed to fit neatly within commercially available RPi cases.

[![The Nooliberry GPIO extension board][8]][7]

[![The Nooliberry on the RPi][6]][5]

The Nooliberry ships with the Contiki Slip-Radio application built for the **nooliberry** target of Contiki. If you would like to reprogram the Slip-Radio application on the Nooliberry, the Contiki platform definitions for the Nooliberry target are [**available here**](https://github.com/Noolitic/Nooliberry) and instructions on how to integrate this platform in your Contiki tree are detailed in the [**nooliberry wiki**](https://github.com/Noolitic/Nooliberry/wiki).

To get started with a RaspberryPi Border Router, follow the [**RaspberryPi software configuration documentation**](https://github.com/cetic/6lbr/wiki/RaspberryPi-Software-Configuration).

### The RPi + Slip-Radio mote

A second way to add an 802.15.4 interface to the RPi is using a USB mote, such as TelosB and Econotag.

[![A TelosB mote on the RPi][4]][3]

To get started with a RaspberryPi Border Router, follow the [**RaspberryPi software configuration documentation**](https://github.com/cetic/6lbr/wiki/RaspberryPi-Software-Configuration).

## Redwire IO

The [**Redwire IO**](http://www.redwirellc.com/collections/frontpage/products/io-embedded-router-contiki-based) embedded router can be used as 6LBR, using the integrated ethernet controller

![Redwire IO][11]

To use the Redwire IO as a Border Router, follow the [**Redwire IO configuration documentation**](https://github.com/cetic/6lbr/wiki/Redwire-IO-Configuration).

## TI CC2538DK
The [**TI CC2538DK**](http://www.ti.com/tool/cc2538dk) can also be used as the 6lbr platform itself, with an attached ethernet chip development kit ([**ENC26J80-H**](https://www.olimex.com/Products/Modules/Ethernet/ENC28J60-H/))

![TI CC2538DK](http://www.ti.com/diagrams/med_cc2538dk_cc2538dk_web_1.jpg)

To use the CC2538DK as a Border Router, follow the [**CC2538DK configuration documentation**](https://github.com/cetic/6lbr/wiki/CC2538DK-Software-Configuration).

## Econotag

The [**Redwire Econotag**](http://www.redwirellc.com/store/node/1) can also be used as the 6lbr platform itself, with an attached ethernet chip development kit ([**ENC26J80-H**](https://www.olimex.com/Products/Modules/Ethernet/ENC28J60-H/))

[![Econotag and ENC28J60-H][2]][1]

To use the Econotag as a Border Router, follow the [**Econotag configuration documentation**](https://github.com/cetic/6lbr/wiki/Econotag-Configuration).

## BeagleBone

The [**BeagleBone**](http://beagleboard.org/bone) is a low-cost ARM based computer the size of a credit card. The BeagleBone ships with a 100Mbit ethernet interface, and a 802.15.4 interface can be added using a USB mote,such as a TelosB

[![A TelosB Mote on the BeagleBone][10]][9]

See the [**BeagleBone software configuration documentation**](https://github.com/cetic/6lbr/wiki/BeagleBone-Software-Configuration) to get started right away with your BeagleBone Border Router.

## Other Linux Hosts

Any other Linux or MacOS-X host with ethernet and USB interfaces, coupled with a USB mote running the Slip-Radio Contiki application.

A generic installation procedure is [**described here**](https://github.com/cetic/6lbr/wiki/Other-Linux-Software-Configuration).

<!-- Econotag -->
 [1]: images/econotag-enc28j60-large.jpg
 [2]: images/econotag-enc28j60-small.jpg
<!-- RPi + Nooliberry -->
 [5]: images/rpi-nooliberry-medium.jpg
 [6]: images/rpi-nooliberry-small.jpg
<!-- RPi + Mote -->
 [3]: images/rpi-telosb.jpg
 [4]: images/rpi-telosb.jpg
<!-- Nooliberry -->
 [7]: images/nooliberry-large.jpg
 [8]: images/nooliberry-small.jpg
<!-- Beaglebone -->
 [9]: images/beaglebone-telosb-large.jpg
 [10]: images/beaglebone-telosb-small.jpg
<!-- IO -->
 [11]: images/redwire-io.jpg