# Phishing Investigation and Response

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![XSOAR Version](https://img.shields.io/badge/XSOAR-%5E6.10.0-green.svg)](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSOAR/6.10/Cortex-XSOAR-Administrator-Guide)
[![Playbook Category](https://img.shields.io/badge/Category-Phishing-orange.svg)]()

## Overview

A comprehensive **Cortex XSOAR** playbook designed to automate the full lifecycle of a phishing investigation — from initial triage and email analysis through indicator enrichment, detonation, user interaction assessment, remediation, and case closure.

This playbook ensures consistent, repeatable handling of phishing incidents while maintaining analyst oversight for critical remediation decisions.

---

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Playbook Inputs](#playbook-inputs)
- [Playbook Outputs](#playbook-outputs)
- [Playbook Flow](#playbook-flow)
- [Dependencies](#dependencies)
- [Installation](#installation)
- [Configuration](#configuration)
- [Author & Version](#author--version)

---

## Prerequisites

- **Cortex XSOAR** v6.10.0 or later
- Active integrations:
  - **ServiceNow CMDB** (for ITSM ticket creation)
  - Email security integrations supporting `Process Email - Generic v2`
  - Threat intelligence / sandbox integrations supporting `Detonate URLs and Files - Generic`
- Configured mail sender for user surveys
- SOC Tier 1 group defined in XSOAR

---

## Playbook Inputs

| Input Key | Default Value | Required | Description |
|-----------|---------------|----------|-------------|
| `incident_type` | `Phishing` | No | Incident type filter |
| `soc_tier1_group` | `SOC` | No | SOC Tier 1 group for incident assignment |
| `approval_required` | `true` | No | Require analyst approval before executing remediation actions |

### Usage Example

```yaml
inputs:
  incident_type: Phishing
  soc_tier1_group: SOC_Tier1
  approval_required: "true"
```

---

## Playbook Outputs

| Output Path | Type | Description |
|-------------|------|-------------|
| `PhishingInvestigation.Verdict` | string | Final phishing verdict: `Benign`, `Spam`, `Suspicious`, `Malicious`, `Simulation`, or `Unknown` |
| `PhishingInvestigation.Summary` | string | Investigation summary and findings |
| `PhishingInvestigation.RemediationApplied` | array | List of remediation actions taken |

---

## Playbook Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│  0. START → Phishing Investigation                                  │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  1. Assign Incident to SOC Tier 1                                   │
│     • Sets incident owner based on `inputs.soc_tier1_group`         │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  2. Check for Duplicate Incidents                                   │
│     • Matches on: emailmessageid, fromemailaddress, emailsubject    │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  3. Process Email - Generic v2 (Sub-Playbook)                       │
│     • Parses email body, from address, and subject                  │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  4. Extract Indicators                                              │
│     • Extracts IOCs from email body (URLs, IPs, hashes, domains)    │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  5. Check Email Authentication Headers                              │
│     • Validates SPF, DKIM, DMARC, and other auth results            │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  6. Enrich Indicators (URLs, Domains, IPs, Hashes)                  │
│     • Queries threat intel feeds and reputation databases           │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  7. Suspicious URLs/Files Detected?                                 │
│     ├─ YES ──► 8. Detonate URLs and Files (Sandbox Analysis)        │
│     └─ NO  ──► 9. Gather User Interaction Details                   │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  9. Gather User Interaction Details (Survey)                        │
│     • Sends questionnaire to reporter                               │
│     • Questions: clicked link? opened attachment? submitted creds?  │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 10. Search for Similar Emails Across Mailboxes                      │
│     • Hunts for emails from same sender / matching subject          │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 11. Calculate Final Verdict                                         │
│     • Considers: URL scores, file verdicts, auth checks             │
│     • Routes: Benign / Spam / Suspicious / Malicious / Simulation   │
└─────────────────────────────────────────────────────────────────────┘
         │                    │                    │
         ▼                    ▼                    ▼
   ┌──────────┐      ┌──────────────┐      ┌──────────────┐
   │ Benign   │      │ Suspicious   │      │ Malicious    │
   │ Spam     │      │ Malicious    │      │ Simulation   │
   │ Unknown  │      └──────┬───────┘      └──────┬───────┘
   └────┬─────┘             │                     │
        │                   ▼                     ▼
        │          ┌─────────────────┐    ┌─────────────────┐
        │          │ 12. Request     │    │ 19. Close       │
        │          │ Analyst Approval│    │ (Simulation)    │
        │          └────────┬────────┘    └─────────────────┘
        │                   │
        │                   ▼
        │          ┌─────────────────┐
        │          │ 13. Approved?   │
        │          ├─ YES ──► 14. Execute Remediation
        │          └─ NO  ──► 18. No Remediation Required
        │
        └──────────────────────► 18. No Remediation Required

┌─────────────────────────────────────────────────────────────────────┐
│ 14. Execute Remediation Actions                                     │
│     • Delete emails                                                 │
│     • Block indicators                                              │
│     • Reset credentials (if user submitted)                         │
│     • Isolate endpoints (if malware detected)                       │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 15. Create ITSM Ticket (ServiceNow)                                 │
│     • Logs investigation outcome and actions taken                  │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 16. Notify Reporter of Final Verdict                                │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 17. Generate Investigation Summary                                  │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 19. Close Incident                                                  │
│     • Sets close reason and notes based on investigation results    │
└─────────────────────────────────────────────────────────────────────┘
```

### Task Summary

| Task ID | Name | Type | Purpose |
|---------|------|------|---------|
| 0 | Start Phishing Investigation | start | Entry point |
| 1 | Assign Incident to SOC Tier 1 | regular | Ownership assignment |
| 2 | Check for Duplicate Incidents | regular | Deduplication |
| 3 | Process Email - Generic v2 | playbook | Email parsing & normalization |
| 4 | Extract Indicators | regular | IOC extraction |
| 5 | Check Email Authentication Headers | regular | SPF/DKIM/DMARC validation |
| 6 | Enrich Indicators | regular | Threat intel enrichment |
| 7 | Check for Suspicious URLs/Files | condition | Detonation gate |
| 8 | Detonate URLs and Files | playbook | Sandbox analysis |
| 9 | Gather User Interaction Details | collection | User survey |
| 10 | Search for Similar Emails | regular | Threat hunting |
| 11 | Calculate Final Verdict | regular | Decision engine |
| 12 | Request Analyst Approval | collection | Approval gate |
| 13 | Check Approval Status | condition | Remediation routing |
| 14 | Execute Remediation Actions | regular | Automated response |
| 15 | Create ITSM Ticket | regular | ServiceNow integration |
| 16 | Notify Reporter | regular | Stakeholder communication |
| 17 | Generate Investigation Summary | regular | Documentation |
| 18 | No Remediation Required | regular | Clean closure path |
| 19 | Close Incident | regular | Final closure |

---

## Dependencies

### Sub-Playbooks
- `Process Email - Generic v2`
- `Detonate URLs and Files - Generic`

### Scripts
- `FindDuplicates`
- `ExtractIndicators`
- `CheckEmailAuthentication`
- `EnrichIndicators`
- `SearchEmailsGeneric`
- `CalculatePhishingVerdict`
- `ExecuteRemediationActions`
- `GeneratePhishingSummary`

### Integrations
- **Builtin** (XSOAR native)
- **ServiceNow CMDB**

### Incident Fields Used
- `incident.emailmessageid`
- `incident.fromemailaddress`
- `incident.emailsubject`
- `incident.emailbody`
- `incident.emailheaders`
- `incident.reporter`
- `incident.name`
- `incident.owner`

### Context Paths Used
- `Indicators`
- `URL` / `URL.Data`
- `File` / `File.MD5`
- `DBotScore.Score`
- `WildFire.Verdicts.Verdict`
- `AuthenticationResult`
- `submitted_credentials`
- `malware_detected`
- `approved_email_deletion`

---

## Installation

1. Download the playbook YAML file: `playbook-phishing_investigation_and_response.yml`
2. In Cortex XSOAR, navigate to **Playbooks** → **Import**
3. Upload the YAML file
4. Verify all dependencies (sub-playbooks, scripts, integrations) are available
5. Configure the playbook inputs for your environment

---

## Configuration

### Recommended Input Overrides

| Environment | `soc_tier1_group` | `approval_required` |
|-------------|-------------------|---------------------|
| Development | `SOC_Dev` | `true` |
| Production  | `SOC_Tier1` | `true` |
| High-Velocity SOC | `SOC_L1` | `false` *(use with caution)* |

### ServiceNow ITSM Mapping

Ensure the `ServiceNow CMDB` integration instance is configured with:
- Valid credentials and instance URL
- Appropriate ticket table (default: `incident`)
- Required fields mapped for phishing incidents

### Survey Configuration

The user interaction survey (Task 9) and analyst approval form (Task 12) use XSOAR's **Collection** task type. Customize:
- Email gateway / mail sender integration
- Survey timeout settings
- Escalation paths for non-responses

---

## Author & Version

| Property | Value |
|----------|-------|
| **Playbook Name** | Phishing Investigation and Response |
| **Version** | -1 |
| **XSOAR Minimum Version** | 6.10.0 |
| **Tags** | Phishing, Investigation, Email Security, Remediation |
| **Supported Platforms** | Cortex XSOAR |

---

## License

This playbook is provided as-is for use within Cortex XSOAR environments. Please ensure compliance with your organization's security policies and licensing requirements for third-party integrations.

---

## Support

For issues or enhancements:
1. Review the [Cortex XSOAR Documentation](https://docs-cortex.paloaltonetworks.com/)
2. Verify all dependent content packs are installed and up to date
3. Check integration instance health for ServiceNow and email services
