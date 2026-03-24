## [[Static Routing]] and Dynamic Comparison

|                              | Dynamic                                  | Static                               |
| ---------------------------- | ---------------------------------------- | ------------------------------------ |
| <br>Configuration complexity | Independent of network size              | Increases with network size          |
| Topology changes             | Automatically adapts to topology changes | Administrative intervention requires |

## Evolution of dynamic routing protocols

### late 1960s([[ARPANET]])
### 1988 - [[R1Pv1]] Released
### Need for More Advanced Protocols
- Network growth exposed RIP's Limitations
- Lack of scalability and slow convergence prompted innovation

### Emergence of Modern protocols
[[RIPv2:]] Improved version with support for [[Subnetting]]
OSPF (Link-State): Faster, more efficient, suitable for large networks
EIFRP (Advanced Distance Vector): Cisco-proprietary, supports unequal cost load balancing


### Routing Algorithm Types:

Distance vector: Choose path based on hop count (eg: RIP) 
Link-State: Builds a map of the entire network(eg: OSFF)
Path vector: Maintains path information(eg: BCP)

[[OSPF]]

#Networking 

