Apache Jena Fuseki is a SPARQL server. Check the latest [version](https://jena.apache.org/download/) of Apache Jena Fuseki before running the wget command, if a newer version is available simply replace the address below with the address of the new version.

`wget http://www-us.apache.org/dist/jena/binaries/apache-jena-fuseki-3.8.0.tar.gz`

`tar -xzf apache-jena-fuseki-3.8.0.tar.gz`

`sudo mkdir /etc/fuseki`

`sudo chown -R tomcat7 /etc/fuseki`

`sudo sh -c 'echo "FUSEKI_BASE=\"/etc/fuseki/\"" >> /etc/environment'`

`source /etc/environment`

`sudo cp apache-jena-fuseki-3.8.0/fuseki.war /var/lib/tomcat7/webapps/`

`rm apache-jena-fuseki-3.8.0.tar.gz`

Edit the shiro.ini file to add usernames, passwords and roles. Replace the `admin=pw`, with a username=password of your choice. Comment out the `/$/** = localhostFilter` using `#`. Uncomment the `/$/** = authcBasic,user[username]`, and change the username within the [] to your chosen username.

> Eg, Using VIM

`sudo vim /etc/fuseki/shiro.ini`

If you are still having problems, it might help to visit the [Apache Jena Fuseki documentation website](https://jena.apache.org/documentation/fuseki2/). Further help may be found in the below [Fuseki/Tomcat Install](https://github.com/nicholascar/fuseki-tomcat-install)

Increase the memory available to the Java JVM, the crawler can use up memory quite quickly especially at the 256m, check the amount of memory installed to your server before setting this, it is recommended you use 1024m as a minimum to avoid Java memory leaks. The line you need to replace is: `JAVA_OPTS="-Djava.awt.headless=true -Xmx1024m -server -XX:+UseConcMarkSweepGC"`. This will increase the available memory to 1024mb and activate Java Hotspot Server VM to optimise the JVM for server configurations.

> Eg, Using VIM

`sudo vim /etc/default/tomcat7`

Lastly, restart the server.

`sudo service tomcat7 restart`

As an additional option, we found on larger runs that we maxed out our hard drive memory and required an additional partition to hold the database. You can modify the template of tdb2 datasets by following the below commands: (Replace new-partition with your partition location)

`mkdir /new-partition/databases`

`cd /etc/fuseki/templates`

`sudo vim config-tdb2`

Change the below line:

`tdb2:location "{FUSEKI_BASE}/databases/{NAME}" ;`

To the below: (Replace new-partition with your partition location)

`tdb2:location "/new-partition/databases/{NAME}" ;`





