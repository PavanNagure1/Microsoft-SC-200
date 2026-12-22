# Day 8 — Microsoft Sentinel Workspace Design, RBAC & Table Tiers

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 7 (Ch 1)](../ch01-defender-xdr-setup/day-07-ch01-lab.md) · [🧪 Today's Lab](./labs/day-08-lab-sentinel-workspace.md) · [Next: Day 9 →](./day-09-connectors-ama.md) · [📘 Ch 2 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 2 — Microsoft Sentinel SIEM Setup & Detections |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch02-sentinel-and-detections/day-08-sentinel-workspace.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

**Microsoft Sentinel** runs on top of an **Azure Log Analytics workspace**. Good workspace design saves massive money and avoids compliance violations!

### Single vs Multi-Workspace
- **Default Recommendation:** Start with a **single workspace** (easiest KQL joins, lowest overhead, unified incidents).
- **Split into Multi-Workspace ONLY when required by:**
  - **Data residency / sovereignty** (e.g., EU GDPR logs stay in West Europe, US logs in East US).
  - **Strict RBAC / tenant isolation** (subsidiaries, MSSP clients).
  - **Billing chargeback** where table-level RBAC isn't enough.

### Sentinel Built-In RBAC Roles (Least Privilege)
- **Microsoft Sentinel Reader:** View data, incidents, workbooks.
- **Microsoft Sentinel Responder:** Reader + triage, assign, comment, run playbooks (on incidents).
- **Microsoft Sentinel Contributor:** Responder + create/edit analytics rules, connectors, automation rules, workbooks.
- **Microsoft Sentinel Playbook Operator:** Trigger/run Logic Apps playbooks (assign separately!).

### Log Table Tiers (Huge Cost Topic on SC-200!)
| Tier | Cost | KQL Analytics / Alerts? | Interactive Retention | Best For |
| --- | :---: | :---: | :---: | --- |
| **Analytics** | Highest | ✅ Full (NRT, Scheduled, Workbooks) | Up to 2 yrs (default 90d free in Sentinel) | `SecurityAlert`, `SigninLogs`, `SecurityEvent`, critical logs |
| **Basic** | Low | ❌ No scheduled analytics (limited single-table search & `where`/`project`) | 30 days interactive (archive up to 12 yrs) | High-volume verbose firewall / DNS / NetFlow logs |
| **Auxiliary** | Lowest | ❌ No analytics (low-cost raw storage + summary rules) | 30 days interactive (long-term retention) | Massive compliance/raw audit logs |

```mermaid
flowchart TD
    D["Org: 2 Regions (EU + US)"] --> Q{"Strict Data\nResidency Law?"}
    Q -->|"No"| ONE["Single Workspace\n(Best KQL + Simple Ops)"]
    Q -->|"Yes"| TWO["Multi-Workspace\nEU-WS + US-WS"]
    ONE --> T["Assign Table Tiers:\nAnalytics = Alerts/Identities\nBasic/Aux = Verbose Raw Logs"]
    TWO --> T
    T --> R["Apply Least-Privilege\nSentinel RBAC"]
```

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
- **Single workspace** is always preferred unless **data residency, tenant boundary, or strict ownership/billing** forces a split.
- **Basic/Auxiliary** tiers slash ingestion cost dramatically — **trade-off:** no full Scheduled/NRT analytics rules directly on Basic/Auxiliary tables!
- Use **Archive** / long-term retention (up to 12 years) for compliance; **Restore** or **Search jobs** pull archived data back when investigating.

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
