Welcome to the NET-330 wiki!

## Week 2 - 9/7/2021
### VLSM Table
![table](https://github.com/bigbulse/NET-330/blob/main/VLSM_table.png?raw=true)

### Lab 2-1: Subnet Design
[Subnet Design Lab](https://github.com/bigbulse/NET-330/wiki/Lab-2-1-Subnet-Design)

## Week 3 -
**DHCP**

A DHCP client/server interaction:
D - Discover,
O - Offer,
R - Request,
A - Ack

The RFC for DHCP in IPv4 is RFC 2131 [8] and RFC 3315 [9] describes DHCPv6. It is based on UDP and the Client Hardware (Ethernet/MAC) Address (CHADDR) is used as a client ID to ensure that the offer and ACK are to the same ID. The Transaction ID consists of a random number, chosen by the client, and used by the client and server to associate messages and responses.

DHCP Offer pakcet:
(1) The Subnet Mask
(2) The Default Gateway (Router)
(3) The Lease Time
(4) The DNS server address or Windows Internet Name Service (WINS) server address, i.e., the Network Based Input/Output System (NetBIOS) Name Service, and the NetBIOS Node Type

* [DHCP Lab](https://github.com/bigbulse/NET-330/wiki/Lab-3-3-DHCP-Server-Packet-Tracer)

# Week 4 - 9/21/2021
* [Lab Notes](https://github.com/bigbulse/NET-330/wiki/Lab-4-1:--Small-Enterprise-Class)