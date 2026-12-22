# Day 7 Capstone Lab — Rescue a Misconfigured Defender XDR Tenant

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 7 Notes](../day-07-ch01-lab.md) · [← Day 6 Lab](./day-06-lab-mdo-mdca-policies.md) · [Next Lab: Day 8 (Ch 2) →](../../ch02-sentinel-and-detections/labs/day-08-lab-sentinel-workspace.md)

## Scenario — "Northwind Traders" Tenant Audit
You are hired as the new Security Operations Analyst. The previous admin rushed the Defender XDR setup and left **6 major flaws**. Diagnose and fix every single one using skills from Days 1–6.

| # | Symptom Found in Audit | Root Cause (Which Day's Concept?) | Exact Remediation Step | Verification Check |
| :---: | --- | --- | --- | --- |
| 1 | Tier 1 SOC analysts receive 250 emails/day for *Low* alerts & ignore real High alerts | | | |
| 2 | An internal vulnerability scanner triggers alerts, so someone created a suppression rule matching *all* alerts containing `"PowerShell"` | | | |
| 3 | 14 Azure Windows Servers show **"No sensor data"** in Defender portal | | | |
| 4 | A production SQL server `DEV-SQL-PROD01` was auto-remediated offline during patching | | | |
| 5 | Developers' build tool was killed immediately after someone enabled all ASR rules in **Block** mode on Day 1 | | | |
| 6 | Execs still click lookalike phishing links (`n0rthwind.com`) and download *Confidential* files on personal home PCs | | | |

---

## Bonus Architecture Check
Sketch how the fixed Defender XDR tenant hands incidents forward to **Microsoft Sentinel** (setting up tomorrow's Chapter 2!).

```text
Your fixed architecture handoff note:


```

## Completion Gate
- [ ] All 6 flaws mapped to the exact feature/policy + verification step.
- [ ] Zero unsafe shortcuts (no global disables, no broad exclusions, no excess RBAC).
- [ ] Completed the **10-Question Quiz** in [99-chapter-summary.md](../99-chapter-summary.md) and logged score in [weekly-scores.md](../../weekly-scores.md).
