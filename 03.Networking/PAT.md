#Networking 

PAT(Port Address Translation) is the process of translating private IP address into public IP address through port number.

It has 2 types:
1. Static
2. Overloaded PAT

==Because the port numbers are based on a 16-bit encoding, a router can theoretically support up to 65,536 port numbers per external IP address==


### How does port address translation work?

![[Pasted image 20260503074322.png]]

PAT is implemented by positioning a PAT-enabled router between the inside and outside network as shown in the figure.

Each device connected to the inside network receives a private IPv4 address.

The router has both private and public IP address.

To support the PAT process, the router maintains an address translation table that maps the private IPs and ports to a specific combination of the public IP and port number. The port numbers are unique to each connection between the inside network and outside network. In this way, the router can map the inside global address to each connection, even when the same computer initiates multiple connections.










[[NAT]]