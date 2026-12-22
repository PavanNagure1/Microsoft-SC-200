# Day 14 — Chapter 2 Capstone & Check

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 13](./day-13-mitre-anomalies.md) · [🧪 Today's Lab](./labs/day-14-lab-ch02-capstone.md) · [Next: Day 15 (Ch 3) →](../ch03-incident-response-soar/day-15-incident-lifecycle.md) · [📘 Ch 2 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 2 — Microsoft Sentinel SIEM Setup & Detections (Capstone) |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch02-sentinel-and-detections/day-14-ch02-lab.md` |

---

## Step 1 — Capstone Goal

Today pulls together **Days 8–13** into one **Detection Engineering Pipeline**:
1. Workspace, RBAC & Analytics/Basic/Aux Tiers (Day 8)
2. Content Hub Solutions, Connectors & AMA/DCRs (Day 9)
3. Threat Intelligence & Watchlists (Day 10)
4. Sentinel Analytics Rules (Scheduled, NRT, MS Security, Fusion, TI) (Day 11)
5. Defender XDR Custom Detections (Day 12)
6. Anomalies & MITRE ATT&CK Coverage Gap Report (Day 13)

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
