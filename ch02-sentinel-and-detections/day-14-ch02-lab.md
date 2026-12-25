# Day 14 — Chapter 2 Capstone & Check

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 13](./day-13-mitre-anomalies.md) · [🧪 Today's Lab](./labs/day-14-lab-ch02-capstone.md) · [Next: Day 15 (Ch 3) →](../ch03-incident-response-soar/day-15-incident-lifecycle.md) · [📘 Ch 2 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 2 — Microsoft Sentinel SIEM Setup & Detections (Capstone) |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch02-sentinel-and-detections/day-14-ch02-lab.md` |

---

## Step 1 — Capstone Detection Engineering Pipeline (Days 8–13 Recap)

Today integrates **every Microsoft Sentinel & detection engineering layer** before moving into Incident Response & SOAR (Chapter 3):

| Stage | Day | Key Design Choice | Golden Rule |
| --- | :---: | --- | --- |
| **1. Foundation** | 8 | Workspaces, RBAC & Table Tiers | Single workspace unless residency/legal split; **Analytics** for rules, **Basic/Aux** for verbose raw; separate `Playbook Operator` |
| **2. Ingestion** | 9 | Content Hub Solutions + AMA/DCR | Never legacy MMA; XPath/facility filters at source; **Linux forwarder (:514)** for CEF; monitor `Heartbeat` vs table |
| **3. Context** | 10 | TI (TAXII/API/MDTI) + Watchlists | `arg_max` + `Active == true` + unexpired + `ConfidenceScore`; Watchlist CSV needs unique **`SearchKey`** |
| **4. SIEM Rules** | 11 | Scheduled / NRT / MS Security / Fusion / TI | **`Lookback >= Frequency + latency buffer`**; NRT = 1m (no joins); always **map entities**! |
| **5. XDR Rules** | 12 | Defender XDR Custom Detections | Free + native containment on XDR tables; **MUST keep `Timestamp`, `ReportId`, and Entity ID** |
| **6. Coverage** | 13 | Anomalies + MITRE ATT&CK | Test anomalies in **Flighting**; close active gaps across Persistence, Lateral Movement, Exfil & Impact |

```mermaid
flowchart LR
    SRC["Log Sources\n(Entra, XDR, Win DCs, Firewalls)"] --> COL["Content Hub +\nAMA / DCR (XPath Filter)"]
    COL --> TIER["Workspace Tiers\n(Analytics vs Basic/Aux)"]
    TIER --> ENR["Enrichment\n(TI + Watchlists + Anomalies)"]
    ENR --> DET["Rules\n(Sentinel Analytics + XDR Custom)"]
    DET --> MIT["MITRE ATT&CK\nCoverage & Gap Audit"]
    MIT --> CH3["Handoff to Ch 3:\nIncident Response & SOAR Playbooks"]
```

---

## Step 2 — Draw Your Detection Engineering Pipeline End-to-End

Draw from **raw log source** → **connector/DCR** → **table tier** → **enrichment (TI/watchlist)** → **rule** → **MITRE dashboard**:

```text
Your end-to-end pipeline:


```

---

## Step 3 — Capstone Lab

Open the dedicated lab sheet: **[🧪 Day 14 Capstone Lab — Full Sentinel Build Spec →](./labs/day-14-lab-ch02-capstone.md)**

---

## Step 4 — Review & Score Check

| Weak Area Identified | Fix Applied | Ready for Ch 3? |
| --- | --- | :---: |
| | | [ ] |

---

## Step 5 — End of Chapter 2 Checklist

- [ ] Finish **[ch02-sentinel-and-detections/99-chapter-summary.md](./99-chapter-summary.md)**
- [ ] Take the **10-question Chapter 2 Quiz**
- [ ] Log your **Week 2 score** in **[weekly-scores.md](../weekly-scores.md)**
- [ ] Commit & push Week 2 work to GitHub:

```powershell
git add .
git commit -m "ch02: complete chapter 2 capstone, summary, and week 2 quiz"
git push
```

- [ ] Advance to **[Chapter 3 / Day 15 — Unified Incident Lifecycle →](../ch03-incident-response-soar/day-15-incident-lifecycle.md)**
