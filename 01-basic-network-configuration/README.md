# 01 - Basic Network Configuration

## Project Overview
This project demonstrates the configuration of a basic Local Area Network (LAN) using Cisco Packet Tracer.

The network consists of two PCs connected to one switch using copper straight-through cables.

## Network Topology
- 2 PCs
- 1 Cisco Switch
- Copper Straight-Through Cables

## IP Address Configuration

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.1.10 | 255.255.255.0 |
| PC1 | 192.168.1.11 | 255.255.255.0 |

## Testing
Connectivity was tested using the `ping` command.

**Test result:**
- 4 packets sent
- 4 packets received
- 0% packet loss

## Analysis
Both PCs are configured within the same subnet (`192.168.1.0/24`).

Because they belong to the same network, they can communicate directly through the switch without requiring a default gateway.

## Conclusion
This lab demonstrates the fundamentals of LAN connectivity, IPv4 addressing, subnet masks, and basic network troubleshooting using Cisco Packet Tracer.

## Tools Used
- Cisco Packet Tracer
