6LBR is an enhanced version of Contiki's 6LoWPAN Border Router solution. Compared to existing border router solutions, 6LBR is the only stand-alone router which doesn't require a Linux host for routing while smartly interconnecting IPv6/NDP mechanisms and RPL.

6LBR focuses on ease of deployment in an industrial environment, auto-configuration and support of low-cost embedded platforms. In particular, it runs out-of-the-box on the following hardware configurations:

* The [**RaspberryPi**](http://www.raspberrypi.org/faqs) coupled with a [**Nooliberry daughter board**](https://github.com/Noolitic/Nooliberry/wiki) by [**NooliTIC**](http://www.noolitic.com).
* The [**Econotag by Redwire**](http://www.redwirellc.com/store/node/1) with an attached ethernet chip development kit ([**ENC26J80-H**](https://www.olimex.com/Products/Modules/Ethernet/ENC28J60-H/))
* Any other Linux host with ethernet and USB interfaces, coupled with a USB mote running the Slip-Radio Contiki application.

See the [**Supported Hardware page**](wiki/Supported-Hardware) for more details.

## Overview

6LBR is a Contiki application which can be built for a variety of platforms provided they are properly equipped with ethernet and IEEE 802.15.4 interfaces. The role of a 6LoWPAN Border Router is to handle the interconnection of 6LoWPAN Wireless Sensor Networks and the Internet. 

![temp](https://github.com/cetic/6lbr/wiki/images/6lbr-top-medium.png)

## 6LBR Installation Instructions

## Getting started with 6LBR

These examples will guide you through your first steps with 6LBR. They require one of the supported border router platforms, and assume that you have already gone through the **installation guide**.

* [**First Steps: Hello 6LBR!**](wiki/Example-1:-Hello-6LBR!)
* [**Prefix Propagation**](wiki/Example-2:-Prefix-Propagation)