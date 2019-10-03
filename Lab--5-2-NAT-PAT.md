PAT: Port Address Translation

Sometimes, if you have only a handful of global IP addresses and hundreds of internal IP addresses you need to use PAT for correct NAT.

To configure PAT:

1: Define inside and outside interfaces (See 5-1)

2: Create an address pool for your public IP addresses that your internal clients can use. The following command only creates 1 IP:

`R1(config)#ip nat pool test 192.168.1.2 192.168.1.2 netmask 255.255.255.0`

3: Create an access-list that defines which internal IP's can use the Public IP pool.

`R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255`

4: Assign pool and access rule to interface with NAT statement. This says access-list 1 (192.168.1 addresses) can be translated to the PAT IP from the pool when going from inside to outside. Overload states that up to 64,000 clients can use the IP.

`R1(config)#ip nat inside source list 1 pool test overload`

If PAT is working, you should be able to show IP NAT translations:
`R1#show ip nat translations`