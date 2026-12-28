# Security Automation Workflows

The project implements four security automation playbooks within a Microsoft Azure-based SIEM, SOAR and XDR architecture. Each workflow addresses a different security scenario, combining automated detection, investigation, threat intelligence enrichment and incident response.

The automation model ranges from fully autonomous containment to Human-in-the-Loop (HITL) decision-making, depending on the nature and potential impact of the incident.

---

## 1. SSH Brute-Force Detection & Automated IP Blocking

**Response Model:** Fully Autonomous  
**Primary Technologies:** Microsoft Sentinel, Azure Logic Apps, Azure Network Security Groups (NSG), SSH

### Overview

This playbook detects repeated SSH authentication failures against an Azure-hosted environment and automatically prevents the attacking source IP from establishing further connections.

For demonstration and testing purposes, the detection threshold was configured to trigger after the fifth failed authentication attempt.

### Detection & Investigation

Once the threshold is reached, the playbook investigates whether the same source IP has already successfully authenticated.

This additional verification addresses a potential timing gap between detection and containment: an attacker could successfully authenticate before the automated blocking action is completed.

### Automated Response

The response workflow performs two actions:

1. **Active Session Termination:** If a successful login is identified, the playbook executes a session termination action to disconnect the potentially compromised session.
2. **Network-Level Blocking:** The source IP is added to the Azure Network Security Group deny rules, preventing subsequent connections from that address.

### Incident Management

The workflow operates autonomously without requiring human approval.

Execution results and response actions are retained in the security incident history within Microsoft Sentinel. Successfully handled incidents are closed, preserving an audit trail of the automated response.

**Security Objective:** Minimize the exposure window between brute-force detection and containment, including cases where authentication succeeds before the blocking mechanism takes effect.

---

## 2. Identity Protection – Human-in-the-Loop Response

**Response Model:** Automated Investigation + Human-in-the-Loop Remediation  
**Primary Technologies:** Microsoft Sentinel, Azure Logic Apps, Microsoft Entra ID, VirusTotal, WHOIS, Microsoft Outlook, Microsoft Graph API

### Overview

This playbook evaluates sign-in activity across the Azure ecosystem to identify potentially compromised or suspicious identities.

Rather than relying exclusively on authentication failures, the workflow enriches sign-in events with contextual information about the source IP, geographical location and network reputation.

### Detection & Threat Intelligence Enrichment

For each sign-in event processed by the workflow, the playbook evaluates several security indicators:

- **Geographical Analysis:** Identifies the country and location associated with the authentication attempt, including countries not previously observed for the user.
- **IP Intelligence:** Investigates the source IP, including its associated network or service provider.
- **VPN & Network Analysis:** Checks whether the connection originates from a VPN or potentially suspicious network.
- **External Reputation Checks:** Uses open-source intelligence platforms such as VirusTotal and WHOIS to enrich the investigation with IP reputation, ownership and registration-related information.

Configured suspicious indicators, such as an unfamiliar geographical location, VPN usage or poor IP reputation, can trigger the investigation workflow.

### Automated Incident Reporting

When suspicious activity is detected, the playbook generates a detailed investigation report containing the available information associated with the sign-in attempt and the affected user.

The incident is created in Microsoft Sentinel and an additional notification is sent through Microsoft Outlook to a designated SOC analyst.

For demonstration purposes, Outlook was selected as the analyst notification and decision interface.

### Human-in-the-Loop Remediation

The analyst receives three predefined response options:

| Action | Description |
|---|---|
| Ignore | Dismisses the alert when the activity is considered legitimate or a false positive. |
| Block Account | Blocks sign-in access for a suspicious or potentially unauthorized account. |
| Reset Password | Initiates password remediation when an account is considered compromised. |

The selected action triggers the corresponding automated response through the integrated identity management APIs.

**Security Objective:** Detect suspicious identity activity, provide analysts with enriched investigation context and maintain human oversight over sensitive identity remediation decisions.

---

## 3. Endpoint Isolation – Automated Containment & Analyst Review

**Response Model:** Automated Containment + Human-in-the-Loop Recovery  
**Primary Technologies:** Microsoft Defender for Endpoint (MDE), Microsoft Sentinel, Azure Logic Apps, Microsoft Teams

### Overview

This playbook integrates Microsoft Defender for Endpoint with the SOAR architecture to automate endpoint containment whenever Defender generates a qualifying security alert.

The objective is to minimize the time between endpoint threat detection and network isolation, reducing the attacker's opportunity to perform lateral movement or continue malicious activity through the affected machine.

### Automated Detection & Isolation

When Microsoft Defender for Endpoint generates a qualifying alert, the playbook is triggered and automatically initiates device isolation through the Defender integration.

This creates a near-real-time containment mechanism without requiring an analyst to manually initiate the initial isolation action.

The incident is subsequently shared with a designated group of senior SOC analysts through a Microsoft Teams group chat.

### Human-in-the-Loop Investigation

Following automated containment, senior analysts receive two predefined response options:

**1. Maintain the Isolation**

The endpoint remains isolated while additional investigation takes place.

This option supports further work by:

- Digital Forensics and Incident Response (DFIR) teams.
- Threat Hunting teams.
- Security analysts investigating the initial compromise.
- Teams responsible for identifying persistence mechanisms and potential lateral movement.

Maintaining isolation preserves the containment state while the investigation and evidence collection processes continue.

**2. Unblock and Recover**

The isolation is released when the alert is validated as a false positive or when the investigation establishes that restoring endpoint connectivity is appropriate.

The corresponding response action is executed through the Microsoft Defender integration.

### Security Objective

Automate immediate endpoint containment while preserving senior analyst control over recovery decisions. The workflow supports a structured incident response process, including investigation, containment and recovery activities.

---

## 4. AI-Driven Phishing Incident Enrichment & Classification

**Response Model:** AI-Assisted Investigation + API-Driven ZAP Email Remediation + Confidence-Based Escalation  
**Primary Technologies:** Azure Logic Apps, Azure OpenAI, Microsoft 365, Microsoft Defender for Office 365 (ZAP), VirusTotal, WHOIS, Hybrid Analysis, Jira, Microsoft Teams

### Overview

This playbook uses an AI-based analysis component to investigate incoming emails processed by the security workflow.

The investigation is divided into three complementary stages: email content analysis, external Indicator of Compromise (IOC) enrichment and dynamic attachment analysis.

Each stage generates its own confidence score, contributing to a final aggregated assessment. The AI component makes the final classification decision. When the weighted score reaches the high-confidence range, the AI decision triggers an API request to initiate the configured ZAP response for the identified email. The confidence score determines when the request is sent; it is not submitted to ZAP as a numeric Microsoft threat verdict.

### Investigation Stage 1 – AI-Based Email Analysis

The AI component evaluates the available email information, including:

- Sender identity and displayed sender information.
- Recipient and subject information.
- Email body and message content.
- SPF, DKIM and DMARC authentication results.
- Suspicious language patterns, impersonation attempts and potential blackmail or coercive content.

The analysis evaluates both technical email indicators and the contextual meaning of the message.

At the end of this stage, the AI produces a confidence score between 0 and 100. Higher values indicate a greater likelihood of phishing activity.

### Investigation Stage 2 – IOC Extraction, Domain Intelligence & Reputation Enrichment

The workflow extracts available Indicators of Compromise (IOCs) from the email, including:

- URLs and links.
- Domains.
- IP addresses.

Extracted indicators are submitted to external threat intelligence platforms for reputation analysis and contextual enrichment.

**VirusTotal** is used to investigate known threat intelligence detections, including malicious and suspicious verdicts associated with extracted IP addresses, URLs and domains.

**WHOIS and domain intelligence metadata** provide additional information about domain registration, ownership and lifecycle characteristics.

For domain-related investigations, the workflow also retrieves and evaluates the following attributes:

- **Domain Creation Date:** Identifies when the domain was originally registered, using the available registration metadata.
- **Domain Age:** Determines how long the domain has existed based on its creation date. Newly registered domains can represent an additional risk indicator, particularly when associated with suspicious email activity or poor reputation.
- **Domain Last Modification Date:** Identifies when the domain registration or associated domain metadata was most recently modified. Recent modifications can provide additional context when investigating potentially suspicious domains.
- **Domain Reputation:** Evaluates available external threat intelligence findings, including malicious and suspicious detection results reported by reputation platforms.

These domain lifecycle indicators provide additional context beyond conventional IOC reputation checks. In particular, domain age and recent modifications can help identify potentially suspicious infrastructure associated with phishing campaigns.

If an indicator is missing from the email or the corresponding enrichment data is unavailable, the workflow skips that particular investigation rather than failing the entire process.

The enrichment stage produces an additional confidence assessment based on the available external intelligence findings, domain metadata and IOC reputation results.

### Investigation Stage 3 – Dynamic Attachment Analysis

When the email contains attachments, the workflow submits the available files to a dynamic malware analysis sandbox.

For this project, Hybrid Analysis was used as the sandbox platform.

The sandbox results are retrieved and incorporated into the investigation, providing additional evidence about potentially malicious attachment behaviour.

If no attachments are present, this stage is skipped.

A separate confidence assessment is derived from the available sandbox findings.

### Final Aggregation & Decision Engine

After completing the three investigation stages, the workflow combines their results into a weighted aggregate confidence score.

IOC reputation and attachment analysis findings receive greater weighting in the final assessment.

The resulting score determines which response path is executed.

| Aggregate Score | Classification | Automated Action |
|:----------------|:---------------|:-----------------|
| 0–49 | Low confidence / Benign | Classified as benign; no further escalation through the phishing response path. |
| 50–84 | Requires Analyst Investigation | A Jira ticket is created for the SOC Tier 1 analyst to investigate and classify the case as a true or false positive. |
| 85–100 | High-Confidence Phishing | The AI decision triggers an API request to initiate ZAP remediation for the identified email. ZAP removes the delivered message from the user's inbox and places it in Microsoft 365 Quarantine; the incident is also escalated to senior SOC analysts through Microsoft Teams. |

### High-Confidence Email Containment Through ZAP\n\nWhen the aggregate score reaches **85–100**, the AI decision triggers an API request for the specific email to initiate the configured Zero-hour Auto Purge (ZAP) response. The email is removed from the user's Inbox and placed in **Microsoft 365 Quarantine**, so the user can no longer access it from the inbox. Authorized administrators can review and manage quarantined messages according to the tenant's quarantine policies.\n\nThe AI makes the classification decision and initiates the API request; Microsoft 365 performs the configured post-delivery containment action. Microsoft documents that ZAP quarantines messages identified as **high-confidence phishing** after delivery. For standard phishing verdicts, the result depends on the configured anti-spam policy action ([Microsoft ZAP documentation](https://learn.microsoft.com/defender-office-365/zero-hour-auto-purge?view=o365-worldwide)).\n\n### SOC Escalation & Analyst Workflow

For medium-confidence incidents, Jira provides the SOC Tier 1 analyst with an investigation and classification workflow.

The analyst can validate the findings, dismiss the incident as a false positive or escalate it as a true positive.

For high-confidence incidents, the workflow runs two coordinated actions: the API request triggered by the AI decision initiates ZAP remediation for the identified email, and the incident is escalated to the senior SOC analyst group through Microsoft Teams. This removes the message from the user's Inbox while bringing the case to experienced personnel.

**Security Objective:** Combine AI-assisted email analysis, domain lifecycle intelligence, threat intelligence enrichment and dynamic malware analysis into a confidence-based decision workflow that can automatically quarantine high-confidence phishing messages through API-triggered ZAP remediation, route medium-confidence cases to SOC Tier 1, and escalate critical cases to senior analysts.
