## Installing the required softwares

Server 1 and Server 2 will always use Database and Documents Library from Database server. Install java for both Server 1 and Server 2.

### Java 1.6.0_45
Go to the Oracle site and download Java JDK and JRE in some temp directory.
http://www.oracle.com/technetwork/java/javasebusiness/downloads/java-archive-downloads-javase6-419409.html#jdk-6u45-oth-JPR

**Change to root user**

`sudo -i`
`OR`
`su -`


### Install JDK

`chmod +x jdk-6u45-linux-x64-rpm.bin`
`sh jdk-6u45-linux-x64-rpm.bin`

### Install JRE

`chmod +x jre-6u45-linux-x64-rpm.bin`
`sh jre-6u45-linux-x64-rpm.bin`

### Check version

`java -version`

`javac -version`

### MYSQL

Install mysql on both the servers
> 
sudo yum install mysql-server
>
sudo /sbin/service mysqld start
>
sudo /usr/bin/mysql_secure_installation

Answer yes to all the questions. Set root password as root

Remove forcing lower case table names for MySQL in /etc/my.cnf

`lower_case_table_names=2`

Set innoDB as default storage engine

`default-storage-engine=innodb`

Starting MySQL
`/sbin/service mysqld start`

Launching at reboot
`sudo chkconfig mysqld on`

Create liferay database

On database server, create liferay database and liferay user. Grant privileges on liferay database to local mysql liferay user
>
create database liferay character set utf8;
>
CREATE USER 'liferay'@'localhost' IDENTIFIED BY 'liferay';
>
grant all privileges on liferay.* to 'liferay'@'localhost' identified by 'liferay';

On Server 1(liferay server), create liferay user
>
CREATE USER 'liferay'@'localhost' IDENTIFIED BY 'liferay';

We also need to give suite database access to any other server's suite users. In Database server:
>
grant all privileges on liferay.* to 'liferay'@'192.168.1.21' identified by 'liferay';

where 192.168.1.21 is local ip of Server 1

Check that user from Server1 mysql prompt(liferay server) can connect to Database server
>
mysql -u liferay -p -h 192.168.1.20

On Server 2(liferay server), create liferay user
>
CREATE USER 'liferay'@'localhost' IDENTIFIED BY 'liferay';

We also need to give suite database access to any other server's liferay users. In Database server:
>
grant all privileges on liferay.* to 'liferay'@'192.168.1.22' identified by 'liferay';
192.168.1.22 is local ip of Server 2

Check that user from Server2 mysql prompt(liferay server) can connect to Database server

mysql -u liferay -p -h 192.168.1.20

## MySQL backup

Take sql dump of existing mysql database from old server.
>
mysqldump -u suite -p suite > backup.sql

In Database server import the suite database
>
mysql -u suite -p suite < backup.sql