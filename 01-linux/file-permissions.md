# Linux File Permissions

## 1. Introduction to File Permissions

File permissions are an essential part of Linux security and system administration.

Linux uses a permission system to control who can read, modify, and execute files and directories.

Understanding permissions helps protect sensitive information and prevents unauthorized access to system resources.

## 2. Types of File Permissions

Linux provides three basic permission types:

| Permission | Symbol | Description |
|---|---|---|
| Read | `r` | Allows reading the contents of a file. |
| Write | `w` | Allows modifying a file. |
| Execute | `x` | Allows executing a file or accessing a directory. |

For directories, these permissions have slightly different meanings:

- `r` – allows listing directory contents.
- `w` – allows creating, deleting, and renaming entries, subject to other restrictions.
- `x` – allows accessing entries inside the directory when other permissions permit it.

## 3. Understanding Permission Groups

Linux permissions are assigned to three categories:

1. **Owner (u):** The user who owns the file.
2. **Group (g):** Users belonging to the file's assigned group.
3. **Others (o):** All other users.

The `ls -l` command displays permission information.

Example:

```bash
ls -l example.txt
```

Example output:

```text
-rw-r--r-- 1 user user 120 Dec 28 12:00 example.txt
```

The permission string `-rw-r--r--` can be understood as:

- First character: file type.
- `rw-`: owner permissions.
- `r--`: group permissions.
- `r--`: permissions for others.

## 4. Managing Permissions with chmod

The `chmod` command changes file and directory permissions.

Basic syntax:

```bash
chmod [permissions] filename
```

The command supports three main permission operators:

- `+` – adds permissions.
- `-` – removes permissions.
- `=` – sets permissions to an exact value.

Examples:

Add read permission:

```bash
chmod +r example.txt
```

Remove write permission:

```bash
chmod -w example.txt
```

Set permissions to read-only:

```bash
chmod =r example.txt
```

Permissions can also be specified for particular user categories.

Example:

```bash
chmod u+r example.txt
```

This adds read permission for the file owner.

## 5. Numeric Permission Representation

Linux permissions can also be represented using numbers.

| Permission | Numeric value |
|---|---:|
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |

The values are combined to represent permission sets.

Examples:

| Numeric value | Permissions |
|---|---|
| `7` | Read, write, execute |
| `6` | Read and write |
| `5` | Read and execute |
| `4` | Read only |
| `0` | No permissions |

A complete permission setting contains three digits representing owner, group, and others.

Example:

```bash
chmod 644 example.txt
```

This gives the owner read and write permissions, while the group and others receive read permission.

## 6. Viewing File Permissions

The following commands are useful when inspecting permissions:

```bash
ls -l
```

Displays files and their permissions in the current directory.

```bash
ls -la
```

Displays detailed information, including hidden files.

```bash
stat example.txt
```

Displays detailed information about a specific file, including its permissions.

## 7. Important Security Considerations

File permissions are a fundamental Linux security control.

Important considerations include:

- Avoid granting unnecessary write permissions.
- Limit access to sensitive files.
- Grant execute permissions only when required.
- Review permissions regularly.
- Follow the principle of least privilege.
- Understand the difference between file and directory permissions.

Incorrect permissions can expose sensitive information or allow unauthorized modifications.

## 8. Practical Learning

The following activities help develop basic permission-management skills:

1. Open a Linux terminal.
2. List files using `ls -l`.
3. Identify the permission information displayed.
4. Use `ls -la` to inspect hidden files as well.
5. Examine permissions using `stat`.
6. Practice adding and removing permissions with `chmod`.
7. Verify permission changes using `ls -l`.

Perform practical exercises only in authorized learning environments and only modify files you are permitted to manage.

## 9. Cybersecurity Applications

Linux file permissions are important in cybersecurity because they help control access to system resources.

Common applications include:

- Protecting sensitive configuration files.
- Restricting access to user data.
- Preventing unauthorized file modifications.
- Managing executable scripts.
- Supporting secure server administration.
- Investigating incorrect or overly permissive access settings.

Understanding permissions is essential when securing Linux systems.

## 10. Key Takeaways

This section covered Linux file permissions and their management.

Key concepts covered:

- Read, write, and execute permissions.
- Owner, group, and others permission categories.
- Viewing permissions using `ls -l`.
- Changing permissions using `chmod`.
- Symbolic permission operators (`+`, `-`, and `=`).
- Numeric permission representation.
- Security implications of incorrect permissions.

Understanding file permissions is essential for managing access and maintaining Linux system security.

## 11. Related Topics

- [Kali Linux: Command Line Interface](kali-linux-command-line-interface.md)
- [Linux Users and Groups](users-and-groups.md)
- [Linux Copying Files](linux-copying-files.md)
- [Linux Moving Files](linux-moving-files.md)
- [Linux Hidden Files](linux-hidden-files.md)

---

*This documentation is part of my cybersecurity learning portfolio and is based on practical Linux command-line training.*
