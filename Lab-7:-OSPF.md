## OSPF
### Enabling OSPF
* Create OSPF instance 
  * `(config)# router ospf instance_number` *Note, put `instance_number` as a number, like 1
* Advertise on Area 0 on all the directly connect networks: 
  * `(config-router)# network network_address wildcard_mask area 0`
  * https://en.wikipedia.org/wiki/Wildcard_mask
  * Repeat this for every address directly connected to this router, on each router respectively 