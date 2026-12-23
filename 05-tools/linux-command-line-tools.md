# Linux Command Line Tools

## Overview

Linux command-line tools are essential for system administration, troubleshooting, monitoring, and cybersecurity operations.

They allow users to interact with the operating system, inspect system information, manage files, monitor processes, and analyze network connectivity.

This document introduces commonly used Linux command-line tools.

## 1. File and Directory Management

### ls
Lists files and directories.

```bash
ls
ls -la
```

### pwd
Displays the current working directory.

```bash
pwd
```

### cd
Changes the current directory.

```bash
cd /home/user
```

### mkdir
Creates a new directory.

```bash
mkdir test-directory
```

### cp
Copies files or directories.

```bash
cp file.txt backup.txt
```

### mv
Moves or renames files.

```bash
mv old-name.txt new-name.txt
```

### rm
Removes files or directories. Use carefully because deleted files may not be recoverable.

```bash
rm file.txt
```

## 2. File Inspection and Text Processing

### cat
Displays file contents.

```bash
cat file.txt
```

### less
Displays large files page by page.

```bash
less /var/log/syslog
```

### grep
Searches for specific text in files.

```bash
grep "error" application.log
```

### head
Displays the first lines of a file.

```bash
head -n 10 file.txt
```

### tail
Displays the last lines of a file.

```bash
tail -n 20 application.log
```

## 3. System Information and Monitoring

### uname
Displays system information.

```bash
uname -a
```

### hostname
Displays the system hostname.

```bash
hostname
```

### whoami
Displays the current username.

```bash
whoami
```

### uptime
Shows how long the system has been running.

```bash
uptime
```

### free
Displays memory usage.

```bash
free -h
```

### df
Displays filesystem disk space usage.

```bash
df -h
```

### du
Displays directory or file space usage.

```bash
du -sh /home/user
```

## 4. Process Management

### ps
Displays running processes.

```bash
ps aux
```

### top
Provides real-time process and system resource information.

```bash
top
```

### pgrep
Searches for processes by name.

```bash
pgrep ssh
```

### kill
Sends a signal to a process.

```bash
kill PID
```

Use the correct process ID and understand the signal before terminating a process.

## 5. Network Diagnostic Tools

### ip
Displays and manages network interface and routing information.

```bash
ip addr
ip route
```

### ping
Tests network connectivity to another host.

```bash
ping -c 4 example.com
```

### ss
Displays socket and network connection information.

```bash
ss -tuln
```

### curl
Transfers data to or from a URL.

```bash
curl -I https://example.com
```

### traceroute
Shows the network path to a destination.

```bash
traceroute example.com
```

The traceroute command may need to be installed separately.

## 6. User and Permission Information

### id
Displays user and group identifiers.

```bash
id
```

### groups
Displays the groups of the current user.

```bash
groups
```

### chmod
Changes file permissions.

```bash
chmod 644 file.txt
```

### chown
Changes file ownership.

```bash
chown user:user file.txt
```

Permission and ownership changes should only be performed when necessary and with appropriate authorization.

## 7. Log Analysis

System logs are important for troubleshooting and cybersecurity monitoring.

Common commands include:

```bash
journalctl
journalctl -n 50
journalctl -p err
```

On systems using systemd, journalctl provides access to system journal logs.

## 8. Package Management

Package management tools allow users to install, update, and remove software.

### APT (Debian and Ubuntu)

```bash
apt list --installed
apt search package-name
```

Installing or updating packages requires appropriate permissions and should be done in accordance with system administration procedures.

## 9. Cybersecurity Applications

Linux command-line tools are useful for:

- Monitoring system activity.
- Investigating suspicious processes.
- Reviewing system logs.
- Checking network connectivity.
- Inspecting file permissions.
- Identifying resource usage.
- Troubleshooting system problems.

## 10. Best Practices

- Understand commands before executing them.
- Use administrative privileges only when necessary.
- Verify file paths before modifying or deleting files.
- Avoid executing unknown scripts.
- Review command output carefully.
- Use official documentation when learning new tools.

## Conclusion

Linux command-line tools provide an essential foundation for system administration and cybersecurity.

Learning these commands helps users understand operating system behavior, troubleshoot technical problems, and perform basic security investigations.
