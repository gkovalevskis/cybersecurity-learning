# SSH Security Lab

## 1. Lab Overview

This practical lab introduces Secure Shell (SSH) and its role in securing remote access to Linux systems.

SSH is a network protocol that provides encrypted communication between a client and a remote server. It allows users and administrators to securely connect to remote computers, execute commands, and transfer files.

The exercises focus on understanding SSH, inspecting its configuration, reviewing authentication methods, and identifying common security risks.

## 2. Learning Objectives

After completing this lab, you should be able to:

- Explain the purpose of SSH.
- Understand how SSH connections work.
- Identify SSH client and server components.
- Inspect SSH configuration files.
- Understand password-based and public key authentication.
- Identify common SSH security risks.
- Inspect SSH authentication logs.
- Recognize basic SSH security best practices.

## 3. Lab Environment

**Requirements:**

- Linux virtual machine.
- Terminal access.
- OpenSSH client.
- OpenSSH server (optional, depending on exercises).

**Recommended environment:**

- Ubuntu Linux
- Debian Linux
- Kali Linux

Perform all exercises only on systems you own or are authorized to inspect.

Some commands may require administrative privileges.

## 4. Exercise 1 – Understand SSH

### Objective

Understand the purpose and basic functionality of SSH.

### Background

SSH provides encrypted communication between a client and a remote server.

Common SSH use cases include:

- Remote system administration.
- Secure command execution.
- Secure file transfers.
- Remote server monitoring.
- Access to cloud infrastructure.

### Commands

Check the installed SSH client version:

```bash
ssh -V
```

Check whether the SSH client is available:

```bash
command -v ssh
```

Review the SSH manual:

```bash
man ssh
```

Display SSH usage information:

```bash
ssh
```

### Tasks

1. Identify the installed SSH client version.
2. Locate the SSH executable.
3. Review the available SSH command options.
4. Explain why SSH is preferred over unencrypted remote access protocols such as Telnet.

### Expected Result

You should understand the purpose of SSH and identify the installed SSH client.

## 5. Exercise 2 – Inspect SSH Services

### Objective

Identify whether an SSH server is installed and running.

### Commands

Check SSH service status:

```bash
systemctl status ssh
```

On some distributions, the service may be named `sshd`:

```bash
systemctl status sshd
```

Check whether the SSH server package is installed on Ubuntu or Debian:

```bash
dpkg -l openssh-server
```

Check whether SSH is listening on its default port:

```bash
ss -tuln | grep ':22'
```

### Tasks

1. Check whether the OpenSSH server package is installed.
2. Determine whether the SSH service is running.
3. Identify whether the system is listening on TCP port 22.
4. Explain the difference between an SSH client and an SSH server.

### Expected Result

You should understand how to inspect SSH installation and service status.

**Note:** A missing service or listening port does not necessarily indicate a problem. The SSH server may not be installed or enabled.

## 6. Exercise 3 – Explore SSH Configuration

### Objective

Understand where SSH configuration files are stored and what they control.

### Important Configuration Files

**SSH server configuration:**

```text
/etc/ssh/sshd_config
```

Additional server configuration files may be stored in:

```text
/etc/ssh/sshd_config.d/
```

**SSH client configuration:**

```text
/etc/ssh/ssh_config
```

**User-specific SSH configuration:**

```text
~/.ssh/config
```

### Commands

Inspect the server configuration:

```bash
sudo less /etc/ssh/sshd_config
```

Inspect the client configuration:

```bash
less /etc/ssh/ssh_config
```

List additional server configuration files:

```bash
ls -la /etc/ssh/sshd_config.d/
```

Check the effective SSH server configuration:

```bash
sudo sshd -T
```

### Tasks

1. Locate the SSH server configuration file.
2. Locate the SSH client configuration file.
3. Identify the purpose of each configuration file.
4. Find configuration options related to authentication.
5. Explain why SSH configuration should be reviewed regularly.

### Expected Result

You should understand the location and purpose of the main SSH configuration files.

## 7. Exercise 4 – Understand SSH Authentication

### Objective

Understand the main SSH authentication methods.

### Password-Based Authentication

Password authentication uses a username and password to verify a user's identity.

Security considerations:

- Passwords should be strong and unique.
- Password reuse should be avoided.
- Repeated failed login attempts should be monitored.
- Access should be limited to authorized users.

### Public Key Authentication

SSH public key authentication uses a cryptographic key pair:

- **Private key:** Kept securely by the user.
- **Public key:** Can be placed on the remote server.

The private key must never be shared with other users.

### Commands

List SSH-related files in the user's home directory:

```bash
ls -la ~/.ssh/
```

List available public keys:

```bash
find ~/.ssh -maxdepth 1 -type f -name '*.pub'
```

Inspect a public key fingerprint (if the key exists):

```bash
ssh-keygen -lf ~/.ssh/id_ed25519.pub
```

If the specified file does not exist, the command may return an error. This simply means that the specified public key is not available.

### Tasks

1. Explain the difference between password and public key authentication.
2. Identify the purpose of a private key.
3. Identify the purpose of a public key.
4. Explain why private keys must be protected.
5. Describe why public key authentication is commonly used in server administration.

### Expected Result

You should understand the basic principles of SSH authentication and key management.

## 8. Exercise 5 – Inspect SSH Security Settings

### Objective

Identify SSH configuration options that influence system security.

### Important Configuration Options

| Configuration option | Security purpose |
|---|---|
| PermitRootLogin | Controls direct root login |
| PasswordAuthentication | Controls password-based authentication |
| PubkeyAuthentication | Controls public key authentication |
| AllowUsers | Restricts SSH access to specified users |
| MaxAuthTries | Limits authentication attempts per connection |
| PermitEmptyPasswords | Controls authentication using empty passwords |
| X11Forwarding | Controls X11 forwarding |

### Commands

Search for selected configuration options:

```bash
sudo grep -Ei 'PermitRootLogin|PasswordAuthentication|PubkeyAuthentication|AllowUsers|MaxAuthTries|PermitEmptyPasswords|X11Forwarding' /etc/ssh/sshd_config
```

Check the effective root login setting:

```bash
sudo sshd -T | grep permitrootlogin
```

Check the effective password authentication setting:

```bash
sudo sshd -T | grep passwordauthentication
```

### Tasks

1. Identify the purpose of each listed configuration option.
2. Explain why direct root login can increase security risks.
3. Explain why access should be restricted to authorized users.
4. Identify which settings influence authentication security.
5. Explain why configuration changes should be tested before being applied.

### Expected Result

You should understand how SSH configuration options influence remote access security.

**Important:** The main configuration file may include additional configuration files. A setting that is not explicitly displayed in the main file may still have an effective default or be defined in an included file.

## 9. Exercise 6 – Review SSH Logs

### Objective

Understand how SSH authentication activity can be monitored.

### Commands

On systems using systemd, display SSH service logs:

```bash
sudo journalctl -u ssh
```

On systems where the service is named sshd:

```bash
sudo journalctl -u sshd
```

Review authentication log entries on Ubuntu and Debian:

```bash
sudo grep -i ssh /var/log/auth.log
```

Display recent SSH-related log entries:

```bash
sudo journalctl -u ssh -n 20
```

### Tasks

1. Identify SSH-related log entries.
2. Look for successful authentication events.
3. Look for failed authentication events.
4. Identify timestamps associated with authentication activity.
5. Explain why monitoring failed login attempts is important.

### Expected Result

You should understand how SSH logs can support security monitoring and incident investigation.

**Note:** Log locations and availability depend on the Linux distribution and logging configuration.

## 10. Exercise 7 – SSH Security Assessment

### Objective

Perform a basic SSH security review.

### Security Checklist

- [ ] Identify the installed SSH client version.
- [ ] Check whether an SSH server is installed.
- [ ] Review SSH service status.
- [ ] Identify the SSH configuration files.
- [ ] Understand password-based authentication.
- [ ] Understand public key authentication.
- [ ] Review important SSH security settings.
- [ ] Inspect available SSH logs.
- [ ] Identify potential SSH security weaknesses.

### Security Assessment Questions

1. Why is SSH considered more secure than Telnet?
2. What is the difference between an SSH client and an SSH server?
3. Why should private SSH keys remain confidential?
4. What security risks can result from allowing direct root login?
5. Why should SSH access be restricted to authorized users?
6. What information can SSH logs provide?
7. Why is it important to monitor failed authentication attempts?
8. How can outdated SSH software affect system security?
9. Why should SSH configuration changes be tested before deployment?

## 11. Lab Summary

In this lab, you explored SSH and its role in Linux system security.

You learned how to:

- Identify SSH components.
- Inspect SSH service status.
- Locate SSH configuration files.
- Understand authentication methods.
- Review important security settings.
- Inspect SSH authentication logs.
- Perform a basic SSH security assessment.

SSH security is an important part of Linux administration and cybersecurity because it protects remote access to systems and infrastructure.

## 12. Important Notes

- Use SSH only on systems you own or are authorized to access.
- Never share private SSH keys.
- Protect SSH credentials.
- Review SSH configuration regularly.
- Monitor authentication logs.
- Apply security updates.
- Test configuration changes in a controlled environment before deploying them.
- Avoid changing remote SSH settings without ensuring that authorized access will remain available.

**End of Lab**
