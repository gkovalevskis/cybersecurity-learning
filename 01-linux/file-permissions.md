
# Linux File Permissions

This document covers Linux file permissions, access control and permission management.

## 1. Permission Basics

Linux uses three main types of file permissions:

| Permission | Symbol | Description |
|---|---|---|
| Read | r | Allows reading file contents |
| Write | w | Allows modifying file contents |
| Execute | x | Allows executing a file |

## 2. Permission Categories

Permissions are assigned to three categories:

- Owner – the user who owns the file.
- Group – users belonging to the file's assigned group.
- Others – all other users.

## 3. Understanding Permission Notation

Example:

`-rwxr-xr--`

| Category | Permissions |
|---|---|
| Owner | Read, Write, Execute |
| Group | Read, Execute |
| Others | Read |

## 4. Common Commands

| Command | Description |
|---|---|
| `ls -l` | Displays file permissions |
| `chmod` | Changes file permissions |
| `chown` | Changes file ownership |
| `chgrp` | Changes the group ownership |

## 5. Numeric Permissions

| Number | Permission |
|---|---|
| 4 | Read |
| 2 | Write |
| 1 | Execute |
| 7 | Read, Write, Execute |
| 5 | Read and Execute |
| 6 | Read and Write |

Example:

`chmod 644 filename`

This gives the owner read and write permissions, while the group and others receive read permission.

## 6. Practical Experience

During practical Linux exercises, I learned to:

- Inspect file permissions.
- Identify access restrictions.
- Modify permissions in an authorized learning environment.
- Understand how permissions affect file access.

## 7. Key Takeaways

Linux file permissions help control access to files and directories. Understanding permission types and ownership is essential for system administration and cybersecurity.
