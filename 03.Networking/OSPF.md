OSPF is a link state routing protocol  that  WAS DEVELOPED AS AN ALTERNATIVE FOR THE  DISTANCE  VECTOR ROUTINGG INFROMATION PPROTOCOL.

A link is an interface on a router, a network segment that connects two routers, or a stub network such as an ethernet LAN that is connected to a single router. 

Routers running OSPF exchange messages to convey routing information using 5 types of packets:
1. **Hello packet:**
	Establish and maintain neighbor relationships
2. **Link-state request packet:**
	Request specific LSAs that are missing or outdated
3. **Database description packet:**
	Summarize the contents of the link-state database(LSDB)
4. **Link-State update packet:**
	Transmit LSA to neighbors
5. **Link-State acknowledgement packet:**
	Acknowledge receipt of LSAs

OSPF messages are used to create and maintain 3 OSPF databases, as follows:
1. **Adjacency Database**
2. **Link-State Database(LSDB)**
3. **Forwarding Database**

**Link-State Operation**
To maintain routing information, OSPF routers complete a generic link-state routing process to reach a state of convergence. The following are the link-state routing steps that are completed by a router:
1. Establish Neighbor Adjacencies
2. Exchange Link-State Advertisements
3. Build the Link-State Database
4. Execute SPF Algorithm
5. Choose the best route

**Multiarea OSPF**
The hierarchical-topology design options with multiarea OSPF can offer the following advantages.
- Smaller routing tables
- Reduced link-state update overhead
- Reduced frequency of SPF calculations 

[[Router IDs]]
[[Wildcard mask]]

## OSPF operational states

**Downs state**
NO hello packets received = down
Router sends Help packets
Transition to Init state

**Init State**
Hello packets are receiver from the neighbor
They contain the router id of the sending route 
Transition to two=Way state

**Two-Way State**
In this state, communication between the tow routers in bidirectional 
On multiaccess links, the routers elect a Dr and BDR
Transition to ExStart state

OSPF Operational States(Cont.)

ExStart State
On point-to-point networkd, the two routers decide which router will initiate the DBD packet exchange and decide upon the initial DBD packet sequence number

#Networking 