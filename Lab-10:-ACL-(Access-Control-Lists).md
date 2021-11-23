# Configuring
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
* any means any host; any connection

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
(config-ext-nacl)#deny protocol host source_ip host dst_ip eq port
(config-ext-nacl)#deny protocol source_ip  wildcard_mask dst_ip wildcard_mask 
```
* protocl can be: TCP, UDP, or IP for all

### Permit
```
(config-ext-nacl)#permit ip any any
```
* any means any host; any connection

### Apply ACL
```
(config-ext-nacl)# int interface_port
(config-if)#ip access-group name_here in/out
```

# Troubleshooting
## Delete ACL
```
no ip access-list standard/extended name_here
```
* If you delete an access-list, you also need to remove access-groups from the interfaces if you assigned them