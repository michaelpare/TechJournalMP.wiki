Before beginning, make sure the interfaces on your routers are configured with IP addresses:

`R1(config)#interface FastEthernet 0/0
R1(config-if)#ip address 192.168.0.0 255.255.255.0
R1(config-if)#no shutdown
R1(config-if)#exit`

`R2(config)#interface FastEthernet 0/0
R2(config-if)#ip address 192.168.1.0 255.255.255.0
R2(config-if)#no shutdown
R2(config-if)#exit`

Also make sure that routing is configured between routers:
`R1(config)#ip route 192.168.0.0 255.255.255.0 192.168.1.0`

To configure Static Nat on R1:

1: Define the Inside and Outside NAT interfaces
`R1(config)#interface FastEthernet 0/0
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface FastEthernet 0/1
R1(config-if)#ip nat outside
R1(config-if)#exit`

2: Create the Static Rule:

`R1(config)#ip nat inside source static 192.168.0.0 192.168.1.0`