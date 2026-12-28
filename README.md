# Azure Cloud Security Automation

### Bachelor's Thesis – Microsoft Azure SIEM, SOAR & XDR Architecture for SME Security Automation

**Author:** Emanuel-Alin Dragoi  
**University:** Politehnica University of Timișoara  
**Field:** Computer Science  
**Focus:** Cloud Security, Security Operations, Incident Response & Automation

---

## Project Overview

This project presents the design, implementation and performance evaluation of a Microsoft Azure-based security automation architecture intended to improve security operations for Small and Medium-sized Enterprises (SMEs).

The solution integrates Security Information and Event Management (SIEM), Security Orchestration, Automation and Response (SOAR), and Extended Detection and Response (XDR) capabilities into a unified cloud-based security ecosystem.

The primary objective is to reduce manual investigation and response times, improve incident handling consistency, and minimize the operational impact of security incidents.

The architecture combines automated threat detection, external threat intelligence enrichment, AI-assisted analysis, API-driven remediation and Human-in-the-Loop (HITL) decision-making.

## Core Security Workflows

The implementation consists of four primary security automation playbooks:

### 1. SSH Brute-Force Detection & Automated IP Blocking

Detects repeated SSH authentication failures, investigates potential successful logins, terminates identified active sessions and automatically blocks malicious source IP addresses using Azure Network Security Groups (NSG).

**Response model:** Fully Autonomous.

### 2. Identity Protection – Human-in-the-Loop Response

Enriches suspicious sign-in events through geographical analysis, IP intelligence, VPN detection, VirusTotal and WHOIS. Generates detailed incident reports and provides analysts with interactive identity remediation options.

**Response model:** Automated Investigation + Human-in-the-Loop Remediation.

### 3. Endpoint Isolation – Automated Containment & Analyst Review

Integrates Microsoft Defender for Endpoint to automatically isolate endpoints following qualifying security alerts. Senior SOC analysts can maintain isolation for further investigation or release the device following validation.

**Response model:** Automated Containment + Human-in-the-Loop Recovery.

### 4. AI-Driven Phishing Incident Enrichment & Classification

Combines AI-based email analysis, IOC reputation checks, domain intelligence, domain lifecycle metadata and dynamic attachment analysis through Hybrid Analysis.

A weighted confidence-based decision engine routes benign cases without escalation, sends medium-confidence cases to a SOC Tier 1 analyst through Jira, and handles high-confidence phishing when the AI decision triggers an API request to initiate ZAP remediation for the identified email. ZAP removes the delivered message from the user's inbox and places it in Microsoft 365 Quarantine, while the incident is escalated to senior SOC analysts through Microsoft Teams.

**Response model:** AI-Assisted Investigation + API-Driven ZAP Email Remediation + Confidence-Based Escalation.

---

## Architecture & Technology Stack

| Domain | Technologies |
|---|---|
| SIEM | Microsoft Sentinel |
| SOAR | Azure Logic Apps |
| XDR / Endpoint Security | Microsoft Defender for Endpoint |
| Cloud Identity | Microsoft Entra ID |
| Threat Intelligence | VirusTotal, WHOIS |
| Malware Analysis | Hybrid Analysis |
| AI | Azure OpenAI |
| Incident Management | Jira |
| Analyst Collaboration | Microsoft Teams, Outlook |
| Email Security & Remediation | Microsoft Defender for Office 365 · Zero-hour Auto Purge (ZAP) |
| API Integration | Microsoft Graph API, Defender API, API-driven email remediation |
| Network Security | Azure Network Security Groups |

## Performance Evaluation

The implemented playbooks were evaluated against manually executed investigation and response procedures.

Selected measured results:

| Security Scenario | Manual Execution | Automated Execution |
|:------------------|-----------------:|--------------------:|
| SSH Brute-Force Mitigation | 5–8 min | 26–37 sec |
| Phishing Triage | 7.5–14.5 min | 2–5 min |
| Identity Protection | 4–6 min | 25–40 sec |
| Endpoint Isolation | 4–6 min | 35–50 sec |

The measurements were obtained through direct manual timing and Azure Logic Apps execution history.

## Project Materials

- **[Security Automation Workflows](documentation/automation-workflows.md)** – Technical explanation of all four implemented playbooks.
- **[Architecture Documentation and Diagram](architecture/README.md)** – High-level architecture, components and design principles.
- **[Bachelor's Thesis Presentation](presentation/bachelors-defense.pptx)** – Academic project presentation.
- **[Video Demonstration](video-demonstration/README.md)** – Edited video demonstration and accompanying documentation.

## Demonstration Scope

The accompanying video is a concise, edited demonstration of selected implementation components and security automation workflows.

It is intended as a visual companion to the technical documentation and academic presentation, rather than a complete step-by-step implementation tutorial.

## Project Scope & Disclaimer

This repository documents an academic cybersecurity engineering project and its practical implementation in a controlled cloud environment.

Some integrations and response mechanisms are configured specifically for demonstration and testing purposes. The project is not presented as a production-ready commercial security platform.

All performance measurements refer to the tested environment and configured scenarios.

---

**Author:** Emanuel-Alin Dragoi  
**Project:** Azure Cloud Security Automation  
**University:** Politehnica University of Timișoara
