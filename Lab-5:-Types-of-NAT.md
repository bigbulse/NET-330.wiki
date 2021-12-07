### Example Router Interface Configuration for setup
```
Router>enable
Router#configure terminal
Router(config)#hostname R1
R1(config)#interface fastethernet 0/0
R1(config-if)#ip address 10.0.0.1 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip address 20.0.0.2 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
```
Routing
`R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1`

## Defining Inside and Outside NAT
NAT needs to be established on the border router to allow traffic inside-outside and outside-inside
```
R1(config)#interface fastEthernet 0/0
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface fastEthernet 0/1
R1(config-if)#ip nat outside
R1(config-if)#exit
```

## Configure Static NAT
This is to allow a website hosted on a private IP (10.0.0.2) to be accessible from the public (50.0.0.1)

`R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1`


## PAT 
First we need to establish a public IP address pool (named test) for the clients on the inside network to use 

`R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0` this creates 1 IP in the pool (30.0.0.120)

Now define which private IPs can access the address pool

`R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255` Note: the netmask here is a wild card for a /8 

`ip nat inside source list 1 pool test overload`