This page enumerates the known working hardware configurations for 6LBR.

## Embedded routers

### OpenMote

The [**OpenMote**](http://www.openmote.com) platform with an OpenBase can be used as the 6lbr platform itself (available from release 1.4.0).

### Zolertia Ethernet IoT Gateway

![](http://i.imgur.com/nkCFuuKm.jpg)

The **Zolertia Ethernet IoT Gateway** provides a 6lbr platform in a bundle, allowing active POE (power over Ethernet) support.  Instructions on how to Install and configure the device are available in [**Zolertia's 6lbr wiki page**](https://github.com/Zolertia/Resources/wiki/6lbr).  Instructions on how to use an existing [**RE-Mote**](https://github.com/Zolertia/Resources/wiki/RE-Mote) or [**Firefly**](https://github.com/Zolertia/Resources/wiki/Firefly) with an [**ENC26J80-H**](https://www.olimex.com/Products/Modules/Ethernet/ENC28J60-H/) module are available as well.  Support for the platform is already available from release 1.4.0.

### The Redwire IO

The [**Redwire IO**](http://www.redwirellc.com/collections/frontpage/products/io-embedded-router-contiki-based) embedded router can be used as 6LBR, using the integrated ethernet controller

![Redwire IO][11]

To use the Redwire IO as a Border Router, follow the [**Redwire IO configuration documentation**](https://github.com/cetic/6lbr/wiki/Redwire-IO-Configuration).

### The Redwire Econotag

The [**Redwire Econotag**](http://www.redwirellc.com/store/node/1) can also be used as the 6lbr platform itself, with an attached ethernet chip development kit ([**ENC26J80-H**](https://www.olimex.com/Products/Modules/Ethernet/ENC28J60-H/))

[![Econotag and ENC28J60-H][2]][1]

To use the Econotag as a Border Router, follow the [**Econotag configuration documentation**](https://github.com/cetic/6lbr/wiki/Econotag-Configuration).

### TI CC2538DK

The [**TI CC2538DK**](http://www.ti.com/tool/cc2538dk) can be used as the 6lbr platform itself, with an attached Ethernet chip development kit ([**ENC26J80-H**](https://www.olimex.com/Products/Modules/Ethernet/ENC28J60-H/))

![TI CC2538DK](http://www.ti.com/diagrams/med_cc2538dk_cc2538dk_web_1.jpg)

To use the CC2538DK as a Border Router, follow the [**CC2538DK configuration documentation**](https://github.com/cetic/6lbr/wiki/CC2538DK-Software-Configuration).

### TI CC2650DK

The [**TI CC2650DK**](http://www.ti.com/tool/cc2650dk) can be used as the 6lbr platform itself, with an attached Ethernet chip development kit ([**ENC26J80-H**](https://www.olimex.com/Products/Modules/Ethernet/ENC28J60-H/))

## Linux hosts

Any Linux host with Ethernet and USB interfaces, coupled with a mote running the Slip-Radio Contiki application, can run 6LBR. We maintain packages for RaspberryPi and BeagleBone platforms.

### RaspberryPi

The [**RaspberryPi**](http://www.raspberrypi.org/faqs) (RPi) is a low-cost ARM based computer the size of a credit card. The RPi ships with a 100Mbit ethernet interface.

[![A RaspberryPi with Nooliberry][6]][5]

To get started with a RaspberryPi Border Router, follow the [**RaspberryPi software configuration documentation**](https://github.com/cetic/6lbr/wiki/RaspberryPi-Software-Configuration).


### BeagleBone

The [**BeagleBone**](http://beagleboard.org/bone) is a low-cost ARM based computer the size of a credit card. The BeagleBone ships with a 100Mbit ethernet interface.

[![A TelosB Mote on the BeagleBone][10]][9]

See the [**BeagleBone software configuration documentation**](https://github.com/cetic/6lbr/wiki/BeagleBone-Software-Configuration) to get started right away with your BeagleBone Border Router.

### Other Linux Hosts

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