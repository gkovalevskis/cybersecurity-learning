
# Network Troubleshooting Lab

## 1. Objective

The objective of this lab is to understand basic network troubleshooting techniques and learn how to identify common network connectivity problems.

The exercises focus on IP configuration, network connectivity, DNS resolution, network paths, and network diagnostics.

## 2. Environment

- Operating System: Linux
- Command Line Interface: Terminal
- Topic: Network Troubleshooting
- Category: Network Security

Perform all exercises only on your own system or an authorized lab environment.

## 3. Tools and Commands

| Command | Purpose |
|---|---|
| `ip addr` | Display network interface configuration |
| `ip route` | Display routing information |
| `ping` | Test network connectivity |
| `traceroute` | Examine the network path to a destination |
| `nslookup` | Check DNS resolution |
| `ss` | Display network connections and listening ports |

Some tools may not be installed by default on every Linux distribution.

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

**Important:** A failed ping does not always mean that a destination is unavailable. Some networks block ICMP traffic.

### Task 4: Test DNS Resolution

Execute:

```bash
nslookup example.com
```

Identify:

- DNS server used.
- Resolved IP address.
- DNS query response.

**Important:** The `nslookup` command may not be installed by default. If it is unavailable, record this as an environment limitation.

### Task 5: Examine the Network Path

First, check whether traceroute is available:

```bash
command -v traceroute
```

If the utility is available, execute:

```bash
traceroute example.com
```

Review:

- Destination hostname.
- Number of network hops displayed.
- Response times.
- Any hops that do not return a response.

**Important:** Some routers and networks do not respond to traceroute probes. Missing responses do not necessarily indicate a network failure.

### Task 6: Review Network Connections

Execute:

```bash
ss -tuln
```

Observe:

- Listening TCP ports.
- Listening UDP ports.
- Local addresses.
- Port numbers.

**Important:** This command displays listening sockets. It does not identify every active network connection or always show the names of the applications using the ports.

## 5. Common Network Problems

| Problem | Possible Cause |
|---|---|
| No network connectivity | Network interface unavailable |
| Incorrect IP configuration | DHCP or manual configuration issue |
| DNS resolution failure | DNS server configuration problem |
| High latency | Network congestion or connectivity issues |
| Connection refused | Destination service is not accepting connections |
| Missing traceroute responses | Routers may not respond to diagnostic probes |

## 6. Security Findings

Network troubleshooting helps identify configuration problems that may affect system availability and security.

Regular network configuration reviews help administrators detect:

- Unexpected network interfaces.
- Incorrect IP configuration.
- Unexpected routing entries.
- Exposed network services.
- DNS configuration problems.
- Connectivity issues.

Understanding network traffic and listening services is an important part of maintaining a secure infrastructure.

## 7. Lessons Learned

Through this exercise, the following concepts can be understood:

- How to inspect network interface configuration.
- How IP addressing and routing work.
- How to test network connectivity.
- How DNS resolution works.
- How to examine a network path.
- How to identify listening network services.
- Why network monitoring is important for cybersecurity.

## 8. Conclusion

Network troubleshooting is an essential skill in IT support and cybersecurity.

Understanding basic diagnostic commands helps identify connectivity problems, examine network configuration, and support the investigation of potential network security issues.

**End of Lab**

