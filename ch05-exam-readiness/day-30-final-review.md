# Day 30 — Final Rapid Review & Exam Day Playbook

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 29](./day-29-mock-exam-review.md) · [🧪 Today's Lab](./labs/day-30-lab-rapid-fire-drill.md) · [📘 Final Cheat Sheet](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 5 — Exam Readiness & Final Sprint (Final Day!) |
| **Domain Weight** | All Domains Combined |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch05-exam-readiness/day-30-final-review.md` |

---

## Step 1 — Final Sprint Strategy & Exam-Day Execution

Today is **active recall + calm readiness** — NOT cramming brand-new topics!

### 30.1 The 3 Final Readiness Benchmarks
1. **Consistent Score:** **`80%+`** on official Microsoft Learn practice assessment & blind re-runs of your 4 chapter quizzes (`32+/40`).
2. **Blank-Page Recall:** Write your **1-page SC-200 cheat sheet from memory** (Step 2 below) and verify against **[99-chapter-summary.md](./99-chapter-summary.md)**.
3. **Rapid-Fire Weakest 20%:** Score `8+/10` on **[Day 30 Rapid-Fire Drill](./labs/day-30-lab-rapid-fire-drill.md)**.

### 30.2 Smart Time Management Inside the Real Exam
- **Watch the Clock:** Never burn > 2 minutes stuck on one tricky question — pick your best educated choice, **mark for review**, and keep moving!
- **Case Studies Warning:** Remember that once you **submit/leave a case study section**, you normally **cannot return** to change those answers — review flagged case-study questions *before* clicking Next!
- **Using Open-Book Microsoft Learn (Available in Role-Based Exams):**
  - **Use it ONLY** to double-check *one specific fact* (exact RBAC role name, table column, port, or NRT limit).
  - **Do NOT** read long tutorials — you'll run out of time!
- **Read the Constraint Words Twice:** **`FIRST`**, **`LEAST administrative effort`**, **`LOWEST cost`**, **`LEAST privilege`**, **`EACH correct answer presents a complete solution`**.

### 30.3 Portal-to-Task Instant Recall Table
| If the Question Says… | Open This Portal / Blade |
| --- | --- |
| Unified RBAC, Device Groups, Onboarding, ASR reports, AIR, Email alerts, Alert tuning | **`security.microsoft.com` (Defender portal)** |
| Threat Explorer, Safe Links, Safe Attachments, Anti-Phishing, Submissions, TABL | **`security.microsoft.com` → Email & collaboration** |
| Shadow IT / Cloud Discovery, OAuth apps, Session & Activity Policies | **`security.microsoft.com` → Cloud apps** |
| Log Analytics tiers, Content Hub, AMA/DCR, Watchlists, Analytics Rules, Automation/Playbooks, Workbooks, Hunting | **Azure Portal → Microsoft Sentinel** *(or unified Defender portal!)* |
| Risky Users, Risky Sign-ins, Conditional Access risk policies, PIM | **`entra.microsoft.com`** |
| Sensitivity labels, DLP, Insider Risk Management, Unified Audit Log | **`purview.microsoft.com`** |
| Secure Score, CSPM, CWPP plans (Servers/Containers/Storage/SQL/Key Vault), JIT VM Access | **Azure Portal → Defender for Cloud** |

---

## Step 2 — Your 1-Page SC-200 Cheat Sheet From Memory (No Peeking!)

```text
1. Key Ports & Connectors (Syslog/CEF, AMA/DCR, TAXII):

2. Defender XDR (RBAC, Device Groups, ASR Modes, AIR Levels, MDO, MDCA):

3. Sentinel (Tiers, RBAC, 5 Rule Types, Custom Detection Required Columns):

4. Incident Response (TP/BP/FP, Full vs Selective Isolation, Token Theft, Playbooks):

5. Top KQL Operators & Key Tables (Timestamp vs TimeGenerated):
```

---

## Step 3 — Rapid-Fire Weakest-20% Drill

Open the dedicated lab sheet: **[🧪 Day 30 Lab — Rapid-Fire KQL & Scenario Drill →](./labs/day-30-lab-rapid-fire-drill.md)**

---

## Step 4 — Gap Check vs Official Study Guide

- [ ] Compare your Step 2 sheet against [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200).
- [ ] Mark any last-minute reminder below:

```text
Last-minute exam reminders:


```

---

## Step 5 — Final Repository Push & Celebration!

- [ ] Finish **[ch05-exam-readiness/99-chapter-summary.md](./99-chapter-summary.md)**
- [ ] Confirm **80%+** readiness logged in **[weekly-scores.md](../weekly-scores.md)**
- [ ] Check off Day 30 in **[README.md](../README.md)**
- [ ] Push your complete 30-day SC-200 study repo to GitHub:

```powershell
git add .
git commit -m "day-30: complete 30-day SC-200 study plan and final readiness review"
git push
```

Good luck on Exam SC-200 — you built real SOC muscle memory every single day! 🎯
