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
(config-std-nacl)#deny tcp host_net  wildcard_mask dst_ip wildcard_mask
```

### Permit
```
(config-std-nacl)##permit ip any any
```

### Apply ACL
```
(config-std-nacl)# int interface_port
(config-if)#ip access-group name_here in
```