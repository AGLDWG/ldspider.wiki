**Commands**

`sudo apt-get update`

`sudo apt-get upgrade`

`sudo timedatectl set-timezone Country/City` 

>eg, Australia/Brisbane

**Port redirection if port 8080 is not available**

`sudo /sbin/iptables -A INPUT -i eth0 -p tcp --dport 80 -j ACCEPT`

`sudo /sbin/iptables -A INPUT -i eth0 -p tcp --dport 8080 -j ACCEPT`

`sudo /sbin/iptables -A PREROUTING -t nat -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 8080`