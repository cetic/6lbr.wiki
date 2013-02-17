These examples will guide you through your first steps with 6LBR. They require one of the supported border router platforms.

## Hello 6LBR!: 2 motes and a RaspberryPi in manual configuration, router mode

Our first example is very simple, and will allow to check that your configuration is working. We will use a RaspberryPi as Border Router platform, and extend it with a TelosB (sky) mote for the 802.15.4 radio interface. On the ethernet side of the RaspberryPi, we connect the RPi ethernet port directly to a development PC. A USB-to-serial cable is used to open a console on the RPi through the UART. Conceptually, the network we are setting up will look like this:

![Example 1](https://github.com/cetic/6lbr/wiki/example1/6lbr-example1-a.png)

### Required hardware:

* A RaspberryPi
* An SD Card, with an installation of Raspbian and 6LBR. See the **installation page** for details.
* A Linux or MacOSX computer with a Contiki Toolchain installed. This computer will be used:
    * To compile and upload the required applications to the motes
    * As an IPv6 host to interact with the border router and the WSN motes
* A [USB-to-serial cable](https://www.olimex.com/Products/Components/Cables/USB-Serial-Cable/USB-Serial-Cable-F/), with USB A male connector and 2.54mm breadboard female connectors
* Two or more Sky/TelosB motes or equivalent
* An RJ-45 cable 

### Flashing the motes

One of the sky motes will serve as a 802.15.4 interface for the RaspberryPi. Connect it (alone) to the Linux/Mac computer, and program it with the **slip-radio** application. 

<pre> cd $CONTIKI_HOME/examples/6lbr-demo/slip-radio
 make TARGET=sky slip-radio.upload</pre>

Once it's done, remove it and connect the remaining mote(s). These need to be configured to run as nodes of a wireless sensor network. We will use the provided 6lbr-demo application, which is the same as Contiki's sky-websense application with an additional periodic UDP message sent by each node to the sink. In this example, we will be using nullrdc and CSMA on channel 26, so make sure the **$CONTIKI_HOME/examples/6lbr-demo/project-conf.h** file contains the following lines: 
<pre>
 #define NETSTACK_CONF_MAC   csma_driver
 #define NETSTACK_CONF_RDC   nullrdc_driver
 #define RF_CHANNEL          26
</pre>

<pre> cd $CONTIKI_HOME/examples/6lbr-demo
 make TARGET=sky 6lbr-demo.upload</pre>

### Setup

* Attach the **slip-radio** mote to the RaspberryPi
* Connect the RaspberryPi to the Linux/MacOSX computer with an RJ-45 cable to simulate an IPv6 LAN.
* Connect the **sky-websense** motes to any USB-powered Hub, or power them on with AA batteries.
* Connect the USB-to-serial cable to the Linux/MacOSX computer, and the female breadboard connectors to the GPIO pins of the RaspberryPi:
    * Blue on GROUND
    * Green on GPIO 14
    * Red on GPIO 15

![Example 1 Setup](https://github.com/cetic/6lbr/wiki/example1/example1-setup-.jpg)

### Check the SD Card configuration

Before powering on the RasberryPi, make sure that Raspbian installation is correctly configured for this example. To check this, mount the SD card on the Linux/MacOSX computer and open the two partitions. In the boot partition, open the cmdline.txt file and make sure it contains the following:

<pre> dwc_otg.lpm_enable=0 dwc_otg.speed=1 console=ttyAMA0,115200 kgdboc=ttyAMA0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline rootwait</pre>

* **dwc_otg.speed=1** enables the support for the high baudrate usb-serial SLIP connector with the slip-radio mote. This is necessary due to a limitation in the current Raspbian distribution.
* **console=ttyAMA0,115200 kgdboc=ttyAMA0,115200** should already be there by default, it allows to use the UART for a serial console. 

Note that when using the Nooliberry instead of a USB slip-radio mote, the above options should be erased.

Also, open **/etc/inittab** in the ext4 partition of the SD card and make sure that the following line at the bottom of the file is uncommented:

<pre> #Spawn a getty on Raspberry Pi serial line
 T0:23:respawn:/sbin/getty -L ttyAMA0 115200 vt100</pre>

Again, when using the Nooliberry on the RPi's GPIO, that line should be commented so as not to launch getty on /dev/ttyAMA0.

### Run the example

![Example 1 Webserver](https://github.com/cetic/6lbr/wiki/example1/example1-summary.png)

## A second example: prefix autoconfiguration

In this example, we will add an IPv6 Router and a network switch on the LAN to showcase one of the unique features of 6LBR: prefix handling. When the border router boots in auto-configuration mode, it will start a RPL network without a prefix and nodes will use the DAG ID as destination for their UDP traffic. When the border router receives a RA message from the IPv6 Router, it will autoconfigure its own global IPv6 address using this prefix, and propagate the prefix on the WSN side using the PIO option in DIO messages. When nodes receive this PIO, they configure a new global IPv6 address for themselves, and change their UDP destination using the new prefix.

The required hardware is the same as the previous example, with in addition:
* A switch
* An IPv6 Router. This can be another PC with radvd, or a real router.

If you don't have a router or a second computer, you can run radvd on the host 