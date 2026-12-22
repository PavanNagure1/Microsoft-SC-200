# Day 29 — Full Practice Exam Simulation & Weak-Area Triage

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 28 (Ch 4)](../ch04-kql-threat-hunting/day-28-ch04-lab.md) · [🧪 Today's Lab](./labs/day-29-lab-mock-exam-drill.md) · [Next: Day 30 →](./day-30-final-review.md) · [📘 Ch 5 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 5 — Exam Readiness & Final Sprint |
| **Domain Weight** | All Domains Combined (Target: **80%+** consistent score) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch05-exam-readiness/day-29-mock-exam-review.md` |

---

## Step 1 — Exam-Simulation Strategy

Real **Exam SC-200** rewards **calm triage under time pressure**:
- **Passing Score:** `700 / 1000` (Aim for **80%+** on practice tests before booking!).
- **Read the *LAST* sentence first** on long scenario questions ("What should you configure *FIRST*?", "Which minimizes *cost*?", "Which follows *least privilege*?").
- **Eliminate 2 wrong answers immediately** (legacy MMA, global disable, password-only reset for stolen token, Basic tier for analytics rule, hardcoded IPs).

```mermaid
flowchart LR
    T["Timed Mock Exam\n(Flag <70% Confidence)"] --> R["Review EVERY Missed\n+ Guessed Question"]
    R --> M["5-Minute Mini-Lab\nper Weak Topic"]
    M --> U["Update Day Notes +\nLog Score in weekly-scores.md"]
```

---

## Step 2 — Confidence Tracking (Before Checking Answers!)

Before grading your mock exam, list **every question number where you felt `< 70%` sure**:

```text
Flagged <70% questions:
- Manage SOC Environment (40-45%):
- Respond to Security Incidents (35-40%):
- Perform Threat Hunting (20-25%):
```

---

## Step 3 — Hands-On Timed Drill & Weak-Area Mini-Labs

Open the dedicated lab sheet: **[🧪 Day 29 Lab — Timed Practice Drill & Weak-Area Triage →](./labs/day-29-lab-mock-exam-drill.md)**

---

## Step 4 — Missed-Question Error Log

| Q# / Topic | Why I Missed It (`Concept Gap` / `Misread` / `Rushed`) | Exact Fix / Rule to Remember | 5-Min Mini-Lab Done? |
| --- | --- | --- | :---: |
| | | | [ ] |
| | | | [ ] |
| | | | [ ] |
| | | | [ ] |
| | | | [ ] |

---

## Step 5 — Final Notes, Official Links & Git Commit

- [Microsoft Certified: Security Operations Analyst Associate](https://learn.microsoft.com/en-us/credentials/certifications/security-operations-analyst-associate/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)
- [ ] Log mock score in **[weekly-scores.md](../weekly-scores.md)** (`___ / 100`)

```powershell
git add ch05-exam-readiness/day-29-mock-exam-review.md ch05-exam-readiness/labs/day-29-lab-mock-exam-drill.md weekly-scores.md
git commit -m "day-29: complete full mock exam simulation and weak-area triage"
git push
```

- [ ] Move to **[Day 30 Notes →](./day-30-final-review.md)**
