To configure DHCP Pools on a Cisco Packet Tracer DHCP Service:

Go to the Services tab and enable DHCP

Add the Default Gateway

Change the Start Address of serverPool to the first IP you will use for your hosts

Add the subnet mask for the VLAN

Add the maximum users to indicate how many IPs are in the pool.

Add the pool to the list. 

IP Helper-Address: A function that tells routers where the DHCP server is through entering an IP address. By entering an IP Helper-Address your router will forward DHCP queries to the server.

To add an IP Helper-Address simply follow the steps:

Enter the configuration for the VLAN you want to add the address to.

`ip address-helper 192.168.0.1`

``