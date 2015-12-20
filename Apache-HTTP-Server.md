# Apache Server Installation
ssh to server with ip address 192.168.19 and give following command:

`yum install httpd`

`yum install mod_ssl`

# Configuration

At the bottom of file /etc/httpd/conf/httpd.conf add following:

`<Proxy *>`
`Order deny,allow`
`Allow from all`
`</Proxy>`
 
`<Proxy balancer://mycluster>`
`# WebHead1`
`BalancerMember ajp://192.168.1.21:8010/ route=tomcatB loadfactor=1`
 
`# WebHead2`
`BalancerMember ajp://192.168.1.22:8011/ route=tomcatC loadfactor=1`
 
`ProxySet lbmethod=by requests`
`</Proxy>`
 
 
`<Location /balancer-manager>`
 
   `SetHandler balancer-manager`
 
`</Location>`
 
 
`ProxyPass /balancer-manager !`
 
`ProxyPass / balancer://mycluster/ stickysession=JSESSIONID nofailover=Off`
 
`ProxyPassReverse / ajp://192.168.1.21:8010`
 
`ProxyPassReverse / ajp://192.168.1.22:8011`

*  ajp://192.168.1.21:8010 - the liferay server localhost which will be invoked on incoming request by Load Balancer.
*  route=tomcatB - entry to be made in liferay server configuration(we will do it later)
*  loadfactor=1 specifies that incoming traffic will be distributed equally on both the servers

**Starting Apache Server**

`service httpd restart`

