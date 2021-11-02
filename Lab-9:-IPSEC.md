### Set Default Routes
```
R1(config)#ip route 0.0.0.0 0.0.0.0 ip_Address
```
### Identify Traffic to Tunnel on R1
```
R1(config)# access-list number_here permit ip src_net  src_mask_wildcard  dst_net  dst_mask_wildcard 
```
* Note: Source is the private IP of the source network and the dst ip is the network of the dst 
* If you make a mistake, use: `no access-list access-list-number`

### IKE Phase 1 ISAKMP
* The purpose of the first phase is to set up secure key exchange
```
R1(config)# crypto isakmp policy 10
R1(config-isakmp)# encryption aes 256
R1(config-isakmp)# authentication pre-share
R1(config-isakmp)# group 5
R1(config-isakmp)# exit
R1(config)# crypto isakmp key NET330 address public_ip_of_R2
```

### IKE Phase 2
* Sets the Internal Tunnel parameter
* Run this command to setup the cryptography settings
```
R1(config)# crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
```
* Create the Crypto map (VPN-MAP) to bind all the phase 2 paramters together
```
R1(config)# crypto map VPN-MAP 10 ipsec-isakmp
R1(config-crypto-map)# description VPN connection to Destination Network
R1(config-crypto-map)# set peer pub_ip_R2
R1(config-crypto-map)# set transform-set VPN-SET
R1(config-crypto-map)# match address number_of_access-list_set_above
R1(config-crypto-map)# exit
```

### Config Crypto Map on Outgoing Interface
```
R1(config)# interface FastEthernet 0/0
R1(config-if)# crypto map VPN-MAP
```

### Repeat above steps on R2

### Verification
```
#show crypto ipsec sa
```