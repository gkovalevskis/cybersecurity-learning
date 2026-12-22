
# Networking Terms

## Overview

This document explains essential networking terminology used in computer networks, network administration, and cybersecurity.

Understanding networking concepts is important for analyzing network traffic, troubleshooting connectivity issues, identifying security weaknesses, and protecting network infrastructure.

## Network Fundamentals

| Term | Definition |
|---|---|
| Computer Network | A group of interconnected devices that communicate and share resources. |
| Network | An infrastructure that enables communication between connected devices. |
| LAN | Local Area Network. A network covering a limited geographical area, such as an office or building. |
| WAN | Wide Area Network. A network connecting devices or smaller networks across large geographical areas. |
| WLAN | Wireless Local Area Network. A local network that uses wireless communication. |
| PAN | Personal Area Network. A small network connecting personal devices. |
| Internet | A global network of interconnected computer networks. |
| Intranet | A private network accessible to authorized members of an organization. |
| Network Topology | The physical or logical arrangement of devices and connections in a network. |
| Bandwidth | The maximum data transfer capacity of a network connection. |
| Latency | The time required for data to travel from one point to another. |
| Throughput | The actual amount of data successfully transferred over a network during a given period. |
| Packet | A formatted unit of data transmitted across a network. |
| Node | Any device or connection point participating in a network. |
| Network Interface Card (NIC) | Hardware that allows a device to connect to a network. |

## IP Addressing and Network Identification

| Term | Definition |
|---|---|
| IP Address | A numerical address used to identify a device on an IP network. |
| IPv4 | Internet Protocol version 4, using 32-bit addresses. |
| IPv6 | Internet Protocol version 6, using 128-bit addresses. |
| MAC Address | A hardware-level address associated with a network interface. |
| Subnet | A logically divided portion of an IP network. |
| Subnet Mask | A value used to identify the network and host portions of an IPv4 address. |
| Default Gateway | A device that forwards traffic from a local network to other networks. |
| Public IP Address | An IP address that is publicly routable on the internet. |
| Private IP Address | An IP address reserved for use within private networks. |
| DHCP | Dynamic Host Configuration Protocol. Automatically assigns IP configuration to network devices. |
| DNS | Domain Name System. Translates domain names into IP addresses and other records. |
| FQDN | Fully Qualified Domain Name. The complete domain name identifying a specific host. |
| NAT | Network Address Translation. Translates IP addresses between network addressing domains. |
| CIDR | Classless Inter-Domain Routing. A method of representing IP networks using prefix lengths. |

## Network Protocols

| Term | Definition |
|---|---|
| Protocol | A set of rules governing communication between devices. |
| TCP | Transmission Control Protocol. Provides reliable, connection-oriented data transmission. |
| UDP | User Datagram Protocol. Provides connectionless data transmission without guaranteed delivery. |
| HTTP | Hypertext Transfer Protocol. A protocol used to transfer web resources. |
| HTTPS | HTTP Secure. HTTP communication protected using TLS. |
| FTP | File Transfer Protocol. A protocol designed for transferring files. |
| SFTP | SSH File Transfer Protocol. A secure file transfer protocol operating over SSH. |
| SSH | Secure Shell. A protocol for secure remote access and system administration. |
| TLS | Transport Layer Security. A protocol that provides encryption and authentication for network communication. |
| ICMP | Internet Control Message Protocol. Used for network diagnostic and error-reporting messages. |
| ARP | Address Resolution Protocol. Maps IPv4 addresses to MAC addresses on a local network. |
| SMTP | Simple Mail Transfer Protocol. Used for sending email messages. |
| POP3 | Post Office Protocol version 3. Used to retrieve email from a mail server. |
| IMAP | Internet Message Access Protocol. Used to access and manage email stored on a mail server. |
| SNMP | Simple Network Management Protocol. Used to monitor and manage network devices. |
| NTP | Network Time Protocol. Used to synchronize system clocks over a network. |

## Network Infrastructure

| Term | Definition |
|---|---|
| Router | A device that forwards data packets between different networks. |
| Switch | A device that connects devices within a local network and forwards Ethernet frames. |
| Hub | A basic network device that repeats incoming signals to connected ports. |
| Firewall | A security system that monitors and controls network traffic according to defined rules. |
| Access Point (AP) | A device that provides wireless connectivity to a network. |
| Modem | A device that converts signals to enable communication over a particular transmission medium. |
| Proxy Server | A server that acts as an intermediary between a client and another server. |
| VPN | Virtual Private Network. Creates a protected network connection over an existing network. |
| Load Balancer | A system that distributes network traffic across multiple servers or resources. |
| VLAN | Virtual Local Area Network. A logical segmentation of a network. |
| IDS | Intrusion Detection System. Monitors activity to identify potential security threats. |
| IPS | Intrusion Prevention System. Detects and can automatically block suspicious network activity. |

## Network Security

| Term | Definition |
|---|---|
| Network Security | Measures used to protect network infrastructure, devices, and data. |
| Packet Filtering | Examining network packets against predefined filtering rules. |
| Port | A logical communication endpoint used by network protocols and applications. |
| Port Scanning | The process of checking which network ports are open or responding on a system. |
| Open Port | A port accepting connections or communication requests. |
| Closed Port | A port that is not accepting connections. |
| Network Segmentation | Dividing a network into smaller sections to improve security and management. |
| Zero Trust | A security approach that requires verification rather than automatically trusting users or devices. |
| Encryption | The process of converting readable data into an encoded form to protect its confidentiality. |
| Network Traffic | Data moving across a network. |
| Packet Capture | Recording network packets for analysis and troubleshooting. |
| Deep Packet Inspection (DPI) | Analyzing packet contents beyond basic header information. |
| DDoS | Distributed Denial of Service. An attack that attempts to disrupt a service using traffic from multiple sources. |

## Common Port Numbers

| Port | Protocol / Service | Description |
|---|---|---|
| 20 | FTP | FTP data transfer in active mode. |
| 21 | FTP | FTP control connection. |
| 22 | SSH | Secure remote access. |
| 23 | Telnet | Unencrypted remote terminal access. |
| 25 | SMTP | Email transmission. |
| 53 | DNS | Domain name resolution. |
| 67/68 | DHCP | Dynamic IP configuration. |
| 80 | HTTP | Web communication. |
| 110 | POP3 | Email retrieval. |
| 123 | NTP | Time synchronization. |
| 143 | IMAP | Email access. |
| 161 | SNMP | Network management. |
| 443 | HTTPS | Secure web communication. |
| 445 | SMB | Windows file and printer sharing. |
| 3389 | RDP | Remote Desktop Protocol. |

## Common Abbreviations

| Abbreviation | Full Term |
|---|---|
| LAN | Local Area Network |
| WAN | Wide Area Network |
| WLAN | Wireless Local Area Network |
| IP | Internet Protocol |
| MAC | Media Access Control |
| TCP | Transmission Control Protocol |
| UDP | User Datagram Protocol |
| DNS | Domain Name System |
| DHCP | Dynamic Host Configuration Protocol |
| NAT | Network Address Translation |
| VPN | Virtual Private Network |
| VLAN | Virtual Local Area Network |
| IDS | Intrusion Detection System |
| IPS | Intrusion Prevention System |
| NIC | Network Interface Card |
| MTU | Maximum Transmission Unit |

## Key Takeaways

- Networks allow devices to communicate and exchange information.
- IP and MAC addresses serve different purposes in network communication.
- Protocols define how devices exchange data.
- Routers and switches perform different network functions.
- Firewalls and network segmentation help protect network infrastructure.
- Understanding common ports and protocols is essential for network security analysis.

## Further Reading

- [Cisco Networking Basics](https://www.cisco.com/)
- [Cloudflare Learning Center](https://www.cloudflare.com/learning/)
- [IANA Service Name and Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
- [RFC Editor](https://www.rfc-editor.org/)
