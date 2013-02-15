## RaspberryPi

The [**RaspberryPi**](http://www.raspberrypi.org/faqs) (RPi) is a low-cost ARM based computer the size of a credit card. The RPi ships with a 100Mbit ethernet interface, and a 802.15.4 interface can be added in two ways: 

1. using a [**Nooliberry daughter board**](https://github.com/Noolitic/Nooliberry/wiki) by [**NooliTIC**](http://www.noolitic.com)
1. a USB mote running the Contiki Slip-Radio Application.

6LBR requires running the Raspbian operating system, which is a Debian distribution for the RaspberryPi.

### The RPi + Nooliberry

The [**Nooliberry**](https://github.com/Noolitic/Nooliberry/wiki) is a RPi GPIO extension board equipped with an 802.15.4 radio, designed to fit neatly within commercially available RPi cases.

<!--TODO:picture-->

The Nooliberry ships with the Contiki Slip-Radio application built for the **nooliberry** target of Contiki. If you would like to reprogram the Slip-Radio application on the Nooliberry, the Contiki platform definitions for the Nooliberry targer are [**available here**](https://github.com/Noolitic/Nooliberry) and instructions on how to integrate this platform in you r Contiki tree are detailed in the [**nooliberry wiki**](https://github.com/Noolitic/Nooliberry/wiki).

### The RPi + Slip-Radio mote

6LBR can run on any Linux host

## Econotag

The [**Econotag by Redwire**](http://www.redwirellc.com/store/node/1) with an attached ethernet chip development kit ([**ENC26J80-H**](https://www.olimex.com/Products/Modules/Ethernet/ENC28J60-H/))

## Other Linux Hosts

Any other Linux host with ethernet and USB interfaces, coupled with a USB mote running the Slip-Radio Contiki application.