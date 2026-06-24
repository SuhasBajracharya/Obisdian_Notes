#Networking 
If a single administrator wants to access 100 routers that uses its local database for username and pass then the admin has to make the same user account on 100 diff devices.

To ease this task Cisco ACS (Access Control Server) is used. ACS provides a central management system where the database of username and pass are  kept. User authorization can also be configured.

Two protocols are used between the ACS server and the client to serve this purpose: 

1. [[TACACS+ ]]
2. [[RADIUS]]