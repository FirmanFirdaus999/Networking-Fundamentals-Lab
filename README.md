# Networking Fundamentals Lab

**Beginner Networking & Network Security Learning Journey**

This repository documents my hands-on learning journey in computer networking and network security fundamentals using Cisco Packet Tracer, Wireshark, and Windows Command Prompt.

My learning journey starts with basic networking concepts, including IP addressing, MAC addresses, ARP, ICMP, TTL, Traceroute, DNS, and network packet analysis.

## Objectives

- Understand fundamental computer networking concepts.
- Practice network configuration and troubleshooting.
- Analyze network traffic using Wireshark.
- Build a strong foundation for Network Engineering and Network Security.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Cisco Packet Tracer | Network simulation |
| Wireshark | Network packet analysis |
| Npcap | Packet capture support on Windows |
| Windows Command Prompt | Network troubleshooting |

## Learning Progress & Practical Labs

### 01. Basic Network Configuration

**Tool:** Cisco Packet Tracer

Created a simple Local Area Network (LAN) consisting of two PCs connected through one switch.

| Device | IPv4 Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.1.10 | 255.255.255.0 |
| PC1 | 192.168.1.11 | 255.255.255.0 |

**Activities:**
- Connected two PCs to a network switch.
- Configured IPv4 addresses and subnet masks.
- Tested connectivity using the ping command.

**Results:**
- PC0 successfully pinged PC1.
- PC1 successfully pinged PC0.
- Both devices achieved 0% packet loss.

### 02. MAC Address & ARP

**Tools:** Cisco Packet Tracer, Windows Command Prompt

Learned the differences between IP addresses and MAC addresses and how Address Resolution Protocol (ARP) maps IP addresses to MAC addresses within a local network.

**Commands:**

```cmd
ipconfig /all
arp -a
```

**Results:**
- Identified IP and MAC addresses.
- Inspected the ARP table.
- Observed dynamic IP-to-MAC address mappings.

### 03. ICMP & Connectivity Testing

**Tools:** Windows Command Prompt, Wireshark

Practiced network connectivity testing using ICMP Echo Requests and Echo Replies.

**Commands:**

```cmd
ping 192.168.1.11
ping 8.8.8.8 -n 4
```

**Results:**
- Successfully tested connectivity between two PCs.
- Captured ICMP packets using Wireshark.
- Identified source and destination IP addresses.

### 04. TTL & Traceroute

**Tool:** Windows Command Prompt

Learned how Time To Live (TTL) works and how packets travel through routers to reach their destinations.

**Commands:**

```cmd
ping 8.8.8.8 -i 1
ping 8.8.8.8 -i 2
tracert 8.8.8.8
```

**Results:**
- Observed TTL expiration.
- Learned how TTL decreases as packets pass through routers.
- Traced the network route to Google DNS.
- Observed that some routers may not respond to traceroute probes.

### 05. DNS Lookup

**Tool:** Windows Command Prompt

Learned how Domain Name System (DNS) translates domain names into IP addresses.

**Command:**

```cmd
nslookup google.com
```

**Results:**
- Retrieved IPv4 and IPv6 addresses for google.com.
- Identified the DNS resolver address.
- Understood the basic DNS resolution process.

### 06. DNS Packet Analysis

**Tool:** Wireshark

Captured and analyzed DNS queries and responses to understand how DNS communication works at the packet level.

**Display Filter:**

```text
dns
```

**Sample DNS Query:**

```text
Standard query 0xcf8c A accounts.google.com
```

**Sample DNS Response:**

```text
Standard query response 0xcf8c A accounts.google.com A 142.251.175.84
```

**Analysis:**
- Identified DNS Query and DNS Response packets.
- Observed the A record used for IPv4 address resolution.
- Identified the DNS transaction ID.
- Matched the query and response using transaction ID `0xcf8c`.

## Key Learning Outcomes

Through these practical exercises, I have gained foundational knowledge of:

- IPv4 Addressing and Subnet Masks
- MAC Addresses
- ARP
- Local Area Networks (LAN)
- Switch Fundamentals
- ICMP and Ping
- TTL and Traceroute
- DNS Resolution
- Wireshark Packet Analysis
- Basic Network Troubleshooting

## Future Learning Roadmap

The following topics are planned for future practical exercises:

- OSI Model and TCP/IP Model
- IPv4 and IPv6
- DNS A and AAAA Records
- DHCP
- Subnetting
- TCP and UDP
- VLAN Configuration
- Routing Fundamentals
- Firewall Fundamentals
- Network Security and Traffic Analysis

## Repository Structure

```text
networking-fundamentals-lab/
│
├── README.md
│
├── 01-basic-network-configuration/
├── 02-mac-address-and-arp/
├── 03-icmp-and-ping/
├── 04-ttl-and-traceroute/
├── 05-dns-lookup/
└── 06-dns-packet-analysis/
```

## Disclaimer

This repository represents my personal learning journey and beginner-level networking exercises. All activities are conducted in simulated environments or on networks I am authorized to use for educational purposes.

**Status:** In Progress — Continuously Learning and Improving.
