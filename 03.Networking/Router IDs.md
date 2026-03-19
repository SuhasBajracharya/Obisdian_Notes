- An OSPF router id is a  32 bit value, represented as  an Ipv4 address. It is used to uniquely identify an OSPF router, and all OSPF packets include the router Id of the original router

- Every router participate in an OSPF domain

- Participate in the synchronization of OSPF databases

- Participate in the election of the designated 
## Router ID Order Precedence
![[Pasted image 20250811085547.png]]
Cisco routers derive the router ID based on one of the three criteria, in the following preferential order:
1. The router ID is explicitly configured using the OSPF router-id rid router configuration mode command. This is the recommended method to assign a router ID.

2. The router chooses the highest Ipv4 address of any of configured loopback interfaces

3. The router chooses the highest active IPv4 address of any of its physical interfaces.
#Networking 

