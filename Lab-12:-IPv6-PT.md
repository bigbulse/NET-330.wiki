### Enable IPv6 on the router
* `(config)# ipv6 unicast-routing`

### Assigning IPv6 via CLI
* `(config)# interface fastethernet0/1`
* `(config-if)# ipv6 address 2620:E4:C000::1/64`
  * Give the interface `2620:e4:c000:0:0:0:0:1` or `2620:e4:c000::1`

### SLAAC
* used for auto-assigning IP addresses based on the local router prefixes/host MAC
* On Host PC navigate to Desktop>IP Configuration>IPv6 Configuration>Automatic
* The IP should start with the same string as the Router 
  * In this example: `2620:e4:c000...`
* Test by pinging router (2620:e4:c000::1)

### eui shortcut
* auto-config but for the router
* on the ISP router
  * `(config)# ipv6 unicast-routing`
  * `(config-if)# ipv6 address x.x.x.x::/64 eui-64`  where x's are the VTEL prefix
  * check with `# show ipv6 interface brief`
* on connected routers
  * `(config-if)# ipv6 address autoconfig`

### IPv6 RIP
* For the purpose of making the Routes Broadcast
* From interface config run this command where x can be any number (ex: 1)
  * `(config-if)# ipv6 rip processx enable`
  * check with `# show ipv6 route`
