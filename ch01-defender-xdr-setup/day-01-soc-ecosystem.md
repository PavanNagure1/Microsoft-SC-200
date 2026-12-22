# Day 1 — SOC Fundamentals & SC-200 Ecosystem

> **Chain Navigation:** [🏠 README](../README.md) · [🧪 Today's Lab](./labs/day-01-lab-soc-ecosystem.md) · [Next: Day 2 →](./day-02-xdr-roles-tuning.md) · [📘 Ch 1 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 1 — Foundations & Microsoft Defender XDR Setup |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch01-defender-xdr-setup/day-01-soc-ecosystem.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

Microsoft's SOC stack splits into **two complementary layers**:
- **Microsoft Defender XDR (Best-of-Suite XDR):** Deep, native telemetry and automatic correlation across endpoints (**MDE**), email/collaboration (**MDO**), identity (**MDI** + **Entra ID Protection**), and SaaS apps (**MDCA**). Great for real-time detection and **automatic attack disruption**.
- **Microsoft Sentinel (Cloud-native SIEM + SOAR):** Aggregates alerts *and* raw logs from Microsoft **and** third-party sources (firewalls, Linux, AWS/GCP, SaaS) for long-term retention, cross-source analytics, workbooks, and Logic Apps SOAR.
- **Microsoft Defender for Cloud (CNAPP):** Posture management (CSPM) and workload protection (CWPP) for Azure/hybrid/multi-cloud VMs, containers, storage, and SQL.
- **Microsoft Purview:** Data security context — sensitivity labels, DLP alerts, insider risk, and audit logs.

### Real SOC Example
A user clicks a malicious invoice link in Outlook:
1. **MDO** logs the URL click and email sender metadata.
2. **Entra ID Protection** detects an unfamiliar sign-in / suspicious token replay.
3. **MDE** sees `WINWORD.EXE` spawn `powershell.exe` dropping an encrypted payload.
4. **Defender for Cloud** flags lateral movement attempts against an Azure SQL / VM workload.
5. **Purview** flags bulk download of files labeled *Confidential*.
6. **Sentinel** correlates everything with perimeter firewall logs and fires a Logic App ticket/Teams alert.

### Telemetry Flow Diagram

```mermaid
flowchart LR
    U["Laptop / Server\n(MDE)"] --> XDR["Microsoft Defender XDR\nUnified Incidents & Correlation"]
    E["Email / Teams\n(MDO)"] --> XDR
    I["Identity\n(Entra ID + MDI)"] --> XDR
    A["SaaS Apps\n(MDCA)"] --> XDR
    C["Azure / Hybrid Cloud\n(Defender for Cloud)"] --> SEN["Microsoft Sentinel\n(SIEM + SOAR)"]
    P["Data / DLP\n(Microsoft Purview)"] --> SEN
    F["3rd-Party Firewalls\n& Syslog/CEF"] --> SEN
    XDR -->|"Unified Incident & Alert Connector"| SEN
```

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
- Defender XDR excels at **deep, correlated Microsoft 365 signal + automated disruption**; Sentinel excels at **broad SIEM ingestion, third-party telemetry, long retention, and Logic Apps SOAR**.
- In SC-200, **Microsoft Purview** answers *"what sensitive data was touched?"* while **Defender for Cloud** answers *"what cloud infrastructure/workload was targeted?"*
- Always know which **portal** hosts what: **Defender portal** (`security.microsoft.com`), **Sentinel** (Azure portal or unified Defender portal), **Entra** (`entra.microsoft.com`), **Purview** (`purview.microsoft.com`).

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
