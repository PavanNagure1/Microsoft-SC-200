# Day 13 Lab — MITRE ATT&CK Gap Audit & Anomaly Threshold Tuning

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 13 Notes](../day-13-mitre-anomalies.md) · [← Day 12 Lab](./day-12-lab-custom-detections.md) · [Next Lab: Day 14 →](./day-14-lab-ch02-capstone.md)

## Objective
Audit a sample company's active Sentinel rules against the **MITRE ATT&CK matrix**, identify blind spots, and **tune an Anomaly rule** using **Flighting** mode.

---

## Task 1 — Audit Rule Coverage Against MITRE ATT&CK

Here are the company's **only 5 active rules**:
1. Brute-force sign-in (`SigninLogs`) → `Credential Access`
2. Malware detected in email (`EmailEvents`) → `Initial Access`
3. Suspicious PowerShell (`DeviceProcessEvents`) → `Execution`
4. Failed SSH logins (`Syslog`) → `Credential Access`
5. Multiple failed MFA (`SigninLogs`) → `Credential Access`

| MITRE Tactic | Active Rule Count | Status (`Covered` / `GAP`) | Recommended Rule / Connector to Close Gap |
| --- | :---: | :---: | --- |
| Initial Access | 1 | | |
| Execution | 1 | | |
| **Persistence** | 0 | | |
| **Privilege Escalation** | 0 | | |
| **Defense Evasion** | 0 | | |
| Credential Access | 3 | | |
| **Lateral Movement** | 0 | | |
| **Exfiltration** | 0 | | |
| **Impact** | 0 | | |

---

## Task 2 — Tune an Anomaly Rule Safely (Flighting vs Production)

An anomaly rule *"Anomalous Azure AD / Entra ID Sign-In Volume"* triggers **500 anomaly rows/day** because your automated CI/CD service principal signs in heavily every hour.

1. Should you **delete** the anomaly rule, **switch to Flighting**, or **tune a duplicate in Flighting mode with a lower-noise threshold & exclusion**?
2. Write a KQL snippet joining `Anomalies` with `SigninLogs` to inspect the top noisy principals before excluding one:

```kql
Anomalies
| where TimeGenerated > ago(7d)
| summarize AnomalyCount = count() by RuleName, UserName, SourceIPAddress
| sort by AnomalyCount desc
```

---

## Task 3 — Intentionally Break It! (Why "Zero Anomalies" Isn't Success)

Suppose you raise the anomaly rule's threshold multiplier from `2.0` to **`100.0`** so `Anomalies` drops to **0 rows/week**.
- **What is the hidden consequence for Fusion and Threat Hunting?**
- **How do you balance signal vs noise properly?**

```text
Your answer:


```

## Self-Check Rubric
- [ ] Identified all 6 zero-coverage tactics in Task 1 and suggested concrete detections.
- [ ] Explained why **Anomalies** should stay tuned in **Flighting** before replacing **Production**.
- [ ] Noted that over-tuning anomalies starves **Fusion** and **Hunting** of weak-signal context.
