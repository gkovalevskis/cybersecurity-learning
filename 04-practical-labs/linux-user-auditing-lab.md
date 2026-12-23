
# Linux User Auditing Lab

## 1. Lab Overview

This practical lab introduces Linux user account auditing and access control review.

User auditing is an important part of system security because it helps administrators understand who has access to a system, what privileges users have, and whether account configurations follow security best practices.

The exercises focus on inspecting user accounts, reviewing group memberships, examining administrative privileges, and identifying potentially suspicious account configurations.

## 2. Learning Objectives

After completing this lab, you should be able to:

- Identify local Linux user accounts.
- Understand Linux user IDs and group IDs.
- Review user group memberships.
- Inspect administrative privileges.
- Understand sudo access.
- Review user login activity.
- Identify potentially suspicious account configurations.
- Perform a basic Linux user security audit.

## 3. Lab Environment

**Requirements:**

- Linux virtual machine.
- Terminal access.
- Basic knowledge of Linux commands.
- Sudo privileges for selected inspection tasks.

**Recommended environment:**

- Ubuntu Linux
- Debian Linux
- Kali Linux

Perform all exercises only on systems you own or are authorized to inspect.

## 4. Exercise 1 – Identify Local User Accounts

### Objective

Identify local user accounts configured on a Linux system.

### Background

Linux uses user accounts to identify individuals and processes interacting with the operating system.

Each user account has a unique User ID (UID).

The `/etc/passwd` file contains information about local user accounts.

### Commands

Display local user accounts:

```bash
cat /etc/passwd
```

Display usernames only:

```bash
cut -d: -f1 /etc/passwd
```

Display the current username:

```bash
whoami
```

Display the current user's UID and GID:

```bash
id
```

### Tasks

1. Display the local user account list.
2. Identify the current username.
3. Find the UID associated with the current account.
4. Identify accounts used by system services.
5. Explain why systems require different user accounts.

### Expected Result

You should understand how Linux stores local account information and how user identities are represented.

## 5. Exercise 2 – Review User Groups

### Objective

Understand how Linux groups organize users and influence access control.

### Background

Linux groups allow administrators to assign permissions and manage access for multiple users.

A user can belong to one or more groups.

Group information is stored in `/etc/group`.

### Commands

Display group information:

```bash
cat /etc/group
```

Display the current user's groups:

```bash
groups
```

Display detailed user and group information:

```bash
id
```

Identify groups associated with a specific user:

```bash
groups username
```

Replace `username` with an existing local account.

### Tasks

1. Display the local group list.
2. Identify the groups associated with your account.
3. Identify the primary group.
4. Explain the difference between a user and a group.
5. Explain why group membership should be reviewed regularly.

### Expected Result

You should understand how Linux groups organize users and support access management.

## 6. Exercise 3 – Inspect Administrative Privileges

### Objective

Understand how administrative privileges are assigned and reviewed.

### Background

Linux provides administrative privileges through mechanisms such as sudo.

The sudo utility allows authorized users to execute selected commands with elevated privileges.

Administrative access should be granted only when necessary.

### Commands

Check whether sudo is available:

```bash
command -v sudo
```

Display the current user's sudo privileges:

```bash
sudo -l
```

Identify users belonging to the sudo group:

```bash
getent group sudo
```

On some distributions, the administrative group may be named `wheel`:

```bash
getent group wheel
```

### Tasks

1. Check whether the current user can use sudo.
2. Review the privileges available to the current account.
3. Identify members of the sudo group.
4. Explain why administrative privileges should be restricted.
5. Describe the risks of excessive administrative access.

### Expected Result

You should understand how administrative privileges are assigned and why they require regular auditing.

## 7. Exercise 4 – Inspect Account Configuration

### Objective

Review selected account configuration information.

### Background

Linux account information is stored in several system files.

Important files include:

| File | Purpose |
|---|---|
| /etc/passwd | Local user account information |
| /etc/shadow | Protected password-related account information |
| /etc/group | Local group information |
| /etc/gshadow | Protected group administration information |

Access to protected account files is restricted.

### Commands

Display account information:

```bash
getent passwd
```

Display information about a specific account:

```bash
getent passwd username
```

Check account expiration information:

```bash
sudo chage -l username
```

Replace `username` with an existing local account.

### Tasks

1. Identify the purpose of `/etc/passwd`.
2. Explain why `/etc/shadow` requires restricted access.
3. Review the configuration of an existing account.
4. Identify available account expiration information.
5. Explain why account lifecycle management is important.

### Expected Result

You should understand the purpose of important Linux account files and how account configuration can be inspected.

## 8. Exercise 5 – Review Login Activity

### Objective

Understand how Linux login activity can be monitored.

### Background

Login records help administrators review account access and identify unusual authentication activity.

Login history can provide information about usernames, login sessions, and timestamps.

### Commands

Display currently logged-in users:

```bash
who
```

Display detailed login information:

```bash
w
```

Review previous login sessions:

```bash
last
```

Review failed login attempts where the system provides this information:

```bash
sudo lastb
```

Review recent SSH authentication events on systems using the systemd journal.

On Ubuntu and some Debian-based systems:

```bash
sudo journalctl -u ssh -n 50
```

On systems where the SSH service is named `sshd`:

```bash
sudo journalctl -u sshd -n 50
```

### Tasks

1. Identify currently logged-in users.
2. Review previous login sessions.
3. Identify available login timestamps.
4. Review failed login records if available.
5. Explain why login monitoring is important.

### Expected Result

You should understand how login records support account auditing and security monitoring.

## 9. Exercise 6 – Identify Potentially Suspicious Accounts

### Objective

Learn how to recognize account configurations that may require further investigation.

### Background

During a user audit, administrators should look for unusual or unexpected account configurations.

Examples of situations requiring investigation include:

- Accounts belonging to unknown users.
- Unexpected administrative group membership.
- Accounts that are no longer required.
- Unexpected account expiration settings.
- Unusual login activity.
- Accounts with unexpected login shells.

An unusual configuration does not automatically indicate malicious activity. Findings must be investigated and compared with the system's intended configuration.

### Commands

List accounts whose configured shell is not `nologin` or `false`:

```bash
getent passwd | awk -F: '$7 !~ /(nologin|false)$/ {print $1, $7}'
```

Review administrative group membership:

```bash
getent group sudo
```

Review account expiration information:

```bash
sudo chage -l username
```

Review login history:

```bash
last
```

**Important:** The shell command above identifies accounts whose configured shell is not named `nologin` or `false`. This is a starting point for review, not proof that an account belongs to a person or is suspicious. Some system and service accounts may also have other shells configured.

### Tasks

1. Identify accounts whose configured shell may allow interactive login.
2. Review administrative group membership.
3. Identify accounts requiring additional investigation.
4. Explain why unexpected accounts should be investigated.
5. Describe how an administrator should document audit findings.

### Expected Result

You should understand how to identify potentially suspicious account configurations without making assumptions based on a single finding.

## 10. Exercise 7 – Linux User Security Assessment

### Objective

Perform a basic security audit of local Linux user accounts.

### Security Checklist

- [ ] Review local user accounts.
- [ ] Identify the current user.
- [ ] Review UID and GID information.
- [ ] Inspect group memberships.
- [ ] Identify administrative group members.
- [ ] Review sudo privileges.
- [ ] Inspect account configuration.
- [ ] Review account expiration information.
- [ ] Examine login activity.
- [ ] Identify accounts requiring further investigation.

### Security Assessment Questions

1. What is the purpose of a UID?
2. What is the difference between a primary and supplementary group?
3. Why should administrative privileges be restricted?
4. What information is stored in `/etc/passwd`?
5. Why is `/etc/shadow` protected?
6. How can login history support security investigations?
7. Why should inactive accounts be reviewed?
8. Why should unexpected administrative group membership be investigated?
9. What is the purpose of account expiration settings?
10. Why should user account audits be performed regularly?

## 11. Lab Summary

In this lab, you practiced Linux user account auditing and access control inspection.

You learned how to:

- Identify local Linux user accounts.
- Review group memberships.
- Inspect administrative privileges.
- Understand account configuration files.
- Review login activity.
- Identify potentially suspicious account configurations.
- Perform a basic Linux user security audit.

User account auditing is an essential part of Linux administration and cybersecurity because it helps maintain appropriate access to system resources.

## 12. Important Notes

- Perform all exercises only on authorized systems.
- Do not modify user accounts without authorization.
- Protect sensitive account information.
- Never share password hashes or private authentication data.
- Grant administrative privileges only when necessary.
- Investigate unexpected account configurations before taking action.
- Document audit findings.
- Review user accounts regularly.

**End of Lab**
