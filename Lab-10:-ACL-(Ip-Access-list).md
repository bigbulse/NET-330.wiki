## Standard ACL
### Create ACL 
```
(config)#ip access-list standard name_here
```

### Deny
```
(config-std-nacl)#deny net_Address wildcard_mask
```

### Permit
```
(config-std-nacl)#permit any
```

### Apply ACL
```
(config-std-nacl)# int interface_port
(config-if)#ip access-group name_here in
```

## Extended ACL
### Create Extended ACL 
```
(config)#ip access-list extended name_here
```

### Deny
```
(config-std-nacl)#deny protocol source_ip  wildcard_mask dst_ip wildcard_mask
```
* protocl can be: TCP, UDP, ICMP, or IP for all

### Permit
```
(config-std-nacl)#permit ip any any
```

### Apply ACL
```
(config-std-nacl)# int interface_port
(config-if)#ip access-group name_here in
```

## Delete ACL
```
no ip access-list standard/extended name_here
```