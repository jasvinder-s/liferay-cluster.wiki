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