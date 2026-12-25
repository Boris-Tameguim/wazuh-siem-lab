# Wazuh SIEM Lab — Windows Endpoint Security

## Project Overview

A hands-on SOC home lab focused on deploying Wazuh, onboarding a Windows endpoint, collecting security telemetry, investigating findings, and validating remediation. The lab demonstrates the full workflow from detection to investigation, corrective action, and verification.

## Lab Architecture

```text
Windows 10 Pro VM (Wazuh Agent)
          |
          | Security telemetry and inventory
          v
Ubuntu VM (Wazuh Server / Indexer / Dashboard)
          |
          v
Web browser (SOC analyst)
```

The Windows agent collects endpoint telemetry and performs local monitoring. The central Wazuh deployment processes and indexes the data, while the dashboard provides an interface for investigation and reporting.

## Tools & Technologies

- UTM virtualization and Ubuntu Server
- Windows 10 Pro 22H2
- Wazuh 5.0.0 agent and Wazuh dashboard
- Windows PowerShell and Windows Event Logs
- File Integrity Monitoring (FIM)
- Security Configuration Assessment (SCA), CIS Benchmarks
- CVE, CVSS, Wazuh CTI and MITRE ATT&CK

## 1. Wazuh Server Deployment

Deployed the central Wazuh environment on an Ubuntu virtual machine and accessed the dashboard through a web browser.

![Ubuntu VM configuration](screenshots/01-wazuh-server-vm-configuration.png)

![Wazuh installation completed](screenshots/02-wazuh-installation-complete.png)

## 2. Windows Agent Deployment

Installed the Wazuh agent on the Windows endpoint, verified network connectivity, started the service and confirmed that the endpoint was active in the dashboard.

![Windows network connectivity test](screenshots/windows-wazuh-network-test.png)

![Active Windows agent](screenshots/wazuh-windows-agent-active.png)

## 3. Windows Authentication Monitoring

Generated and investigated Windows authentication activity using security event logs.

| Event ID | Meaning |
| --- | --- |
| 4624 | Successful logon |
| 4625 | Failed logon |

Reviewed event details and distinguished successful authentication from failed attempts. A failed logon alone does not establish malicious activity; context is required.

![Authentication findings](screenshots/wazuh-windows-authentication-findings.png)

![Failed logon details](screenshots/wazuh-failed-logon-4625-details.png)

![Successful logon details](screenshots/wazuh-successful-logon-4624-details.png)

## 4. File Integrity Monitoring (FIM)

Configured real-time monitoring for a dedicated test directory in the Windows agent configuration:

```xml
<directories realtime="yes">C:\SOC-Lab</directories>
```

Generated controlled file creation, modification and deletion events using PowerShell. Wazuh detected all three actions. Investigated the modification finding, including changes to file size, modification time and MD5, SHA-1 and SHA-256 hashes.

![File modification investigation](screenshots/wazuh-fim-file-modification-analysis.png)

![File creation and deletion findings](screenshots/wazuh-fim-file-deletion-alert.png)

## 5. Vulnerability Detection & Remediation

Reviewed the endpoint vulnerability inventory and prioritized findings by severity.

| Severity | Initial findings |
| --- | ---: |
| Critical | 101 |
| High | 2,580 |
| Medium | 897 |
| Low | 12 |
| **Total** | **3,590** |

![Vulnerability detection dashboard](screenshots/wazuh-vulnerability-detection-dashboard.png)

Investigated two examples using the affected software version, CVE identifiers, CVSS scores and remediation information reported by Wazuh.

| CVE | Affected component | CVSS | Severity |
| --- | --- | ---: | --- |
| CVE-2023-36760 | Microsoft 3D Viewer | 7.8 | High |
| CVE-2026-96219 | Windows OS / LSASS | 9.8 | Critical |

![Critical vulnerability investigation](screenshots/wazuh-critical-cve-analysis.png)

For the 3D Viewer case, removed the unnecessary vulnerable application from the test endpoint. Initial removal affected only the current user, so additional PowerShell checks identified a staged and provisioned package. Removed the provisioned package and verified that both the all-users and provisioned-package queries returned no matching entries.

After inventory synchronization, the Wazuh vulnerability inventory filtered to 3D Viewer returned no findings, validating the targeted remediation.

![Remediation validation in Wazuh](screenshots/wazuh-remediation-final-validation.png)

The critical Windows OS finding was investigated but not remediated in this exercise. The vulnerability counts represent scanner findings, not confirmed compromises.

## 6. Security Configuration Assessment (SCA)

Reviewed the CIS Microsoft Windows 10 Enterprise Benchmark v4.0.0 checks reported for the Windows 10 Pro lab endpoint. Investigated failed check **15514 — Accounts: Rename guest account**.

Renamed the built-in Guest account to LocalVisitor while keeping it disabled.

```powershell
Rename-LocalUser -Name "Guest" -NewName "LocalVisitor"
Get-LocalUser -Name "LocalVisitor"
```

Validated that the check changed from Failed to Passed.

| Metric | Before | After |
| --- | ---: | ---: |
| Passed | 115 | 116 |
| Failed | 297 | 296 |
| Not applicable | 5 | 5 |
| SCA score | 27.913% | 28.155% |

![SCA check passed](screenshots/sca-guest-account-remediation-validated.png)

![SCA dashboard after remediation](screenshots/sca-dashboard-after-remediation.png)

Renaming the account is a limited hardening measure, not a complete security solution. The benchmark results are a lab baseline rather than a formal compliance certification.

## 7. MITRE ATT&CK Investigation

Investigated a Wazuh finding associated with the SCA configuration change and reviewed its MITRE ATT&CK mappings.

- Tactic: Stealth (TA0005), as displayed by Wazuh
- Techniques: Masquerading (T1036) and Hide Artifacts (T1564)
- Previous check result: Failed
- Current check result: Passed

![MITRE ATT&CK investigation](screenshots/mitre-attack-sca-investigation.png)

The finding was classified as legitimate administrative activity based on the known lab change. A MITRE ATT&CK mapping provides investigative context and is not, by itself, evidence of an attack.

## Key Takeaways & Skills Demonstrated

- SIEM deployment and endpoint onboarding
- Windows security log collection and authentication analysis
- Real-time file integrity monitoring and hash analysis
- Vulnerability triage using CVE and CVSS information
- PowerShell troubleshooting and targeted vulnerability remediation
- CIS-based configuration assessment and endpoint hardening
- MITRE ATT&CK contextual analysis and alert triage
- Before-and-after validation and evidence-based documentation

## Project Status

**Completed — December 2026**

The planned hands-on exercises were completed and documented. Remaining endpoint vulnerabilities and failed configuration checks are outside the targeted remediation scope of this lab.

---

This project is part of my hands-on cybersecurity and SOC analyst home-lab portfolio.
