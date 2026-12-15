# 04 - TTL and Traceroute

## Overview

This project explores the concept of Time To Live (TTL) and how traceroute is used to identify the network path taken by packets toward a destination.

Practical experiments were performed using Windows Command Prompt and Wireshark to understand TTL expiration, ICMP Time Exceeded messages, and network hop analysis.

## Objectives

- Understand the function of TTL in IPv4 packets.
- Understand how routers decrement TTL when forwarding packets.
- Understand how traceroute identifies intermediate network devices.
- Observe ICMP Time Exceeded messages.
- Analyze network hops and response timeouts.
- Inspect ICMP packets and IPv4 headers using Wireshark.

## Tools

- Windows 11
- Windows Command Prompt (CMD)
- `ping`
- `tracert`
- Wireshark

## Practical Exercises

### 1. Normal Ping Test

Command:

```cmd
ping 8.8.8.8 -n 4
```

Result:

```text
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)

Minimum = 26ms, Maximum = 60ms, Average = 46ms
```

Observation:

All four ICMP Echo Requests received responses from Google's public DNS server.

The received TTL value was 115.

The TTL displayed in the ping response represents the remaining TTL in the received Echo Reply packet, not the number of routers traversed.

### 2. TTL Experiment - TTL 1

Command:

```cmd
ping 8.8.8.8 -i 1
```

Result:

```text
Reply from 172.20.10.1: TTL expired in transit.
```

Observation:

The packet was sent with an initial TTL of 1.

When the packet reached the first gateway, its TTL expired. The gateway discarded the packet and returned an ICMP Time Exceeded message.

### 3. TTL Experiment - TTL 2

Command:

```cmd
ping 8.8.8.8 -i 2
```

Result:

```text
Request timed out.
```

Observation:

No response was received for the four probes.

A timeout does not necessarily mean that the next router is offline. The router may not send an ICMP Time Exceeded response, or the response may not reach the source device.

### 4. Traceroute

Command:

```cmd
tracert -d 8.8.8.8
```

Observed network path:

| Hop | IP Address | Observation |
|---|---|---|
| 1 | 172.20.10.1 | Gateway |
| 2 | * * * | Request timed out |
| 3 | 10.6.0.113 | Partial responses |
| 4 | 114.0.212.33 | Responded |
| 5 | 114.0.212.49 | Responded |
| 6 | 114.0.124.187 | Responded |
| 7 | 114.0.78.196 | Partial responses |
| 8 | 74.125.48.68 | Responded |
| 9 | 192.178.109.205 | Responded |
| 10 | 142.251.52.49 | Responded |
| 11 | 8.8.8.8 | Destination reached |

Observation:

- The destination was reached after 11 hops.
- Hop 2 did not return a response.
- Some hops had partial timeouts.
- The destination Google DNS server (8.8.8.8) was successfully reached.

A timeout at an intermediate hop does not necessarily indicate a network failure.

### 5. Wireshark ICMP Packet Analysis

Display filter:

```wireshark
icmp
```

Wireshark was used to capture and inspect ICMP packets generated during the traceroute experiment.

The capture showed two important types of ICMP messages:

| ICMP Type | Code | Meaning |
|---|---|---|
| 8 | 0 | Echo Request |
| 11 | 0 | Time Exceeded |

#### ICMP Time Exceeded - Frame 478

Observed packet:

| Field | Value |
|---|---|
| Source | 172.20.10.1 |
| Destination | 172.20.10.2 |
| ICMP Type | 11 |
| ICMP Code | 0 |
| Meaning | Time-to-live exceeded in transit |

This confirms that the gateway returned an ICMP Time Exceeded message.

#### Original Packet Information

The ICMP error message contained information from the original IPv4 packet that caused the error.

Observed original IPv4 header:

| Field | Value |
|---|---|
| Source Address | 172.20.10.2 |
| Destination Address | 8.8.8.8 |
| TTL | 1 |
| Protocol | ICMP (1) |
| IP Identification | 5479 |

This information identifies the original Echo Request that triggered the TTL expiration.

#### Outer IPv4 Header

The outer IPv4 header of Frame 478 contained:

| Field | Value |
|---|---|
| Source Address | 172.20.10.1 |
| Destination Address | 172.20.10.2 |
| TTL | 64 |
| Protocol | ICMP (1) |

The TTL value of 64 belongs to the gateway's ICMP error response, while the TTL value of 1 belongs to the original packet information embedded inside that response.

These are two different IPv4 headers.

## Key Findings

- TTL limits how many router hops an IPv4 packet can traverse.
- Routers decrement TTL when forwarding IPv4 packets.
- When TTL reaches zero, the router discards the packet and may send an ICMP Type 11 Code 0 message.
- The `ping -i` command can be used to test different TTL values.
- The `tracert` command identifies network hops by progressively increasing TTL.
- A timeout at an intermediate hop does not necessarily mean the router is offline.
- Wireshark can identify ICMP Echo Requests and Time Exceeded messages.
- ICMP Time Exceeded messages contain information from the original packet that triggered the error.
- The outer IPv4 header and the original IPv4 header have different TTL values and purposes.

## Conclusion

This project demonstrates how TTL and traceroute help explain packet forwarding and network paths.

By combining Command Prompt experiments with Wireshark packet analysis, I learned how routers handle TTL expiration, how ICMP Time Exceeded messages are generated, and how to inspect IPv4 headers.

These concepts provide a foundation for network troubleshooting and network security analysis.

## Evidence

Practical screenshots are stored in the `screenshots/` directory:

- Normal ping test
- Ping with TTL 1
- Ping with TTL 2
- Traceroute results
- Wireshark ICMP packet capture
- ICMP Time Exceeded analysis
- IPv4 header analysis
