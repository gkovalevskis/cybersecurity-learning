# UFW – Uncomplicated Firewall

## 1. Introduction

UFW (Uncomplicated Firewall) is a firewall management tool for Linux systems. It provides a simple interface for configuring firewall rules using the underlying Linux firewall framework.

UFW helps administrators control incoming and outgoing network traffic and protect systems from unauthorized network access.

### Main purposes of UFW

- Control incoming network connections.
- Control outgoing network connections.
- Allow or deny traffic on specific ports.
- Restrict access to network services.
- Improve Linux system security.

## 2. How a Firewall Works

A firewall monitors and controls network traffic according to predefined security rules.

Firewall rules determine which network connections are allowed and which are blocked.

### Common firewall actions

| Action | Description |
|---|---|
| Allow | Permits network traffic |
| Deny | Blocks network traffic |
| Reject | Blocks traffic and sends a response |
| Status | Displays firewall status |

## 3. Checking UFW Status

The following command displays the current firewall status:

```bash
sudo ufw status
```

To display detailed information:

```bash
sudo ufw status verbose
```

To display firewall rules with their numbers:

```bash
sudo ufw status numbered
```

## 4. Enabling and Disabling UFW

Enable the firewall:

```bash
sudo ufw enable
```

Disable the firewall:

```bash
sudo ufw disable
```

Reload firewall rules:

```bash
sudo ufw reload
```

**Important:** Before enabling UFW on a remote Linux server, administrators should verify that the required remote administration connections are permitted. Incorrect firewall rules can interrupt access to the system.

## 5. Managing Firewall Rules

UFW allows administrators to define which network services are accessible.

### Allowing a service

```bash
sudo ufw allow ssh
```

### Allowing a specific port

```bash
sudo ufw allow 80
```

### Allowing a port with a specific protocol

```bash
sudo ufw allow 443/tcp
```

### Denying a specific port

```bash
sudo ufw deny 23
```

### Removing a firewall rule

```bash
sudo ufw delete allow 80
```

## 6. Default Firewall Policies

Administrators can define default policies for incoming and outgoing traffic.

Block incoming connections by default:

```bash
sudo ufw default deny incoming
```

Allow outgoing connections by default:

```bash
sudo ufw default allow outgoing
```

These settings provide a common starting point for a basic Linux firewall configuration.

## 7. Application Profiles

UFW can use application profiles to simplify firewall configuration.

List available application profiles:

```bash
sudo ufw app list
```

Display information about a specific profile:

```bash
sudo ufw app info OpenSSH
```

Allow an application profile:

```bash
sudo ufw allow OpenSSH
```

Application profiles help administrators manage firewall rules for commonly used services.

## 8. Logging and Monitoring

UFW supports firewall logging, which can help administrators investigate network activity.

Enable logging:

```bash
sudo ufw logging on
```

Disable logging:

```bash
sudo ufw logging off
```

Firewall logs can help identify blocked connections and unusual network activity.

## 9. Security Best Practices

When using UFW, administrators should follow these practices:

- Allow only the network services that are necessary.
- Block unnecessary incoming connections.
- Review firewall rules regularly.
- Keep firewall configurations up to date.
- Enable logging when appropriate.
- Verify firewall status after configuration changes.
- Document important firewall rules.
- Test changes in a controlled environment.

## 10. Practical Example

A basic Linux firewall configuration may include the following steps:

1. Check the current firewall status.
2. Allow the required remote administration service.
3. Set the default incoming policy to deny.
4. Set the default outgoing policy to allow.
5. Enable UFW.
6. Verify the firewall configuration.

Example commands:

```bash
sudo ufw status
sudo ufw allow OpenSSH
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
```

This example demonstrates how UFW can be used to establish a basic firewall policy.

## 11. Key Takeaways

- UFW is a user-friendly Linux firewall management tool.
- Firewall rules control incoming and outgoing network traffic.
- Administrators can allow or deny connections based on ports and services.
- Default firewall policies help establish basic security controls.
- Regular monitoring and rule reviews improve system security.

## 12. Additional Resources

- [Ubuntu UFW Documentation](https://documentation.ubuntu.com/server/how-to/security/firewalls/)
- [UFW Manual](https://manpages.ubuntu.com/manpages/)
