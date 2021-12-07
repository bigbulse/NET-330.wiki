### Static NAT
`ip nat inside source static 172.16.13.10 152.16.10.10`

### PAT 
`ip nat pool Main 152.16.10.10 152.16.10.10 netmask 255.255.255.0`

`access-list 1 permit 172.16.0.0 0.0.255.255`

`ip nat inside source list 1 pool Main overload`