# Day 28 — Chapter 4 Capstone & Check

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 27](./day-27-ti-to-detection.md) · [🧪 Today's Lab](./labs/day-28-lab-ch04-capstone.md) · [Next: Day 29 (Ch 5) →](../ch05-exam-readiness/day-29-mock-exam-review.md) · [📘 Ch 4 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 4 — KQL & Proactive Threat Hunting (Capstone) |
| **Domain Weight** | Perform threat hunting (20–25%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch04-kql-threat-hunting/day-28-ch04-lab.md` |

---

## Step 1 — Capstone Threat Hunting Blueprint (Days 22–27 Recap)

Today tests your **complete KQL & hunting workflow** from raw JSON logs to production detection rule + SOC executive brief:

| Stage | Day | Skill Exercised | Golden Check |
| --- | :---: | --- | --- |
| **1. Core KQL** | 22 | `where`, `project`, `extend`, `summarize`, `ago()` | Time filter **first**; `=~` & `has` over `==` & `contains` |
| **2. Correlation & Parsing** | 23 | `let`, `join kind=`, `parse_json`, `mv-expand`, `extract` | Explicit **`kind=`**; small table LEFT; `tostring()` on JSON |
| **3. Schema Mastery** | 24 | Picking the exact XDR or Sentinel table | **XDR = `Timestamp`** · **Sentinel = `TimeGenerated`** |
| **4. XDR Hunting** | 25 | Multi-table blast-radius pivots | 30-day default retention; short correlation time window! |
| **5. Sentinel Hunting** | 26 | Hypothesis → `HuntingBookmark` → Livestream → Workbook | Livestream ≠ 24×7 alerting; use TimeRange parameter! |
| **6. TI → Detection** | 27 | Parameterized IoC + TTP rule promotion | `arg_max` + `Active` + expiry + `ConfidenceScore` + TTP > IP! |

```mermaid
flowchart LR
    H["Hypothesis"] --> K["KQL Pivot\n(Email → Sign-in → Process\n→ Registry → Network → Cloud)"]
    K --> B["Evidence & Bookmarks\n(MITRE TTP Timeline)"]
    B --> D["Production Detection\n(Sentinel Rule OR XDR Custom)"]
    D --> R["Brief SOC Hunt Report\n(Scope + Containment Actions)"]
```

---

## Step 2 — Plan Your Full Hunt Workflow

Outline the exact stages you'll execute on the raw mock attack logs:

```text
1. Hypothesis:
2. Tables & Keys to Pivot On:
3. Evidence to Bookmark:
4. Detection Rule Type & Required Fields:
```

---

## Step 3 — Capstone Lab (Investigate Mock Raw Logs)

Open the dedicated lab sheet: **[🧪 Day 28 Capstone Lab — Full Hunt on `mock-attack-logs.json` →](./labs/day-28-lab-ch04-capstone.md)**  
Raw log file: **[mock-attack-logs.json](./sample-data/mock-attack-logs.json)**

---

## Step 4 — Review & Score Check

| Weak Area Identified | Fix Applied | Ready for Final Sprint (Ch 5)? |
| --- | --- | :---: |
| | | [ ] |

---

## Step 5 — End of Chapter 4 Checklist

- [ ] Finish **[ch04-kql-threat-hunting/99-chapter-summary.md](./99-chapter-summary.md)**
- [ ] Take the **10-question Chapter 4 Quiz**
- [ ] Log your **Week 4 score** in **[weekly-scores.md](../weekly-scores.md)**
- [ ] Commit & push Week 4 work to GitHub:

```powershell
git add .
git commit -m "ch04: complete chapter 4 capstone, summary, and week 4 quiz"
git push
```

- [ ] Advance to **[Chapter 5 / Day 29 — Mock Exam Simulation →](../ch05-exam-readiness/day-29-mock-exam-review.md)**
