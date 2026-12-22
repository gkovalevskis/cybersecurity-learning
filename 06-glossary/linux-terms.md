# Linux Terminology Glossary

This document provides a structured reference to common Linux terminology used in system administration, cybersecurity, and technical operations.

## 1. Linux Fundamentals

| Term | Definition |
|---|---|
| Linux | An open-source operating system kernel used in many operating systems and distributions. |
| Kernel | The core component of an operating system that manages hardware and system resources. |
| Distribution (Distro) | A complete operating system built around the Linux kernel, including system tools and applications. |
| GNU | A collection of free software tools commonly used with the Linux kernel. |
| Shell | A command-line interface that allows users to interact with the operating system. |
| Terminal | An application used to access a command-line interface. |
| CLI (Command-Line Interface) | A text-based interface for interacting with a computer system. |
| GUI (Graphical User Interface) | A visual interface that allows users to interact with a system using windows, icons, and menus. |
| Package Manager | A tool used to install, update, and remove software packages. |
| Repository | A storage location containing software packages and related metadata. |

## 2. Linux File System

| Term | Definition |
|---|---|
| File System | A method used by an operating system to organize and store files. |
| Root Directory (`/`) | The top-level directory of the Linux file system. |
| Home Directory (`~`) | A directory containing personal files and settings for a user. |
| Absolute Path | A file or directory path starting from the root directory. |
| Relative Path | A path defined in relation to the current working directory. |
| Working Directory | The directory in which a user or process is currently operating. |
| Mount Point | A directory where a file system is attached and made accessible. |
| Symbolic Link | A file that points to another file or directory. |
| Hidden File | A file whose name begins with a dot (`.`). |
| Inode | A data structure containing information about a file, excluding its name and actual content. |

## 3. Users and Permissions

| Term | Definition |
|---|---|
| Root User | The superuser account with unrestricted administrative privileges. |
| Regular User | A standard account with limited system permissions. |
| Group | A collection of user accounts used to manage permissions. |
| UID (User ID) | A numerical identifier assigned to a user account. |
| GID (Group ID) | A numerical identifier assigned to a group. |
| File Permissions | Rules defining who can read, write, or execute a file. |
| Read (`r`) | Permission to view file contents or list directory contents. |
| Write (`w`) | Permission to modify a file or directory contents. |
| Execute (`x`) | Permission to execute a file or access a directory. |
| Ownership | The user and group associated with a file or directory. |
| Sudo | A command that allows authorized users to execute commands with elevated privileges. |
| Least Privilege | A security principle that grants users only the permissions necessary to perform their tasks. |

## 4. Processes and Services

| Term | Definition |
|---|---|
| Process | A running instance of a program. |
| PID (Process ID) | A unique numerical identifier assigned to a running process. |
| Parent Process | A process that creates another process. |
| Child Process | A process created by another process. |
| Daemon | A background process that provides services or performs system tasks. |
| Service | A system component that performs a specific function, often running in the background. |
| systemd | A system and service manager used by many Linux distributions. |
| Foreground Process | A process that runs interactively in the current terminal session. |
| Background Process | A process that runs without directly occupying the terminal. |
| Signal | A notification sent to a process to request or trigger a particular action. |

## 5. Linux Commands and Administration

| Term | Definition |
|---|---|
| `pwd` | Displays the current working directory. |
| `ls` | Lists files and directories. |
| `cd` | Changes the current working directory. |
| `mkdir` | Creates a new directory. |
| `touch` | Creates an empty file or updates file timestamps. |
| `cp` | Copies files and directories. |
| `mv` | Moves or renames files and directories. |
| `rm` | Removes files or directories. |
| `cat` | Displays file contents. |
| `less` | Allows users to view text files page by page. |
| `grep` | Searches text for matching patterns. |
| `find` | Searches for files and directories. |
| `chmod` | Changes file and directory permissions. |
| `chown` | Changes file or directory ownership. |
| `ps` | Displays information about running processes. |
| `top` | Displays real-time system and process information. |
| `kill` | Sends a signal to a process. |
| `df` | Displays available and used disk space. |
| `du` | Displays file and directory disk usage. |
| `man` | Displays manual pages for commands and system tools. |

## 6. Linux Security Concepts

| Term | Definition |
|---|---|
| Privilege Escalation | A situation where a user or process gains higher permissions than originally assigned. |
| Authentication | The process of verifying a user's identity. |
| Authorization | The process of determining what an authenticated user is allowed to access. |
| Access Control | Mechanisms used to regulate access to system resources. |
| SSH (Secure Shell) | A protocol used to establish secure remote connections to systems. |
| Firewall | A security mechanism that controls incoming and outgoing network traffic. |
| Audit Log | A record of system activities used for monitoring and security investigations. |
| System Hardening | The process of reducing system vulnerabilities by applying security configurations. |
| Patch Management | The process of applying software updates to fix vulnerabilities and improve security. |
| File Integrity | The assurance that files have not been modified in an unauthorized way. |
| SELinux | A Linux security mechanism that enforces mandatory access control policies. |
| AppArmor | A Linux security module that restricts application capabilities through security profiles. |

## 7. Common Linux Directories

| Directory | Purpose |
|---|---|
| `/` | Root of the entire file system. |
| `/home` | Contains regular users' home directories. |
| `/root` | Home directory of the root user. |
| `/etc` | Contains system-wide configuration files. |
| `/var` | Stores variable data such as logs and caches. |
| `/var/log` | Contains system and application log files. |
| `/bin` | Contains essential user command binaries on systems using this directory structure. |
| `/sbin` | Contains system administration binaries on systems using this directory structure. |
| `/usr` | Contains user applications, libraries, and shared resources. |
| `/tmp` | Stores temporary files. |
| `/dev` | Contains device files representing hardware and virtual devices. |
| `/proc` | Provides virtual files containing process and kernel information. |
| `/boot` | Contains files required for system startup. |

## 8. Common Linux Abbreviations

| Abbreviation | Meaning |
|---|---|
| OS | Operating System |
| CLI | Command-Line Interface |
| GUI | Graphical User Interface |
| UID | User Identifier |
| GID | Group Identifier |
| PID | Process Identifier |
| SSH | Secure Shell |
| SFTP | SSH File Transfer Protocol |
| GNU | GNU's Not Unix |
| LVM | Logical Volume Manager |
| ACL | Access Control List |
| MAC | Mandatory Access Control |
| DAC | Discretionary Access Control |
| PAM | Pluggable Authentication Modules |
| FHS | Filesystem Hierarchy Standard |

## 9. Key Takeaways

- Linux is widely used in servers, cloud environments, and cybersecurity operations.
- The kernel manages hardware and system resources.
- The file system organizes data through directories and files.
- User accounts, groups, and permissions control access to system resources.
- Processes and services perform tasks and provide system functionality.
- Linux commands support system administration and troubleshooting.
- Security concepts such as authentication, authorization, auditing, and system hardening help protect Linux systems.

## 10. Knowledge Check

1. What is the main responsibility of the Linux kernel?
2. What is the difference between an absolute path and a relative path?
3. What is the purpose of the root user?
4. What do the `r`, `w`, and `x` permission symbols represent?
5. What is the difference between a process and a service?
6. Which command displays the current working directory?
7. What is the purpose of the `grep` command?
8. What information is commonly stored in the `/var/log` directory?
9. What is the principle of least privilege?
10. Why is system hardening important in cybersecurity?
