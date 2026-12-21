# Cryptography and Encryption

## 1. What is Cryptography?

Cryptography is the practice of protecting information by using mathematical techniques and algorithms to secure communication and data.

It helps ensure that information remains confidential, has not been modified without authorization, and can be verified as authentic.

Cryptography is widely used in computer systems, online communication, financial transactions, and information security.

**Main purposes of cryptography:**
- Confidentiality – protecting information from unauthorized access.
- Integrity – ensuring that information has not been modified without authorization.
- Authentication – verifying the identity of users, systems, or communication partners.
- Non-repudiation – providing evidence that a specific action or communication originated from a particular party.

## 2. What is Encryption?

Encryption is the process of converting readable information, known as plaintext, into an unreadable format called ciphertext using an encryption algorithm and a key.

The purpose of encryption is to prevent unauthorized individuals from understanding sensitive information.

Decryption is the reverse process, in which ciphertext is converted back into readable plaintext using the appropriate key.

**Example:**

A user sends a confidential message over the internet. Encryption transforms the message into ciphertext so that unauthorized parties cannot easily understand its contents.

### Important Terms

- Plaintext – the original readable information.
- Ciphertext – the encrypted, unreadable information.
- Encryption algorithm – the mathematical method used to encrypt data.
- Encryption key – information used by an algorithm to encrypt or decrypt data.
- Decryption – the process of converting ciphertext back into plaintext.

## 3. Symmetric Encryption

Symmetric encryption is a type of encryption in which the same secret key is used for both encryption and decryption.

Both communicating parties must have access to the same secret key and protect it from unauthorized access.

### How It Works

1. A sender has readable information (plaintext).
2. The encryption algorithm uses a secret key to encrypt the information.
3. The encrypted information (ciphertext) is sent to the recipient.
4. The recipient uses the same secret key to decrypt the information.

### Common Symmetric Encryption Algorithms

**AES (Advanced Encryption Standard)**

AES is a widely used symmetric encryption algorithm that supports key sizes of 128, 192, and 256 bits.

It is used to protect data in applications, storage systems, and network communication.

**ChaCha20**

ChaCha20 is a modern symmetric stream cipher used in various security protocols and applications.

### Advantages

- High performance.
- Suitable for encrypting large amounts of data.
- Efficient for storage and network communication.

### Disadvantages

- The secret key must be shared securely.
- Key management becomes more difficult when many users communicate.

## 4. Asymmetric Encryption

Asymmetric encryption uses a pair of mathematically related keys:

- Public Key – can be shared with other people.
- Private Key – must remain secret and protected.

Information encrypted with a recipient's public key can generally be decrypted only using the corresponding private key.

Asymmetric cryptography can also support digital signatures, although signing and encryption are different operations.

### How It Works

1. A recipient generates a public and private key pair.
2. The recipient shares the public key.
3. A sender uses the recipient's public key for encryption.
4. The recipient uses their private key for decryption.

### Common Asymmetric Algorithms

**RSA**

RSA is a widely known public-key cryptographic algorithm used for encryption and digital signatures.

**Elliptic Curve Cryptography (ECC)**

ECC is based on mathematical operations involving elliptic curves and can provide strong security with relatively small key sizes.

**Advantages:**
- Public keys can be shared openly.
- Supports secure key establishment and digital signatures.
- Helps establish secure communication between parties.

**Disadvantages:**
- Generally slower than symmetric encryption.
- Requires careful key management.
- More computationally expensive for large amounts of data.

## 5. Symmetric vs. Asymmetric Encryption

| Feature | Symmetric | Asymmetric |
|---|---|---|
| Number of keys | One shared secret key | Public and private key pair |
| Performance | Generally faster | Generally slower |
| Key sharing | Secret key must be shared securely | Public key can be shared openly |
| Main uses | Data encryption | Key establishment and digital signatures |
| Examples | AES, ChaCha20 | RSA, ECC |

Modern security systems often combine both methods to achieve efficient and secure communication.

## 6. Hashing

Hashing is the process of converting input data into a fixed-length output called a hash value or digest.

A cryptographic hash function is designed to make it computationally difficult to recover the original input from its hash.

Unlike encryption, hashing is not designed to be reversed through decryption.

### Properties of Cryptographic Hash Functions

- Deterministic – the same input produces the same hash.
- Fixed-length output – the output has a defined length.
- One-way – recovering the original input should be computationally difficult.
- Collision resistance – it should be difficult to find two different inputs that produce the same hash.
- Avalanche effect – a small change in input should produce a significantly different hash.

### Common Hashing Algorithms

**SHA-256**

Part of the SHA-2 family, SHA-256 produces a 256-bit hash value.

It is widely used for integrity verification and other security applications.

**SHA-3**

A cryptographic hash function family designed using a different construction from SHA-2.

**MD5**

MD5 produces a 128-bit hash value but is considered cryptographically broken because of known collision weaknesses. It should not be used for security-sensitive integrity or authentication purposes.

### Password Hashing

Passwords should not be stored as plaintext.

Systems should use dedicated password hashing algorithms such as Argon2id, bcrypt, or scrypt, together with unique salts.

A salt is random data added to a password before hashing. It helps prevent attackers from efficiently using precomputed hash databases.

## 7. Encryption vs. Hashing

Encryption and hashing are both important cryptographic techniques, but they serve different purposes.

| Feature | Encryption | Hashing |
|---|---|---|
| Main purpose | Confidentiality | Integrity verification |
| Uses a key | Yes | Not normally |
| Reversible | Yes, with the appropriate key | Designed to be one-way |
| Output | Ciphertext | Hash value |
| Example | AES | SHA-256 |

Encryption protects information from being read by unauthorized parties, while hashing helps verify data integrity.

## 8. Digital Signatures

A digital signature is a cryptographic mechanism used to verify the authenticity and integrity of digital information.

It also provides evidence that a message or document was signed using the private key associated with a particular public key.

### How Digital Signatures Work

1. The sender creates a digital signature using their private key and a digital signature algorithm.
2. The signed message or document is sent to the recipient.
3. The recipient uses the sender's public key to verify the signature.
4. Successful verification confirms that the signature is valid for the received data and the corresponding public key.

### Benefits of Digital Signatures

- Verify the authenticity of signed information.
- Help detect unauthorized modifications.
- Support non-repudiation.
- Improve trust in digital communication.

Digital signatures are commonly used in software distribution, electronic documents, and secure communication.

## 9. Digital Certificates

A digital certificate is an electronic document that connects an identity, such as a website or organization, with a public key.

Certificates are commonly issued and digitally signed by trusted Certificate Authorities (CAs).

A digital certificate may contain:

- The identity of the certificate holder.
- The public key.
- The certificate issuer.
- The validity period.
- A unique serial number.
- The Certificate Authority's digital signature.

### Why Are Digital Certificates Important?

Digital certificates help users and systems verify the identity associated with a public key.

They are widely used to establish trust in secure websites and encrypted communication.

## 10. Public Key Infrastructure (PKI)

Public Key Infrastructure (PKI) is a framework of technologies, policies, and processes used to create, manage, distribute, validate, and revoke digital certificates and public keys.

PKI helps establish trust between users, devices, and services.

### Main PKI Components

**Certificate Authority (CA)**

A trusted organization or system that issues and digitally signs certificates.

**Registration Authority (RA)**

An entity that verifies the identity of certificate applicants and may assist the Certificate Authority.

**Digital Certificates**

Electronic documents that associate identities with public keys.

**Certificate Revocation**

The process of invalidating a certificate before its scheduled expiration when it should no longer be trusted.

**Certificate Repository**

A location where certificates and related information can be published and accessed.

### Importance of PKI

- Establishes trust in digital identities.
- Supports secure communication.
- Enables digital signatures.
- Helps manage public keys and certificates.
- Supports authentication and data protection.

## 11. TLS and SSL

TLS stands for Transport Layer Security.

It is a cryptographic protocol designed to protect communication over networks by providing confidentiality, integrity, and authentication.

TLS is commonly used to secure communication between web browsers and websites.

SSL (Secure Sockets Layer) is the older predecessor of TLS. SSL is obsolete and should not be used.

### How TLS Works

During a TLS handshake, the client and server:

1. Negotiate the security parameters and cryptographic algorithms.
2. Establish or agree on shared session keys.
3. Authenticate the server, commonly using a digital certificate.
4. Establish a secure connection for encrypted communication.

Once the handshake is complete, application data can be transmitted using authenticated encryption.

### HTTPS

HTTPS stands for Hypertext Transfer Protocol Secure.

It is HTTP communication protected using TLS.

When a website uses HTTPS, the communication between the browser and the website is protected against many forms of interception and modification.

However, HTTPS does not automatically mean that a website is trustworthy or free from malicious content.

## 12. Data at Rest and Data in Transit

Cryptography is used to protect information in different states.

### Data at Rest

Data at rest refers to information stored on devices, servers, databases, or other storage systems.

Examples:
- Files stored on a computer.
- Database records.
- Backup files.
- Information stored on external drives.

Encryption at rest helps protect stored information if a storage device is lost, stolen, or accessed without authorization.

### Data in Transit

Data in transit refers to information moving between devices, systems, or networks.

Examples:
- Information sent through a web browser.
- Emails transmitted between servers.
- Communication between applications and databases.

Protocols such as TLS help protect data in transit.

## 13. Key Takeaways

- Cryptography uses mathematical techniques to protect information.
- Encryption converts plaintext into ciphertext to maintain confidentiality.
- Symmetric encryption uses one shared secret key.
- Asymmetric encryption uses a public and private key pair.
- Hashing produces a fixed-length digest and is designed to be one-way.
- Passwords should be protected using dedicated password hashing algorithms.
- Digital signatures help verify authenticity and integrity.
- Digital certificates associate identities with public keys.
- PKI provides a framework for managing digital certificates and trust.
- TLS protects communication over networks.
- HTTPS uses TLS to secure HTTP communication.
- Cryptography protects both data at rest and data in transit.

**Conclusion:** Cryptography is a fundamental part of modern cybersecurity. Encryption, hashing, digital signatures, certificates, and secure communication protocols work together to protect information, verify identities, and maintain trust in digital systems.
