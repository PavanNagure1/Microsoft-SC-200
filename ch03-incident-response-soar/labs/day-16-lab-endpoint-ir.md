# Day 16 Lab — Trace Timeline, Run Live Response & Full vs Selective Isolation

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 16 Notes](../day-16-endpoint-ir.md) · [← Day 15 Lab](./day-15-lab-incident-lifecycle.md) · [Next Lab: Day 17 →](./day-17-lab-email-ir.md)

## Objective
Investigate a simulated compromised endpoint timeline, pick the right **Live Response commands**, and decide between **Full** vs **Selective Isolation** (and catch a dangerous containment mistake).

---

## Task 1 — Read This Simulated Device Timeline

```text
09:12:03  OUTLOOK.EXE  -> User opened "Q4_Bonus_Calc.docm"
09:12:09  WINWORD.EXE  -> Spawned cmd.exe /c powershell -enc JABj...
09:12:14  powershell   -> Downloaded C:\Users\Public\update.exe from 203.0.113.77
09:12:20  update.exe   -> Created Scheduled Task "WinHealthCheck"
09:12:28  update.exe   -> Outbound TLS connection to 203.0.113.77:443
```

Answer:
1. **Initial execution vector:** `__________________`
2. **Persistence mechanism:** `__________________`
3. **C2 IP to block as custom Network Indicator:** `__________________`

---

## Task 2 — Order Your Live Response Commands

Fill in the exact MDE **Live Response** command for each goal:
| Goal | Live Response Command |
| --- | --- |
| List running processes & PIDs | |
| Show active network connections | |
| Check scheduled tasks / persistence | |
| Download `C:\Users\Public\update.exe` for malware analysis | |
| Delete & quarantine the malicious file + remove task | |

*(Hint: `processes`, `connections`, `scheduledtasks`, `getfile`, `remediate`)*

---

## Task 3 — Intentionally Break It! (Wrong Isolation Choice)

Compare two mistakes:
1. **Mistake A:** Analyst hits **Full Isolate** on a **critical Hospital ICU server** instead of scoping the process/file first. What happens?
2. **Mistake B:** Analyst hits **Selective Isolate** on a laptop that is **actively spreading ransomware via Teams attachments**! Why is **Selective** dangerous here?
3. **Bonus:** Why should you NOT click **"Release from isolation"** right after deleting `update.exe`? *(Hint: persistence + AV scan!)*

```text
Your answers:


```

## Self-Check Rubric
- [ ] Identified parent process chain (`OUTLOOK → WINWORD → cmd → powershell → update.exe`).
- [ ] Matched all 5 Live Response commands accurately.
- [ ] Explained when **Full** beats **Selective** isolation and checked persistence before releasing isolation.
