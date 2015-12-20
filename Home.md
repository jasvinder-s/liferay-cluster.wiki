# **Introduction**
Purpose of the document is to detail set up of Apache Load Balancer with Liferay Session replication. Apache server will redirect incoming requests to one of the 2 liferay servers, which will have Unicast session replication to replicate any changes in first server to the second server and vice versa.

We would need 4 servers in total: 1 load balancer, 2 liferay servers and 1 database server.

**Load balancer** - Should have 3 network interfaces, 1 public and 2 local. Public nw interface is used to connect to incoming requests from outside world, whereas local interfaces are used to connect to 2 liferay servers.

**1 Database server** - 2 network interfaces, each connected to liferay servers.

**2 Liferay servers** - Liferay 6.3. Should have 2 network interfaces, 1 which connect them to load balancer and other which connect them to each other. 

For this guide, we assume following:
* Load Balancer - Apache Server - ip address 192.168.1.19
* Database server - 192.168.1.20
* Server 1(Liferay  Application instance) - 192.168.1.21
* Server 2(Liferay application instance) - 192.168.1.22






