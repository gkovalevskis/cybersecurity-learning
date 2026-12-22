# Linux Security Basics Lab

## 1. Overview

This practical laboratory introduces fundamental Linux system security checks. It focuses on understanding the system configuration, identifying running processes, reviewing network services, and checking whether the operating system is up to date.

The laboratory is designed for beginners who want to develop practical Linux security assessment skills.

All activities should be performed on a personally owned computer or an authorized virtual machine.

## 2. Learning Objectives

After completing this laboratory, learners should be able to:

- Identify the Linux operating system and kernel version.
- Review basic system information.
- Identify currently running processes.
- Review active network connections.
- Identify listening network services.
- Check available system updates.
- Recognize why regular security maintenance is important.

## 3. Lab Environment

**Required environment:**

- Linux operating system (Ubuntu or Debian recommended).
- Terminal access.
- Internet connection for checking updates.
- A personal computer or authorized virtual machine.

**Tools used:**

- `uname`
- `hostnamectl`
- `whoami`
- `ps`
- `ss`
- `systemctl`
- `apt`

## 4. Lab Safety Rules

Before starting:

- Use only a system you own or have permission to inspect.
- Do not modify system security settings without understanding their purpose.
- Do not stop or disable system services during this introductory laboratory.
- Do not install unknown software.
- Do not attempt to access systems belonging to other users.

The commands in this laboratory are intended for basic system inspection. The update section explains how to check for available updates without installing them.

## 5. Exercise 1 – Identify the Operating System

### Objective

Identify the operating system and kernel version.

### Tasks

Run the following commands:

```bash
uname -a
```

```bash
hostnamectl
```

```bash
cat /etc/os-release
```

### What to Observe

- Linux kernel version.
- Operating system name.
- Operating system version.
- System architecture.
- Hostname.

### Questions

1. Which Linux distribution is installed?
2. Which kernel version is being used?
3. Why is it important to know the operating system version?

## 6. Exercise 2 – Review the Current User

### Objective

Understand which user account is being used.

### Tasks

Run:

```bash
whoami
```

```bash
id
```

```bash
groups
```

### What to Observe

- Current username.
- User ID (UID).
- Group ID (GID).
- Groups associated with the account.

### Questions

1. Which user account are you currently using?
2. What is the difference between UID and GID?
3. Why should everyday work normally be performed without unnecessary administrator privileges?

## 7. Exercise 3 – Review Running Processes

### Objective

Understand how Linux manages running programs and processes.

### Tasks

Run:

```bash
ps aux
```

For a more readable overview, run:

```bash
top
```

Exit `top` by pressing `q`.

### What to Observe

- Process identification number (PID).
- User running the process.
- CPU usage.
- Memory usage.
- Process name.

### Questions

1. What is a process?
2. What information does PID provide?
3. Why is it important to understand which processes are running?

## 8. Exercise 4 – Review Network Connections

### Objective

Learn how to inspect network connections and listening services.

### Tasks

Run:

```bash
ss -tuln
```

To display additional connection information, run:

```bash
ss -tun
```

### What to Observe

- TCP connections.
- UDP sockets.
- Listening ports.
- Local IP addresses.
- Connection states.

### Questions

1. What is a network port?
2. What is the difference between TCP and UDP?
3. Why should administrators know which services are listening for network connections?

## 9. Exercise 5 – Review System Services

### Objective

Understand how Linux services operate.

### Tasks

Display active services:

```bash
systemctl list-units --type=service --state=running
```

Display failed services:

```bash
systemctl --failed
```

### What to Observe

- Service names.
- Service status.
- Running services.
- Failed services.

### Questions

1. What is a system service?
2. Why should unnecessary services be avoided?
3. Why is it important to investigate failed services?

## 10. Exercise 6 – Check Available System Updates

### Objective

Understand why regular system updates are important for security.

For Ubuntu or Debian, run:

```bash
sudo apt update
```

This command refreshes package information. It does not install updates.

To review packages that can be upgraded, run:

```bash
apt list --upgradable
```

### What to Observe

- Whether package information was refreshed successfully.
- Whether updates are available.
- Which packages have available updates.

### Questions

1. Why are operating system updates important?
2. What is the difference between checking for updates and installing updates?
3. How can outdated software increase security risks?

## 11. Lab Results

Complete the following checklist:

- [ ] Identified the Linux distribution.
- [ ] Identified the kernel version.
- [ ] Reviewed the current user account.
- [ ] Inspected running processes.
- [ ] Reviewed network connections.
- [ ] Identified active system services.
- [ ] Checked for available system updates.

## 12. Knowledge Review

Answer the following questions:

1. Which command displays Linux kernel information?
2. Which command identifies the current user?
3. What does PID mean?
4. Which command displays listening network ports?
5. Which command lists active system services?
6. Why should system updates be checked regularly?
7. Why is the principle of least privilege important?

## 13. Expected Learning Outcomes

After completing the laboratory, the learner should understand the basic elements of Linux system security and be able to perform introductory system inspection.

The learner should also recognize the importance of:

- Operating system maintenance.
- User account management.
- Process monitoring.
- Network service awareness.
- Regular security updates.

## 14. References

- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [Ubuntu Documentation](https://documentation.ubuntu.com/)
- [Debian Documentation](https://www.debian.org/doc/)
- [systemd Documentation](https://systemd.io/)
