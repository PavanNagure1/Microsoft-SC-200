# Day 8 — Microsoft Sentinel Workspace Design, RBAC & Table Tiers

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 7 (Ch 1)](../ch01-defender-xdr-setup/day-07-ch01-lab.md) · [🧪 Today's Lab](./labs/day-08-lab-sentinel-workspace.md) · [Next: Day 9 →](./day-09-connectors-ama.md) · [📘 Ch 2 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 2 — Microsoft Sentinel SIEM Setup & Detections |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch02-sentinel-and-detections/day-08-sentinel-workspace.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 8.1 What Microsoft Sentinel Sits On
**Microsoft Sentinel** is **not** a standalone database — it is a SIEM/SOAR intelligence layer enabled **on top of an Azure Log Analytics workspace** (or onboarded into the unified Microsoft Defender portal!). Every design choice you make here affects **cost, KQL performance, RBAC security, and legal compliance**.

### 8.2 Single vs Multi-Workspace Architecture (Decision Framework)
**Default Microsoft Recommendation:** Start with **ONE single workspace** per organization whenever possible!
- **Why Single Wins:** Cross-table KQL joins are fast and simple, no workspace-switching headaches, Fusion correlates seamlessly across all signals, unified billing commitment tiers, and lower operational overhead.

**Split into Multiple Workspaces ONLY when forced by one of these hard requirements:**
| Driver | Example |
| --- | --- |
| **Data Residency / Sovereignty** | EU GDPR requires German employee logs stay physically in `West Europe`, while US logs stay in `East US` |
| **Strict Tenant / Subsidiary Isolation** | Two legally separate companies or MSSP customer tenants that must never share a workspace |
| **Ownership / Separate Billing Chargeback** | Business unit refuses shared Azure resource group/billing (when table-level RBAC isn't sufficient!) |
| **Data Access Control** | Sensitive HR/legal workspace where only a few analysts may query raw records *(Note: consider **Table-level RBAC / Resource-context RBAC** first before splitting!)* |

> **Workspace Manager / Cross-Workspace Queries:** When you *must* run multiple workspaces (e.g., EU + US or MSSP), use **Azure Lighthouse** (cross-tenant access) + **`workspace('ws-name').TableName`** in KQL (and avoid joining huge remote tables unless pre-filtered!).

### 8.3 Built-In Microsoft Sentinel RBAC Roles (Least Privilege)
Assign **at the Resource Group or Workspace scope** — NOT Subscription Owner!

| Role | View Data & Incidents | Triage, Assign, Comment | Create/Edit Rules, Connectors, Workbooks | Run Logic App Playbooks |
| --- | :---: | :---: | :---: | :---: |
| **Microsoft Sentinel Reader** | ✅ | ❌ | ❌ | ❌ |
| **Microsoft Sentinel Responder** | ✅ | ✅ | ❌ | Requires separate role ↓ |
| **Microsoft Sentinel Contributor** | ✅ | ✅ | ✅ | Requires separate role ↓ |
| **Microsoft Sentinel Playbook Operator** | — | — | — | ✅ *(Assign on Playbook RG!)* |
| **Microsoft Sentinel Automation Contributor** | — | — | — | Assigned to **Sentinel Service Principal** so Automation Rules can invoke Playbooks! |

- **Tip:** In addition to Sentinel RBAC, **Logic Apps Contributor** is needed for engineers who *build/edit* playbooks!

### 8.4 Log Analytics Table Tiers & Retention (Massive SC-200 Cost Topic!)
Every table in your Log Analytics workspace can be assigned a **Data Plan / Tier**:

| Feature | **Analytics Tier** | **Basic Tier** | **Auxiliary Tier** |
| --- | :---: | :---: | :---: |
| **Relative Ingestion Cost** | Highest (full SIEM value) | Much lower | Lowest |
| **Included Interactive Retention** | **90 days free** in Sentinel (extend up to **2 yrs / 730d**) | **30 days interactive** (fixed) | **30 days interactive** (fixed) |
| **Long-Term Retention (Archive)** | Up to **12 years** total | Up to **12 years** total | Up to **12 years** total |
| **Scheduled / NRT Analytics Rules?** | ✅ Full support | ❌ **NOT supported!** | ❌ **NOT supported!** |
| **Full KQL (`join`, `summarize`, Workbooks)?** | ✅ Full support | ❌ Limited single-table KQL (`where`, `project`, `extend`, `parse`, etc.) | ❌ Limited single-table search / Summary Rules |
| **Alerting / Hunting Workarounds** | Native | Search Jobs, Restore, **Summary Rules** | Search Jobs, Restore, **Summary Rules** |
| **Best Tables / Use Cases** | `SigninLogs`, `AuditLogs`, `SecurityAlert`, `SecurityIncident`, `SecurityEvent` (filtered) | High-volume verbose firewall allow logs, DNS debug, NetFlow | Massive compliance/raw audit dumps kept for years |

**Accessing Archived Data (When Incident Happens 2 Years Later):**
- **Search Jobs:** Run an async KQL query directly across Archive/Basic data and save matching hits into a new `<name>_SRCH` Analytics table for investigation!
- **Restore:** Temporarily rehydrate a specific **time window** of an archived table into hot interactive Analytics storage (billed per GB restored + time window).

### 8.5 Commitment Tiers vs Pay-As-You-Go
- **Pay-As-You-Go:** Best for small/pilot workspaces (`< ~100 GB/day`).
- **Commitment Tiers (e.g., 100 GB/day, 200 GB/day, 500 GB/day+):** Discounted fixed daily rate — saves significant money once daily **Analytics-tier** ingestion grows steady and predictable!
- **Free Data Sources in Sentinel:** Office 365 Audit Logs (Exchange, SharePoint, Teams), Azure Activity Logs, and Microsoft Defender XDR / Defender for Cloud **alerts** (note: *raw* `Device*` events ingested separately are billable!).

### 8.6 Architecture Diagram

```mermaid
flowchart TD
    D["Global Org (EU + US)"] --> Q{"Strict Data Residency /\nLegal Tenant Split?"}
    Q -->|"No"| ONE["Single Log Analytics Workspace\n(Best KQL Joins, Fusion & Cost)"]
    Q -->|"Yes"| TWO["Multi-Workspace\nEU-WS + US-WS\n(Azure Lighthouse if cross-tenant)"]
    ONE --> T["Assign Table Tiers:\n• Analytics: SigninLogs, SecurityAlert, SecurityEvent\n• Basic / Auxiliary: Verbose Firewall Allow / DNS"]
    TWO --> T
    T --> R["Retention:\n• Interactive: 90d (free in Sentinel)\n• Archive: Up to 12 Years"]
    R --> RB["RBAC:\nReader / Responder / Contributor\n+ Playbook Operator (separate RG)"]
```

### 8.7 Common Exam Traps
- **Trap 1:** Creating **multiple workspaces "for organization" or "by log type"** (e.g., one for firewalls, one for Entra ID) — breaks correlation and raises cost! Always start with **one**.
- **Trap 2:** Putting `SigninLogs` or `SecurityEvent` in **Basic** or **Auxiliary** tier to save money — **Scheduled and NRT analytics rules immediately stop working** on them!
- **Trap 3:** Thinking **Microsoft Sentinel Contributor** automatically lets you **execute playbooks** — you still need **`Microsoft Sentinel Playbook Operator`** on the Playbook's resource group!
- **Trap 4:** Thinking **Archive** data is instantly queryable in normal KQL dashboards — you need a **Search Job** or **Restore**!

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** Sketch a **single vs multi-workspace** design for a **2-region company** (Germany + US) with one central SOC team. Where do logs go, and why?

```text
Your rough sketch:


```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 8 Lab — Table Tiers, RBAC & Cost Blow-Up →](./labs/day-08-lab-sentinel-workspace.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Single workspace** is default unless **data residency, tenant isolation, or legal billing separation** forces multi-workspace.
- **Analytics tier** = full KQL + alerts + 90d free interactive retention; **Basic/Auxiliary** = huge savings for high-volume verbose logs (**no direct Scheduled/NRT rules!**).
- **Archive** = up to **12 years** (retrieve via **Search Job** or **Restore**).
- Separate **Sentinel RBAC** (`Reader`, `Responder`, `Contributor`) from **Playbook RBAC** (`Playbook Operator`, `Automation Contributor`).

### Verified Official Microsoft Learn Links
- [Microsoft Sentinel Documentation](https://learn.microsoft.com/en-us/azure/sentinel/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch02-sentinel-and-detections/day-08-sentinel-workspace.md ch02-sentinel-and-detections/labs/day-08-lab-sentinel-workspace.md weekly-scores.md
git commit -m "day-08: complete Sentinel workspace, RBAC, and table tiers lab"
git push
```

- [ ] Move to **[Day 9 Notes →](./day-09-connectors-ama.md)**
