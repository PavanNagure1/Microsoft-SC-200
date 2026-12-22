# Day 9 — Content Hub, Solutions & Data Connectors (M365, Entra, AMA, Syslog/CEF)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 8](./day-08-sentinel-workspace.md) · [🧪 Today's Lab](./labs/day-09-lab-connectors-ama.md) · [Next: Day 10 →](./day-10-ti-and-watchlists.md) · [📘 Ch 2 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 2 — Microsoft Sentinel SIEM Setup & Detections |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch02-sentinel-and-detections/day-09-connectors-ama.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

You **install Solutions from Content Hub first** — Solutions bundle **Data Connectors + Analytics Rules + Workbooks + Hunting Queries + Playbooks** together!

### Core Connector Types on SC-200
1. **Service-to-Service (Cloud):** Entra ID, Microsoft Defender XDR, Office 365, Defender for Cloud (Azure Policy / subscription toggle).
2. **Azure Monitor Agent (AMA) + Data Collection Rules (DCR):** Replaces the legacy MMA/Log Analytics agent!
   - **Windows Security Events via AMA:** Filter event sets (*Minimal*, *Common*, *All*, or custom **XPath** filter in DCR to drop noisy Event IDs!).
   - **Syslog / CEF via AMA:** Linux forwarder machine runs AMA + `rsyslog`/`syslog-ng` listening on UDP/TCP **514** (or TLS 6514). Firewall sends CEF → forwarder → `CommonSecurityLog` table.
   - **Note:** Non-Azure on-prem / AWS / GCP servers connect via **Azure Arc** to receive AMA & DCRs!
3. **API / Codeless Connector Framework (CCF):** SaaS apps (Okta, GitHub, AWS S3, etc.) pulled via REST API.

### AMA + DCR Collection Diagram

```mermaid
flowchart LR
    W["Windows Server\n(Event Logs)"] -->|"Azure Arc +\nAMA Agent"| DCR1["Data Collection Rule\n(XPath Filter)"]
    DCR1 --> LA["Log Analytics Workspace\n(SecurityEvent)"]
    FW["Firewall / Router\n(CEF / Syslog :514)"] --> LX["Linux Log Forwarder\n(rsyslog + AMA)"]
    LX --> DCR2["Data Collection Rule\n(Facility/Severity Filter)"]
    DCR2 --> CS["Log Analytics Workspace\n(CommonSecurityLog)"]
```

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
- **Legacy MMA / Log Analytics Agent is deprecated** — always pick **Azure Monitor Agent (AMA) + DCR** on SC-200!
- **XPath filtering in DCR** cuts ingestion cost at the **source** (before bytes hit Sentinel!).
- Use the **`Heartbeat`** table (and **`WorkspaceHealth` / Sentinel Data Connectors status**) to catch silent/disconnected agents fast.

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
