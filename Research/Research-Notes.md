# Technical Research: ToolShell Attacks on Microsoft SharePoint Server

## 1. Introduction

In July 2025, Microsoft SharePoint Server became the target of a series of cyberattacks known as ToolShell.

These attacks involved security vulnerabilities that allowed attackers to gain unauthorized access to vulnerable on-premises SharePoint servers and execute malicious code.

SharePoint is widely used by organizations to store documents, manage information, and support collaboration. Because these systems may contain sensitive business information, a successful attack can create serious security risks.

This research examines the background of the ToolShell attacks, the vulnerabilities involved, the attack process, their security impact, and possible defensive measures.

This project was completed as the final project for Harvard's CS50's Introduction to Cybersecurity course.

## 2. Background and Affected Systems

Microsoft SharePoint is a platform used by organizations to manage documents, websites, and internal collaboration.

The incident primarily affected on-premises SharePoint Server installations. These are servers installed and managed within an organization's own infrastructure.

The affected products included:

- Microsoft SharePoint Server Subscription Edition
- Microsoft SharePoint Server 2019
- Microsoft SharePoint Enterprise Server 2016

SharePoint Online, which is part of Microsoft 365, was not affected by this specific vulnerability chain.

Internet-facing SharePoint servers were particularly exposed because attackers could reach them remotely.

## 3. Timeline of the Incident

The incident developed during July 2025.

- **July 7, 2025:** Early exploitation attempts involving related SharePoint vulnerabilities were observed.
- **July 8, 2025:** Microsoft disclosed and released updates for CVE-2025-49704 and CVE-2025-49706.
- **July 18, 2025:** Active exploitation of a new variation of the ToolShell exploit chain was identified.
- **July 19, 2025:** Microsoft released emergency security guidance and updates addressing the newly identified vulnerabilities.
- **July 22, 2025:** Microsoft published additional technical information about the attacks and observed threat actors.

The timeline shows how quickly a vulnerability can become a serious security incident when attackers actively exploit exposed systems.

## 4. Vulnerability Analysis

Two important vulnerabilities were associated with the July 2025 ToolShell attacks.

### 4.1 CVE-2025-53770

CVE-2025-53770 is a critical remote code execution vulnerability affecting Microsoft SharePoint Server.

It is related to the deserialization of untrusted data. Insecure handling of serialized data can allow an attacker to execute arbitrary code on a vulnerable server.

The vulnerability received a CVSS score of 9.8, indicating critical severity.

Microsoft identified it as a patch bypass related to the earlier CVE-2025-49704 vulnerability.

### 4.2 CVE-2025-53771

CVE-2025-53771 is a related vulnerability involving improper path restrictions, also described as path traversal.

It received a CVSS score of 6.3.

Microsoft identified it as a patch bypass related to the earlier CVE-2025-49706 vulnerability.

Together, these vulnerabilities demonstrated how attackers can continue exploiting systems when security fixes do not fully address related weaknesses.

## 5. Understanding the Attack Process

The ToolShell attacks targeted internet-facing SharePoint servers.

At a high level, the attack process involved several stages:

1. **Target Identification:** Attackers identified exposed SharePoint servers.
2. **Initial Request:** Specially crafted HTTP POST requests were sent to the ToolPane endpoint.
3. **Vulnerability Exploitation:** Security weaknesses were exploited to bypass authentication protections and achieve remote code execution.
4. **Code Execution:** Malicious code was executed within the SharePoint server environment.
5. **Post-Exploitation:** Attackers attempted to maintain access, collect sensitive information, and interact with other systems.

The IIS worker process, `w3wp.exe`, was involved in observed activity. This is a legitimate Windows process used by Internet Information Services (IIS) to run web applications. Its presence alone does not indicate malicious activity.

## 6. Post-Exploitation Activities

After successfully compromising a SharePoint server, attackers performed different activities depending on the campaign.

Microsoft reported several techniques, including:

### Web Shell Deployment

In some observed attacks, attackers deployed a web shell named `spinstall0.aspx`.

A web shell is a malicious server-side script that can provide attackers with a way to interact with a compromised web server.

However, not every investigated environment contained this specific file. Security teams should therefore investigate suspicious behavior rather than relying on a single filename.

### MachineKey Theft

Attackers attempted to obtain ASP.NET MachineKeys.

These cryptographic keys are important for protecting and validating application data. If stolen, they may allow attackers to forge authentication-related data and maintain unauthorized access.

### Credential Access and Lateral Movement

Some observed attacks involved attempts to collect credentials and move to other systems within the organization's network.

This demonstrates how compromising one internet-facing server can create risks for an organization's wider infrastructure.

### Ransomware Activity

Microsoft also reported ransomware-related activity associated with the threat actor Storm-2603.

These activities included attempts to move through compromised networks and deploy ransomware.

Not all victims experienced the same post-exploitation activities.

## 7. Security Impact

The ToolShell incident demonstrates risks to the three main principles of information security.

### Confidentiality

Attackers could potentially access private documents, credentials, and other sensitive organizational information.

### Integrity

Unauthorized code execution and access to server resources could allow attackers to modify files, settings, or other system components.

### Availability

Ransomware and other malicious activities could interrupt services and affect business operations.

The incident shows that a compromised server can create security risks beyond the original system.

## 8. Defensive Measures and Recommendations

Organizations should use several security measures to reduce the risk of similar incidents.

### Security Updates

Install the latest supported Microsoft SharePoint security updates as soon as possible.

### Network Isolation

Temporarily isolate potentially vulnerable or compromised servers from the internet and internal networks when necessary.

### Compromise Assessment

Investigate servers for signs of unauthorized access before assuming that installing a security update has resolved the incident.

### MachineKey Rotation

After assessing and patching affected systems, rotate ASP.NET MachineKeys according to Microsoft's recovery guidance and restart IIS.

### Monitoring and Detection

Monitor suspicious HTTP requests, unexpected processes, unusual file creation, and signs of unauthorized access.

### Endpoint Protection

Enable and properly configure the Antimalware Scan Interface (AMSI) and use endpoint detection and response solutions.

### Network Security

Use network segmentation and the principle of least privilege to limit the potential impact of a compromised server.

## 9. Connection to CS50 Cybersecurity

This research connects to several topics covered in Harvard's CS50's Introduction to Cybersecurity.

**Securing Systems:** The incident demonstrates the importance of protecting internet-facing servers and monitoring system activity.

**Securing Software:** The vulnerabilities show how software weaknesses can allow unauthorized code execution.

**Securing Data:** The potential theft of credentials, cryptographic keys, and sensitive documents highlights the importance of protecting information.

**Preserving Privacy:** Unauthorized access to organizational information can expose private and confidential data.

These connections demonstrate how the concepts covered in the course apply to real-world security incidents.

## 10. Conclusion

The ToolShell attacks demonstrate how vulnerabilities in widely used enterprise software can create serious security risks.

The incident also shows that installing security updates is only one part of responding to a cyberattack. Organizations must investigate possible compromises, monitor suspicious activity, and take additional recovery measures.

Understanding incidents like ToolShell helps cybersecurity students recognize the importance of secure software development, system protection, and incident response.

## 11. References

1. Microsoft Security Blog – Disrupting Active Exploitation of On-Premises SharePoint Vulnerabilities (July 22, 2025).
   https://www.microsoft.com/en-us/security/blog/2025/07/22/disrupting-active-exploitation-of-on-premises-sharepoint-vulnerabilities/

2. CERT-EU – Critical Vulnerabilities in Microsoft SharePoint.
   https://cert.europa.eu/publications/security-advisories/2025-027

3. Canadian Centre for Cyber Security – Threat Detection for SharePoint Vulnerabilities.
   https://www.cyber.gc.ca/en/news-events/threat-detection-sharepoint-vulnerabilities

4. CERT-EU – Joint Statement on SharePoint Vulnerabilities.
   https://cert.europa.eu/blog/sharepoint-vulnerabilities-joint-statement

5. Cybersecurity and Infrastructure Security Agency (CISA) – Malware Analysis Report Associated with Microsoft SharePoint Vulnerabilities.
   https://www.cisa.gov/

6. MITRE ATT&CK – SharePoint ToolShell Exploitation Campaign.
   https://attack.mitre.org/campaigns/C0058/

## 12. Project Information

- **Author:** Amir Mohammad Taji
- **Institution:** Azad University of Shahrekord
- **Course:** Harvard CS50's Introduction to Cybersecurity
- **Project Type:** Academic Cybersecurity Research
- **Research Topic:** Microsoft SharePoint ToolShell Attacks
- **Incident Period:** July 2025
- **Project Year:** 2026

## Disclaimer

This project is intended for educational and research purposes. It focuses on understanding a real-world cybersecurity incident, its technical implications, and defensive security practices. It does not provide instructions for exploiting vulnerable systems.
