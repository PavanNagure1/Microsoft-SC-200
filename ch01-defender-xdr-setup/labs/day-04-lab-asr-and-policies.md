# Day 4 Lab — Draft ASR Policy, Break an App & Fix With Targeted Exclusion

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 4 Notes](../day-04-asr-and-policies.md) · [← Day 3 Lab](./day-03-lab-mde-onboarding.md) · [Next Lab: Day 5 →](./day-05-lab-air-action-center.md)

## Objective
Design an **ASR rollout policy** (Audit vs Warn vs Block), write the KQL query to review ASR audit hits, then **break a legitimate business app** with an overly strict rule and fix it safely with a **per-rule exclusion**.

---

## Task 1 — Design Your ASR Policy (Finance vs Developers)

Choose `Audit`, `Warn`, or `Block` for each group:

| ASR Rule | Finance Laptops | Dev Workstations | Reason |
| --- | :---: | :---: | --- |
| Block executable content from email & webmail | | | |
| Block Office apps from creating child processes | | | |
| Block credential stealing from `lsass.exe` | | | |
| Block process creations from PSExec & WMI | | | |
| Block untrusted & unsigned processes from USB | | | |

---

## Task 2 — Audit Hits in Advanced Hunting (KQL Practice)

Fill in the blank filter to find **all ASR audit & block events** over the last 7 days:

```kql
DeviceEvents
| where Timestamp > ago(7d)
| where ActionType startswith "Asr"
| summarize HitCount = count(), Devices = dcount(DeviceName)
    by ActionType, InitiatingProcessFileName, FileName
| sort by HitCount desc
```

*Bonus:* Add a `where ActionType endswith "Audited"` filter to isolate **only audit-mode hits** before flipping to Block!

---

## Task 3 — Intentionally Break It! (Broken Excel Add-In / Admin Script)

**Scenario:** You flip **"Block Office apps from creating child processes"** AND **"Block process creations from PSExec & WMI"** directly to **Block** without an Audit phase.
- Immediately, **Finance's signed ERP Excel Macro** stops launching `C:\ERP\ExportTool.exe`.
- **IT Admins' SCCM remote management** breaks when using WMI.

Answer:
1. **Where do you see the exact blocked event (portal + KQL table)?**
2. **Which fix is WRONG and dangerous:**
   - Option A: Disable both ASR rules globally for the whole company.
   - Option B: Exclude `C:\` in Defender Antivirus exclusions.
   - Option C: Add a **per-rule exclusion** for `C:\ERP\ExportTool.exe` (and target group scoping for SCCM server admins).
3. **Why is Option C strictly better than A and B?**

```text
Your answers:


```

## Self-Check Rubric
- [ ] Put risky/noisy dev rules in **Audit** first rather than blind Block.
- [ ] Checked `DeviceEvents` with `ActionType startswith "Asr"`.
- [ ] Used **per-rule ASR exclusion**, never global AV disable or `C:\` wildcard.
