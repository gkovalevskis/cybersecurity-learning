
# Linux File Permissions Lab

## 1. Objective

The objective of this lab is to understand how Linux file permissions work and how access to files and directories is managed.

This exercise focuses on identifying file permissions, understanding ownership, interpreting numeric permission values, and practicing basic permission management in a safe test environment.

## 2. Learning Objectives

After completing this lab, learners should be able to:

- Identify file permissions in Linux.
- Understand file ownership.
- Explain read, write, and execute permissions.
- Understand owner, group, and others permission categories.
- Interpret symbolic and numeric permission representations.
- Inspect file permissions using Linux commands.
- Change permissions on files created for testing.
- Understand the principle of least privilege.

## 3. Environment

- Operating System: Linux
- Command Line Interface: Terminal
- Topic: Linux File Permissions
- Category: System Security

All practical exercises should be performed using files and directories created specifically for this laboratory.

Do not change permissions on system files or files belonging to other users.

## 4. Tools and Commands

| Command | Purpose |
|---|---|
| `ls -l` | Display file permissions and ownership |
| `stat` | Display detailed file information |
| `id` | Display current user information |
| `groups` | Display group memberships |
| `whoami` | Identify the current user |
| `chmod` | Change file permissions |
| `mkdir` | Create directories |
| `touch` | Create empty files |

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

### Symbolic Permission Representation

A typical `ls -l` permission string looks like this:

```text
-rwxr-xr--
```

The first character identifies the file type. The remaining nine characters represent permissions for the owner, group, and others.

For example:

```text
-rwxr-xr--
```

- Owner: read, write, execute.
- Group: read, execute.
- Others: read only.

### Numeric Permission Representation

Linux permissions can also be represented using numbers.

| Permission | Numeric Value |
|---|---|
| Read (r) | 4 |
| Write (w) | 2 |
| Execute (x) | 1 |

The values are added together for each permission category.

| Numeric Value | Permissions |
|---|---|
| 7 | rwx |
| 6 | rw- |
| 5 | r-x |
| 4 | r-- |
| 3 | -wx |
| 2 | -w- |
| 1 | --x |
| 0 | --- |

For example:

`640` means:

- Owner: 6 = read and write.
- Group: 4 = read only.
- Others: 0 = no permissions.

## 6. Exercise 1 – Identify File Permissions

### Objective

Learn how to inspect file permissions and ownership.

### Commands

Display files and directories:

```bash
ls -l
```

Display detailed information about a file:

```bash
stat filename
```

Replace `filename` with an existing file.

### Tasks

1. Display the contents of the current directory.
2. Select an existing file.
3. Identify its owner and group.
4. Identify its read, write, and execute permissions.
5. Explain what the permission string represents.

### Questions

1. What does the first character in the permission string represent?
2. Which characters represent owner permissions?
3. Which characters represent group permissions?
4. Which characters represent permissions for others?

## 7. Exercise 2 – Create a Safe Test Environment

### Objective

Create files and directories that can be used to practice permission management.

### Commands

Create a test directory:

```bash
mkdir ~/permissions-lab
```

Move into the directory:

```bash
cd ~/permissions-lab
```

Create two test files:

```bash
touch document.txt
touch notes.txt
```

Display the directory contents:

```bash
ls -l
```

### Tasks

1. Create the test directory.
2. Create two empty files.
3. Identify the owner of each file.
4. Review the initial permissions.
5. Explain why a separate test directory is useful.

### Expected Result

You should have a personal test directory containing two empty files.

## 8. Exercise 3 – Change File Permissions

### Objective

Practice changing file permissions using the `chmod` command.

### Commands

Set permissions to `640`:

```bash
chmod 640 document.txt
```

Set permissions to `600`:

```bash
chmod 600 notes.txt
```

Review the results:

```bash
ls -l
```

Inspect detailed file information:

```bash
stat document.txt
```

### What to Observe

For `document.txt`:

- Owner can read and write.
- Group can read.
- Others have no permissions.

For `notes.txt`:

- Owner can read and write.
- Group has no permissions.
- Others have no permissions.

### Tasks

1. Apply permission `640` to `document.txt`.
2. Apply permission `600` to `notes.txt`.
3. Compare the permission strings.
4. Explain the difference between the two configurations.
5. Explain why sensitive files should not automatically be accessible to everyone.

## 9. Exercise 4 – Understand Symbolic Permissions

### Objective

Understand how symbolic permissions can be used with `chmod`.

### Commands

Add execute permission for the owner:

```bash
chmod u+x document.txt
```

Remove execute permission from the owner:

```bash
chmod u-x document.txt
```

Review the permissions:

```bash
ls -l
```

### Explanation

Symbolic permission notation uses:

- `u` – owner.
- `g` – group.
- `o` – others.
- `a` – all categories.
- `+` – add a permission.
- `-` – remove a permission.
- `=` – set permissions explicitly.

### Tasks

1. Add execute permission for the owner.
2. Review the permission string.
3. Remove execute permission.
4. Review the permission string again.
5. Explain the difference between numeric and symbolic permission notation.

## 10. Exercise 5 – Understand Directory Permissions

### Objective

Understand how permissions affect access to directories.

### Background

Directory permissions have specific meanings:

- Read (`r`) – allows listing directory contents.
- Write (`w`) – allows creating, deleting, or renaming directory entries, subject to other access controls.
- Execute (`x`) – allows accessing directory entries when the required permissions are satisfied.

### Commands

Display directory permissions:

```bash
ls -ld ~/permissions-lab
```

Inspect detailed information:

```bash
stat ~/permissions-lab
```

### Tasks

1. Identify the directory owner.
2. Identify group permissions.
3. Identify permissions for others.
4. Explain why execute permission is important for directory access.
5. Explain how directory permissions differ from file permissions.

## 11. Exercise 6 – Review User and Group Information

### Objective

Understand how user identity and group membership relate to file permissions.

### Commands

Display the current username:

```bash
whoami
```

Display user and group IDs:

```bash
id
```

Display group memberships:

```bash
groups
```

### Tasks

1. Identify the current username.
2. Identify the UID.
3. Identify the primary GID.
4. Review supplementary group memberships.
5. Explain how group membership affects access to files.

## 12. Exercise 7 – Linux File Permissions Assessment

### Objective

Review the concepts and practical skills covered in this laboratory.

### Security Checklist

- [ ] Identified file permissions.
- [ ] Identified file ownership.
- [ ] Understood owner, group, and others.
- [ ] Explained read, write, and execute permissions.
- [ ] Interpreted numeric permission values.
- [ ] Created a test directory.
- [ ] Created test files.
- [ ] Changed file permissions.
- [ ] Reviewed directory permissions.
- [ ] Inspected user and group information.

### Knowledge Review

1. What does the `r` permission mean?
2. What does the `w` permission mean?
3. What does the `x` permission mean?
4. What is the difference between owner and group permissions?
5. What does permission value `640` represent?
6. Which command displays file ownership and permissions?
7. Which command changes file permissions?
8. Why should sensitive files have restricted access?
9. What is the principle of least privilege?
10. Why should permissions be reviewed regularly?

## 13. Cleanup

### Objective

Remove the test files and directory created during this laboratory.

Move outside the test directory:

```bash
cd ~
```

Remove the test directory and its contents:

```bash
rm -r ~/permissions-lab
```

**Important:** Only execute this command if you created the `permissions-lab` directory specifically for this exercise and no longer need its contents.

## 14. Conclusion

Linux file permissions provide an essential layer of system access control.

Through this laboratory, you practiced inspecting file permissions, understanding ownership, interpreting numeric permission values, and changing permissions in a controlled test environment.

Understanding file permissions is an important skill for Linux administration and cybersecurity.

## 15. References

- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [chmod Manual](https://man7.org/linux/man-pages/man1/chmod.1.html)
- [stat Manual](https://man7.org/linux/man-pages/man1/stat.1.html)
- [Ubuntu Documentation](https://documentation.ubuntu.com/)

**End of Lab**

