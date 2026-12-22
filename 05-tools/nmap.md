# Nmap

## 1. Overview

Nmap (Network Mapper) is an open-source tool used for network discovery and security auditing.

It helps administrators understand which devices and services are present in an authorized network environment.

Nmap is commonly used by network administrators and cybersecurity professionals.

## 2. Main Purpose

Nmap can be used to:

- Identify devices in an authorized network.
- Discover available network services.
- Review network configurations.
- Support network inventory management.
- Assist with security assessments.
- Identify services that may require further investigation.

## 3. Key Features

| Feature | Description |
|---|---|
| Host Discovery | Identifies active devices in a network |
| Port Scanning | Checks which network ports are accessible |
| Service Detection | Helps identify services running on devices |
| Operating System Detection | Attempts to identify an operating system |
| Network Inventory | Supports documentation of network devices |
| Output Reporting | Provides results for further analysis |

## 4. Important Concepts

### IP Address

An IP address identifies a device on an IP network.

### Port

A port is a logical communication endpoint used by network services.

### Service

A service is an application or process that provides functionality over a network.

### Open Port

An open port indicates that a service is accepting network connections.

### Closed Port

A closed port indicates that the device is reachable but no service is accepting connections on that port.

### Filtered Port

A filtered port means that network filtering prevents Nmap from determining whether the port is open or closed.

## 5. Practical Applications

Nmap can support defensive security activities such as:

- Maintaining an inventory of authorized network devices.
- Identifying unexpected network services.
- Reviewing network exposure.
- Supporting vulnerability management.
- Verifying network configuration changes.

All network assessments must be performed only with appropriate authorization.

## 6. Interpreting Results

When reviewing Nmap results, consider:

- Which devices were identified?
- Which services were detected?
- Are the identified services expected?
- Are unnecessary services exposed?
- Do the results match the organization's network inventory?
- Is further investigation required?

A detected open port does not automatically indicate a vulnerability.

## 7. Security Considerations

Nmap is a powerful network assessment tool.

Responsible use requires:

- Written or clearly established authorization.
- A defined assessment scope.
- Respect for network policies.
- Avoiding disruption to network services.
- Protecting collected information.
- Documenting findings accurately.

## 8. Advantages and Limitations

### Advantages

- Free and open-source.
- Supports many network environments.
- Provides useful network discovery information.
- Helps administrators understand network exposure.
- Supports security auditing.

### Limitations

- Requires networking knowledge.
- Results may need additional verification.
- Network firewalls can affect results.
- It does not automatically identify every security vulnerability.
- Incorrect or unauthorized use can disrupt systems or violate policies.

## 9. Conclusion

Nmap is a widely used network discovery and security auditing tool.

It helps administrators identify devices, review available services, and understand network exposure.

When used responsibly in authorized environments, Nmap supports network administration and defensive cybersecurity.
