
# Linux Log Analysis Lab

## 1. Objective

The objective of this lab is to understand how Linux system logs are used to monitor system activity, identify errors, and detect potentially suspicious events.

The exercise focuses on locating log files, filtering log entries, identifying authentication events, and recognizing unusual activity.

## 2. Environment

- Operating System: Linux
- Command Line Interface: Terminal
- Topic: Log Analysis
- Category: Security Monitoring

## 3. Tools and Commands

| Tool / Command | Purpose |
|---|---|
| `journalctl` | Review system journal entries |
| `grep` | Search for specific text in log files |
| `tail` | Display the latest log entries |
| `less` | Read log files |
| `head` | Display the first lines of a file |
| `wc` | Count lines and other elements |
| `date` | Display the current date and time |

## 4. Tasks

### Task 1: Identify Available Log Files

Execute:

```bash
ls -lah /var/log/
```

Review the available log files and directories.

Identify:

- System log files.
- Authentication-related logs.
- Kernel-related logs.
- Application logs.

Note: Log file names and availability depend on the Linux distribution and system configuration.

### Task 2: Review Recent System Events

Execute:

```bash
journalctl -n 50
```

Review the latest 50 journal entries.

Identify:

- System information messages.
- Warning messages.
- Error messages.
- Events that may require further investigation.

### Task 3: Search for Authentication Events

On systems that use the traditional authentication log:

```bash
sudo grep -i "failed" /var/log/auth.log
```

On some distributions, authentication events may be stored in different files or accessed through the system journal.

Review the results and consider:

- Are there repeated authentication failures?
- Are there unexpected authentication events?
- Is additional investigation necessary?

### Task 4: Filter Log Entries

Use:

```bash
journalctl -p warning
```

This command displays warning-level and higher-priority journal entries.

Review the results and identify events that may affect system stability or security.

### Task 5: Review the Latest Log Entries

Execute:

```bash
tail -n 20 /var/log/syslog
```

Review the latest entries in the system log.

Note: The syslog file may not exist on every Linux distribution.

## 5. Common Log Analysis Indicators

| Indicator | Possible Meaning |
|---|---|
| Repeated failed logins | Possible authentication issue |
| Unexpected service activity | Potential configuration or security concern |
| Repeated system errors | Possible system malfunction |
| Unusual authentication events | Activity requiring verification |
| Unexpected service restarts | Possible operational or security issue |

## 6. Security Findings

Log analysis provides visibility into system activity and helps administrators identify events that require attention.

Regular monitoring can help detect:

- Authentication problems.
- Unexpected system behavior.
- Service failures.
- Potential unauthorized access attempts.
- Configuration-related issues.

Log entries should always be interpreted in context. A single warning or failed login does not automatically indicate a security incident.

## 7. Lessons Learned

Through this exercise, the following concepts can be understood:

- Where Linux system logs are stored.
- How to review system journal entries.
- How to filter log information.
- How to identify authentication-related events.
- How to recognize unusual system activity.
- Why centralized logging and regular monitoring are important.

## 8. Conclusion

Log analysis is a fundamental cybersecurity monitoring skill.

System logs provide valuable information about operating system activity, authentication events, and application behavior.

Understanding how to collect, filter, and interpret log information helps security professionals identify potential problems and investigate security incidents.
