## Node configuration file

The Node configuration file allows per [[node configuration|6LBR-Node-Config]]. Currently, only a few parameters are configurable currently using this file.

The node configuration file is specified in [[6lbr.conf|6lbr-configuration-file]], using `NODE_CONFIG`. For example :

    NODE_CONFIG=/etc/6lbr/node_config.conf

Each node entry has the following syntax, all the parameters are optional.

    [<MAC Address>]
    name=<node name>
    coap=<NAT64 coap port>
    http=<NAT64 http port>

Example :

<pre>
[00:12:4b:00:06:a0:09:87]
name=Sensortag-1
coap=10087
</pre>

If coap or http is not present in the file, a new port is allocated by 6LBR
