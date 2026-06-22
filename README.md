# Azure Intune MDM & Endpoint Security

![Azure](https://img.shields.io/badge/Azure-Endpoint%20Security-0078D4?style=for-the-badge&logo=microsoftazure)
![Intune](https://img.shields.io/badge/Microsoft-Intune-blue?style=for-the-badge&logo=microsoft)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)

## Overview
This project implements **Mobile Device Management (MDM) and Endpoint Security** using Microsoft Intune. It demonstrates the full endpoint security enforcement loop: enrolling a device, defining a compliance baseline, enforcing security settings via configuration profiles, and verifying device state through the Intune compliance engine.

The project reflects real-world enterprise MDM architecture — the same pattern used by security teams to enforce endpoint controls across thousands of managed devices.

---

## Architecture

```
FRITZGERALD (Windows 11 - HP Pavilion)
        │
        ▼
Microsoft Intune MDM Channel (HTTPS / MDM CSP)
        │
        ├── Compliance Policy: Windows-Security-Baseline-Compliance
        │        Evaluates: BitLocker, Secure Boot, TPM, Defender,
        │                   Firewall, Antivirus, OS Version, Password
        │        Result: Compliant / Noncompliant
        │
        └── Configuration Profile: Windows-Security-Baseline-Config
                 Enforces: BitLocker encryption, Defender real-time
                           protection, Cloud Protection, Firewall
                           (Domain/Private/Public), Password policy
                           (minimum 8 characters)
```

---

## What I Built

### Phase 1 — MDM Authority
- Confirmed Microsoft Intune as MDM authority
- Tenant: FritzEkane@FritzEkane.onmicrosoft.com
- Region: Europe | Licenses: 25

### Phase 2 — Device Enrollment
- Enrolled Windows device FRITZGERALD (HP Pavilion) into Intune
- Verified device visibility in Intune admin center
- Confirmed MDM channel established

### Phase 3 — Compliance Policy
Built and deployed `Windows-Security-Baseline-Compliance` targeting All Devices with the following requirements:

| Setting | Required Value |
|---------|---------------|
| BitLocker | Required |
| Secure Boot | Required |
| Code Integrity | Required |
| TPM | Required |
| Minimum OS Version | 10.0.19041.0 |
| Firewall | Required |
| Antivirus | Required |
| Microsoft Defender | Required |
| Real-time Protection | Required |
| Minimum Password Length | 8 characters |
| Password Expiration | 90 days |
| Encryption | Required |

### Phase 4 — Configuration Profile
Built and deployed `Windows-Security-Baseline-Config` to enforce the baseline settings via MDM CSPs:

| Category | Settings Enforced |
|----------|------------------|
| BitLocker | Require Device Encryption: Enabled, Block warning for other disk encryption |
| Microsoft Defender | Allow Realtime Monitoring, Allow Cloud Protection, Submit Samples Consent |
| Firewall | Enable Domain/Private/Public Network Firewall: True |
| Device Lock | Device Password Enabled, Minimum Password Length: 8 |

---

## Security Controls Implemented

| Control | Implementation |
|---------|---------------|
| Endpoint Compliance Baseline | 11-setting compliance policy with immediate noncompliance action |
| BitLocker Encryption | Enforced via configuration profile, verified via compliance engine |
| Defender Real-time Protection | Enforced and cloud-connected |
| Firewall Enforcement | All three network profiles enforced (Domain, Private, Public) |
| Password Policy | Minimum 8 characters enforced at device level |
| MDM Enrollment | Cloud-native enrollment — no domain join required |
| Compliance Monitoring | Per-setting status reporting via Intune Monitor tab |

---

## Key Findings & Real-World Insights

### 1. Compliance Policy vs Configuration Profile — Critical Distinction
A compliance policy **checks** whether security settings exist. A configuration profile **enforces** them. Without a configuration profile, you are auditing against a standard you never implemented. Both must exist together for a complete endpoint security posture.

### 2. Intune Notification Template Dependency
The "Send email to end user" noncompliance action requires a pre-configured notification email template. Without it, the action cannot be saved. Removed this action and retained "Mark device noncompliant immediately" — a real-world operational detail worth documenting in enterprise deployments.

### 3. Compliance Evaluation is Asynchronous
Per-setting status and device-level compliance rollup update independently. The per-setting report showed all 11 settings compliant while the device-level summary still showed noncompliant — demonstrating that Intune's compliance evaluation has async components. In production, this matters for Conditional Access gate timing.

### 4. MDM CSP Layer
Intune communicates with Windows devices via MDM CSPs (Configuration Service Providers) — a low-level Windows component that translates MDM instructions into OS-level configurations without requiring domain join or Group Policy. This is the architectural foundation of cloud-native endpoint management.

### 5. All Devices vs Group-Based Assignment
Used "All Devices" assignment for lab simplicity. In production, assignments target specific Entra ID device groups to scope policies appropriately — for example, separate policies for executive devices, kiosk devices, and standard workstations.

---

## MITRE ATT&CK Mapping

| Technique | ID | Mitigation |
|-----------|-----|-----------|
| Valid Accounts | T1078 | Password policy enforcement via Device Lock |
| Inhibit System Recovery | T1490 | BitLocker encryption protects data at rest |
| Disable or Modify Tools | T1562 | Defender real-time protection enforced via MDM |
| Modify System Firewall | T1562.004 | Firewall enforced across all network profiles |
| Data Encrypted for Impact | T1486 | BitLocker prevents data access if device stolen |

---

## Screenshots

### M365 Admin center Confirmed
![MDM Authority](screenshots/01-m365-admin-center.png)

### Intune Admin Center
![Device Enrolled](screenshots/02-intune-admin-center.png)

### Bitlocker
![Compliance Policy](screenshots/09-device-health-bitlocker-secureboot-codeintegrity.png)

### System Security Settings
![Compliance Settings](screenshots/10-system-security-settings.png)

### Compliance Policy Monitor
![Policy Active](screenshots/12-compliance-policy-monitor-pending.png)

### Monitor Tab — Noncompliant Result
![Noncompliant](screenshots/14-compliance-policy-noncompliant-result.png)

### Per-Setting Compliance Breakdown
![Per Setting](screenshots/15-per-setting-compliance-breakdown.png)

### Configuration Profile — Name & Description
![Config Profile](screenshots/16-config-profile-name-description.png)

### Configuration Profile — Device Lock Settings
![Device Lock](screenshots/17-config-profile-device-lock-settings.png)

### Configuration Profile — Active
![Profile Active](screenshots/18-config-profile-active.png)

### Device Check-in Status
![Check-in](screenshots/19-config-profile-checkin-pending.png)

---

## Technologies Used
- Microsoft Intune (MDM Authority)
- Microsoft Endpoint Manager Admin Center
- Windows MDM CSP (Configuration Service Provider)
- Microsoft Entra ID (Device Identity)
- Company Portal (Device Sync & Compliance Check)
- M365 Business Standard + Intune Plan 1

---

## Enterprise Relevance
In enterprise environments, this architecture scales to thousands of devices. Compliance policies integrate with **Conditional Access** in Entra ID — noncompliant devices are automatically blocked from accessing Microsoft 365, Azure resources, and corporate applications regardless of valid credentials. This project demonstrates the foundational enforcement loop that underpins Zero Trust endpoint security.

---

## Related Projects
- Project 1: [Zero Trust Network Security](https://github.com/fritzekane/azure-zerotrust-network-security)
- Project 2: [IAM Hardening with Microsoft Entra ID](https://github.com/fritzekane/azure-iam-hardening)
- Project 3: [Security Monitoring with Microsoft Sentinel](https://github.com/fritzekane/azure-sentinel-siem)
- Project 4: [Compliance Automation with Azure Policy](https://github.com/fritzekane/azure-compliance-automation)
- Project 6: [CSPM with Microsoft Defender for Cloud](coming soon)
- Project 7: [Fintech SaaS Security — PCI-DSS Alignment](coming soon)

---
*Part of my Azure Cloud Security Portfolio — 7 hands-on projects demonstrating real-world security engineering skills.*
