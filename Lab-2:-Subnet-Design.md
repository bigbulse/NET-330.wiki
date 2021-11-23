## Cisco Router Commands
Enable the terminal
* enable

Enter configuration mode
* config terminal

To verify you are in configure mode, the line starts with (config)

Exit
* exit

## VLAN Commands
* (config)interface FastEthernet 0/x
* (config)switchport access vlan x

## Access and Trunk ports
* (config) switchport tunk allowed vlan x


## Configure in Ranges 
To configure multiple interfaces at once:

* (config)interface range FastEthernet 0/x-y 
* (config-if-range)switchport access vlan x

To configure multiple trunk ports at once:

* (config) switchport trunk allowed range vlan x

## Enable Routing
* (config)ip routing (turns on routing on multilayer switches)
* (config)interface vlan 100 (brings you into vlan interface config mode)
* (config-if)ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)