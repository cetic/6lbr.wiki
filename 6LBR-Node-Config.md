## Node configuration

The Node configuration module allows to associate configuration parameters to nodes using their MAC address. Currently, only a few parameters are configurable.

## Display

The current configuration can be seen in the Webserver in the Node Configuration page

[[screenshots/Config-Sensors.png]]

## Node name

User friendly name of the node, used in the status pages

## NAT64 port mapping

If [[NAT64 static port mapping|NAT64]] is activated, the port mapping can be used to associate a port to CoAP and HTTP connections.

## Node filtering

If activated, the Border Router will create routes only for the nodes present in the node configuration file and block traffic for the nodes not present. Node filtering can be activated in the [[WSN configuration|WSN]] section
