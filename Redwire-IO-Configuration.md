## Introduction

The [**Redwire IO**](http://www.redwirellc.com/collections/frontpage/products/io-embedded-router-contiki-based) is an embedded router based on the FreeScale MC13224 ARM7 802.15.4 System on Chip. It is based on the Redwire M12, which amongst other things, provides 96KB of RAM and 128KB of flash and a variety of I/O; and an Ethernet controller based on ENC28J60.

![Redwire IO][1]

## Download binaries package

Download the 6lbr package for Redwire-IO if you do not plan to build it yourself. Check the [**releases**](https://github.com/cetic/6lbr/wiki/Releases) page for the latest packages.

## Manual build

1. Install a cross-compilation evironment for mc1322X
This document does not describe how to set up a cross-compilation environment for mc1322x, for a good starter check [**libmc1322x**](https://github.com/malvira/libmc1322x/wiki)
1. Obtain the latest version of 6LBR:
<pre>git clone https://github.com/cetic/6lbr
cd 6lbr
git submodule update --init --recursive
cd examples/6lbr
</pre>
1. In 6lbr source directory, do the following commands :
<pre>make all_red-io
make tools</pre>

Binaries for all the modes are created in bin_red-io/

## Binary loading

Use the mc1322x-load(.pl) program to load the 6LBR on the M12
<pre> mc1322x-load.pl -t /dev/ttyUSB1 -f bin_red-io/cetic_6lbr_smart_bridge </pre>
Note that you have to upload the 6LBR again when the Econotag is reset/restarted

You can program the M12 NVM with the flasher tool provided with libmc322x :
<pre>bbmc -l econotag erase
mc1322x-load.pl -t /dev/ttyUSB1 -f tools/econotag/flasher_m12.bin -s bin_econotag/cetic_6lbr_smart_bridge -c 'bbmc -l econotag reset' -b 200
</pre>

## Configuration update

Due to the limited size of the M12 RAM, it is not possible to update configuration parameters of the 6LBR directly. In order to modify these configuration parameters, one has to create a NVM configuration file using [**NVM Tool**](https://github.com/cetic/6lbr/wiki/Nvm-Tool) and flash the M12 NVM with it.

A flashing script is available to help flashing the configuration parameters into the NVM without erasing the whole NVM.

<pre>tools/econotag/flasher.sh --nvm &lt;nvm conf file&gt; --dev &lt;device&gt; --board m12 [&lt;additional parameters&gt;]</pre>

For example, il you want to use the channel 24, with "cccc::" as WSN prefix, you will do :

<pre>nvm_tool --new --channel 24 --wsn-net-prefix 'cccc::' nvm.dat
flasher.sh --nvm nvm.dat --dev /dev/ttyUSB1 --board m12
</pre>

Your parameters should be now present in the NVM and will be used at 6LBR restart. This tool does not erase the whole NVM nor does it alter the boot flag, so you do not need to flash again the 6LBR binary.

### Rebuild 

The 6lbr_nvm_flasher binary can be rebuilt using the following command in 6lbr/tools/econotag :
<pre>make MC1322X=&lt;path to your copy of libmc1322x&gt; BOARD=m12</pre>

<!-- IO -->
 [1]: images/redwire-io.jpg

