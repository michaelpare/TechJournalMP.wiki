Before we begin, a few Cisco Packet Tracer commands:

enable: To begin giving commands.

configure terminal: To access the terminal.

interface (interface name): Access a specific interface.

In subnet design, one should create a table of their subnets and information before continuing. 
Example:
VLAN	VLAN_NAME	Hosts Needed	Network	   Netmask    Router Address
1	Management	250			
100	FacStaff	200			
110	Student	        450			
130	StuLab1	        35			
140	StuLab2	        35			
200	StuWireless	900			
210	FSWireless	650			

To configure multiple ports:
`(config)interface range FastEthernet 0/x-y`

To define VLAN for all ports in the selected range:
`(config-if-range)switchport access vlan x`

To turn on touring on multilayer switches:
`(config)ip routing`

To bring you to the VLAN configure mode:
`(config)interface vlan 100`

To set the IP addresses for a VLAN on a routing switch:
`(config-if)ip address 192.168.0.1 255.255.255.0`


