
# 05 — Cybersecurity Fundamentals

Cybersecurity is the practice of protecting computers, networks, applications, systems, and data against unauthorized access, attacks, damage, and disruption.

Before specializing in penetration testing, defensive security, cloud security, or another cybersecurity field, you need to understand the fundamental principles behind information security.

This phase introduces the concepts, terminology, threats, and security practices used across the cybersecurity industry.

## Important: Cybersecurity Is More Than Hacking

Cybersecurity is a broad field. Ethical hacking and penetration testing are only two parts of it.

Security professionals also work in:

- Defensive Security and SOC Operations.
- Digital Forensics and Incident Response (DFIR).
- Security Engineering.
- Application and Web Security.
- Cloud Security.
- Malware Analysis and Reverse Engineering.
- Governance, Risk, and Compliance (GRC).
- AI and LLM Security.

You do not need to master every specialization. However, understanding the fundamentals will help you choose a direction and communicate with professionals in other security roles.

## Learning Objectives

By completing this phase, you should be able to:

- Explain the purpose of cybersecurity.
- Understand the CIA Triad.
- Differentiate threats, vulnerabilities, risks, and exploits.
- Understand authentication and authorization.
- Explain basic cryptography concepts.
- Recognize common cyberattacks.
- Understand security controls and defense in depth.
- Explain vulnerability management.
- Understand the basics of incident response.
- Recognize the importance of ethics and legal authorization.

## 1. Introduction to Cybersecurity

Study these concepts:

- What is cybersecurity?
- Cybersecurity vs. information security.
- Why organizations need cybersecurity.
- Assets and sensitive information.
- Attack surfaces.
- Threat actors.
- Common cybersecurity roles.
- Security policies and procedures.
- The difference between offensive and defensive security.

### Important Terminology

| Term | Meaning |
|---|---|
| Asset | Something valuable that needs protection |
| Threat | A potential cause of harm |
| Vulnerability | A weakness that could be exploited |
| Exploit | A technique or code that takes advantage of a vulnerability |
| Risk | The potential impact and likelihood of harm |
| Attack surface | All the possible points where a system could be attacked |
| Security control | A measure used to reduce security risks |
| Incident | An event that affects or threatens security |

**Important:** A vulnerability is not the same as a threat or an exploit. Learn to distinguish these terms because they are used throughout cybersecurity.

## 2. The CIA Triad

The CIA Triad represents three fundamental security principles.

### Confidentiality

Information should only be accessible to authorized individuals.

Examples:
- Encryption.
- Access control.
- Authentication.
- Data classification.

### Integrity

Information should remain accurate and protected against unauthorized modification.

Examples:
- Cryptographic hashes.
- Digital signatures.
- File integrity monitoring.
- Access restrictions.

### Availability

Systems and information should remain accessible when authorized users need them.

Examples:
- Backups.
- Redundancy.
- Disaster recovery.
- Protection against denial-of-service attacks.

**Practical question:** What happens to confidentiality, integrity, and availability when a company's database is stolen, modified, or made inaccessible?

## 3. Authentication, Authorization, and Accounting

Understand the difference between these three concepts.

### Authentication

Verifies who a user or system is.

Examples:
- Passwords.
- Multi-factor authentication (MFA).
- Security keys.
- Biometrics.

### Authorization

Determines what an authenticated user is allowed to access or do.

Examples:
- File permissions.
- Role-based access control (RBAC).
- Administrator privileges.
- Least privilege.

### Accounting

Records activities so they can be reviewed and audited.

Examples:
- Login logs.
- Access logs.
- Audit trails.
- Security monitoring.

### Important Security Principles

- Least privilege.
- Need-to-know access.
- Separation of duties.
- Multi-factor authentication.
- Strong password management.
- Secure account recovery.

## 4. Common Cyber Threats and Attacks

Learn how common attacks work conceptually and how organizations defend against them.

### Social Engineering

- Phishing.
- Spear phishing.
- Business Email Compromise (BEC).
- Vishing.
- Smishing.
- Impersonation.

### Malware

- Viruses.
- Worms.
- Trojans.
- Ransomware.
- Spyware.
- Rootkits.
- Keyloggers.

### Network Attacks

- Denial of Service (DoS).
- Distributed Denial of Service (DDoS).
- Man-in-the-Middle (MitM).
- ARP spoofing.
- DNS spoofing.
- Session hijacking.

### Application Attacks

- SQL Injection.
- Cross-Site Scripting (XSS).
- Cross-Site Request Forgery (CSRF).
- Authentication weaknesses.
- Insecure file uploads.
- Broken access control.

### Password Attacks

- Brute force.
- Dictionary attacks.
- Password spraying.
- Credential stuffing.
- Password reuse.

**Important:** Learn the underlying weakness and defensive measures, not just the attack names. Understanding why an attack succeeds is more valuable than memorizing terminology.

## 5. Cryptography Fundamentals

Cryptography helps protect information and communication.

Study:

### Hashing

- What is hashing?
- SHA-256.
- File integrity verification.
- Hash collisions.
- Why password storage requires specialized password-hashing algorithms.

### Symmetric Encryption

- One shared secret key is used for encryption and decryption.
- Examples: AES.

### Asymmetric Encryption

- Uses a public key and a private key.
- Understand the basic purpose of RSA and elliptic-curve cryptography.

### Digital Signatures

- Authenticity.
- Integrity.
- Non-repudiation.

### TLS and HTTPS

- Why encrypted communication matters.
- Certificates.
- Public Key Infrastructure (PKI).
- Basic TLS handshake concepts.

**Important distinctions:**

- Encoding is not encryption.
- Hashing is not encryption.
- Encryption is designed to be reversible with the appropriate key.
- A hash is not normally reversible to recover the original input.

Never use plain SHA-256 alone to store user passwords. Learn about Argon2id, bcrypt, and scrypt.

## 6. Security Controls and Defense in Depth

Security controls reduce the likelihood or impact of security incidents.

### Types of Controls

**Administrative controls**
- Security policies.
- Employee awareness training.
- Access management procedures.
- Risk assessments.

**Technical controls**
- Firewalls.
- Antivirus and Endpoint Detection and Response (EDR).
- Encryption.
- Multi-factor authentication.
- Intrusion Detection and Prevention Systems (IDS/IPS).

**Physical controls**
- Locks.
- Security cameras.
- Access cards.
- Physical security barriers.

### Defense in Depth

Understand why organizations use multiple layers of security rather than depending on one security product.

Study:
- Network segmentation.
- Endpoint protection.
- Identity security.
- Secure configurations.
- Monitoring and logging.
- Backup and recovery.

## 7. Vulnerability Management

Understand how organizations identify and manage security weaknesses.

Topics:

- Vulnerability discovery.
- Vulnerability assessment.
- Vulnerability scanning.
- Common Vulnerabilities and Exposures (CVE).
- Common Vulnerability Scoring System (CVSS).
- Security patches.
- Configuration weaknesses.
- Remediation and verification.
- Risk prioritization.

### Important Concepts

**CVE:** A public identifier assigned to a disclosed cybersecurity vulnerability.

**CVSS:** A framework for communicating vulnerability severity.

**Important:** A high CVSS score does not automatically mean a vulnerability is the highest priority in every organization. Business impact, exposure, and exploitability also matter.

## 8. Security Monitoring and Incident Response

Learn the basic defensive workflow.

### Security Monitoring

- System logs.
- Authentication logs.
- Network logs.
- Endpoint telemetry.
- Security alerts.
- Indicators of Compromise (IOCs).
- Security Information and Event Management (SIEM).

### Incident Response

Understand the main stages:

1. Preparation.
2. Detection and analysis.
3. Containment.
4. Eradication.
5. Recovery.
6. Lessons learned.

Study how security teams investigate suspicious activity, preserve evidence, and restore affected systems.

## 9. Cybersecurity Specializations

The fundamentals are shared, but the skills required become different as you specialize.

| Specialization | Main Focus |
|---|---|
| Penetration Testing | Finding and validating security weaknesses |
| Red Team | Simulating realistic adversary activity |
| Blue Team | Detecting, preventing, and responding to attacks |
| Purple Team | Improving collaboration between offensive and defensive teams |
| SOC Analyst | Monitoring alerts and investigating incidents |
| DFIR | Investigating incidents and analyzing digital evidence |
| Web Security | Protecting web applications and APIs |
| Cloud Security | Protecting cloud infrastructure and services |
| Malware Analysis | Understanding malicious software |
| AI Security | Protecting AI systems, models, and applications |
| GRC | Managing security risk, policies, and compliance |

**Recommended approach:** Explore different fields before choosing one. You can specialize later without needing to master every area first.

## Practical Exercises

### Exercise 1 — CIA Triad

For each scenario, identify the main security principle affected.

- [ ] A database containing private customer information is stolen.
- [ ] An attacker modifies financial records.
- [ ] A company website becomes unavailable.
- [ ] Explain which CIA principles could be affected in each scenario.

### Exercise 2 — Threats, Vulnerabilities, and Risks

- [ ] Explain the difference between a threat and a vulnerability.
- [ ] Find a publicly disclosed vulnerability in the NVD database.
- [ ] Identify the affected software.
- [ ] Explain the potential impact.
- [ ] Describe a possible mitigation.

Resource: https://nvd.nist.gov/

### Exercise 3 — Authentication and Authorization

- [ ] Explain authentication and authorization.
- [ ] Enable MFA on a test account.
- [ ] Compare a standard user account with an administrator account.
- [ ] Explain why least privilege matters.

### Exercise 4 — Cryptography

- [ ] Calculate a SHA-256 hash of a test file.
- [ ] Modify the file and calculate its hash again.
- [ ] Compare the two hashes.
- [ ] Explain why the values changed.
- [ ] Explain hashing versus encryption.

### Exercise 5 — Phishing Awareness

- [ ] Examine a publicly available phishing example.
- [ ] Identify suspicious sender information.
- [ ] Look for misleading links and urgent language.
- [ ] Identify possible indicators of impersonation.
- [ ] Explain how a user should report the message.

Never interact with suspicious links or attachments.

### Exercise 6 — Incident Response Scenario

Imagine that an employee reports an unexpected login notification.

Write a short incident report explaining:

- [ ] What information you would collect.
- [ ] How you would determine whether the login was legitimate.
- [ ] What containment actions might be appropriate.
- [ ] How you would preserve relevant evidence.
- [ ] How you would document the incident.

Use a fictional scenario. Do not investigate real accounts without authorization.

## Free Learning Resources

### 1. Microsoft — Security 101

https://github.com/microsoft/Security-101

- Beginner cybersecurity curriculum.
- CIA Triad and security concepts.
- Risk, threats, and controls.
- Identity, networking, and infrastructure security.
- Lessons, quizzes, and practical scenarios.

### 2. Cisco Networking Academy — Introduction to Cybersecurity

https://www.netacad.com/courses/introduction-to-cybersecurity

- Cybersecurity fundamentals.
- Common threats and vulnerabilities.
- Personal and organizational security.
- Cybersecurity career awareness.

Check the course page for current enrollment conditions.

### 3. NIST — Free and Low-Cost Cybersecurity Learning

https://www.nist.gov/itl/applied-cybersecurity/nice/free-and-low-cost-online-cybersecurity-learning-content

- Curated cybersecurity education resources.
- Beginner and advanced learning opportunities.
- Offensive and defensive training options.
- Career development resources.

### 4. OWASP Developer Guide — Security Fundamentals

https://devguide.owasp.org/en/02-foundations/01-security-fundamentals/

- Security principles.
- CIA Triad.
- Application security foundations.
- Secure software development concepts.

### 5. NIST National Vulnerability Database

https://nvd.nist.gov/

- Search publicly disclosed vulnerabilities.
- Understand CVE identifiers.
- Explore CVSS severity information.
- Learn how vulnerability information is documented.

### 6. CISA — Cybersecurity Resources

https://www.cisa.gov/

- Cybersecurity guidance.
- Threat and vulnerability information.
- Defensive security recommendations.
- Incident response and awareness resources.

## Recommended Practice Platforms

- TryHackMe: https://tryhackme.com/
- Hack The Box Academy: https://academy.hackthebox.com/
- CyberDefenders: https://cyberdefenders.org/
- OWASP Web Security Academy: https://portswigger.net/web-security

Choose beginner-friendly exercises that match the topic you are studying. Some platforms have free and paid content.

## Ethics and Legal Considerations

Cybersecurity skills must be used responsibly.

- Only test systems you own or have explicit permission to assess.
- Respect the scope and rules of authorized labs and bug bounty programs.
- Never access, modify, or extract someone else's data without authorization.
- Do not use techniques against university, company, or public networks without permission.
- Protect sensitive information and preserve evidence responsibly.
- Follow applicable laws and platform rules.

Learning ethical hacking does not give you permission to test arbitrary systems.

## Completion Checklist

- [ ] I understand the purpose of cybersecurity.
- [ ] I can explain the CIA Triad.
- [ ] I understand threats, vulnerabilities, exploits, and risks.
- [ ] I understand authentication and authorization.
- [ ] I know the differences between hashing and encryption.
- [ ] I recognize common cyber threats and attacks.
- [ ] I understand security controls and defense in depth.
- [ ] I understand vulnerability management basics.
- [ ] I understand the incident response process.
- [ ] I can identify different cybersecurity specializations.
- [ ] I completed the practical exercises.
- [ ] I understand the importance of authorized security testing.

## Next Phase

**06 — Ethical Hacking and Penetration Testing**

Learn the penetration testing methodology, reconnaissance, enumeration, vulnerability assessment, exploitation fundamentals, reporting, and responsible security testing.
