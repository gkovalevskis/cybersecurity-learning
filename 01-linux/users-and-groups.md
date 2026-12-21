
# Linux Users and Groups

This document covers Linux user accounts, groups and basic user management concepts.

## 1. User Accounts

Linux is a multi-user operating system. Each user account has its own identity and permissions.

Important concepts:

- Username – identifies a user account.
- User ID (UID) – a numerical identifier assigned to a user.
- Home directory – the user's personal directory.
- Primary group – the main group associated with a user.

## 2. Groups

Groups allow administrators to manage permissions for multiple users.

Two main types of groups:

- Primary group – the default group associated with a user.
- Secondary groups – additional groups a user can belong to.

## 3. Useful Commands

| Command | Description |
|---|---|
| `whoami` | Displays the current username |
| `id` | Displays user and group information |
| `groups` | Shows the groups a user belongs to |
| `getent passwd` | Displays user account information |
| `getent group` | Displays group information |
| `sudo` | Executes permitted commands with elevated privileges |

## 4. Important Linux Files

| File | Purpose |
|---|---|
| `/etc/passwd` | Stores user account information |
| `/etc/group` | Stores group information |
| `/etc/shadow` | Stores protected password information |

## 5. User and Group Management

Linux administrators can manage user accounts and group membership.

Common administration commands include:

- `useradd` – creates a user account.
- `usermod` – modifies an existing user account.
- `userdel` – removes a user account.
- `groupadd` – creates a group.
- `groupdel` – removes a group.

These commands require appropriate administrative permissions.

## 6. Practical Experience

During practical Linux exercises, I learned to:

- Identify the current user.
- Understand user accounts and permissions.
- Navigate user home directories.
- Work with files belonging to different users.

## 7. Key Takeaways

Understanding Linux users and groups is important for managing system access, controlling permissions and maintaining system security.
