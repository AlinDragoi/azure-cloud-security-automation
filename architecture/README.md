# Architecture Overview

This directory documents the high-level architecture of the Azure Cloud Security Automation project.

The solution follows a unified security architecture built around Microsoft Sentinel (SIEM), Azure Logic Apps (SOAR) and Microsoft Defender XDR, including Microsoft Defender for Endpoint and Microsoft Defender for Office 365 for endpoint and email protection. It integrates cloud identity, threat intelligence, AI-assisted investigation and automated incident response.

## High-Level Architecture

![Azure Cloud Security Automation Architecture](azure-cloud-security-automation-architecture.svg)

## Architecture Components

### 1. Telemetry Ingestion & SIEM

**Primary Component:** Microsoft Sentinel

The architecture centralizes security telemetry from multiple sources:

- Microsoft Defender for Endpoint.
- Microsoft Entra ID and identity-related events.
- Microsoft 365 and email security events.
- SSH authentication and infrastructure logs.

Microsoft Sentinel acts as the central security monitoring and incident management platform, correlating events and providing the detection layer for automated workflows.

### 2. SOAR Orchestration

**Primary Component:** Azure Logic Apps

Azure Logic Apps coordinates the security automation workflows triggered by security events and incidents.

The orchestration layer handles:

- Automated investigation and enrichment.
- API integrations with external security services.
- Incident notification and reporting.
- Automated containment and remediation.
- Human-in-the-Loop decision processing.

### 3. Threat Intelligence & AI Enrichment

The architecture integrates external intelligence and AI-assisted analysis to improve investigation context.

Integrated components include:

- **Azure OpenAI:** AI-assisted phishing and email content analysis.
- **VirusTotal:** IOC reputation and threat intelligence enrichment.
- **WHOIS:** Domain registration and lifecycle information.
- **Hybrid Analysis:** Dynamic malware analysis for submitted email attachments.

### 4. Response & Remediation Layer

The response layer executes security actions through integrated APIs and analyst-controlled workflows.

Depending on the incident type, actions include:

- **Network Containment:** Source IP blocking through Azure Network Security Groups.
- **Identity Remediation:** Account blocking, password reset and related identity response actions through Microsoft Graph API.
- **Endpoint Containment:** Device isolation and recovery through Microsoft Defender for Endpoint.
- **Email Containment:** For high-confidence phishing, the AI classification triggers an API request to initiate the configured ZAP response for the identified message. ZAP removes the delivered email from the user's Inbox and places it in Microsoft 365 Quarantine. See [Microsoft's ZAP documentation](https://learn.microsoft.com/defender-office-365/zero-hour-auto-purge?view=o365-worldwide).
- **Incident Escalation:** SOC notification and investigation workflows through Microsoft Teams, Outlook and Jira.

### 5. Human-in-the-Loop & Analyst Interaction

Human approval and decision-making are incorporated into security workflows where automated remediation requires additional validation.

Microsoft Teams and Outlook provide analyst-facing decision interfaces, while Jira supports SOC Tier 1 investigation and classification.

The architecture distinguishes between fully autonomous containment and response workflows requiring analyst intervention.

## Architecture Design Principles

- **Centralized Visibility:** Consolidation of security telemetry across identity, endpoint, network and email sources.
- **Automated Response:** Reduction of manual intervention through event-driven orchestration.
- **Human Oversight:** Analyst involvement for sensitive remediation and recovery decisions.
- **Modular Integration:** Independent security services connected through APIs and automation workflows.
- **Operational Measurement:** Evaluation of response efficiency through execution history and manual-versus-automated performance comparisons.

## Related Documentation

For detailed implementation logic, investigation procedures and response actions, see:

[Security Automation Workflows](../documentation/automation-workflows.md)
