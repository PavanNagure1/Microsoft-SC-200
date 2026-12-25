# Day 29 — Full Practice Exam Simulation & Weak-Area Triage

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 28 (Ch 4)](../ch04-kql-threat-hunting/day-28-ch04-lab.md) · [🧪 Today's Lab](./labs/day-29-lab-mock-exam-drill.md) · [Next: Day 30 →](./day-30-final-review.md) · [📘 Ch 5 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 5 — Exam Readiness & Final Sprint |
| **Domain Weight** | All Domains Combined (Target: **80%+** consistent score) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch05-exam-readiness/day-29-mock-exam-review.md` |

---

## Step 1 — Detailed Exam-Simulation Strategy & Distractor Patterns

### 29.1 How Exam SC-200 Questions Are Structured
Microsoft role-based exams test **practical decision-making under constraints** — not rote trivia! Expect a mix of:
- **Case Studies:** Multi-tab business scenarios (environment, existing setup, problem statement, requirements) — *read the **actual question** first, then jump to the relevant requirement tab!*
- **Drag-and-Drop / Ordered Lists:** Sequencing IR actions (e.g., *token-theft containment order*, *ASR rollout phases*, *connector deployment*).
- **KQL Drop-Down / Fill-in-the-Blank:** Picking the right table name, `join kind=`, operator (`has` vs `contains`, `mv-expand`, `summarize`), or column (`Timestamp` vs `TimeGenerated`).
- **Hot Area / Yes-No Series:** *"Does this proposed solution meet the goal?"* — **treat each statement independently!**

### 29.2 The 10 Classic SC-200 "Wrong-Answer Distractors" (Eliminate Immediately!)
| When You See This Option… | Why It's Usually WRONG! | Pick Instead… |
| --- | --- | --- |
| **Legacy MMA / Log Analytics Agent** | Deprecated! | **Azure Monitor Agent (AMA) + DCR (+ Azure Arc)** |
| **Global Defender AV Exclusion (`C:\`)** | Disables ALL AV scanning! | **Per-rule ASR exclusion** or narrow hash/signer tuning |
| **ASR straight to Block on Day 1** | Breaks legitimate tools/macros! | **Audit mode (`2`)** → inspect `DeviceEvents` → **Block (`1`)** |
| **Password reset ONLY for stolen token** | Existing refresh tokens stay valid! | **Confirm Compromised + Revoke sign-in sessions** (+ MFA/OAuth/rules!) |
| **Basic / Auxiliary tier for an Analytics Rule** | Scheduled/NRT rules can't run on them! | **Analytics tier** (keep Basic/Aux for verbose raw logs!) |
| **Multiple workspaces "just to organize logs"** | Breaks correlation & raises cost! | **Single workspace** unless residency/tenant split! |
| **NRT rule with `join` / `union` / cross-workspace** | Unsupported by NRT! | **Scheduled rule (5 min)** |
| **Custom Detection dropping `Timestamp`/`ReportId`** | Rejected by Defender XDR! | Keep **`Timestamp`**, **`ReportId`**, and an **Entity ID** (`arg_max()`) |
| **Authorized Red Team closed as `False Positive`** | Detection actually worked correctly! | **`Benign Positive`** |
| **Livestream for 24×7 alerting** | Stops when session ends! | **Scheduled / NRT Analytics Rule** |

### 29.3 Triage Protocol — Don't Waste Time Reviewing What You Already Know!
Use the **`< 70%` Confidence Rule**:
1. While taking the mock exam, write down **every question where you felt `< 70%` sure** — *even if you end up guessing right!*
2. Grade your exam, then group misses + lucky guesses by **SC-200 Domain**:
   - **Manage a security operations environment (40–45%)** → Review Ch 1 & Ch 2!
   - **Respond to security incidents (35–40%)** → Review Ch 3!
   - **Perform threat hunting (20–25%)** → Review Ch 4!
3. Redo **every weak topic** as a **5-minute mini-lab** (rewrite the KQL, sketch the RBAC/tier rule, or recite the containment order without notes!).

### 29.4 Simulation Feedback Loop

```mermaid
flowchart LR
    T["Timed Mock Exam\n(Flag ALL <70% Guesses)"] --> G["Grade by Domain\n(40-45% / 35-40% / 20-25%)"]
    G --> R["Classify Every Error:\nConcept Gap vs Misread vs Rushed"]
    R --> M["5-Minute Mini-Lab\nper Weak Topic"]
    M --> U["Update Notes + Log Score\nin weekly-scores.md"]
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
