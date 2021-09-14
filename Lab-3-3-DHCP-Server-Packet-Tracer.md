## How to create pools
* On a server, go to services tab
* enable DHCP
* This will create a default pool which we cannot delete
* Change the start address of the default serverPool to 100 in the last octet

## Working with serverPool
* Creating new pools for each VLAN:
  * Default Gateway is respective router address for the VLAN
  * DNS is 0.0.0.0 for now
  * Start IP Address is the first IP you want to assign (start at 20 if unsure)
  * Subnet Mask should match the respective VLAN
  * Maximum Users is respective to the VLAN/Net Mask
  * Leave TFTP as is

## Assigning ip helper addresses
* Setting up DHCP broadcast across VLANS
  * Begin by opening the cli on switch that the server is connected to
  * `config terminal`
  * `(config) interface vlan x`
  * `(config-if) ip helper-address x` where x is the IP of the DHCP server
  * Repeat for all VLANs


