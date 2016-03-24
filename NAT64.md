## Dual Stack / NAT64

6LBR integrate an extended version of the NAT64 module from Contiki. It allows to access the Border Router and all the nodes using IPv4 instead of IPv6. Contrary to Contiki, the IPv6 stack is still accessible when NAT64 is activated.

### Configuration

The NAT64 service is disabled by default, to activate it either set in on in the [[Network Configuration|Webserver-config]] page or using [[nvm_tool|Nvm-tool]]

The IPv4 configuration can be static or configured via DHCP. By default the following static configuration is used :

Todo

### Dynamic port mapping

Todo

### Static port mapping

Todo

### Status

If enabled, the configured address can be found on the webserver main page.