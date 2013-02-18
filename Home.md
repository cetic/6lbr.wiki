6LBR is an enhanced version of Contiki's 6LoWPAN Border Router solution. Compared to existing border router solutions, 6LBR is the only stand-alone router which doesn't require a Linux host for routing while smartly interconnecting IPv6/NDP mechanisms and RPL.



6LBR is deployment-ready for industrial use-cases; you don't need to be a Contiki expert to get started with it. It runs out-of-the-box on low-cost and open hardware platforms:

* The [**RaspberryPi**](http://www.raspberrypi.org/faqs) coupled with a [**Nooliberry daughter board**](https://github.com/Noolitic/Nooliberry/wiki) by [**NooliTIC**](http://www.noolitic.com).
* The [**Econotag by Redwire**](http://www.redwirellc.com/store/node/1) with an attached ethernet chip.
* Any other Linux host with ethernet and USB interfaces, coupled with a USB mote running the Slip-Radio Contiki application.

See the [**Supported Hardware page**](wiki/Supported-Hardware) for more details.

## Overview

The purpose of the 6LBR is to interconnect a WSN network, based on 802.15.4 and 6LoWPAN, with an existing IPv6 network, based on Ethernet. This connection can be done at several levels of the network stack:
* At the link layer (layer 2), we usually speak of bridge or switch equipment
* At the network layer (layer 3), we usually speak of router
* At the application layer (layer 7), we usually speak of gateway

![temp](https://github.com/cetic/6lbr/wiki/images/6lbr-top-medium.png)

One should not keep in mind that this OSI classification is fairly academic and not really sensible; modern equipment takes into accounts several layers in order to perform efficient network interconnection. The CETIC 6LBR uses layer 2 (Ethernet and 802.15.4), layer 3 (IPv6/6LowPAN) and "layer 4" (ICMPv6/RPL) to switch and route packets.

The CETIC 6LBR can act as a Bridge or as a Router. Each of these modes is more suitable in given situation than the others, please refer to the [**6LBR Modes Documentation**](https://github.com/cetic/6lbr/wiki/6LBR-Modes) for more information.

## 6LBR Installation Instructions

6LBR is deployment-focused. We provide packages and installation instructions for several platforms:

* [**The RaspberryPi**](https://github.com/cetic/6lbr/wiki/RaspberryPi-Software-Configuration)
* [**The Econotag**](https://github.com/cetic/6lbr/wiki/Econotag-Software-Configuration)
* [**The BeagleBone**](https://github.com/cetic/6lbr/wiki/BeagleBone-Software-Configuration)
* [**Other Linux platforms**](https://github.com/cetic/6lbr/wiki/Other-Linux-Software-Configuration)

## Getting started with 6LBR

These examples will guide you through your first steps with 6LBR. They require one of the supported border router platforms, and assume that you have already gone through the **installation guide**.

* [**First Steps: Hello 6LBR!**](wiki/Example-1:-Hello-6LBR!)
* [**Prefix Propagation**](wiki/Example-2:-Prefix-Propagation)

## More Information

* [**Configuration Parameters**](https://github.com/cetic/6lbr/wiki/6LBR-Configuration)

## Contact

The [**6LBR issue tracker**](https://github.com/cetic/6lbr/issues) is open to all. Also, feel free to contact us for feedback or bugfixes at 6lbr@cetic.be