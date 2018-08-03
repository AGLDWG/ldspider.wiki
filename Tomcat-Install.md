`sudo apt-get install -y tomcat7`

`sudo apt-get install -y tomcat7-admin`

Edit the tomcat-users.xml file in /var/lib/tomcat7/conf directory to add roles, usernames and passwords.

> Eg, Using Vim

`sudo vim /var/lib/tomcat7/conf/tomcat-users.xml`

[Example tomcat-users.xml](https://github.com/nicholascar/fuseki-tomcat-install/blob/master/tomcat-users.xml)

