# Day 28 Capstone Lab — Investigate Mock Raw Logs & Write Detection + Report

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 28 Notes](../day-28-ch04-lab.md) · [← Day 27 Lab](./day-27-lab-ti-to-detection.md) · [Next Lab: Day 29 (Ch 5) →](../../ch05-exam-readiness/labs/day-29-lab-mock-exam-drill.md)

## Objective
Investigate **[mock-attack-logs.json](../sample-data/mock-attack-logs.json)** end-to-end, reconstruct the attacker's TTPs, write **one KQL detection query** (valid for either Sentinel Scheduled Rule or Defender Custom Detection), and write a **brief SOC hunt report**.

---

## Task 1 — Reconstruct the Timeline & MITRE ATT&CK TTPs

| Time (UTC) | Table | What Happened | MITRE Tactic |
| :---: | --- | --- | --- |
| `01:12:04` | `EmailEvents` | | |
| `01:14:19` | `UrlClickEvents` | | |
| `01:18:45` | `SigninLogs` | | |
| `01:21:02` | `DeviceProcessEvents` | | |
| `01:21:18` | `DeviceRegistryEvents` | | |
| `01:22:05` | `DeviceNetworkEvents` | | |
| `01:25:30` | `CloudAppEvents` | | |

---

## Task 2 — Bonus Local Parse (Optional PowerShell Check)

Run inside this repo folder to inspect the JSON timeline locally:
```powershell
Get-Content ch04-kql-threat-hunting/sample-data/mock-attack-logs.json | ConvertFrom-Json | Format-Table Timestamp, Table, DeviceName, ActionType
```

---

## Task 3 — Write Your Production Detection Query + Brief Report

1. **Detection Query:** Write a KQL rule that catches **WinWord spawning hidden PowerShell downloading a file** *(make sure you include `Timestamp`, `ReportId`, and `DeviceId` if targeting Defender XDR Custom Detection — OR entity mapping if Sentinel!)*:
   ```kql
   // Your production detection query:


   ```
2. **Short Hunt Report (5 lines max):** Compromised user, compromised device, C2 IP, persistence artifact, and **3 immediate remediation steps**.

```text
Your brief SOC report:


```

## Completion Gate
- [ ] All 7 log events mapped accurately to MITRE ATT&CK tactics.
- [ ] Detection query is syntactically clean and meets rule-platform column rules.
- [ ] Completed the **10-Question Quiz** in [99-chapter-summary.md](../99-chapter-summary.md) and logged Week 4 score in [weekly-scores.md](../../weekly-scores.md).
