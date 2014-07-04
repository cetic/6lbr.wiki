## Introduction

The CC2538DK is now available in the develop branch of 6LBR. Combined with an ENC28J60 Ethernet controller, it can be used to run a lightweight border router. The ENC28J60 can be either connected using GPIO or the SPI controller of the CC2538.
By default the webserver is enabled, allowing runtime configuration of the 6LBR through the webserver.

## Compilation

Binaries can be compiled using the following command :

<pre>
make all_cc2538dk
</pre>

Selection of the device controller is done in the Makefile using CC2538_ENC28J60_ARCH, default is GPIO. The actual ports can be configured individually, see enc28j60-arch-xxx.c files.

## Usage

Documentation is still to be done.