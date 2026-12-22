
# Network Troubleshooting Lab

## 1. Objective

The objective of this lab is to understand basic network troubleshooting techniques and learn how to identify common network connectivity problems.

The exercise focuses on IP configuration, network connectivity, DNS resolution, and network diagnostics.

## 2. Environment

- Operating System: Linux
- Command Line Interface: Terminal
- Topic: Network Troubleshooting
- Category: Network Security

## 3. Tools and Commands

| Command | Purpose |
|---|---|
| `ip addr` | Display network interface configuration |
| `ip route` | Display routing information |
| `ping` | Test network connectivity |
| `traceroute` | Examine the network path to a destination |
| `nslookup` | Check DNS resolution |
| `ss` | Display network connections and listening ports |

## 4. Tasks

### Task 1: Examine Network Configuration

Execute:

```bash
ip addr
```

Identify:

- Available network interfaces.
- Assigned IP addresses.
- Interface status.

### Task 2: Review Routing Information

Execute:

```bash
ip route
```

Identify:

- Default gateway.
- Available network routes.
- Network destinations.

### Task 3: Test Network Connectivity

Execute:

```bash
ping -c 4 1.1.1.1
```

Review:

- Number of transmitted packets.
- Number of received packets.
- Packet loss.
- Response time.

### Task 4: Test DNS Resolution

Execute:

```bash
nslookup example.com
```

Identify:

- DNS server used.
- Resolved IP address.
- DNS query response.

### Task 5: Review Network Connections

Execute:

```bash
ss -tuln
```

Observe:

- Listening TCP ports.
- Listening UDP ports.
- Services waiting for incoming connections.

## 5. Common Network Problems

| Problem | Possible Cause |
|---|---|
| No network connectivity | Network interface unavailable |
| Incorrect IP configuration | DHCP or manual configuration issue |
| DNS resolution failure | DNS server configuration problem |
| High latency | Network congestion or connectivity issues |
| Connection refused | Destination service is not accepting connections |

## 6. Security Findings

Network troubleshooting helps identify configuration problems that may affect system availability and security.

Regular network configuration reviews help administrators detect unexpected interfaces, exposed services, and connectivity issues.

Understanding network traffic and listening services is an important part of maintaining a secure infrastructure.

## 7. Lessons Learned

Through this exercise, the following concepts can be understood:

- How to inspect network interface configuration.
- How IP addressing and routing work.
- How to test network connectivity.
- How DNS resolution works.
- How to identify listening network services.
- Why network monitoring is important for cybersecurity.

## 8. Conclusion

Network troubleshooting is an essential skill in IT support and cybersecurity.

Understanding basic diagnostic commands helps identify connectivity problems and supports the investigation of potential network security issues.
