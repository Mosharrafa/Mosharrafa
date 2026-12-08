<div align="center">

# Mosharrafa Ahmad

### Cybersecurity Analyst · Cloud Security · Identity & Access Management

I simulate real attacks, investigate them end to end, and document how they happened, how I found them, and how to prevent them.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/moshahm)
![Security+](https://img.shields.io/badge/CompTIA-Security%2B-C8202F?style=for-the-badge)
![Network+](https://img.shields.io/badge/CompTIA-Network%2B-C8202F?style=for-the-badge)
![SC-300](https://img.shields.io/badge/Microsoft-SC--300_In_Progress-0078D4?style=for-the-badge)

[**🔐 Identity & Access**](#-identity--access-management) ·
[**🛡️ Vulnerability Management**](#-vulnerability-management--security-hardening) ·
[**🚨 Security Operations**](#-security-operations) ·
[**🛠️ Technical Skills**](#-technical-skills) ·
[**📜 Certifications**](#-certifications)

</div>

---

## 👨‍💻 About Me

- 5 years of professional IT Service Desk and technical support experience in MSP environments.
- Strong foundation in technical troubleshooting, IT service management, incident handling, and escalation.
- Hands-on portfolio focused on Microsoft identity technologies, privileged access, vulnerability remediation, and security operations.
- Interested in identity lifecycle management, authentication security, least privilege, and security automation.
- Committed to continuous learning, practical implementation, and evidence-based technical documentation.

---


## 🧭 What I Do

| Area | Focus |
|---|---|
| 🔐 **Identity & Access Management (IAM)** | Active Directory, Microsoft Entra ID, Hybrid Identity, Entra Connect Sync, PHS, SSPR, Password Writeback |
| 🔑 **Privileged Access Management (PAM)** | Entra PIM, JIT Access, RBAC, Approval Workflows, Least Privilege, Privileged Access Auditing |
| 🛡️ **Authentication & Identity Security** | Phishing-Resistant MFA, FIDO2, Passkeys, WebAuthn, Conditional Access, Authentication Strengths, Temporary Access Pass |
| 🔗 **Identity Federation & Lifecycle Management** | SAML 2.0, SSO, SCIM 2.0, Enterprise Applications, AWS IAM Identity Center, Cross-Cloud Federation, Automated Provisioning and Deprovisioning |
| ⚠️ **Vulnerability Management** | Tenable, Vulnerability Assessment, Risk-Based Remediation, Patch Management, Remediation Validation |
| ⚙️ **Security Hardening & Compliance** | DISA STIG, Windows 11 Security Hardening, PowerShell, Security Auditing, Compliance Validation |
| 🚨 **Security Operations (SOC)** | Threat Hunting, Incident Response, Detection Engineering, Microsoft Defender, Microsoft Sentinel, KQL |
| 💻 **IT Operations & Infrastructure** | 5 Years of MSP Experience, IT Service Desk, Technical Troubleshooting, ITSM, Incident Management, Technical Documentation |


---

### 📚 Currently Working On

- Phishing-Resistant MFA — FIDO2, Passkeys, WebAuthn, Temporary Access Pass (TAP), Authentication Strengths
- Enterprise SSO & Identity Federation — SAML 2.0, Microsoft Entra ID, AWS IAM Identity Center
- Automated Identity Provisioning — SCIM 2.0, User Provisioning and Deprovisioning




## 🔐 Identity & Access Management

| Project | What it covers |
|---|---|
| **[Hybrid Identity Lab: Active Directory + Microsoft Entra ID](https://github.com/Mosharrafa/Hybrid-Identity-Lab-AD-Entra)** | AD forest on Azure synced to Entra ID with Password Hash Sync and OU-scoped filtering, Conditional Access (MFA, block legacy auth), hybrid SSPR with password writeback, AD Recycle Bin, audit logging for SIEM |
| **[Entra PIM, Just-in-Time Admin Access](https://github.com/Mosharrafa/Entra-PIM-JIT-Access-Lab)** | Eligible User Administrator assignment with MFA, justification and approval, tested with before/after access checks and PIM audit evidence |
 **[Entra SAML SSO](https://github.com/Mosharrafa/Entra-SAML-SSO-Lab)** | SAML 2.0 SSO between Entra ID (IdP) and Microsoft's SAML Toolkit (SP). Tested direct assignment, group assignment and unassigned-user denial (AADSTS50105), with sign-in log evidence |
 | **[Entra ID Protection, Risk-Based Conditional Access](https://github.com/Mosharrafa/Entra-ID-Protection-Lab)** | User-risk and sign-in-risk policies in Report-only, an Anonymous IP detection from a Tor test sign-in, session revocation, production rollout runbook and policy-as-code JSON |
 | **[Entra ID Protection Validation (Lab 4.1)](https://github.com/Mosharrafa/Entra-ID-Protection-Validation)** | Follow-up to Lab 4: verified a named Report-only policy match, session revocation against an already-open browser session, and cloud password writeback to on-prem AD, with PowerShell checks and redacted evidence |
 | **[AD Joiner Automation with n8n](https://github.com/Mosharrafa/AD-n8n-Joiner)** | PowerShell watcher detects a new AD test account and sends an authenticated event to n8n, which generates a welcome message and writes a timestamped audit row. Joiner part only, with redacted evidence and a 60-second walkthrough |

**Next labs:** Slack notifications and group assignment for the joiner flow, Mover and Leaver automation, FIDO2 Passkeys, Phishing-Resistant MFA, SCIM Provisioning, AWS IAM Identity Center, Identity Governance, and Microsoft Sentinel integration.

---

## 🚨 Security Operations

### Full attack-chain investigations
| Project | Type |
|---|---|
| [Rocky Clinic OpenEMR Breach](https://github.com/Mosharrafa/Threat-Hunt-Investigation-Rocky-Clinic-OpenEMR-Breach-Full-Attack-Chain-Reconstruction) | Threat hunt, full attack chain |
| [Corporate Espionage via RDP: Azuki Port of Entry](https://github.com/Mosharrafa/Threat-Hunt-Investigation-Corporate-Espionage-via-RDP-Full-Attack-Chain-Reconstruction) | Threat hunt, full attack chain |
| [VM Compromise via RDP Password Spray](https://github.com/Mosharrafa/SOC-Investigation-VM-Compromise-RDP-Password-Spray) | SOC investigation |
| [Helpdesk Deception](https://github.com/Mosharrafa/Helpdesk-deception) | Threat hunt |

### Threat hunting scenarios
| Project | Type |
|---|---|
| [Unauthorized Tor Browser Usage](https://github.com/Mosharrafa/Threat-Hunt-Report-Unauthorized-TOR-Usage) | Threat hunt |
| [Devices Accidentally Exposed to the Internet](https://github.com/Mosharrafa/Devices-Accidentally-Exposed-to-the-Internet) | Threat hunt |
| [Internal Network Slowdown](https://github.com/Mosharrafa/Threat-hunt-internal-network-slowdown) | Threat hunt |
| [Insider Data Exfiltration (Microsoft Defender for Endpoint)](https://github.com/Mosharrafa/Microsoft-Defender-for-Endpoint-Insider-Data-Exfiltration-Investigation) | Investigation |

### Incident response & detection
| Project | Type |
|---|---|
| [Brute-Force Attempt Detection](https://github.com/Mosharrafa/Incident-Response-Brute-Force-Attempt-Detection) | Incident response |
| [Zero-Day Ransomware (PwnCrypt) Outbreak](https://github.com/Mosharrafa/Incident-Response-Plan-Zero-Day-Ransomware-PwnCrypt-Outbreak) | IR plan |
| [PowerShell Suspicious Web Request](https://github.com/Mosharrafa/Incident-Response-Create-Alert-Rule-PowerShell-Suspicious-Web-Request-) | Alert rule |
| [Potential Impossible Travel Detection](https://github.com/Mosharrafa/Incident-Report-Potential-Impossible-Travel-Detection) | Incident report |

---

## ⚠️ Vulnerability Management

| Project | Type |
|---|---|
| [Enterprise-Grade Security Assessment & Remediation on Windows 11](https://github.com/Mosharrafa/Manual-Vulnerability-Remediation-on-Windows) | Assessment and remediation |
| [DISA STIG Remediation & Implementation](https://github.com/Mosharrafa/DISA-STIG-Remediation-and-Implementation) | Hardening |

---

## 📜 Certifications

| Certification | Status |
|---|---|
| CompTIA Security+ | Issued Aug 2026 · Expires Aug 2029 |
| CompTIA Network+ | Issued Sep 2025 · Expires Sep 2028 |
| Microsoft SC-300: Identity and Access Administrator | Exam planned Dec 2026 |


## 🛠️ Tools & Technologies

`Microsoft Defender for Endpoint` `Microsoft Entra ID` `Active Directory` `Azure` `KQL` `PowerShell` `DISA STIGs` `Windows Server`

---

## 🤳 Connect with Me:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/moshahm)

![Quote](https://github-readme-quotes-bay.vercel.app/quote?theme=tokyonight&animation=default&quoteCategory=motivational)
