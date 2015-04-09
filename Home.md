6LBR is an enhanced version of Contiki's 6LoWPAN Border Router solution. Compared to [existing border router solutions](https://github.com/cetic/6lbr/wiki/Comparison-to-existing-solutions), 6LBR is the only stand-alone router which doesn't require a Linux host for routing while smartly interconnecting IPv6/NDP mechanisms and RPL.

6LBR is deployment-ready for industrial use-cases; you don't need to be a Contiki expert to get started with it. It runs out-of-the-box on low-cost and open hardware platforms:

* The [**RaspberryPi**](http://www.raspberrypi.org/faqs) coupled with a [**Nooliberry daughter board**](https://github.com/Noolitic/Nooliberry/wiki) by [**NooliTIC**](http://www.noolitic.com).
* The [**Redwire IO**](http://www.redwirellc.com/collections/frontpage/products/io-embedded-router-contiki-based) embedded router
* The [**Redwire Econotag**](http://www.redwirellc.com/store/node/1) with an attached ethernet chip.
* The [**TI CC2538DK**](http://www.ti.com/tool/cc2538dk) with an attached ethernet chip.
* The [**OpenMote**](http://www.openmote.com) platform with an OpenBase (available on the develop branch).
* Any other Linux host with ethernet and USB interfaces, coupled with a USB mote running the Slip-Radio Contiki application.

For a concise overview of 6LBR see,
* the [**Supported Hardware page**](wiki/Supported-Hardware)
* a short feature-list: [**6LBR in a Nutshell**](https://github.com/cetic/6lbr/wiki/6LBR-in-a-Nutshell)

## Status

**Latest release** : [6LBR version 1.3.2](https://github.com/cetic/6lbr/wiki/Releases) (Septembre 2014)

[**1.3 Maintenance branch**](https://github.com/cetic/6lbr/tree/dev_1.3.3) : Stable (09/04/2015)

[**Develop branch**](https://github.com/cetic/6lbr/tree/develop) : Stable (09/04/2015)

[**Contiki merge branch**](https://github.com/cetic/6lbr/tree/contiki-merge) : Non-regression tests OK (09/04/2015)

## Overview

The purpose of the 6LBR is to interconnect a WSN network, based on 802.15.4 and 6LoWPAN, with an existing IPv6 network, based on Ethernet. This connection can be done at several levels of the network stack:
* At the link layer (layer 2), we usually speak of bridge or switch equipment
* At the network layer (layer 3), we usually speak of router
* At the application layer (layer 7), we usually speak of gateway

![temp](https://github.com/cetic/6lbr/wiki/images/6lbr-top-medium.png)

One should keep in mind that this OSI classification is fairly academic and not really sensible; modern equipment takes into accounts several layers in order to perform efficient network interconnection. The CETIC 6LBR uses layer 2 (Ethernet and 802.15.4), layer 3 (IPv6/6LowPAN) and "layer 4" (ICMPv6/RPL) to switch and route packets.

The CETIC 6LBR can act as a Bridge or as a Router. Each of these modes is more suitable in given situation than the others, please refer to the [**6LBR Modes Documentation**](https://github.com/cetic/6lbr/wiki/6LBR-Modes) for more information.

## 6LBR Installation Instructions

6LBR is deployment-focused. We provide packages and installation instructions for several platforms:

* [**The RaspberryPi**](https://github.com/cetic/6lbr/wiki/RaspberryPi-Software-Configuration)
* [**The Redwire IO**](https://github.com/cetic/6lbr/wiki/Redwire-IO-Configuration)
* [**The Redwire Econotag**](https://github.com/cetic/6lbr/wiki/Econotag-Configuration)
* [**The BeagleBone**](https://github.com/cetic/6lbr/wiki/BeagleBone-Software-Configuration)
* [**Other Linux platforms**](https://github.com/cetic/6lbr/wiki/Other-Linux-Software-Configuration)

## Getting started with 6LBR

These examples will guide you through your first steps with 6LBR. They require one of the supported border router platforms, and assume that you have already gone through the **installation guide**.

* [**First Steps: Hello 6LBR!**](wiki/Example-1:-Hello-6LBR)
* [**Prefix Propagation**](wiki/Example-2:-Prefix-Propagation)
* [**6LBR & Simulated WSN**](wiki/COOJA-Interface)

## More Information

* [**Embedded Webserver Overview**](https://github.com/cetic/6lbr/wiki/Webserver-Overview)
* [**Configuration Parameters**](https://github.com/cetic/6lbr/wiki/6LBR-Configuration)
* [**Future Work**](https://github.com/cetic/6lbr/wiki/Future-work)
* [**Frequently Asked Questions & Troubleshooting Guide**](https://github.com/cetic/6lbr/wiki/FAQ)
* [**Article en français [FR]**](http://www.cetic.be/6LBR)

## Scientific Publications

* Laurent Deru, Sébastien Dawans, Mathieu Ocaña, Bruno Quoitin and Olivier Bonaventure. [**Redundant Border Routers for Mission-Critical 6LoWPAN Networks**](http://inl.info.ucl.ac.be/system/files/deru13redundant.pdf), in the Proceedings of the Fifth Workshop on Real-World Wireless Sensor Networks, September 2013.

## Acknowledgements

6LBR is based on previous work:

* The Contiki Native Border Router solution forms the basis of 6LBR
* The ENC28J60 code is derived from the Microchip example code and [**Maciej Wasilak's Grinch Border Router**](http://sixpinetrees.blogspot.be/2011/11/grinch-border-router-routing-in-lan.html)
* The code handling RIO emissions is also derived from the Grinch Border Router source code
* Maxime Denis from UMons contributed to 6LBR during his internship at CETIC.
* Kiril Petrov provided the updated ENC28J60 driver for cc2538 based on Thinksquare ENC28J60 driver

## Licence

All source code provided in 6LBR is released under [the same licence as Contiki](http://www.contiki-os.org/license.html): a permissive 3-clause BSD-style open source license. Any part of 6LBR can be freely reused in a commercial or non-commercial application, provided that the copywright header in the source code is preserved. It does not impose any specific type of licence on your own code.

## Contact

* 6lbr has a dedicated [**Mailing List, 6lbr-dev**](http://lists.cetic.be/cgi-bin/mailman/listinfo/6lbr-dev) for general discussions and questions around 6LBR and its development.
* Code-related comments and bug reports can be submitted in the [**6lbr issue tracker on Github**](https://github.com/cetic/6lbr/issues)
* We welcome Github pull requests if you would like to contribute to the project. Project maintainers are [Laurent Deru](https://github.com/laurentderu), [Sébastien Dawans](https://github.com/sdawans) and [Mathieu Ocaña](https://github.com/ocanam). Drop us a <a href="mailto:6lbr@cetic.be?subject=6LBR GitHub Request - ">private email</a>