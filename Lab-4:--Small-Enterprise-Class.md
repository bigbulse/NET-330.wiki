## Notes
* Always double check that the default vlan is up
```
>enable
#config t
(config) interface vlan x
(config-if)no shutdown
```

* Make sure that the ip-helper address is the IP of the DHCP server
* Simulation mode is a fantastic trouble shooter