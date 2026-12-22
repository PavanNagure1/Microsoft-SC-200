# Day 19 — Defender for Cloud & Microsoft Purview Incident Context

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 18](./day-18-identity-ir.md) · [🧪 Today's Lab](./labs/day-19-lab-cloud-purview-ir.md) · [Next: Day 20 →](./day-20-soar-playbooks.md) · [📘 Ch 3 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 3 — Incident Response & SOAR Automation |
| **Domain Weight** | Respond to security incidents (35–40%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch03-incident-response-soar/day-19-cloud-purview-ir.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

SOC analysts need **two extra lenses** beyond endpoints & identity:
1. **Microsoft Defender for Cloud (Infrastructure & Workloads):**
   - **CSPM** (Secure Score, misconfigurations, public storage accounts, attack paths).
   - **CWPP Plans:** Defender for **Servers**, **Containers**, **Storage**, **SQL**, **Key Vault**, **App Service**, **Resource Manager** — if a plan isn't enabled, you get **NO workload alerts** for that resource type!
   - Also supports **multi-cloud** (AWS & GCP connectors via Azure Arc / CSPM).
2. **Microsoft Purview (Data Security & Exfiltration):**
   - **Sensitivity Labels** (e.g., *Confidential*, *PCI*, *Highly Restricted*).
   - **Data Loss Prevention (DLP)** alerts (USB copy, upload to cloud, email exfil of SSN/credit cards).
   - **Insider Risk Management** (departing employee bulk downloading IP).
   - **Audit (Unified Audit Log)** — crucial forensic timeline for SharePoint/OneDrive/Exchange!

```mermaid
flowchart LR
    subgraph Cloud["Defender for Cloud (CWPP/CSPM)"]
        VM["Azure VM / Container Alert\n(Cryptominer / Public Blob)"]
    end
    subgraph Data["Microsoft Purview (Data Context)"]
        DLP["DLP / Insider Risk Alert\n(Confidential Files Exfiltrated)"]
    end
    VM --> INC["Unified Incident\n(Defender XDR / Sentinel)"]
    DLP --> INC
    INC --> CTX["Full Impact Answer:\nWHAT infra was hit + WHAT sensitive data left!"]
```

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
- **Defender for Cloud** workload alerts require the **matching Defender plan enabled** on the subscription/resource (e.g., *Defender for Storage*, *Defender for Containers*, *Defender for Key Vault*).
- **Microsoft Purview** enriches SOC triage with **business data impact** (sensitivity labels, DLP policy match, insider risk score).
- In **Sentinel**, ingest both **Defender for Cloud** and **Purview DLP/Insider Risk** connectors to correlate infra attacks with data exfiltration!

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
