## Default Route
* This is done on your company network after ospf has been set up so that the router can communicate with the ISP router
* `(config)#ip route 0.0.0.0 0.0.0.0 192.168.2.1`
* `(config)#router ospf 1`
* `(config-router)#default-information originate`

## BGP routing 
* `(config)#router bgp as_number`
* `(config-router)#redistribute ospf 1` (note, you would only use this command on your company network [the one using ospf])
* `(config-router)#neighbor neighbor_ip_address remote-as neighbor_as_number`
  * This should give you a little confirmation message from your neighbor
  * hidely ho neighborino
* Repeat this for each neighbor that is directly connected to the router



## Advertise Networks within that AS
* `(config-router)#network interface_network mask network_mask`
* Note: Repeat this all interface networks
