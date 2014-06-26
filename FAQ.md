Here are common issues encountered by new users during the installation and their first steps with 6LBR. 

### The examples use Ethernet as the IPv6 interface. Is it possible to use Wi-Fi instead?

Yes, as [**reported recently by one of the users**](https://github.com/cetic/6lbr/issues/9), it's as simple as specifying the Wi-Fi interface name for the **DEV_ETH** parameter in 6lbr.conf, for example: **DEV_ETH=wlan0**.

### I'm running 6LBR on a Raspberry Pi. What management interface may I use?

The RPi can be accessed via Ethernet or serial port. We recommend the Ethernet access, as this is common for all configurations of the RPi, whereas the serial port access is only possible when the */dev/ttyAMA0* of the RPi is not used by the Nooliberry.

**todo: detail**

### I'm running 6LBR on a Raspberry Pi. When 6LBR starts up, I loose connectivity.

When an interface is added to a bridge, all its configuration is lost. So when 6LBR starts up and add the Ethernet interface to its bridge the connectivity is lost.
The solution is to create the bridge at RPI boot, using the provided interfaces example file (in /etc/6lbr/interfaces.*.example), and set CREATE_BRIDGE=0 in /etc/6lbr/6lbr.conf.

### Is 6LBR compatible with IPv4 and non-IP networks?

No, 6LBR is IPv6-only. We have no plans to extend to IP4. 
For IPv4-IPv6 support, **[The Mist by Thingsquare](http://thingsquare.com/tech/)** is a good way to go.

### serial2pty build fail: can't find jni.h

    [exec] gcc -I /include -I /include/linux -Wall -o libpty.so -fPIC -shared pty.c -lc
    [exec] In file included from pty.c:39:0:
    [exec] include/LinuxPseudoTerminal.h:2:17: fatal error: jni.h: No such file or directory

Check that your JAVA_HOME environment variable is correct. Depending on your platform, its value will vary, it is something like **/usr/lib/jvm/java-6-sun/**