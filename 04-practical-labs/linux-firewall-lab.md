# Linux Firewall Lab

## 1. Lab Overview

This practical lab introduces Linux firewall concepts and basic network access control using UFW (Uncomplicated Firewall).

A firewall is a security mechanism that monitors and controls incoming and outgoing network traffic according to predefined rules.

The exercises focus on understanding firewall functionality, inspecting firewall status, reviewing rules, and evaluating basic network security configurations.

## 2. Learning Objectives

After completing this lab, you should be able to:

- Explain the purpose of a firewall.
- Understand basic firewall operation.
- Identify the main features of UFW.
- Inspect firewall status and configuration.
- Understand firewall rules.
- Distinguish between TCP and UDP traffic.
- Identify the purpose of network ports.
- Review firewall logging information.
- Recognize common firewall configuration risks.

## 3. Lab Environment

**Requirements:**

- Linux virtual machine.
- Terminal access.
- UFW firewall utility.
- Basic understanding of IP addresses and network ports.

**Recommended environment:**

- Ubuntu Linux
- Debian Linux
- Kali Linux

Perform all exercises in your own virtual machine or an authorized lab environment.

**Important:** Do not change firewall settings on a production system or a remotely accessed machine without authorization and a recovery plan. Incorrect firewall rules can interrupt network connectivity.

## 4. Exercise 1 – Understand Firewall Fundamentals

### Objective

Understand the purpose and basic functionality of a firewall.

### Background

A firewall controls network traffic based on security rules.

Common firewall functions include:

- Filtering incoming traffic.
- Filtering outgoing traffic.
- Controlling access to network ports.
- Restricting unauthorized connections.
- Recording selected network events.

Firewalls can operate at different levels of network communication.

### Important Terms

| Term | Description |
|---|---|
| Firewall | A system that controls network traffic |
| Inbound traffic | Network traffic entering a system |
| Outbound traffic | Network traffic leaving a system |
| Port | A logical communication endpoint |
| Rule | A condition controlling network traffic |
| Allow | Permits matching traffic |
| Deny | Rejects matching traffic |
| Logging | Recording selected network events |

### Tasks

1. Explain the purpose of a firewall.
2. Describe the difference between inbound and outbound traffic.
3. Explain what a firewall rule does.
4. Identify why network access should be controlled.
5. Explain how firewalls contribute to cybersecurity.

### Expected Result

You should understand basic firewall concepts and their role in protecting Linux systems.

## 5. Exercise 2 – Identify UFW

### Objective

Identify the UFW utility and check whether it is available.

### Background

UFW stands for Uncomplicated Firewall.

It provides a simplified interface for managing firewall rules on Linux systems.

### Commands

Check the UFW version:

```bash
ufw version
```

Locate the UFW executable:

```bash
which ufw
```

Display available UFW commands:

```bash
ufw --help
```

Check the UFW service status:

```bash
systemctl status ufw
```

### Tasks

1. Check whether UFW is installed.
2. Identify the installed UFW version.
3. Locate the UFW executable.
4. Review the available UFW commands.
5. Explain why simplified firewall management tools are useful.

### Expected Result

You should be able to identify UFW and understand its basic purpose.

## 6. Exercise 3 – Inspect Firewall Status

### Objective

Inspect the current firewall status without changing its configuration.

### Commands

Display the firewall status:

```bash
sudo ufw status
```

Display detailed firewall information:

```bash
sudo ufw status verbose
```

Display numbered firewall rules:

```bash
sudo ufw status numbered
```

### Tasks

1. Determine whether UFW is active or inactive.
2. Identify the default incoming traffic policy.
3. Identify the default outgoing traffic policy.
4. Review the existing firewall rules.
5. Explain why inspecting the current configuration should happen before making changes.

### Expected Result

You should understand how to inspect the firewall configuration and identify its current status.

## 7. Exercise 4 – Understand Firewall Rules

### Objective

Understand how firewall rules control network traffic.

### Common UFW Rule Examples

Allow a specific service:

```bash
sudo ufw allow 22/tcp
```

Allow HTTP traffic:

```bash
sudo ufw allow 80/tcp
```

Allow HTTPS traffic:

```bash
sudo ufw allow 443/tcp
```

Display configured rules:

```bash
sudo ufw status numbered
```

### Understanding the Rules

| Example | Meaning |
|---|---|
| 22/tcp | TCP traffic using port 22 |
| 80/tcp | TCP traffic using port 80 |
| 443/tcp | TCP traffic using port 443 |
| allow | Permits matching traffic |
| deny | Rejects matching traffic |

These examples demonstrate firewall rule syntax. Do not apply rules unless you understand their effect and have authorization.

### Tasks

1. Explain what a firewall rule controls.
2. Identify the purpose of TCP port 22.
3. Identify the purpose of TCP port 80.
4. Identify the purpose of TCP port 443.
5. Explain why allowing unnecessary ports can increase security risks.

### Expected Result

You should understand how UFW rules control access to network services.

## 8. Exercise 5 – Understand Default Firewall Policies

### Objective

Understand how default firewall policies influence network access.

### Background

UFW supports default policies for incoming and outgoing traffic.

Common policy options include:

- Allow: permits matching traffic.
- Deny: blocks matching traffic.
- Reject: blocks matching traffic and sends a rejection response.

A common firewall security approach is to restrict unsolicited incoming connections while allowing necessary outgoing communication.

### Commands

Display the current default policies:

```bash
sudo ufw status verbose
```

Display the available default policy options:

```bash
sudo ufw help
```

### Tasks

1. Explain the purpose of a default incoming policy.
2. Explain the purpose of a default outgoing policy.
3. Describe the difference between deny and reject.
4. Explain why default policies are important.
5. Identify potential problems caused by overly permissive firewall policies.

### Expected Result

You should understand how default firewall policies influence network security.

## 9. Exercise 6 – Review Firewall Logging

### Objective

Understand how firewall logs support security monitoring.

### Commands

Display the firewall logging configuration:

```bash
sudo ufw status verbose
```

Review the UFW logging configuration:

```bash
sudo grep -i logging /etc/ufw/ufw.conf
```

Review system firewall-related log entries:

```bash
sudo journalctl -k | grep -i ufw
```

Review available UFW log entries where the system uses the traditional logging location:

```bash
sudo grep -i ufw /var/log/ufw.log
```

### Tasks

1. Identify whether firewall logging is enabled.
2. Review available firewall-related log entries.
3. Identify timestamps in the available records.
4. Explain why firewall logging is important.
5. Describe how firewall logs can support incident investigation.

### Expected Result

You should understand how firewall logs provide information about network traffic and potential security events.

## 10. Exercise 7 – TCP and UDP Traffic

### Objective

Understand the differences between TCP and UDP in firewall management.

### Background

TCP and UDP are transport-layer protocols.

**TCP (Transmission Control Protocol):**

- Connection-oriented communication.
- Provides reliable data delivery.
- Uses acknowledgements and retransmissions.

**UDP (User Datagram Protocol):**

- Connectionless communication.
- Does not provide the same delivery guarantees as TCP.
- Commonly used for DNS queries and real-time communication.

### Commands

Display listening TCP ports:

```bash
ss -tln
```

Display listening UDP ports:

```bash
ss -uln
```

Display both TCP and UDP listening ports:

```bash
ss -tuln
```

### Tasks

1. Identify listening TCP ports.
2. Identify listening UDP ports.
3. Explain the difference between TCP and UDP.
4. Identify why different services use different transport protocols.
5. Explain why firewall rules should consider both protocol and port.

### Expected Result

You should understand the differences between TCP and UDP and how they relate to firewall configuration.

## 11. Exercise 8 – Basic Firewall Security Assessment

### Objective

Perform a basic review of firewall configuration and network access control.

### Security Checklist

- [ ] Check whether UFW is installed.
- [ ] Identify the UFW version.
- [ ] Check whether the firewall is active.
- [ ] Review default incoming traffic policy.
- [ ] Review default outgoing traffic policy.
- [ ] Inspect existing firewall rules.
- [ ] Identify allowed network ports.
- [ ] Review firewall logging configuration.
- [ ] Inspect available firewall log entries.
- [ ] Identify potentially unnecessary network access.

### Security Assessment Questions

1. Why is a firewall important for Linux system security?
2. What is the difference between inbound and outbound traffic?
3. Why should unnecessary network ports be restricted?
4. What is the purpose of default firewall policies?
5. What is the difference between TCP and UDP?
6. Why should firewall logs be monitored?
7. How can an incorrectly configured firewall affect system security?
8. Why should firewall changes be tested before deployment?

## 12. Lab Summary

In this lab, you explored Linux firewall fundamentals using UFW.

You learned how to:

- Understand firewall operation.
- Identify the UFW utility.
- Inspect firewall status.
- Understand firewall rules.
- Review default firewall policies.
- Inspect firewall logging.
- Identify TCP and UDP listening ports.
- Perform a basic firewall security assessment.

Firewall management is an important part of Linux system administration and network security.

## 13. Important Notes

- Perform exercises only on authorized systems.
- Inspect existing firewall rules before making changes.
- Avoid modifying production firewall configurations without authorization.
- Ensure remote administration access is protected before changing firewall rules.
- Do not expose unnecessary network services.
- Review firewall logs regularly.
- Document firewall configuration changes.

**End of Lab**
