# ToolShell: The 2025 Microsoft SharePoint Server Attacks

## About the Project

This project explores the ToolShell attacks targeting Microsoft SharePoint Server in July 2025.

The purpose of this research is to understand how attackers exploited security vulnerabilities, gained access to vulnerable servers, and potentially affected organizations.

This project was completed as the final project for **Harvard's CS50's Introduction to Cybersecurity** course.

## Research Objectives

- Understand the ToolShell vulnerability and its background.
- Explore the security weaknesses involved in the attacks.
- Analyze the attack process and post-exploitation activities.
- Understand the potential impact on confidentiality, integrity, and availability.
- Identify security measures that can help prevent similar attacks.

## Vulnerabilities

This research focuses on two important vulnerabilities:

- **CVE-2025-53770:** A critical remote code execution vulnerability affecting Microsoft SharePoint Server.
- **CVE-2025-53771:** A related vulnerability involving spoofing and path handling.

The project also discusses how these vulnerabilities relate to earlier security weaknesses.

## Attack Overview

The attacks targeted internet-facing SharePoint Server installations.

At a high level, the attack involved:

1. Targeting vulnerable SharePoint servers.
2. Sending specially crafted HTTP requests.
3. Exploiting security weaknesses to gain code execution.
4. Running malicious code on compromised servers.
5. Attempting to maintain access and collect sensitive information.

## Security Impact

The incident demonstrates potential risks to the three main principles of information security:

- **Confidentiality:** Unauthorized access to sensitive information.
- **Integrity:** Possible modification of files and system components.
- **Availability:** Potential disruption of services and business operations.

## Defensive Measures

Some important security recommendations discussed in this project include:

- Applying the latest supported SharePoint security updates.
- Investigating potentially compromised servers.
- Monitoring suspicious requests and processes.
- Reviewing web shells and other signs of compromise.
- Rotating ASP.NET MachineKeys when required.
- Using endpoint security tools and network monitoring.

## Connection to CS50

This project connects to several topics covered in CS50's Introduction to Cybersecurity, including:

- Securing Systems
- Securing Software
- Securing Data
- Privacy and Information Protection

## Presentation

The final presentation is available on YouTube:

[Watch the Project Presentation](https://youtu.be/jbfBix2aLAg)

## Course Information

- **Course:** CS50's Introduction to Cybersecurity
- **Institution:** Harvard University
- **Project Type:** Final Academic Project
- **Topic:** ToolShell and Microsoft SharePoint Server Attacks
- **Year:** 2026

## Author

**Amir Mohammad Taji**

Computer Engineering Student | Cybersecurity & Network Security

- GitHub: [@amirmohammadtaji](https://github.com/amirmohammadtaji)

## Disclaimer

This repository is intended for educational and research purposes. It focuses on understanding the incident, its security implications, and defensive measures.
