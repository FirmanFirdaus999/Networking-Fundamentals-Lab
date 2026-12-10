# Project Overview

This project focuses on understanding the Internet Control Message Protocol (ICMP) and using the ping command to test network connectivity.

The practical exercises demonstrate how devices send and receive ICMP messages and how these packets can be captured and analyzed using Wireshark.

## Learning Objectives

- Understand the purpose of ICMP.
- Understand ICMP Echo Request and Echo Reply.
- Use the ping command to test network connectivity.
- Identify ICMP packets using Wireshark.
- Analyze source IP, destination IP, and TTL information.

## Tools Used

- Cisco Packet Tracer
- Windows Command Prompt
- Wireshark

## Practical Exercises

### 1. Network Connectivity Test

Used the following command to test connectivity:

```cmd
ping 8.8.8.8
```

The ping command sends ICMP Echo Request messages and waits for ICMP Echo Reply messages.

### 2. ICMP Packet Capture

Used Wireshark to capture network traffic and applied the following display filter:

```text
icmp
```

This filter displays ICMP packets captured by Wireshark.

### 3. ICMP Packet Analysis

Identified the following packet types:

- **Echo Request:** A message sent to test whether a destination can be reached.
- **Echo Reply:** A response sent by the destination to indicate that it received the request.

Also observed packet information such as:

- Source IP Address
- Destination IP Address
- Protocol
- TTL (Time to Live)

## Key Findings

- The ping command uses ICMP to test network connectivity.
- ICMP Echo Request and Echo Reply are used in the ping process.
- Wireshark can capture and display ICMP packets.
- Packet analysis helps understand how network communication works.

## Conclusion

This project provided practical experience in testing network connectivity using ICMP and analyzing ICMP packets with Wireshark.

## Screenshots

1. `01-ping-connectivity-test.png`
2. `02-icmp-echo-request.png`
3. `03-icmp-echo-reply.png`
