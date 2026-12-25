# Day 1 — SOC Fundamentals & SC-200 Ecosystem

> **Chain Navigation:** [🏠 README](../README.md) · [🧪 Today's Lab](./labs/day-01-lab-soc-ecosystem.md) · [Next: Day 2 →](./day-02-xdr-roles-tuning.md) · [📘 Ch 1 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 1 — Foundations & Microsoft Defender XDR Setup |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch01-defender-xdr-setup/day-01-soc-ecosystem.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 1.1 What Is a Modern SOC & Where Does SC-200 Fit?
A **Security Operations Center (SOC)** exists to **prevent, detect, investigate, and respond** to cyber threats while reducing **MTTD (Mean Time to Detect)** and **MTTR (Mean Time to Respond)**. In a Microsoft-centric enterprise, the SOC operates across **five interconnected pillars**:

1. **Microsoft Defender XDR (`security.microsoft.com`):** A unified **Extended Detection and Response (XDR)** platform that natively stitches together signals from endpoints, email/collaboration, identity, and SaaS apps into **correlated incidents** — and can trigger **Automatic Attack Disruption** to halt fast-moving attacks (such as BEC and human-operated ransomware) before analysts even finish reading the alert.
2. **Microsoft Sentinel (Azure Portal or unified Defender portal):** A cloud-native **SIEM (Security Information and Event Management)** and **SOAR (Security Orchestration, Automation, and Response)** solution built on top of an **Azure Log Analytics workspace**. It collects data from **Microsoft AND third-party sources** (firewalls, Linux, AWS, GCP, proxy, custom apps), enables long-term retention, runs cross-source KQL analytics rules, provides Workbooks/Hunting, and automates response via **Automation Rules + Logic Apps Playbooks**.
3. **Microsoft Entra ID Protection (`entra.microsoft.com`):** Cloud identity risk engine monitoring user and sign-in risk (leaked credentials, password spray, anonymous IP, unfamiliar sign-in properties, anomalous token replay). Feeds Conditional Access to enforce MFA, password reset, or session blocking dynamically.
4. **Microsoft Defender for Cloud (`portal.azure.com`):** Microsoft's **CNAPP** combining **CSPM** (Cloud Security Posture Management — Secure Score, misconfigurations, attack path analysis) and **CWPP** (Cloud Workload Protection Platform — active threat alerts for Servers, Containers/AKS, Storage, SQL, Key Vault, App Service, ARM) across Azure, AWS, GCP, and hybrid Arc-enabled servers.
5. **Microsoft Purview (`purview.microsoft.com`):** Data governance and protection platform supplying **sensitivity labels**, **Data Loss Prevention (DLP)** alerts, **Insider Risk Management** signals, and the **Unified Audit Log** so the SOC knows *which sensitive business data* was accessed, copied, or exfiltrated.

### 1.2 Inside Microsoft Defender XDR — The 4 Core Workloads
| Workload | Acronym | Protects | Key Detections | Key Data Tables (XDR) |
| --- | :---: | --- | --- | --- |
| **Defender for Endpoint** | **MDE** | Windows, macOS, Linux, iOS, Android laptops & servers | Ransomware, encoded PowerShell, LSASS dump, persistence, USB abuse | `DeviceProcessEvents`, `DeviceFileEvents`, `DeviceNetworkEvents`, `DeviceEvents`, `DeviceRegistryEvents`, `DeviceLogonEvents` |
| **Defender for Office 365** | **MDO** | Exchange Online, Teams, SharePoint, OneDrive | Phishing, spoofing, malicious URLs & attachments, BEC campaigns | `EmailEvents`, `EmailUrlInfo`, `EmailAttachmentInfo`, `UrlClickEvents` |
| **Defender for Identity** | **MDI** | On-prem Active Directory Domain Services & AD FS | Kerberoasting, Pass-the-Hash, Pass-the-Ticket, Golden Ticket, DCSync, LDAP recon | `IdentityLogonEvents`, `IdentityQueryEvents`, `IdentityDirectoryEvents` |
| **Defender for Cloud Apps** | **MDCA** | SaaS apps (M365, Salesforce, Box, Slack, Shadow IT) | Impossible travel, mass downloads, rogue OAuth apps, inbox forwarding rules | `CloudAppEvents` |

### 1.3 Defender XDR vs. Microsoft Sentinel — When to Use Each
| Capability | Microsoft Defender XDR | Microsoft Sentinel |
| --- | --- | --- |
| **Primary Role** | Best-of-suite XDR (deep M365 native signal + auto-disruption) | Cloud-native SIEM + SOAR (broad cross-vendor visibility) |
| **Third-Party Logs (Firewalls, AWS, Syslog/CEF)** | Limited (primarily Microsoft ecosystem) | **Primary strength** (300+ Content Hub solutions + AMA/DCR) |
| **Raw Telemetry Retention** | **30 days** in Advanced Hunting by default | Configurable up to **2 years interactive**, **12 years Archive** |
| **Native Automated Remediation** | Built-in AIR, Attack Disruption, isolate device, quarantine file, soft-delete mail | Requires **Automation Rules → Azure Logic Apps Playbooks** |
| **Cost Model** | Included per licensed M365/Defender user or server | Pay-per-GB ingested into Log Analytics (+ retention/tier options) |
| **Timestamp Column in KQL** | **`Timestamp`** | **`TimeGenerated`** |

> **Unified SOC Operations Experience:** Microsoft allows connecting **Microsoft Sentinel directly into the Microsoft Defender portal (`security.microsoft.com`)** so analysts work from **one unified incident queue**, **one entity graph**, and **bidirectional status/assignment sync** across XDR and Sentinel!

### 1.4 Real-World SOC Example (End-to-End Kill Chain)
Imagine a Finance employee (`maya@contoso.example`) opens an overdue-invoice email:
1. **MDO** records email delivery (`EmailEvents`), rewritten link (`EmailUrlInfo`), and click (`UrlClickEvents`).
2. **Entra ID Protection** flags an anomalous sign-in from a foreign VPN IP (`SigninLogs`) using a stolen session cookie.
3. **MDCA** detects a rogue OAuth app consent and hidden Exchange inbox forwarding rule (`CloudAppEvents`).
4. **MDE** catches `WINWORD.EXE` spawning `powershell.exe -enc ...`, downloading `svc.exe`, and connecting to a C2 server (`DeviceProcessEvents`, `DeviceNetworkEvents`).
5. **MDI** spots Kerberoasting LDAP queries from Maya's laptop against the Domain Controller (`IdentityQueryEvents`).
6. **Defender for Cloud** alerts when the compromised service token enumerates Azure Key Vault secrets (`SecurityAlert`).
7. **Purview** escalates severity because the files exfiltrated carry the **Confidential — Finance** sensitivity label (DLP / Insider Risk alert).
8. **Sentinel** correlates *all* of the above with outbound **Palo Alto firewall** egress logs (`CommonSecurityLog`) and triggers a Logic App playbook to post in Teams and open a ServiceNow P1 ticket!

### 1.5 SOC Roles & Tier Model (Classic vs Modern)
- **Tier 1 (Triage Analyst):** Monitors unified queue, filters false positives, validates severity, escalates true incidents, follows runbooks.
- **Tier 2 (Incident Responder):** Performs deep forensic investigation (Live Response, Threat Explorer, KQL pivots), executes containment (isolation, token revocation), handles post-incident recovery.
- **Tier 3 (Threat Hunter / Detection Engineer):** Proactively hunts hidden TTPs using KQL hypotheses, builds custom detections/analytics rules, maps MITRE ATT&CK gaps.
- **SOC Manager / SecOps Admin:** Owns RBAC, connectors, policy tuning, SLAs, metrics (MTTD/MTTR), and executive reporting.

### 1.6 Telemetry Flow Diagram

```mermaid
flowchart LR
    U["Laptop / Server\n(MDE)"] --> XDR["Microsoft Defender XDR\nUnified Incidents & Correlation"]
    E["Email / Teams\n(MDO)"] --> XDR
    I["Identity\n(Entra ID + MDI)"] --> XDR
    A["SaaS Apps\n(MDCA)"] --> XDR
    C["Azure / Hybrid Cloud\n(Defender for Cloud)"] --> SEN["Microsoft Sentinel\n(SIEM + SOAR)"]
    P["Data / DLP\n(Microsoft Purview)"] --> SEN
    F["3rd-Party Firewalls\n& Syslog/CEF"] --> SEN
    XDR -->|"Unified Incident, Alert\n& Optional Raw Telemetry Connector"| SEN
```

### 1.7 Common Exam Traps to Watch Out For
- **Trap 1:** Picking **Defender XDR** when the scenario requires **third-party firewall/Syslog ingestion** or **multi-year retention** → that's **Microsoft Sentinel**!
- **Trap 2:** Confusing **Defender for Cloud** (cloud infrastructure posture/workload protection) with **Defender for Cloud Apps** (SaaS shadow IT, OAuth apps, session proxy)!
- **Trap 3:** Forgetting **Purview** when the question asks about **sensitivity labels, DLP policy violations, or insider risk**!
- **Trap 4:** Thinking **Entra ID Protection** covers on-prem Active Directory Kerberoasting/DCSync → that's **Defender for Identity (MDI)**!

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** Draw (ASCII, Mermaid, or bullet flow) how telemetry flows from a **laptop**, **email inbox**, and **cloud VM** into **Defender XDR** and **Microsoft Sentinel**.

```text
Write your rough sketch or flow here before opening the lab:


```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 1 Lab — Map Ransomware & Break a Link →](./labs/day-01-lab-soc-ecosystem.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Defender XDR** excels at deep, correlated Microsoft 365 signal + automated disruption; **Sentinel** excels at broad SIEM ingestion, third-party telemetry, long retention, and Logic Apps SOAR.
- **Defender for Cloud** = Azure/hybrid/multi-cloud infra (**CSPM/CWPP**); **Defender for Cloud Apps** = SaaS apps (**CASB**).
- **Entra ID Protection** = cloud identity risk; **Defender for Identity** = on-prem AD / AD FS attacks.
- **Microsoft Purview** answers *"what sensitive data was touched?"*
- Know portal homes: **Defender** (`security.microsoft.com`), **Sentinel** (Azure portal / unified Defender portal), **Entra** (`entra.microsoft.com`), **Purview** (`purview.microsoft.com`).

### Verified Official Microsoft Learn Links
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)
- [Microsoft Defender XDR Documentation](https://learn.microsoft.com/en-us/defender-xdr/)
- [Microsoft Sentinel Documentation](https://learn.microsoft.com/en-us/azure/sentinel/)
- [Microsoft Defender for Cloud Documentation](https://learn.microsoft.com/en-us/azure/defender-for-cloud/)
- [Microsoft Purview Documentation](https://learn.microsoft.com/en-us/purview/)
- [Microsoft Entra ID Protection Documentation](https://learn.microsoft.com/en-us/entra/id-protection/)

### Commit & Advance
```powershell
git add ch01-defender-xdr-setup/day-01-soc-ecosystem.md ch01-defender-xdr-setup/labs/day-01-lab-soc-ecosystem.md weekly-scores.md
git commit -m "day-01: complete SOC ecosystem notes and lab"
git push
```

- [ ] Mark Day 1 complete in [weekly-scores.md](../weekly-scores.md)
- [ ] Move to **[Day 2 Notes →](./day-02-xdr-roles-tuning.md)**
