### Server 1
Bridged
```
dhclient
ip a
vi /var/www/html/index.html
```
### Server 2
Bridged
```
dhclient
ip a
vi /var/www/html/index.html
```

### HAProxy
Bridged
```
dhclient
ip a
```
* vi /etc/haproxy/haproxy.cfg

```
# define frontend
frontend web-srv-pool-1 
bind *:80
default_backend web_servers

# define backend
backend web_servers
balance roundrobin
server server1 ip_of_server1:80
server server2 ip_of_server2:80
```

### Load Balance test
* Navigate to the HAProxy IP and refresh the page
* Should swap between the two server pages