
# Security Incident Investigation Lab

## 1. Objective

The objective of this lab is to understand how cybersecurity professionals identify, investigate, and respond to potential security incidents.

The exercise focuses on recognizing suspicious activity, collecting relevant information, assessing risks, and documenting investigation findings.

## 2. Environment

- Operating System: Linux
- Command Line Interface: Terminal
- Topic: Security Incident Investigation
- Category: Cybersecurity Operations

## 3. Tools and Commands

| Tool / Command | Purpose |
|---|---|
| `journalctl` | Review system logs |
| `last` | Review recent login sessions |
| `who` | Display currently logged-in users |
| `ps` | Display running processes |
| `ss` | Review network connections |
| `grep` | Search for specific information in log files |

## 4. Investigation Scenario

### Scenario: Suspicious Login Activity

An organization notices unusual login activity on one of its Linux servers.

The IT security team is asked to investigate the situation and determine whether the activity requires further attention.

The investigation should focus on identifying unusual events and documenting relevant findings.

## 5. Investigation Tasks

### Task 1: Review System Logs

Execute:

```bash
journalctl -n 50
```

Review recent system events and identify any unusual messages.

Questions:

- Are there any unexpected system events?
- Are there repeated error messages?
- Is there any activity that requires further investigation?

### Task 2: Review Login History

Execute:

```bash
last
```

Review the available login history.

Questions:

- Are there unfamiliar login sessions?
- Are there unexpected login times?
- Are there unusual login patterns?

### Task 3: Identify Active Users

Execute:

```bash
who
```

Review currently active user sessions.

Questions:

- How many users are currently logged in?
- Are all sessions expected?
- Is additional verification necessary?

### Task 4: Review Running Processes

Execute:

```bash
ps aux
```

Review running processes.

Questions:

- Are there unfamiliar processes?
- Are there processes that require further investigation?
- Is there any unexpected system activity?

### Task 5: Review Network Connections

Execute:

```bash
ss -tuln
```

Review listening network services.

Questions:

- Which services are listening for connections?
- Are all services expected?
- Should any exposed services be reviewed?

## 6. Incident Investigation Process

A basic security incident investigation can follow these steps:

1. Identification – recognize potentially suspicious activity.
2. Initial assessment – determine the potential impact.
3. Evidence collection – gather relevant logs and system information.
4. Analysis – examine the collected information.
5. Response – follow the organization's incident response procedures.
6. Documentation – record findings and recommendations.

## 7. Security Findings

During an investigation, cybersecurity professionals should consider:

- Unusual login activity.
- Unexpected system processes.
- Suspicious network connections.
- Repeated authentication failures.
- Unexpected system configuration changes.

Not every unusual event represents a security incident. Findings should be verified before conclusions are made.

## 8. Lessons Learned

Through this exercise, the following concepts can be understood:

- How to review Linux system logs.
- How to examine login history.
- How to identify active user sessions.
- How to review running processes.
- How to examine network services.
- Why evidence collection and documentation are important.
- How structured incident investigation supports cybersecurity operations.

## 9. Conclusion

Security incident investigation is an important responsibility in cybersecurity.

System logs, user activity, running processes, and network information provide valuable evidence when investigating potential security incidents.

A structured investigation process helps organizations understand suspicious activity and make informed security decisions.
