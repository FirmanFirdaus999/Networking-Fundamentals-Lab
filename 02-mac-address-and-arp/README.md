02 - MAC Address & ARP

## Project Overview

This project explores MAC addresses and the Address Resolution Protocol (ARP) in a Local Area Network (LAN) environment.

The purpose of this lab is to understand how devices identify each other using MAC addresses and how ARP resolves IPv4 addresses into corresponding MAC addresses within a local network.

## Learning Objectives

- Understand the difference between IP addresses and MAC addresses.
- Identify the MAC address of network devices.
- Understand the basic ARP process.
- Examine ARP table entries.
- Understand how devices map IP addresses to MAC addresses.

## Lab Environment

- Cisco Packet Tracer
- 2 PCs (PC0 and PC1)
- 1 Network Switch
- LAN connection using Copper Straight-Through cables

## Network Configuration

| Device | IP Address | MAC Address |
|---|---|---|
| PC0 | 192.168.1.10 | 000D.BD6D.72DE |
| PC1 | 192.168.1.11 | 0001.C7D3.4884 |

## Practical Exercises

### 1. Identifying MAC Addresses

MAC addresses were identified using the network configuration information available on each PC.

A MAC address is a unique hardware address used to identify a network interface within a local network.

### 2. ARP Table Verification

The ARP table was checked using the following command:

```cmd
arp -a
```

**PC0 ARP Table Result:**

| Internet Address | Physical Address | Type |
|---|---|---|
| 192.168.1.11 | 0001.C7D3.4884 | Dynamic |

This result shows that PC0 successfully learned the MAC address associated with PC1's IP address.

### 3. Understanding ARP Request and Reply

ARP works through two basic processes:

- **ARP Request:** A device broadcasts a request to discover the MAC address associated with a target IPv4 address.
- **ARP Reply:** The device that owns the requested IPv4 address responds with its MAC address.

This process allows devices within the same local network to communicate using their MAC addresses.

## Key Findings

- IP addresses identify devices logically within an IP network.
- MAC addresses identify network interfaces at the data link layer.
- ARP maps IPv4 addresses to MAC addresses.
- ARP table entries can be viewed using the `arp -a` command.
- The ARP entry in PC0 successfully identified PC1's MAC address.

## Conclusion

This lab demonstrates how MAC addresses and ARP support communication between devices in a local network.

By examining the ARP table, the relationship between IPv4 addresses and MAC addresses can be observed and verified.

## Tools Used

- Cisco Packet Tracer

## Screenshots

Screenshots documenting the practical exercises are available in the `screenshots` folder.

- MAC Address Identification
- ARP Table Verification on PC0
- ARP Table Verification on PC1
