# Cloud Security Terminology Glossary

This document provides a structured reference to cloud computing, cloud infrastructure, virtualization, containerization, and cloud security concepts used in modern IT environments.

## 1. Cloud Computing Fundamentals

| Term | Definition |
|---|---|
| Cloud Computing | Delivery of computing resources such as servers, storage, databases, and software over a network. |
| Cloud Service Provider (CSP) | An organization that provides cloud computing services. |
| Cloud Infrastructure | The hardware and software resources used to deliver cloud services. |
| Public Cloud | Cloud infrastructure made available to multiple customers through a provider. |
| Private Cloud | Cloud infrastructure dedicated to a single organization. |
| Hybrid Cloud | An environment combining private and public cloud resources. |
| Multi-Cloud | The use of services from multiple cloud providers. |
| Scalability | The ability of a system to increase or decrease resources according to demand. |
| Elasticity | The ability to automatically adjust computing resources as workloads change. |
| Availability Zone | An isolated location within a cloud region designed to provide service resilience. |
| Cloud Region | A geographical area containing cloud infrastructure and services. |

## 2. Cloud Service Models

| Term | Definition |
|---|---|
| IaaS | Infrastructure as a Service. Provides virtualized computing infrastructure. |
| PaaS | Platform as a Service. Provides an environment for developing and deploying applications. |
| SaaS | Software as a Service. Provides software applications over a network. |
| FaaS | Function as a Service. Allows developers to execute individual functions without managing the underlying server infrastructure. |
| Serverless Computing | A cloud model where the provider manages the underlying infrastructure and resource allocation. |
| Managed Service | A service operated and maintained by a cloud provider or specialized service company. |

## 3. Virtualization and Containers

| Term | Definition |
|---|---|
| Virtualization | Technology that creates virtual versions of computing resources. |
| Virtual Machine (VM) | A software-based computer that runs its own operating system. |
| Hypervisor | Software that creates and manages virtual machines. |
| Type 1 Hypervisor | A hypervisor that runs directly on physical hardware. |
| Type 2 Hypervisor | A hypervisor that runs on top of a host operating system. |
| Container | An isolated application environment that shares the host operating system kernel. |
| Containerization | The process of packaging applications and dependencies into containers. |
| Container Image | A template containing the application and its required dependencies. |
| Container Registry | A storage service for container images. |
| Docker | A platform for building, distributing, and running containers. |
| Kubernetes | An open-source platform for orchestrating containerized applications. |
| Pod | The smallest deployable unit in Kubernetes, containing one or more containers. |
| Namespace | A mechanism used to separate and organize resources in Kubernetes. |

## 4. Cloud Security Fundamentals

| Term | Definition |
|---|---|
| Cloud Security | Policies, technologies, and controls designed to protect cloud environments. |
| Shared Responsibility Model | A security model dividing responsibilities between a cloud provider and its customer. |
| Cloud Security Posture Management (CSPM) | Technologies used to identify and manage cloud security misconfigurations and risks. |
| Cloud Workload Protection | Security measures designed to protect applications and workloads running in cloud environments. |
| Cloud Access Security Broker (CASB) | A security solution that provides visibility and control over cloud service usage. |
| Cloud Misconfiguration | An incorrect cloud setting that may expose systems or data to security risks. |
| Cloud-Native Security | Security practices designed for cloud-native applications and infrastructure. |
| Zero Trust | A security approach that requires continuous verification of access requests. |
| Least Privilege | A principle granting only the permissions required to perform a specific task. |
| Security Baseline | A predefined set of recommended security configurations. |

## 5. Cloud Identity and Access Management

| Term | Definition |
|---|---|
| Identity and Access Management (IAM) | A framework for managing digital identities and access permissions. |
| Identity Provider (IdP) | A service responsible for authenticating users and providing identity information. |
| Single Sign-On (SSO) | An authentication method allowing users to access multiple services with one login. |
| Multi-Factor Authentication (MFA) | Authentication requiring multiple independent verification factors. |
| Role-Based Access Control (RBAC) | An access control model assigning permissions according to user roles. |
| Attribute-Based Access Control (ABAC) | An access control model based on attributes of users, resources, and environmental conditions. |
| Federated Identity | An arrangement allowing identities to be recognized across multiple systems or organizations. |
| Service Account | A non-human account used by applications or services. |
| Managed Identity | An identity managed by a cloud platform to allow services to authenticate without manually managing credentials. |
| Privileged Access Management (PAM) | Tools and processes for controlling and monitoring privileged accounts. |

## 6. Cloud Network Security

| Term | Definition |
|---|---|
| Virtual Private Cloud (VPC) | A logically isolated virtual network within a public cloud. |
| Virtual Network (VNet) | A logically isolated network environment provided by a cloud platform. |
| Subnet | A smaller network segment within a larger network. |
| Security Group | A virtual firewall controlling network traffic associated with cloud resources. |
| Network Access Control List (NACL) | A rule-based mechanism controlling traffic entering or leaving a subnet. |
| VPN Gateway | A cloud service that establishes secure connections between networks. |
| Private Endpoint | A network interface providing private connectivity to a cloud service. |
| Network Segmentation | Dividing a network into separate sections to limit unauthorized access and reduce risk. |
| Load Balancer | A service that distributes incoming network traffic across multiple resources. |
| Web Application Firewall (WAF) | A security solution that filters and monitors HTTP traffic to web applications. |

## 7. Cloud Data Protection

| Term | Definition |
|---|---|
| Cloud Storage | A service for storing data on remotely managed infrastructure. |
| Object Storage | A storage model that manages data as individual objects with associated metadata. |
| Block Storage | A storage model that organizes data into fixed-size blocks. |
| File Storage | A storage model that organizes data in files and directories. |
| Encryption at Rest | Encryption protecting stored data. |
| Encryption in Transit | Encryption protecting data while it is transmitted. |
| Key Management Service (KMS) | A service used to manage cryptographic keys. |
| Secrets Management | The secure storage and management of passwords, API keys, and other confidential credentials. |
| Data Residency | The geographical location where data is stored or processed. |
| Data Sovereignty | The legal and regulatory requirements applicable to data based on its location and jurisdiction. |
| Immutable Backup | A backup protected against modification or deletion for a defined period. |

## 8. Cloud Monitoring and Incident Management

| Term | Definition |
|---|---|
| Cloud Logging | The collection and storage of logs generated by cloud services. |
| Cloud Monitoring | The continuous observation of cloud resources and their performance or security status. |
| Audit Log | A record of activities performed by users, applications, or services. |
| Cloud Security Alert | A notification about a potentially suspicious or unsafe cloud activity. |
| Security Information and Event Management (SIEM) | A platform that collects and analyzes security events from multiple sources. |
| Cloud Detection and Response | Processes and technologies used to identify and respond to threats in cloud environments. |
| Incident Response | The organized handling of cybersecurity incidents. |
| Disaster Recovery | Processes for restoring IT systems and services after major disruptions. |
| Recovery Point Objective (RPO) | The maximum acceptable amount of data loss measured in time. |
| Recovery Time Objective (RTO) | The target time for restoring a service after disruption. |

## 9. Common Cloud Security Risks

| Risk | Description |
|---|---|
| Misconfigured Storage | Storage resources configured in a way that exposes data to unauthorized access. |
| Excessive Permissions | Users or services receiving more privileges than necessary. |
| Exposed Credentials | Cloud credentials accidentally disclosed or improperly protected. |
| Insecure APIs | Application interfaces with insufficient security controls. |
| Insecure Network Configuration | Network rules that allow unintended access. |
| Account Compromise | Unauthorized access to a cloud account. |
| Data Leakage | Sensitive information being disclosed to unauthorized parties. |
| Inadequate Logging | Insufficient event records for monitoring and investigations. |
| Unpatched Workloads | Cloud applications or systems running outdated software with known vulnerabilities. |
| Supply Chain Risk | Security risks introduced through external software, services, or providers. |

## 10. Key Takeaways

- Cloud computing provides flexible access to computing resources and services.
- IaaS, PaaS, and SaaS represent different cloud service models.
- Virtual machines and containers provide different approaches to workload isolation.
- Cloud security follows a shared responsibility model.
- Identity and access management is essential for protecting cloud resources.
- Encryption protects information both at rest and in transit.
- Misconfigurations and excessive permissions are important cloud security risks.
- Logging and monitoring support threat detection and incident investigations.
- Backup and disaster recovery planning help maintain business continuity.

## 11. References

- [NIST Cloud Computing](https://www.nist.gov/programs-projects/nist-cloud-computing-program-nccp)
- [AWS Security Documentation](https://docs.aws.amazon.com/security/)
- [Microsoft Azure Security Documentation](https://learn.microsoft.com/en-us/azure/security/)
- [Google Cloud Security Documentation](https://cloud.google.com/security)
- [Cloud Security Alliance](https://cloudsecurityalliance.org/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Docker Documentation](https://docs.docker.com/)
