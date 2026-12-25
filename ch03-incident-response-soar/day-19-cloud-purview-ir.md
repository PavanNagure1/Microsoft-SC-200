# Day 19 — Defender for Cloud & Microsoft Purview Incident Context

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 18](./day-18-identity-ir.md) · [🧪 Today's Lab](./labs/day-19-lab-cloud-purview-ir.md) · [Next: Day 20 →](./day-20-soar-playbooks.md) · [📘 Ch 3 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 3 — Incident Response & SOAR Automation |
| **Domain Weight** | Respond to security incidents (35–40%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch03-incident-response-soar/day-19-cloud-purview-ir.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 19.1 Why SOC Analysts Need Both Cloud Infra & Data Context
Endpoint and identity alerts tell you *who* ran *what*. Two more Microsoft platforms complete the **severity & impact picture**:
1. **Microsoft Defender for Cloud:** Tells you **which cloud infrastructure/workload** is misconfigured or actively attacked (Azure, AWS, GCP, and hybrid Arc servers!).
2. **Microsoft Purview:** Tells you **which sensitive business data** (credit cards, SSNs, IP, patient records) was accessed, copied, shared, or exfiltrated!

### 19.2 Microsoft Defender for Cloud — CSPM vs CWPP Plans
- **CSPM (Cloud Security Posture Management):** Preventive hygiene — **Secure Score**, security recommendations (e.g., *enable MFA*, *close SSH port 22*, *disable public Blob access*), **Attack Path Analysis**, and regulatory compliance dashboards.
- **CWPP (Cloud Workload Protection Platform — Paid per-resource Defender plans!):** Active threat detection & alerts! **If a plan is OFF, you get ZERO workload alerts for that resource!**

| Defender for Cloud Plan | Protects | Example SC-200 Alert |
| --- | --- | --- |
| **Defender for Servers** (Plan 1 / Plan 2) | Azure, AWS, GCP & Arc-enabled Windows/Linux VMs *(bundles MDE!)* | Suspicious cryptominer, brute-force RDP/SSH, FIM changes (Plan 2) |
| **Defender for Containers** | AKS, EKS, GKE Kubernetes clusters & container registries | Reverse shell inside pod, privileged container escape, malicious image |
| **Defender for Storage** | Azure Blob Storage, Data Lake Gen2, Azure Files | Unusual access from Tor IP, malware upload scanning, massive exfil |
| **Defender for Databases (SQL)** | Azure SQL, SQL on VM, open-source DBs | SQL injection attempt, brute-force, unusual data dump |
| **Defender for Key Vault** | Azure Key Vault secrets, keys, certificates | High-volume secret listing/access from unusual IP/identity |
| **Defender for App Service** | Web Apps & API Apps | Dangling DNS, PHP/web shell injection, suspicious command |
| **Defender for Resource Manager** | Azure control plane (ARM) | Suspicious subscription role elevation, mass resource deletion |

- **Bonus Features:** **Just-in-Time (JIT) VM Access** (locks down RDP `3389` / SSH `22` until requested!), **Adaptive Application Controls**, and **Multi-Cloud Connectors** (connect AWS & GCP accounts directly!).

### 19.3 Microsoft Purview — Data Security Context for SOC
Key Purview signals that dramatically change incident severity:
1. **Sensitivity Labels:** Tags attached to files/emails (e.g., `Public`, `Internal`, `Confidential`, `PCI-Restricted`) — optionally **encrypts** the file so even stolen copies can't be opened without auth!
2. **Data Loss Prevention (DLP) Alerts:** Triggers when sensitive data (credit card numbers, SSNs, passports, API keys) violates policy across **Exchange, SharePoint, OneDrive, Teams, or Windows/macOS Endpoints (Endpoint DLP)** — e.g., copying labeled files to a **USB drive** or uploading to a personal cloud!
3. **Insider Risk Management (IRM):** Correlates HR signals (e.g., **resignation date**) with risky user actions (mass SharePoint download, printing, USB copy, obfuscating filenames).
4. **Unified Audit Log (`OfficeActivity` / Purview Audit):** Essential forensic timeline showing **who viewed, downloaded, shared, or deleted** specific SharePoint/OneDrive/Exchange items!

### 19.4 Integrating Both Into Your SOC Queue
- Connect **Defender for Cloud → Microsoft Sentinel** (subscription-based connector; alerts land in `SecurityAlert`!).
- Connect **Microsoft Purview (DLP / Insider Risk) → Defender XDR / Sentinel** so **DLP alerts automatically correlate with endpoint/identity incidents**!
- **Real Severity Escalation Example:** A pod running a cryptominer might initially look like a **Medium** abuse incident — until Purview flags that the *same* service principal just downloaded 4,200 `PCI-Confidential` customer card rows! Immediately becomes a **Critical Data Breach** requiring legal/CISO escalation!

### 19.5 Combined Cloud + Data Context Diagram

```mermaid
flowchart LR
    subgraph Cloud["Defender for Cloud (CWPP / CSPM)"]
        VM["AKS Pod / VM / Key Vault Alert\n(Requires Matching Plan ON!)"]
        ST["Azure Storage Alert\n(Requires Defender for Storage!)"]
    end
    subgraph Data["Microsoft Purview (Data Risk)"]
        DLP["DLP Alert + Sensitivity Label\n(e.g., PCI-Confidential)"]
        IRM["Insider Risk / Audit Log\n(Departing Employee Mass Download)"]
    end
    VM --> INC["Unified Incident\n(Defender XDR / Sentinel)"]
    ST --> INC
    DLP --> INC
    IRM --> INC
    INC --> CTX["Complete Business Impact:\nInfrastructure Hit + Sensitive Data Exposed!"]
```

### 19.6 Common Exam Traps
- **Trap 1:** Assuming **all Azure resources automatically send threat alerts** without enabling the **specific Defender for Cloud plan** (e.g., *Defender for Storage*, *Defender for Key Vault*, *Defender for Containers*)!
- **Trap 2:** Confusing **Defender for Cloud** (Azure/AWS/GCP infrastructure & workloads) with **Defender for Cloud Apps** (SaaS apps & Shadow IT)!
- **Trap 3:** Not recognizing **Purview Insider Risk / DLP** when a question describes a **resigning employee copying *Confidential* files to USB / personal OneDrive**!
- **Trap 4:** Checking `DeviceProcessEvents` for **who downloaded a SharePoint file** instead of **`OfficeActivity` / Purview Unified Audit Log / `CloudAppEvents`**!

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** Explain in 2–3 sentences how a **Defender for Cloud VM/container alert** differs from a **Microsoft Purview DLP / sensitive-data alert** — and why correlating *both* matters.

```text
Your explanation:


```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 19 Lab — Cloud Alert + Purview Correlation & Missing Plan →](./labs/day-19-lab-cloud-purview-ir.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Defender for Cloud:** **CSPM** (Secure Score / attack paths) + **CWPP** (must enable **matching Defender plan** per resource type!).
- **Microsoft Purview:** **Sensitivity Labels**, **DLP** (incl. Endpoint DLP), **Insider Risk**, and **Unified Audit Log (`OfficeActivity`)**.
- Correlating **infrastructure alerts + data risk** prevents under-triaging real data breaches!

### Verified Official Microsoft Learn Links
- [Microsoft Defender for Cloud Documentation](https://learn.microsoft.com/en-us/azure/defender-for-cloud/)
- [Microsoft Purview Documentation](https://learn.microsoft.com/en-us/purview/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch03-incident-response-soar/day-19-cloud-purview-ir.md ch03-incident-response-soar/labs/day-19-lab-cloud-purview-ir.md weekly-scores.md
git commit -m "day-19: complete Defender for Cloud and Purview IR lab"
git push
```

- [ ] Move to **[Day 20 Notes →](./day-20-soar-playbooks.md)**
