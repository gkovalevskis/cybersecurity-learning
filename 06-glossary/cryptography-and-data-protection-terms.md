# Cryptography and Data Protection Terminology Glossary

This document provides a structured reference to cryptography, encryption, digital signatures, data protection, privacy, and secure communication concepts used in cybersecurity.

## 1. Cryptography Fundamentals

| Term | Definition |
|---|---|
| Cryptography | The science of protecting information through mathematical techniques. |
| Plaintext | Information in its original, readable form. |
| Ciphertext | Information transformed into an unreadable form through encryption. |
| Encryption | The process of converting plaintext into ciphertext. |
| Decryption | The process of converting ciphertext back into plaintext. |
| Cipher | An algorithm used to encrypt and decrypt information. |
| Cryptographic Key | A value used by a cryptographic algorithm to perform encryption, decryption, or other cryptographic operations. |
| Key Length | The number of bits used to represent a cryptographic key. |
| Cryptanalysis | The study of analyzing and evaluating cryptographic systems. |
| Cryptographic Algorithm | A mathematical procedure used to provide cryptographic security. |

## 2. Encryption Types

| Term | Definition |
|---|---|
| Symmetric Encryption | Encryption that uses the same secret key for encryption and decryption. |
| Asymmetric Encryption | Encryption based on a mathematically related public and private key pair. |
| AES | Advanced Encryption Standard, a widely used symmetric encryption algorithm. |
| RSA | A public-key cryptographic algorithm used for encryption and digital signatures. |
| ECC | Elliptic Curve Cryptography, a family of public-key cryptographic techniques. |
| ChaCha20 | A modern stream cipher used for symmetric encryption. |
| Hybrid Encryption | A method combining symmetric and asymmetric cryptography. |
| End-to-End Encryption (E2EE) | Encryption where only the communicating endpoints can access the readable message content. |
| Full Disk Encryption (FDE) | Encryption that protects the contents of an entire storage device. |
| File Encryption | Encryption applied to individual files. |

## 3. Hashing and Data Integrity

| Term | Definition |
|---|---|
| Hash Function | A mathematical function that produces a fixed-length output from input data. |
| Hash Value | The output produced by a hash function. |
| SHA-256 | A cryptographic hash function producing a 256-bit output. |
| SHA-3 | A family of cryptographic hash functions standardized by NIST. |
| MD5 | An older hash function that is no longer considered secure for collision-resistant security applications. |
| Collision | A situation where two different inputs produce the same hash value. |
| Salt | Random data added to a password before hashing to make precomputed attacks more difficult. |
| HMAC | Hash-Based Message Authentication Code, used to verify message integrity and authenticity. |
| Data Integrity | Assurance that information has not been altered in an unauthorized way. |
| Checksum | A value used to detect accidental changes in data. |

## 4. Digital Signatures and Certificates

| Term | Definition |
|---|---|
| Digital Signature | A cryptographic mechanism used to verify the authenticity and integrity of digital information. |
| Public Key | A cryptographic key that can be shared publicly. |
| Private Key | A secret cryptographic key that must be protected by its owner. |
| Key Pair | A mathematically related public key and private key. |
| Digital Certificate | An electronic document that binds an identity to a public key. |
| X.509 | A standard defining the format of public-key certificates. |
| Certificate Authority (CA) | An organization or service that issues and manages digital certificates. |
| PKI | Public Key Infrastructure, a system for managing digital certificates and public-key cryptography. |
| Certificate Revocation | The process of invalidating a certificate before its expiration date. |
| CRL | Certificate Revocation List, a list of certificates that have been revoked. |
| OCSP | Online Certificate Status Protocol, used to check certificate revocation status. |

## 5. Secure Communication Protocols

| Term | Definition |
|---|---|
| TLS | Transport Layer Security, a protocol that protects data transmitted over networks. |
| SSL | Secure Sockets Layer, an obsolete predecessor of TLS. |
| HTTPS | HTTP communication protected using TLS. |
| SSH | Secure Shell, a protocol for secure remote access and administration. |
| SFTP | SSH File Transfer Protocol, used for secure file transfers over SSH. |
| IPsec | A collection of protocols that provide security at the IP network layer. |
| VPN | Virtual Private Network, a technology that creates a protected network connection. |
| WPA2 | A wireless network security standard based on the IEEE 802.11i framework. |
| WPA3 | A newer wireless network security standard with improved security mechanisms. |
| Secure Channel | A communication channel protected against unauthorized access or modification. |

## 6. Data Protection Concepts

| Term | Definition |
|---|---|
| Data Protection | Measures used to protect information against unauthorized access, alteration, loss, or disclosure. |
| Data Confidentiality | Ensuring that information is accessible only to authorized individuals or systems. |
| Data Availability | Ensuring that information and services are accessible when needed. |
| Data Classification | Categorizing information according to its sensitivity and protection requirements. |
| Data Minimization | Collecting and processing only the personal data necessary for a specific purpose. |
| Data Retention | The period during which information is stored. |
| Data Disposal | The secure removal of information when it is no longer needed. |
| Data Loss Prevention (DLP) | Technologies and policies designed to prevent unauthorized disclosure or transfer of sensitive information. |
| Data Breach | A security incident involving unauthorized access to, disclosure of, or loss of protected information. |
| Backup | A separate copy of information maintained for recovery purposes. |
| Data Recovery | Restoring information after loss, corruption, or system failure. |

## 7. Privacy and Personal Data

| Term | Definition |
|---|---|
| Privacy | The right and ability to control how personal information is collected and used. |
| Personal Data | Information relating to an identified or identifiable natural person. |
| Sensitive Personal Data | Personal information requiring additional protection under applicable legal frameworks. |
| Data Subject | An individual whose personal data is processed. |
| Data Controller | An entity that determines the purposes and means of personal data processing. |
| Data Processor | An entity that processes personal data on behalf of a controller. |
| Consent | A freely given, specific, informed, and unambiguous indication of agreement to personal data processing where consent is the applicable legal basis. |
| Anonymization | Processing data so that an individual can no longer be identified. |
| Pseudonymization | Processing personal data so that it cannot be attributed to an individual without additional information. |
| GDPR | General Data Protection Regulation, the European Union's data protection regulation. |
| Data Protection Officer (DPO) | A designated professional responsible for advising and monitoring data protection compliance in applicable circumstances. |

## 8. Cryptographic Security Principles

| Term | Definition |
|---|---|
| Confidentiality | Preventing unauthorized disclosure of information. |
| Integrity | Protecting information against unauthorized modification. |
| Authenticity | Confirming that information or an entity is genuine. |
| Non-Repudiation | Providing evidence that helps prevent a party from credibly denying a particular action or communication. |
| Key Management | The secure generation, storage, distribution, rotation, and destruction of cryptographic keys. |
| Key Rotation | Replacing cryptographic keys periodically or when required. |
| Key Escrow | An arrangement in which a trusted party holds a copy of cryptographic keys under defined conditions. |
| Perfect Forward Secrecy (PFS) | A property ensuring that compromise of a long-term key does not expose previously established session keys. |
| Random Number Generator (RNG) | A mechanism used to generate random values. |
| Cryptographic Randomness | Randomness suitable for security-sensitive cryptographic operations. |

## 9. Common Cryptographic Abbreviations

| Abbreviation | Meaning |
|---|---|
| AES | Advanced Encryption Standard |
| RSA | Rivest-Shamir-Adleman |
| ECC | Elliptic Curve Cryptography |
| SHA | Secure Hash Algorithm |
| HMAC | Hash-Based Message Authentication Code |
| PKI | Public Key Infrastructure |
| CA | Certificate Authority |
| CRL | Certificate Revocation List |
| OCSP | Online Certificate Status Protocol |
| TLS | Transport Layer Security |
| SSL | Secure Sockets Layer |
| HTTPS | Hypertext Transfer Protocol Secure |
| SSH | Secure Shell |
| VPN | Virtual Private Network |
| DLP | Data Loss Prevention |
| GDPR | General Data Protection Regulation |
| DPO | Data Protection Officer |
| E2EE | End-to-End Encryption |
| FDE | Full Disk Encryption |

## 10. Key Takeaways

- Cryptography protects information through encryption, hashing, and digital signatures.
- Symmetric and asymmetric encryption serve different security purposes.
- Hashing supports data integrity verification and secure password storage when appropriate password-hashing algorithms are used.
- Digital certificates help establish trust in online communication.
- TLS protects information transmitted between systems.
- Data protection includes confidentiality, integrity, availability, and appropriate handling of personal information.
- GDPR establishes important requirements for personal data processing within the European Union.
- Cryptographic keys must be generated, stored, and managed securely.
- Encryption does not replace access control, backups, or other security measures.

## 11. References

- [NIST Cryptography Standards and Guidelines](https://csrc.nist.gov/)
- [NIST Computer Security Resource Center](https://csrc.nist.gov/publications)
- [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
- [European Commission - Data Protection](https://commission.europa.eu/law/law-topic/data-protection_en)
- [GDPR Official Text](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [Let's Encrypt Documentation](https://letsencrypt.org/docs/)
- [OpenSSL Documentation](https://docs.openssl.org/)
