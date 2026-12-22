
# Linux File Permissions Lab

## 1. Objective

The objective of this lab is to understand how Linux file permissions work and how access to files and directories is managed.

This exercise focuses on identifying file permissions, understanding ownership, and reviewing access control principles.

## 2. Environment

- Operating System: Linux
- Command Line Interface: Terminal
- Topic: Linux File Permissions
- Category: System Security

## 3. Tools and Commands

The following Linux commands are relevant to this exercise:

| Command | Purpose |
|---|---|
| `ls -l` | Display file permissions and ownership |
| `stat` | Display detailed file information |
| `id` | Display current user information |
| `groups` | Display group memberships |
| `whoami` | Identify the current user |

## 4. Tasks

### Task 1: Identify File Permissions

Use the following command:

```bash
ls -l
```

Review the output and identify:

- File owner
- Group owner
- Read permissions
- Write permissions
- Execute permissions

### Task 2: Examine File Information

Use:

```bash
stat filename
```

Review the file information, including its access permissions and ownership.

### Task 3: Identify User and Group Information

Execute:

```bash
whoami
id
groups
```

Observe the current user's identity and group memberships.

## 5. Key Concepts

### Permission Types

| Permission | Symbol | Description |
|---|---|---|
| Read | r | Allows reading file contents |
| Write | w | Allows modifying file contents |
| Execute | x | Allows executing a file |

### Permission Categories

Linux permissions are assigned to three categories:

- Owner – the user who owns the file.
- Group – users belonging to the assigned group.
- Others – all other users.

## 6. Security Findings

Linux file permissions are an important part of system security.

Incorrect permissions may expose sensitive information or allow unauthorized modifications.

Regular permission reviews help administrators identify unnecessary access rights and reduce security risks.

## 7. Lessons Learned

Through this exercise, the following concepts can be understood:

- How Linux file permissions are represented.
- How file ownership affects access.
- How user and group memberships work.
- Why access control is important for system security.
- Why permissions should follow the principle of least privilege.

## 8. Conclusion

Linux file permissions provide a fundamental layer of access control.

Understanding ownership, user groups, and permission types is essential for maintaining secure Linux systems.
