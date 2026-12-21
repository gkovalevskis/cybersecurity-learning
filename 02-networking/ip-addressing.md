
# IP Addressing and Subnetting

This document introduces IP addressing and the basic concepts of subnetting.

## 1. What Is an IP Address?

An IP address is a numerical identifier assigned to a device on an IP network.

## 2. IPv4 Address Structure

An IPv4 address consists of 32 bits, represented as four decimal numbers separated by dots.

Example:

`192.168.1.10`

Each number ranges from 0 to 255.

## 3. Subnet Mask

A subnet mask identifies which part of an IPv4 address represents the network and which part identifies the host.

Example:

`255.255.255.0`

## 4. CIDR Notation

CIDR (Classless Inter-Domain Routing) represents network prefixes.

Example:

`192.168.1.0/24`

The `/24` indicates that the first 24 bits represent the network prefix.

## 5. Basic Network Commands

| Command | Description |
|---|---|
| `ip addr` | Displays network interface addresses |
| `ip route` | Displays routing information |
| `ping` | Tests network connectivity |
| `traceroute` | Shows the route to a destination |
| `nslookup` | Queries DNS information |

## 6. Key Takeaways

IP addressing and subnetting are essential concepts for understanding network structure, communication and network security.
