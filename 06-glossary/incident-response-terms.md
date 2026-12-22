# Incident Response Terminology Glossary

This document provides a structured reference to cybersecurity incident response, security investigations, incident handling, digital evidence, recovery, and post-incident analysis.

## 1. Incident Response Fundamentals

| Term | Definition |
|---|---|
| Security Incident | An event that compromises or threatens the confidentiality, integrity, or availability of information or systems. |
| Security Event | An observable occurrence within a system, application, or network. |
| Incident Response (IR) | The organized process of identifying, managing, and recovering from cybersecurity incidents. |
| Incident Response Plan (IRP) | A documented plan describing how an organization handles security incidents. |
| Incident Response Team (IRT) | A group responsible for coordinating and managing security incidents. |
| CSIRT | Computer Security Incident Response Team. |
| CERT | Computer Emergency Response Team. |
| Incident Handler | A person responsible for investigating and managing security incidents. |
| Incident Lifecycle | The stages involved in preparing for, detecting, responding to, and recovering from incidents. |
| Escalation | Transferring an incident to a higher level of responsibility or expertise. |

## 2. Incident Detection and Identification

| Term | Definition |
|---|---|
| Detection | The process of identifying potentially malicious or abnormal activity. |
| Identification | Determining whether an event represents a security incident. |
| Alert | A notification generated when monitoring systems identify potentially suspicious activity. |
| Anomaly | Activity that differs from expected system or user behavior. |
| Indicator of Compromise (IOC) | Observable evidence that may indicate a system has been compromised. |
| Indicator of Attack (IOA) | An observable behavior that may indicate an ongoing or attempted attack. |
| Threat Intelligence | Information used to understand and assess cyber threats. |
| Threat Hunting | Proactive searching for suspicious activity that may not have triggered existing security alerts. |
| False Positive | An alert incorrectly identifying legitimate activity as malicious. |
| False Negative | A failure to detect an actual security threat or malicious activity. |
| Baseline | A reference representation of normal system or network behavior. |
| Security Monitoring | Continuous observation of systems, networks, and applications for security-related activity. |

## 3. Incident Classification and Prioritization

| Term | Definition |
|---|---|
| Incident Classification | Categorizing an incident according to its nature and characteristics. |
| Severity | The assessed seriousness and potential impact of an incident. |
| Priority | The order in which an incident should be addressed. |
| Impact | The actual or potential consequences of an incident. |
| Scope | The systems, users, networks, or information affected by an incident. |
| Business Impact | The effect of an incident on organizational operations and objectives. |
| Risk Assessment | The process of evaluating potential threats, vulnerabilities, likelihood, and consequences. |
| Critical Asset | An information asset or system essential to organizational operations. |
| Incident Triage | The initial assessment used to determine an incident's nature, severity, and required response. |
| Root Cause | The underlying reason an incident occurred. |

## 4. Incident Containment and Response

| Term | Definition |
|---|---|
| Containment | Actions taken to limit the impact and spread of a security incident. |
| Short-Term Containment | Immediate measures designed to reduce ongoing incident impact. |
| Long-Term Containment | Measures that maintain security while permanent remediation is prepared. |
| Eradication | Removing the cause of an incident and eliminating associated threats. |
| Remediation | Correcting weaknesses and addressing the conditions that enabled an incident. |
| Mitigation | Measures that reduce the likelihood or impact of a security threat. |
| Isolation | Separating an affected system or resource to reduce further risk. |
| Recovery | Restoring affected systems and services to normal operation. |
| Validation | Confirming that restored systems operate correctly and meet security requirements. |
| Communication Plan | A documented approach for communicating with relevant stakeholders during an incident. |

## 5. Digital Evidence and Forensics

| Term | Definition |
|---|---|
| Digital Evidence | Information stored or transmitted in digital form that may support an investigation. |
| Digital Forensics | The collection, preservation, examination, and analysis of digital evidence. |
| Evidence Preservation | Protecting evidence from unauthorized modification, loss, or destruction. |
| Chain of Custody | Documentation recording the collection, handling, transfer, and storage of evidence. |
| Forensic Image | A bit-by-bit copy of a storage device or digital medium. |
| Hash Verification | Comparing cryptographic hash values to verify that data has not changed. |
| File Metadata | Information describing a file, such as creation time, modification time, and ownership. |
| System Logs | Records of activities performed by operating systems and applications. |
| Network Logs | Records of network-related activity and communication. |
| Memory Forensics | Examination of volatile memory for investigative purposes. |
| Timeline Analysis | Organizing events chronologically to understand an incident. |
| Volatile Data | Information that may be lost when a system is powered off or restarted. |

## 6. Incident Documentation and Reporting

| Term | Definition |
|---|---|
| Incident Report | A formal document describing a security incident and its handling. |
| Incident Timeline | A chronological record of significant incident events. |
| Investigation Notes | Records of observations, findings, and actions during an investigation. |
| Evidence Register | A record identifying collected evidence and its handling information. |
| Incident Ticket | A tracked record used to manage an incident and its associated tasks. |
| Situation Report (SITREP) | A summary of the current status of an incident. |
| Executive Summary | A concise overview of an incident intended for management. |
| Technical Report | A detailed document describing technical findings and investigative results. |
| Lessons Learned | Knowledge gained from reviewing an incident and its response. |
| Post-Incident Review | A structured evaluation conducted after an incident has been handled. |

## 7. Business Continuity and Disaster Recovery

| Term | Definition |
|---|---|
| Business Continuity | The ability of an organization to maintain essential operations during disruptions. |
| Business Continuity Plan (BCP) | A documented plan for maintaining critical business functions. |
| Disaster Recovery (DR) | Processes used to restore IT systems and services after major disruptions. |
| Disaster Recovery Plan (DRP) | A documented plan describing how IT infrastructure and services will be restored. |
| Recovery Point Objective (RPO) | The maximum acceptable amount of data loss measured in time. |
| Recovery Time Objective (RTO) | The target time for restoring a system or service after disruption. |
| Backup | A separate copy of information maintained for recovery purposes. |
| Redundancy | The use of additional components or resources to improve reliability and availability. |
| Failover | Switching operations to an alternative system or resource when the primary one becomes unavailable. |
| Business Impact Analysis (BIA) | An assessment of how disruptions affect essential organizational activities. |

## 8. Incident Response Roles

| Role | Responsibility |
|---|---|
| Incident Commander | Coordinates the overall incident response and decision-making process. |
| Security Analyst | Monitors alerts and investigates suspicious activity. |
| Incident Handler | Coordinates technical incident management activities. |
| Digital Forensics Specialist | Collects and analyzes digital evidence. |
| System Administrator | Supports system investigation, containment, and recovery. |
| Network Administrator | Investigates network-related incidents and supports network recovery. |
| Legal Advisor | Provides guidance on legal obligations and evidence handling. |
| Communications Officer | Coordinates internal and external incident communications. |
| Management | Provides organizational oversight and approves important decisions. |

## 9. Incident Response Frameworks

| Framework | Description |
|---|---|
| NIST SP 800-61 | NIST guidance for computer security incident handling. |
| NIST Cybersecurity Framework (CSF) | A framework for managing cybersecurity risks through organizational security outcomes. |
| ISO/IEC 27035 | An international standard series covering information security incident management. |
| SANS Incident Response Process | A commonly referenced incident response methodology. |
| MITRE ATT&CK | A knowledge base used to understand and investigate adversary tactics and techniques. |
| FIRST CSIRT Services Framework | A framework describing services and capabilities of incident response teams. |

## 10. Common Incident Categories

| Category | Description |
|---|---|
| Malware Infection | An incident involving malicious software on a system. |
| Phishing Incident | An incident involving fraudulent messages intended to deceive users. |
| Data Breach | Unauthorized access to or disclosure of protected information. |
| Account Compromise | Unauthorized access to a user or service account. |
| Ransomware Incident | An incident involving ransomware activity. |
| Denial of Service | An incident affecting the availability of systems or services. |
| Unauthorized Access | Access to systems or information without appropriate authorization. |
| Data Loss | Accidental or unauthorized loss of information. |
| Insider Incident | A security incident involving an individual with authorized organizational access. |
| Cloud Security Incident | A security incident affecting cloud infrastructure, services, or data. |

## 11. Key Takeaways

- Incident response is a structured process for managing cybersecurity incidents.
- Early detection and accurate classification help organizations respond effectively.
- Containment reduces the potential impact of an incident.
- Digital evidence must be preserved and handled appropriately.
- Chain of custody supports the reliability and traceability of evidence.
- Incident documentation is essential for investigations and organizational accountability.
- Recovery planning helps restore essential services after disruptions.
- Post-incident reviews identify weaknesses and opportunities for improvement.
- Established frameworks such as NIST SP 800-61 support consistent incident handling.

## 12. References

- [NIST SP 800-61 - Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [CISA - Incident Response Resources](https://www.cisa.gov/)
- [FIRST - Forum of Incident Response and Security Teams](https://www.first.org/)
- [ENISA - European Union Agency for Cybersecurity](https://www.enisa.europa.eu/)
- [ISO/IEC 27035 Information Security Incident Management](https://www.iso.org/standard/78973.html)
- [MITRE ATT&CK](https://attack.mitre.org/)
