## A second example: prefix autoconfiguration

In this example, we will add an IPv6 Router and a network switch on the LAN to showcase one of the great features of 6LBR: prefix handling. When the border router boots in auto-configuration mode, it will start a RPL network without a prefix and nodes will use the DAG ID as destination for their UDP traffic. When the border router receives a RA message from the IPv6 Router, it will autoconfigure its own global IPv6 address using this prefix, and propagate the prefix on the WSN side using the PIO option in DIO messages. When nodes receive this PIO, they configure a new global IPv6 address for themselves, and change their UDP destination using the new prefix.

The required hardware is the same as [the previous example](https://github.com/cetic/6lbr/wiki/Example-1:-Hello-6LBR!), with in addition:
* A switch
* An IPv6 Router. This can be another PC with radvd, or a real router.

If you don't have a router or a second computer, you can run radvd on the host 

(under construction)