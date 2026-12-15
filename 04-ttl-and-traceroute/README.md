# 04 - TTL and Traceroute

## Overview
This project explores the concept of Time To Live (TTL) and how traceroute is used to identify the network path taken by packets toward a destination.

## Objectives
- Understand the function of TTL in IP packets.
- Understand how traceroute identifies intermediate network devices.
- Observe ICMP Time Exceeded messages.
- Analyze network hops and response timeouts.

## Tools
- Windows Command Prompt (CMD)
- `tracert`
- `ping`
- Wireshark (for packet analysis, if applicable)

## Practical Exercises

### 1. Traceroute
Command:
```cmd
tracert 8.8.8.8
```

This command was used to observe the network path from the local computer to Google's public DNS server.

The output displayed multiple network hops. Some intermediate hops did not respond within the timeout period.

### 2. TTL Experiment
Command:
```cmd
ping 8.8.8.8 -i 1
```

Result:
```text
Reply from 172.20.10.1: TTL expired in transit.
```

This demonstrates that the packet's TTL reached zero before arriving at its destination. An intermediate router returned an ICMP Time Exceeded message.

### 3. Understanding TTL
TTL (Time To Live) is a field in the IP header that limits how many router hops a packet can traverse.

Each router that forwards the packet decreases its TTL value. When the TTL reaches zero, the packet is discarded and an ICMP Time Exceeded message may be returned.

## Key Findings
- Traceroute reveals intermediate hops between the source and destination.
- TTL helps prevent packets from circulating indefinitely.
- ICMP Time Exceeded messages indicate that a packet's TTL expired.
- A timeout at an intermediate hop does not necessarily mean the router is offline; it may simply not respond to traceroute probes.

## Conclusion
This exercise demonstrates how TTL and traceroute help understand packet forwarding and network paths. These concepts are useful for network troubleshooting and network security analysis.

## Evidence
Screenshots of the practical exercises are included in this project directory.
