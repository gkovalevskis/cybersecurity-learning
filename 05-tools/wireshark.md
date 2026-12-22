# Wireshark

## 1. Overview

Wireshark is a network protocol analyzer used to capture and examine network traffic.

It helps network administrators and cybersecurity professionals understand how devices communicate and identify potential network problems.

Wireshark is widely used for network troubleshooting, monitoring, and security analysis.

## 2. Main Purpose

Wireshark can be used to:

- Capture network traffic.
- Analyze network communication.
- Identify network protocols.
- Investigate connectivity problems.
- Examine communication between devices.
- Support cybersecurity investigations.

## 3. Key Features

| Feature | Description |
|---|---|
| Packet Capture | Collects network packets for analysis |
| Protocol Analysis | Identifies protocols used in communication |
| Display Filters | Filters captured traffic based on specific conditions |
| Packet Details | Provides detailed information about individual packets |
| Statistics | Shows information about network traffic patterns |
| Export | Allows selected packet data to be saved for further analysis |

## 4. Common Protocols

Wireshark can identify and analyze many network protocols.

| Protocol | Purpose |
|---|---|
| TCP | Provides reliable data transmission |
| UDP | Provides connectionless data transmission |
| DNS | Translates domain names into IP addresses |
| HTTP | Transfers web content |
| HTTPS | Provides encrypted web communication |
| DHCP | Automatically assigns IP configuration |
| ICMP | Supports network diagnostics |

## 5. Basic Display Filters

Wireshark provides display filters that help users focus on specific types of network traffic.

| Filter | Purpose |
|---|---|
| `dns` | Displays DNS traffic |
| `http` | Displays HTTP traffic |
| `tcp` | Displays TCP traffic |
| `udp` | Displays UDP traffic |
| `icmp` | Displays ICMP traffic |
| `ip.addr == 192.168.1.1` | Displays traffic involving a specific IP address |
| `tcp.port == 443` | Displays TCP traffic using port 443 |

Display filters do not delete captured packets. They only change which packets are currently displayed.

## 6. Practical Use

A basic Wireshark analysis can include the following steps:

1. Open Wireshark.
2. Select an authorized network interface.
3. Start a packet capture.
4. Generate ordinary network activity, such as opening a website.
5. Stop the capture.
6. Apply display filters.
7. Examine packet details.
8. Identify the protocols involved in communication.

Only capture network traffic on devices and networks where you have permission to do so.

## 7. Network Traffic Analysis

When examining captured traffic, it is useful to review:

- Source IP address.
- Destination IP address.
- Source and destination ports.
- Protocol type.
- Packet length.
- Communication sequence.
- Error messages and unusual patterns.

Network traffic should be interpreted in context. An unusual packet or connection does not automatically indicate a security incident.

## 8. Cybersecurity Applications

Wireshark can support defensive cybersecurity activities, including:

- Investigating suspicious network activity.
- Identifying unexpected communication.
- Troubleshooting network connectivity.
- Understanding network protocols.
- Reviewing traffic during an authorized security investigation.
- Supporting incident response activities.

Encrypted traffic generally protects the contents of communications, although some connection metadata may still be visible.

## 9. Advantages and Limitations

### Advantages

- Free and open-source software.
- Supports many network protocols.
- Provides detailed packet information.
- Useful for troubleshooting and security analysis.
- Offers flexible display filters.

### Limitations

- Requires basic networking knowledge.
- Large captures can be difficult to analyze.
- Encrypted communication limits visibility into content.
- Packet captures may contain sensitive information.
- It does not automatically determine whether traffic is malicious.

## 10. Conclusion

Wireshark is an important tool for network troubleshooting and defensive cybersecurity.

It allows professionals to examine network traffic, understand communication between devices, and investigate potential network issues.

Learning to use Wireshark helps develop practical network analysis skills.
