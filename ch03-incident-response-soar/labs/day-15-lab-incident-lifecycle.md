# Day 15 Lab — Triage Incident Queue, SLA Priority & Misclassification Catch

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 15 Notes](../day-15-incident-lifecycle.md) · [← Day 14 Lab (Ch 2)](../../ch02-sentinel-and-detections/labs/day-14-lab-ch02-capstone.md) · [Next Lab: Day 16 →](./day-16-lab-endpoint-ir.md)

## Objective
Prioritize a realistic 5-incident SOC queue using **blast radius + entity criticality + SLA**, then catch and fix **misclassified closed incidents**.

---

## Task 1 — Prioritize Your Incident Queue (1 = First, 5 = Last)

| Incident ID | Summary | Severity | Impacted Assets | Priority Rank (1–5) | Next Triage Action |
| --- | --- | :---: | --- | :---: | --- |
| `INC-101` | Approved Q4 Red Team simulated phishing | High | 3 test users (change ticket #CR-441) | | |
| `INC-102` | Possible LSASS dump + Cobalt Strike beacon | High | `DC-01` (Domain Controller) | | |
| `INC-103` | Single blocked spam email in quarantine | Low | 1 intern mailbox | | |
| `INC-104` | Impossible travel + new inbox forwarding rule | Medium | `cfo@contoso.example` (VIP) | | |
| `INC-105` | Unusual PowerShell script from IT patching | Medium | 15 servers (scheduled maintenance) | | |

---

## Task 2 — Intentionally Break It! (Catch the Misclassifications)

A night-shift analyst closed 4 incidents in a hurry. Spot **which ones were classified WRONG** and give the right classification:

| Incident | What Actually Happened | Analyst Closed As | Correct Classification (`TP` / `BP` / `FP` / `Reopen!`) | Why? |
| --- | --- | :---: | :---: | --- |
| `INC-201` | External attacker logged in as Finance VP with stolen cookie & created rule | `False Positive` | | |
| `INC-202` | Authorized penetration tester ran `BloodHound` (confirmed by CISO) | `False Positive` | | |
| `INC-203` | Brand-new backup tool tripped a poorly written regex KQL rule | `True Positive` | | |
| `INC-204` | Malware alert on isolated laptop, never investigated root cause | `Benign Positive` | | |

## Self-Check Rubric
- [ ] Ranked **`INC-102` (DC compromise)** and **`INC-104` (CFO BEC)** above lower-risk/authorized incidents.
- [ ] Correctly distinguished **True Positive**, **Benign Positive**, and **False Positive**.
