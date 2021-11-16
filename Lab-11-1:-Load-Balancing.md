## Load Balancing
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

## Logging
* vi /etc/rsyslog.conf  
* navigate to `Provide UDP syslog reception` and uncomment/add the following
```
$ModLoad Imdup
$UDPServerRun 514
$AllowSender UDP 514
```
* Navigate to `RULES` and uncomment/add the following
```
*.info;mail.none;authpriv.none;corn.none,loca2.none /var/log/messages
local2.*                                            /var/log/haproxy.log
```
* Save and restart rsyslog and haproxy
* Check with `tail -f /var/log/haproxy.log`

## Health Checks
* vi /etc/haproxy/haproxy.cfg
* add `check` to the send of each server line
```
server server1 ip_of_server1:80 check
server server2 ip_of_server2:80 check
```
* test
  * `tail -f /var/log/haproxy.log`
  * shutdown server2
  * wait for downlog to appear
  * refresh load balancer webpage
  * turn server2 back on, dhclient, restart httpd
  * should see server2 UP log
