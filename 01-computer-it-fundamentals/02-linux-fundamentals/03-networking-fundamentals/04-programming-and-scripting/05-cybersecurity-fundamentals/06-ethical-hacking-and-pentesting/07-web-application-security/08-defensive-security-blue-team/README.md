
# 08 - Defensive Security and Blue Team

## Introduction

Defensive Security focuses on protecting systems, networks, applications, and data against cyber threats.

Blue Team professionals monitor environments, identify suspicious activity, investigate security incidents, improve defenses, and help organizations reduce risk.

This phase introduces security operations, log analysis, threat detection, incident response, endpoint security, network monitoring, and digital forensics fundamentals.

**Important:** Defensive security is a broad specialization. You do not need to master every tool or technology listed here. Your depth should depend on your intended career path, such as SOC Analyst, Detection Engineer, Incident Responder, DFIR Analyst, or Security Engineer.

Understanding defensive security is also useful for penetration testers and Purple Team professionals because it helps explain how attacks are detected and prevented.

## Learning Objectives

By the end of this phase, you should be able to:

- Explain the responsibilities of a Blue Team.
- Understand basic Security Operations Center (SOC) workflows.
- Read and interpret system and security logs.
- Identify suspicious network and endpoint activity.
- Understand SIEM and EDR technologies.
- Explain the incident response lifecycle.
- Understand threat intelligence and MITRE ATT&CK.
- Perform basic security investigations in training environments.
- Explain common defensive security controls.

## 1. Security Operations Center (SOC)

A Security Operations Center is a team or function responsible for monitoring and responding to security threats.

### Topics

- What is a SOC?
- SOC roles and responsibilities
- SOC Analyst Level 1, 2, and 3
- Alert triage
- Security monitoring
- Incident escalation
- False positives and false negatives
- Security events vs security incidents
- Detection and response workflows
- Security policies and procedures

### Practical Exercises

- Review sample security alerts.
- Decide whether an alert requires investigation.
- Identify relevant evidence.
- Write a short incident summary.
- Practice distinguishing false positives from suspicious activity.

## 2. Log Analysis and Monitoring

Logs provide records of activities performed by systems, applications, users, and network services.

### Topics

- What are logs?
- Log sources and log formats
- Authentication logs
- System logs
- Application logs
- Network logs
- Firewall logs
- Web server logs
- Windows Event Logs
- Linux authentication logs
- Failed login attempts
- Suspicious processes
- Unusual network connections
- Log correlation
- Time synchronization and timestamps

### Linux Log Locations

Understand common locations such as:

- /var/log/auth.log
- /var/log/syslog
- /var/log/kern.log
- /var/log/

Log locations vary between distributions and logging configurations.

### Windows Logging

Study:

- Windows Event Viewer
- Security logs
- System logs
- Application logs
- Windows authentication events
- PowerShell logging
- Sysmon fundamentals

### Practical Exercises

- Inspect Linux authentication logs.
- Identify failed login attempts.
- Examine Windows Event Viewer.
- Review sample web server logs.
- Identify suspicious patterns in authentication activity.

## 3. SIEM Fundamentals

Security Information and Event Management (SIEM) systems collect, normalize, correlate, and analyze security events.

### Topics

- What is a SIEM?
- Log collection and ingestion
- Log normalization
- Search and filtering
- Event correlation
- Detection rules
- Alert generation
- Dashboards
- Incident investigation
- SIEM limitations

### Recommended Tools

- Splunk
- Elastic Security
- Microsoft Sentinel
- Wazuh

### Practical Exercises

- Import sample logs into a SIEM.
- Search for failed authentication events.
- Create a basic detection rule.
- Investigate a generated alert.
- Build a simple security dashboard.

**Note:** Some platforms offer free training or limited free features, while other functionality may require a paid license or cloud subscription. Check current terms before setting up a lab.

## 4. Endpoint Security and EDR

Endpoint security protects computers, servers, and other devices.

### Topics

- Endpoint Detection and Response (EDR)
- Antivirus and anti-malware
- Host-based firewalls
- Endpoint monitoring
- Process monitoring
- Persistence mechanisms
- Suspicious file activity
- Application control
- System hardening
- Patch management
- Device security

### Recommended Tools and Technologies

- Microsoft Defender
- Sysmon
- Wazuh
- Windows Security
- Linux security tools

### Practical Exercises

- Inspect running processes.
- Review startup applications.
- Examine suspicious process behavior in a lab.
- Review endpoint security alerts.
- Understand how endpoint monitoring detects malicious activity.

## 5. Network Security Monitoring

Network monitoring helps identify suspicious communication and potential attacks.

### Topics

- Network traffic analysis
- Packet capture
- DNS monitoring
- HTTP and HTTPS traffic
- Firewall logs
- IDS and IPS
- Network segmentation
- Suspicious outbound connections
- Network anomalies
- Lateral movement indicators
- Intrusion detection fundamentals

### Recommended Tools

- Wireshark
- Zeek
- Suricata
- Snort
- Security Onion

### Practical Exercises

- Analyze a PCAP file in Wireshark.
- Identify DNS queries and network connections.
- Inspect suspicious traffic in a training dataset.
- Understand basic IDS alerts.
- Explain how network segmentation reduces risk.

## 6. Threat Intelligence and MITRE ATT&CK

Threat intelligence helps security teams understand adversaries, their techniques, and potential indicators of compromise.

### Topics

- Threat intelligence fundamentals
- Indicators of Compromise (IOCs)
- Indicators of Attack (IOAs)
- IP addresses and domains
- File hashes
- Malware intelligence
- Threat actors and campaigns
- MITRE ATT&CK framework
- Tactics, techniques, and procedures (TTPs)
- Threat hunting fundamentals

### Recommended Resources

- MITRE ATT&CK: https://attack.mitre.org/
- VirusTotal: https://www.virustotal.com/
- AbuseIPDB: https://www.abuseipdb.com/
- URLhaus: https://urlhaus.abuse.ch/

**Important:** Threat intelligence sources can contain inaccurate, outdated, or context-dependent information. An IOC alone does not prove that a system is compromised. Verify findings using additional evidence.

### Practical Exercises

- Explore MITRE ATT&CK techniques.
- Research a publicly documented malware campaign.
- Examine sample indicators from a training dataset.
- Map observed behavior to relevant ATT&CK techniques.

## 7. Incident Response

Incident response is the structured process of handling cybersecurity incidents.

### Topics

- Incident identification
- Preparation
- Detection and analysis
- Containment
- Eradication
- Recovery
- Lessons learned
- Evidence preservation
- Incident documentation
- Communication and escalation

### Practical Exercises

- Investigate a simulated phishing incident.
- Build a basic incident timeline.
- Identify affected systems and accounts.
- Recommend containment measures.
- Write a short incident report.

### Recommended Reference

NIST Computer Security Incident Handling Guide:
https://csrc.nist.gov/pubs/sp/800/61/r2/final

Check NIST for newer publications and updates before relying on a specific revision.

## 8. Digital Forensics and Incident Response (DFIR)

DFIR combines forensic investigation with incident response.

### Topics

- Digital evidence
- Evidence integrity
- File metadata
- File hashes
- Disk forensics fundamentals
- Memory forensics fundamentals
- Timeline analysis
- Browser artifacts
- Windows forensic artifacts
- Linux forensic artifacts
- Network forensics
- Chain of custody
- Forensic reporting

### Recommended Tools

- Autopsy
- Volatility
- KAPE
- Velociraptor
- Plaso
- Wireshark

### Practical Exercises

- Analyze a forensic training image.
- Calculate and compare file hashes.
- Inspect file metadata.
- Build a basic investigation timeline.
- Write findings with supporting evidence.

**Important:** Perform forensic work on authorized copies or dedicated training datasets. Preserve original evidence and document any actions that could modify it.

## 9. Security Hardening and Prevention

Security hardening reduces the attack surface and helps prevent compromise.

### Topics

- Operating system hardening
- Secure configuration
- Patch management
- Least privilege
- Account security
- Multi-factor authentication
- Firewall configuration
- Network segmentation
- Secure remote access
- Backup strategies
- Encryption
- Vulnerability management
- Configuration monitoring
- Security baselines

### Practical Exercises

- Review a Linux system's security configuration.
- Inspect Windows security settings.
- Identify unnecessary services.
- Review user permissions.
- Create a basic system-hardening checklist.

## 10. Detection Engineering

Detection engineering focuses on creating, testing, and improving security detections.

### Topics

- Detection logic
- Detection rules
- Event correlation
- Log sources
- Alert quality
- False positive reduction
- Detection coverage
- Sigma rules
- YARA fundamentals
- MITRE ATT&CK mapping
- Detection testing

### Recommended Resources

- Sigma: https://sigmahq.io/
- YARA: https://virustotal.github.io/yara/
- MITRE ATT&CK: https://attack.mitre.org/

### Practical Exercises

- Read an existing Sigma rule.
- Understand what behavior it detects.
- Write a simple detection rule using sample logs.
- Explain the expected false positives.
- Map the detection to an ATT&CK technique.

## 11. Practice Labs and Learning Platforms

Use legal training environments and datasets.

### Recommended Resources

1. CyberDefenders:
   https://cyberdefenders.org/

2. LetsDefend:
   https://letsdefend.io/

3. Blue Team Labs Online:
   https://blueteamlabs.online/

4. Splunk Training:
   https://www.splunk.com/en_us/training.html

5. Microsoft Learn:
   https://learn.microsoft.com/

6. Security Onion:
   https://securityonionsolutions.com/

7. Wazuh Documentation:
   https://documentation.wazuh.com/

8. MITRE ATT&CK:
   https://attack.mitre.org/

**Learning recommendation:** Start with basic log analysis and SOC alert triage. Then move to SIEM investigations, endpoint monitoring, and incident response.

Check the current availability and free/paid limitations of each platform.

## 12. Suggested Projects

### Project 1: Linux Security Log Analyzer

- Collect sample authentication logs.
- Identify failed login attempts.
- Count suspicious events.
- Write a Python script to summarize findings.
- Document limitations and false positives.

### Project 2: Home SIEM Lab

- Deploy a lightweight SIEM in an isolated lab.
- Collect logs from a test machine.
- Create a basic detection rule.
- Generate test events.
- Investigate the resulting alerts.

### Project 3: Network Traffic Investigation

- Analyze an authorized PCAP dataset.
- Identify DNS and HTTP activity.
- Look for suspicious communication patterns.
- Write an investigation report.

### Project 4: Incident Response Report

- Use a simulated incident.
- Build a timeline.
- Identify affected assets.
- Document evidence.
- Recommend containment and recovery actions.

### Project 5: Detection Rule Development

- Select a suspicious behavior.
- Identify the required log source.
- Create a basic Sigma detection.
- Test it against sample events.
- Explain false positives and limitations.

## 13. Specialization Guidance

Blue Team knowledge supports several career paths.

### SOC Analyst

Focus on:

- Alert triage
- SIEM
- Log analysis
- Windows and Linux events
- Network monitoring
- Incident escalation

### DFIR Analyst

Focus on:

- Digital forensics
- Memory and disk analysis
- Timeline construction
- Evidence preservation
- Incident investigation
- Forensic reporting

### Detection Engineer

Focus on:

- SIEM queries
- Sigma
- YARA
- Detection logic
- MITRE ATT&CK
- Detection testing and tuning

### Security Engineer

Focus on:

- System hardening
- Network security
- Endpoint protection
- Security architecture
- Automation and scripting
- Vulnerability management

### Purple Team

Focus on:

- Understanding offensive techniques
- Understanding defensive detections
- Testing detection coverage
- Improving security controls
- Collaborating between Red and Blue Teams

**Important:** Purple Team work requires understanding both offensive and defensive security. It is not simply learning every tool used by Red and Blue Teams.

## 14. Legal and Ethical Requirements

- Only monitor systems and networks you are authorized to access.
- Use isolated environments for security experiments.
- Do not access private data without permission.
- Preserve evidence when investigating incidents.
- Follow organizational policies and applicable laws.
- Handle logs and security data as potentially sensitive information.

## 15. Completion Checklist

Before considering this phase complete, make sure you can:

- [ ] Explain what a SOC does.
- [ ] Understand basic security alert triage.
- [ ] Read common Linux and Windows logs.
- [ ] Explain SIEM and EDR.
- [ ] Analyze basic network traffic with Wireshark.
- [ ] Understand MITRE ATT&CK.
- [ ] Explain the incident response lifecycle.
- [ ] Understand basic digital forensics concepts.
- [ ] Explain system hardening and least privilege.
- [ ] Understand basic Sigma and YARA use cases.
- [ ] Complete beginner-level Blue Team labs.
- [ ] Produce a basic incident investigation report.

## Next Steps

The eight core learning phases are now complete.

Continue with the repository's practical projects section:

[Projects](../projects/README.md)

Then review the repository structure, documentation, learning sequence, and resource links.
