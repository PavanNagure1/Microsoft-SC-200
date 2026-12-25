# Day 9 — Content Hub, Solutions & Data Connectors (M365, Entra, AMA, Syslog/CEF)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 8](./day-08-sentinel-workspace.md) · [🧪 Today's Lab](./labs/day-09-lab-connectors-ama.md) · [Next: Day 10 →](./day-10-ti-and-watchlists.md) · [📘 Ch 2 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 2 — Microsoft Sentinel SIEM Setup & Detections |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch02-sentinel-and-detections/day-09-connectors-ama.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 9.1 Content Hub & Solutions (Always Install Here First!)
In modern Microsoft Sentinel, standalone "Data Connectors" have been organized into **Solutions** inside **Content Hub**. Installing a single Solution (e.g., *Microsoft Entra ID*, *Windows Security Events*, *Palo Alto Networks*, *Common Event Format*) bundles **everything together in one click**:
- **Data Connector(s)** (ingestion pipeline)
- **Analytics Rule Templates** (ready-to-enable detections)
- **Workbooks** (pre-built dashboards)
- **Hunting Queries** (MITRE-mapped KQL hunts)
- **Playbooks** (Logic App templates)
- **Parsers** (ASIM / KQL normalization functions!)

> **Workflow:** **Content Hub → Search Solution → Install** → **Data Connectors → Open connector page → Configure!**

### 9.2 The 4 Major Data Connector Families
1. **Service-to-Service (Cloud-to-Cloud):** Native Microsoft integrations configured with a few clicks (requires appropriate Entra/Global/Security Admin role):
   - **Microsoft Entra ID:** `SigninLogs`, `AuditLogs`, `AADNonInteractiveUserSignInLogs`, `AADRiskyUsers`, `AADUserRiskEvents`
   - **Microsoft Defender XDR:** Bidirectional incidents & alerts (`SecurityIncident`, `SecurityAlert`) + optional raw `Device*`, `Email*`, `Identity*`, `CloudAppEvents` tables!
   - **Office 365:** Exchange, SharePoint, Teams (`OfficeActivity` — **free ingestion!**)
   - **Microsoft Defender for Cloud:** Alerts per subscription (`SecurityAlert`)
   - **Azure Activity:** Subscription control-plane logs (`AzureActivity` — **free ingestion!**)
2. **Azure Monitor Agent (AMA) + Data Collection Rules (DCR):** Microsoft's **modern unified agent** that completely **replaces the deprecated legacy MMA / Log Analytics Agent**!
   - Works natively on **Azure VMs** and extends to **on-prem, AWS, and GCP servers via Azure Arc**!
   - Uses **DCRs (Data Collection Rules)** to define *exactly what to collect*, *how to filter it at the source*, and *which Log Analytics workspace(s) receive it* (**multi-homing supported!**).
3. **Syslog & CEF (Common Event Format) via AMA:**
   - Network appliances (Palo Alto, Fortinet, Cisco, Check Point, F5) cannot run AMA directly!
   - Deploy a **dedicated Linux Log Forwarder VM** running `rsyslog` or `syslog-ng` + **AMA**!
   - Appliance sends Syslog/CEF on **UDP/TCP `514`** (or encrypted **TLS `6514`**) → Linux forwarder → **DCR** → **`CommonSecurityLog`** (for CEF) or **`Syslog`** (for standard Syslog)!
4. **API / Codeless Connector Framework (CCF) / Azure Functions:** Pulls logs from third-party SaaS/cloud APIs (AWS S3/CloudTrail, GCP, Okta, GitHub, Salesforce, CrowdStrike).

### 9.3 Windows Security Events via AMA — DCR Collection Modes
When configuring **Windows Security Events via AMA**, pick the leanest event set that meets detection requirements:
- **Minimal:** Smallest set (~10 essential events — logons, lockouts, clear audit log). Lowest cost!
- **Common:** Standard SOC baseline (~100 events — adds `4688` process creation, user/group modifications, privilege use). **Most recommended!**
- **All Security Events:** Extremely noisy & expensive — rarely needed!
- **Custom (XPath Query):** Laser-precise XML filter applied **on the Windows agent BEFORE bytes cross the network or get billed!**
  ```xml
  Security!*[System[(EventID=4624 or EventID=4625 or EventID=4688 or EventID=4720 or EventID=4740)]]
  ```

### 9.4 Diagnostic Checklist — How to Debug a Silent / Broken Connector
When ingestion drops to `0`, **ALWAYS split the diagnosis in two using `Heartbeat`!**

| Check Result | What It Proves | Exact Root Causes to Check |
| --- | --- | --- |
| **No `Heartbeat` for > 30 min** | The **VM / agent / network path to Azure** is broken | VM stopped/crashed, `AzureMonitorAgent` service stopped, firewall blocking outbound **HTTPS `443`**, proxy misconfig, Azure Arc disconnected |
| **`Heartbeat` IS fresh, target table (`CommonSecurityLog` / `SecurityEvent`) is `0`** | The **VM & AMA are healthy** — the **log pipeline/DCR** is broken! | Firewall stopped exporting CEF, `rsyslog`/`syslog-ng` service stopped or blocked on **port `514`**, DCR **not associated** with the VM, wrong XPath/facility filter, or **CEF formatting error** |

> **Bonus Tip — Data Ingestion Anomaly Alert:** Configure a **Scheduled Analytics Rule** checking `Heartbeat` or `Usage` / `max(TimeGenerated)` per table so Sentinel automatically alerts your SOC if a critical firewall or DC goes silent!

### 9.5 AMA + DCR Collection Diagram

```mermaid
flowchart LR
    W["Windows Server\n(Event Logs)"] -->|"Azure Arc +\nAMA Agent"| DCR1["Data Collection Rule\n(Minimal / Common / XPath Filter)"]
    DCR1 --> LA["Log Analytics Workspace\n(SecurityEvent)"]
    FW["Firewall / Router\n(CEF / Syslog :514 / TLS :6514)"] --> LX["Linux Log Forwarder\n(rsyslog/syslog-ng + AMA)"]
    LX --> DCR2["Data Collection Rule\n(Facility & Severity Filter)"]
    DCR2 --> CS["Log Analytics Workspace\n(CommonSecurityLog)"]
```

### 9.6 Key Windows Event IDs to Memorize for SC-200
| Event ID | Meaning | Event ID | Meaning |
| :---: | --- | :---: | --- |
| **`4624`** | Successful logon | **`4720`** | User account created |
| **`4625`** | Failed logon | **`4728 / 4732`** | Member added to security-enabled group |
| **`4648`** | Explicit credential logon (`runas`) | **`4740`** | User account locked out |
| **`4688`** | New process created *(enable cmdline logging!)* | **`1102`** | **Security audit log was cleared!** |

### 9.7 Common Exam Traps
- **Trap 1:** Picking the **legacy MMA / Log Analytics Agent** or old *Security Events* connector — **always pick AMA + DCR**!
- **Trap 2:** Trying to install **AMA directly on a Palo Alto/Fortinet firewall** — you need a **Linux forwarder VM** running `rsyslog`/`syslog-ng` + AMA!
- **Trap 3:** Forgetting **Azure Arc** when deploying AMA + DCR to **on-prem, AWS, or GCP servers**!
- **Trap 4:** Confusing **`Syslog`** table (raw Linux OS messages) with **`CommonSecurityLog`** table (CEF-formatted security appliance logs)!

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** Diagram how a **Windows Domain Controller Event ID 4625** AND a **Linux / Firewall CEF log** travel into Microsoft Sentinel via **AMA and DCRs**.

```text
Your rough sketch:


```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 9 Lab — Data Collection Plan & Broken Heartbeat →](./labs/day-09-lab-connectors-ama.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Content Hub → Solutions** bundles connectors, rules, workbooks, hunting queries, and playbooks.
- **AMA + DCR (+ Azure Arc for non-Azure)** is the modern standard; **XPath/facility filters in DCR** cut cost at the source.
- **CEF → `CommonSecurityLog`**; **Linux OS Syslog → `Syslog`**; **Windows Events → `SecurityEvent`**.
- **Debugging:** Healthy `Heartbeat` + zero table rows = **`rsyslog`/port 514/DCR issue**; missing `Heartbeat` = **VM/agent/outbound 443 issue**.

### Verified Official Microsoft Learn Links
- [Microsoft Sentinel Documentation](https://learn.microsoft.com/en-us/azure/sentinel/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch02-sentinel-and-detections/day-09-connectors-ama.md ch02-sentinel-and-detections/labs/day-09-lab-connectors-ama.md weekly-scores.md
git commit -m "day-09: complete Content Hub, AMA/DCR connectors, and troubleshooting lab"
git push
```

- [ ] Move to **[Day 10 Notes →](./day-10-ti-and-watchlists.md)**
