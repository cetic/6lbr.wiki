6LBR is a deployment-ready platform for interconnecting IPv6 and 6LoWPAN networks. It assumes an ethernet interface on the IPv6 side and an 802.15.4 interface on the 6LoWPAN side.

### IPv6 / 6LoWPAN Interconnection

* Synchronizes a RPL-based WSN with an IPv6 network
* Supports a variety of architectures with [**7 modes (more details)**](https://github.com/cetic/6lbr/wiki/6LBR-Modes)
    * **Router**: Real routing between IPv6 and 6LoWPAN, treated as independant subnetworks. A grounded in 6LBR or standalone RPL root handles the WSN network.
    * **SmartBridge**: Bridged deployment between the 802.15.4 and ethernet interfaces while keeping a RPL root
    * **TransparentBridge**: 802.15.4 interface fully-bridged with the ethernet interface
* Supports redundant and distributed 6LBR with synchronisation 
* Supports prefix reconfiguration & propagation at runtime
* Supports prefix-less RPL DAGs
* No manual operations, such as hardcoding mac addresses in NDP
* ...

### Easy Deployment

* Provides deployment-ready packages and installation scripts
* Reconfiguration without recompiling
* An enhanced [**webserver**](https://github.com/cetic/6lbr/wiki/Webserver-Overview) with configuration commands and RPL DAG visualisation
* Runs as a Linux daemon, starts at system boot
* Scripted ifup/ifdown
* Ethernet interface:
    * Automatic bridging between a tap0 and eth0
    * Supports raw-ethernet
* 802.15.4 interface:
    * Runs with any Contiki USB mote
    * Runs on the Raspberry Pi with the [**Nooliberry**](https://github.com/Noolitic/Nooliberry/wiki), a low-cost 802.15.4 daughter board

### Easy testing

* Provides an integrated test environment allowing you to run the same tests on simulation and on real hardware
* Provides also automated Cooja configurations files