Here are common issues encountered by new users during the installation and their first steps with 6LBR. 

### The examples use Ethernet as the IPv6 interface. Is it possible to use Wi-Fi instead?

Yes, as [**reported by one of the users**](https://github.com/cetic/6lbr/issues/9), it's as simple as specifying the Wi-Fi interface name for the **DEV_ETH** parameter in 6lbr.conf, for example: **DEV_ETH=wlan0**.

### I'm running 6LBR on a Raspberry Pi. What management interface may I use?

The RPi can be accessed via Ethernet or serial port. We recommend the Ethernet access, as this is common for all configurations of the RPi, whereas the serial port access is only possible when the */dev/ttyAMA0* of the RPi is not used by the Nooliberry.

**todo: detail**

### When 6LBR starts up, I lose connectivity.

When an interface is added to a bridge, all its configuration is lost. So when 6LBR starts up and add the Ethernet interface to its bridge the connectivity is lost.
The solution is to create the bridge at system boot, using the provided interfaces example file (in /etc/6lbr/interfaces.*.example), and set CREATE_BRIDGE=0 in /etc/6lbr/6lbr.conf.

### Is 6LBR compatible with IPv4 and non-IP networks?

No, 6LBR is IPv6-only. We have no plans to extend to IP4. You can use either tunneling solutions (Sixxs, Gogoc, ...) or [6to4](http://en.wikipedia.org/wiki/6to4) to send traffi trough IPv4 networks.

### How can I get the IP address of the 6LBR ?

When 6LBR is running on Raspberry, BeagleBone, or a Linux machine, its address can be retrieved from /var/log/6lbr.ip

### My CC2538 nodes are not visible in 6LBR webserver

The default PAN-ID defined in Contiki platform for CC2538 (0x5449) is not the default PAN-ID used in all other platform (0xabcd), you have to modify it either in 6LBR or in your nodes. See project-conf.h of 6lbr-demo.

### serial2pty build fail: can't find jni.h

    [exec] gcc -I /include -I /include/linux -Wall -o libpty.so -fPIC -shared pty.c -lc
    [exec] In file included from pty.c:39:0:
    [exec] include/LinuxPseudoTerminal.h:2:17: fatal error: jni.h: No such file or directory

Check that your JAVA_HOME environment variable is correct. Depending on your platform, its value will vary, it is something like **/usr/lib/jvm/java-6-sun/**

### At startup, I get several PF: No input function set

When 6LBR starts up, the packet filter (PF) is disconnected from the IPv6 stack until the IPv6 stack is fully initialised, in the mean time it drops all incoming packets with a warning.
