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
(config-if)#ip group name_here in
```