# Apache Server Installation
ssh to server with ip address 192.168.19 and give following command:
> yum install httpd

> yum install mod_ssl

### Configure Apache Server
At the bottom of file /etc/httpd/conf/httpd.conf add following:

`<Proxy *>`
`Order deny,allow`
`Allow from all`
`</Proxy>`
 
`<Proxy balancer://mycluster>`

`BalancerMember ajp://192.168.1.31:8010/ route=tomcatB loadfactor=1`
 

`BalancerMember ajp://192.168.1.32:8011/ route=tomcatC loadfactor=1`
 
`ProxySet lbmethod=by requests`
`</Proxy>`
 
 
`<Location /balancer-manager>`
 
   `SetHandler balancer-manager`
 
`</Location>`
 
 
`ProxyPass /balancer-manager !`
 
`ProxyPass / balancer://mycluster/ stickysession=JSESSIONID nofailover=Off`
 
`ProxyPassReverse / ajp://192.168.1.31:8010`
 
`ProxyPassReverse / ajp://192.168.1.32:8011`

* ajp://192.168.1.31:8010 - the liferay server localhost which will be invoked on incoming request by Load Balancer.
* route=tomcatB - entry to be made in liferay server configuration(we will do it later)
* loadfactor=1 specifies that incoming traffic will be distributed equally on both the servers

**Starting apache server**

`service httpd restart`
### HTTPS on Apache Server - Self signed certificate

**Getting required software**

`yum install mod_ssl openssl`

**Generate a self signed certificate**

This step is needed only in testing phase, when testing for secure connection on load balancer. Install actual CA certificate on production server.

To create the key you will need to be root so you can either su to root or use sudo in front of the commands. Create any temp directory and from there issue following commands:

> openssl genrsa \-out ca.key 2048 # Generate private key

> openssl req \-new \-key ca.key \-out ca.csr # Generate CSR
>  

> openssl x509 \-req \-days 365 \-in ca.csr \-signkey ca.key \-out ca.crt # Generate Self Signed Key
>  

> cp ca.crt /etc/pki/tls/certs # Copy the files to the correct locations

> cp ca.key /etc/pki/tls/private/ca.key

> cp ca.csr /etc/pki/tls/private/ca.csr

After this update Apache SSL Configuration file (/etc/httpd/conf.d/ssl.conf). Change the paths to match where files are stored:

> SSLCertificateFile /etc/pki/tls/certs/ca.crt

> SSLCertificateKeyFile /etc/pki/tls/private/ca.key

###  CA certificate on load balancer
This assumes that certificate was already installed on tomcat and now we want to install the same certificate on Apache load balancer. Certificate in apache is required in PEM format.

1. Convert to pkcs2 file

`/usr/java/jre1.6.0_45/bin/keytool -importkeystore -srckeystore tomcat.keystore -srcstoretype jks -destkeystore apache.p12 -deststoretype pkcs12 -srcalias tomcat -destkeypass PASSWORD_HERE`

2. From .p12 file extract .pem certificate

`openssl pkcs12 -in apache.p12 -clcerts -nokeys -out apache.pem`

3. Extract private key

`openssl pkcs12 -in apache.p12 -nocerts -nodes -out apachekey.pem`

4. Get the intermediate CA Certificatefile from SSL Certificate provider.

At the end we should have 3 files: apache.pem, apache key.pem and root_bundle.crt file(provided by SSL Certificate provider). Store it to some location and edit /etc/httpd/conf.d/ssl.conf to refer to these files:

`SSLCertificateFile /etc/pki/tls/private/apache_20151027/apache.pem`

`SSLCertificateKeyFile /etc/pki/tls/private/apache_20151027/apachekey.pem`

`SSLCACertificateFile /etc/pki/tls/certs/GT_RapidSSL_SHA-2_under_SHA-1_root_bundle.crt`


