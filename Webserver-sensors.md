The Sensors page list all the detected sensors. For each of them it displays :
* Their IP address and friendly name
* The sensor type (deduced from their MAC address)
* a link to the potential web or coap server
* the number of seconds since a message from that sensor has been received
* their preferred parent, if udp-client from 6lbr-demo is running
* the sequence number of the last udp-client message received.

It also displays a graphical view of the RPL topology for the WSN formed by the Border Router RPL root inferred using the preferred parent information from udp-client.

See the [**simple UDP example**](https://github.com/cetic/6lbr/wiki/Example-:-Udp-client) for more information on how to setup the udp-client.

![](https://github.com/cetic/6lbr/wiki/images/webserver/Sensors-multi.png)

