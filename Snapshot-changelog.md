## Snapshot xx-01-2017

### Changelog

* Features
  * RPL Non-Storing mode
  * CC26xx/CC13xx Launchpad support (thanks to Márcio Miguel)
  * Merge of Contiki [20170120](https://github.com/cetic/6lbr/tree/contiki-base-develop-20170120)
* Bugfixes
  * Fix node-info export configuration
  * Improve Cooja support

## Snapshot 20-01-2017

### Changelog

* Features
  * Slip-Radio CRC-8 support
  * Option to deactivate NUD on WSN subnet
  * Merge of Contiki [20160630](https://github.com/cetic/6lbr/tree/contiki-base-develop-20160630)
* Bugfixes
  * Fix connectivity loss due to conflicting entries in neighbor table

## Snapshot 22-12-2016

### Changelog

* Features
  * DAO-Ack support
  * NullMAC support for TSCH Slip-Radio
  * Updated default parameters
    * WSN prefix and 6LoWPAN context 0 are now fd00::/64
    * DAO-Ack enabled by default
    * Prefix autoconfiguration in SmartBridge mode disabled
  * PAN-ID configuration on native platform

## Release 1.4.1

See https://github.com/cetic/6lbr/wiki/Changelog#141

## Release 1.4.0

See https://github.com/cetic/6lbr/wiki/Changelog#140

## Snapshot 21-04-2016

### Changelog

* Features
  * [[Zoul|http://www.zolertia.com/]] platform support (contributed by Antonio Liñán)
  * Basic CC26xx support for low power BR
  * Runtime configuration of log level
  * NAT64 links in sensors page
  * Static route support
  * Tap/bridge interface autoconfiguration

* Bugfixes
  * Wrong first hop when doing trace route
  * Store and log IPv4 address when NAT64 is enabled
  * Increase uip_buf in 6lbr-demo to cope with large DNS replies
  * Fix infinite lifetime route in RPL

### Known issues
* Documentation is not up to date

## Snapshot 23-03-2016

### Changelog

* Features
 * OpenWRT support
 * Static port mapping in NAT64 (allow inbound connection)
 * NAT64 prefix configuration
 * mDNS advertising
 * DNS Forwarder
 * RDNSS support
 * nvm-tool supports all the new parameters
 * Support dynamic tap interface
 * Webserver improvements
 * RPL stability fixes from Contiki
 * Node approval
 * 6lowpan context configuration (limited)
 * RFC 4193 configuration script
 * Latest TinyDTLS integration
 * ...

* Bugfixes
 * Fix CRC when Adress overriding is enabled
 * CC2538DK alignment issues solved
 * Loss of connectivity in SmartBridge mode
 * Big Endian platform support
 * Multi-dodag bugfixes
 * Fix CSMA infinite retransmissions
 * Various webserver glitches fixed
 * Wrong month in logs fixed
 * LLSEC reboot workaround
 * Global DODAG id correction
 * Core-Interface / LWM2M / IPSO bugfixes
 * ...

### Known issues
* Documentation is not up to date

## Snapshot 25-08-2015

### Changelog

* Features
 * Rebase on Contiki 3.0
 * Improved plugins support
 * Out of tree plugins support
 * Custom build support
 * CC26xx support in 6lbr-demo
 * Runtime node-config refresh
* Simple Core Interface library ([draft-ietf-core-interfaces](https://tools.ietf.org/html/draft-ietf-core-interfaces-03))
 * Observe binding support
 * CoAP push binding support
 * Runtime configurable binding
 * Text, JSON, XML and SenML encoding
 * Linked list, batch and linked batch support
 * Simple Resource Directory client
 * IPSO Application Framework demo
 * LWM2M demo
* Bugfixes
 * LLSEC support bugfixes (Thanks to Gilles Bourgeois)
 * Throughput bug fixes (Thanks to Jai Shukeri)
 * Fix bad FCS in Cooja
 * Better support of truncated packets
 * ...

### Known issues

* CC2538 support is broken due to misaligned addresses in packet management, use develop-20150506 in the meantime
* nvm-tool does not support yet new configuration parameters
* Documentation is not up to date
* Bundled tinyDTLS is not up to date

## Snapshot 08-05-2015

### Changelog

* Latest Contiki rebase
* 6LBR 1.3.3 merge
* LLSEC integration
 * Runtime configurable (selection between no-security and pre-shared key)
* IP64 integration
 * Runtime configurable
 * No impact on IPv6 network
* RFC CoAP
* OpenMote support
* New modular web server
 * Dynamic pages and menus
 * Standardized commands
* Improved NodeInfo
 * PRR analysis (Upstream and downstream)
 * Parent switch
 * Hop Count
* CC2538DK I2C demo
* Bugfixes & improvement
 * Improve slip-radio throughput
 * User configuration of more RPLP parameters
 * RPL stability bugfixes
 * Grounded dodag
 * Init link metric set to two
 * Better platform split up
 * ....

### Known issues

* none yet :)