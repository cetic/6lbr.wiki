6LBR comes with an embedded webserver to configuration the Border Router and view some status information.

### Configuration Page in Router Mode

The screenshot below shows the configuration page in Router Mode.

Network :

[![Configuration Page in Router mode - network][2]][2]

RA Daemon :

[![Configuration Page in Router mode - RA Daemon][3]][3]

RPL Configuration :

[![Configuration Page in Router mode - RPL Configuration][4]][4]

Address rewrite :

[![Configuration Page in Router mode - Address rewrite][5]][5]

### Configuration Page in Bridge Mode

The configuration page lets the user change some parameteres of 6lbr directly via the webserver. This page adapts itself to the current mode (bridge or router)

See the [**6LBR Configuration page**](https://github.com/cetic/6lbr/wiki/6LBR-Configuration) for a description of each parameter

Network :

[![Configuration Page in SmartBridge mode - network][1]][1]

RPL Configuration :

[![Configuration Page in Router mode - RPL Configuration][4]][4]

### Information Page

This page shows general information on the currently running 6LBR and information on the WSN and Ethernet interfaces.

[![Information Page][6]][6]

### Network Page

The network page is similar to the original Contiki Border Router example. A list of 1-hop neighbors is shown, as well as all the known destinations and the routes to reach each one.

[![Network Page][7]][7]

### RPL Page

In Router and SmartBridge modes, the Border Router maintains a RPL DAG. Information on that DAG is shown in the RPL page.

[![RPL Page][8]][8]

### Sensors Page

The sensors page offers a graphical view of the RPL topology for the WSN formed by the Border Router RPL root. This is available for the Router and SmartBridge modes. The information necessary to reconstruct the DAG is sent periodically by each node to the sink by UDP, using the sky-websense demo application in the **/examples/6lbr-demo/** folder. See the [**Hello 6LBR! example**](https://github.com/cetic/6lbr/wiki/Example-1:-Hello-6LBR!) for more information on how to accomplish this.

[![Sensors Page][9]][9]

[1]: https://github.com/cetic/6lbr/wiki/images/webserver/1.1/smartbridge-network.png
[2]: https://github.com/cetic/6lbr/wiki/images/webserver/1.1/router-network.png
[3]: https://github.com/cetic/6lbr/wiki/images/webserver/1.1/router-ra-daemon.png
[4]: https://github.com/cetic/6lbr/wiki/images/webserver/1.1/rpl-configuration.png
[5]: https://github.com/cetic/6lbr/wiki/images/webserver/1.1/router-filter.png
[6]: https://github.com/cetic/6lbr/wiki/images/webserver/Info.png
[7]: https://github.com/cetic/6lbr/wiki/images/webserver/Network-multi.png
[8]: https://github.com/cetic/6lbr/wiki/images/webserver/RPL.png
[9]: https://github.com/cetic/6lbr/wiki/images/webserver/Sensors-multi.png