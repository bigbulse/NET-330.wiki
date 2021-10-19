## OSPF
### Enabling OSPF
* Create OSPF instance 
  * `(config)# router ospf instance_number` *Note, put `instance_number` as a number, like 1
  * instance doesn't need to be the same acrosss multiple routers
* Advertise on Area 0 on all the directly connect networks: 
  * `(config-router)# network network_address wildcard_mask area 0`
  * https://en.wikipedia.org/wiki/Wildcard_mask
  * Repeat this for every address directly connected to this router, on each router respectively 
  * area has to be the same across these routers for routers to talk to each other
  * Use `no router ospf 1` to reset at any time
* Check with `show ip route`
* Tip: make sure all gateways and addresses are correct before starting ospf. If there are an discrpecines, OSPF will not work and will have to be reset after any changes made

## OSPF Authentication
```
Router#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#interface GigabitEthernet0/0
Router(config-if)#ip ospf message-digest-key 1 md5 cisco@123
Router(config-if)#exit
Router(config)#router ospf 1
Router(config-router)#area 0 authentication message-digest
Router(config-router)#exit
```
* Repeat for each interface on each router
* Use `no ip ospf ospf message-digest-key 1` to clear the key if you mistyped it