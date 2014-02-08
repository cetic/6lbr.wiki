In Router, Smartbridge and RPL mode, this page lists all the RPL instances advertised by the DODAG Root. If 6LR mode, this page lists all the RPL instances the node known of.

For Each DODAG it displays the following information :
* The DODAG ID
* The DODAG version number
* The grounded flag
* The preference level
* The current mode of operation
* The current interval between successive DIO as well as the  minimum interval and the maximum interval
* The objective function used
* The joined status of the node (6LR mode only)
* The Rank of the node in this DODAG (6LR mode only)

If webserver is allowed to modify the configuration, it is possible from this page to trigger a Global Repair in order to rebuild the RPL network; to reset DIO timer to force child to update their route; and to trigger DIO emission from all the neighbors.

![](https://github.com/cetic/6lbr/wiki/images/webserver/RPL.png)