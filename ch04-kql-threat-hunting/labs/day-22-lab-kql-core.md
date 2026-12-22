# Day 22 Lab — Build, Run & Break 8 Starter KQL Queries

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 22 Notes](../day-22-kql-core.md) · [← Day 21 Lab (Ch 3)](../../ch03-incident-response-soar/labs/day-21-lab-ch03-capstone.md) · [Next Lab: Day 23 →](./day-23-lab-kql-joins-parsing.md)

## Objective
Practice the **8 essential KQL starter queries** (run in the free Microsoft Log Analytics Demo workspace **`https://aka.ms/LADemo`** or your own lab!) and **intentionally break** 3 classic KQL gotchas.

---

## Task 1 — Run / Trace the 8 Starter Queries

1. **Sample 10 rows:**
   ```kql
   SecurityAlert | take 10
   ```
2. **Filter last 24h + High severity:**
   ```kql
   SecurityAlert
   | where TimeGenerated > ago(24h)
   | where AlertSeverity == "High"
   | project TimeGenerated, AlertName, CompromisedEntity, ProductName
   ```
3. **Count failed sign-ins per user (`bin()` 1-hour buckets):**
   ```kql
   SigninLogs
   | where TimeGenerated > ago(24h) and ResultType != 0
   | summarize FailedCount = count() by UserPrincipalName, bin(TimeGenerated, 1h)
   | sort by FailedCount desc
   ```
4. **Distinct count (`dcount`) of IPs per user:**
   ```kql
   SigninLogs
   | where TimeGenerated > ago(7d)
   | summarize UniqueIPs = dcount(IPAddress), IPList = make_set(IPAddress, 5) by UserPrincipalName
   | where UniqueIPs >= 5
   ```
5. **Add derived column with `extend` + `case()`:**
   ```kql
   SecurityEvent
   | where TimeGenerated > ago(1d) and EventID in (4624, 4625)
   | extend Outcome = case(EventID == 4624, "Success", EventID == 4625, "Failed", "Other")
   | summarize Count = count() by Account, Outcome
   ```
6. **Top 10 talking firewall IPs (`CommonSecurityLog`):**
   ```kql
   CommonSecurityLog
   | where TimeGenerated > ago(24h)
   | summarize Hits = count() by SourceIP
   | top 10 by Hits desc
   ```
7. **Token-fast `has` vs `contains` (`SecurityEvent`):**
   ```kql
   SecurityEvent
   | where TimeGenerated > ago(24h) and EventID == 4688
   | where CommandLine has "powershell"
   | project TimeGenerated, Computer, Account, CommandLine
   ```
8. **Case-insensitive `=~` check:**
   ```kql
   SecurityEvent
   | where TimeGenerated > ago(24h)
   | where Process =~ "CMD.EXE"
   | summarize count() by Computer
   ```

---

## Task 2 — Intentionally Break It! (Fix All 3 Broken Queries)

| # | Broken Query | Why It Breaks / Runs Slowly / Returns 0 Rows | Fixed Query |
| :---: | --- | --- | --- |
| **A** | `DeviceProcessEvents \| where FileName == "POWERSHELL.EXE"` | | |
| **B** | `SigninLogs \| summarize count() by UserPrincipalName \| where TimeGenerated > ago(24h)` | | |
| **C** | `SigninLogs \| where TimeGenerated > ago(1d) \| summarize count() by UserPrincipalName \| project UserPrincipalName, IPAddress` | | |

```text
Paste your query results or Task 2 fixes here:


```

## Self-Check Rubric
- [ ] Caught **A:** `==` is case-sensitive → use `=~ "powershell.exe"`.
- [ ] Caught **B:** `summarize` dropped `TimeGenerated` (and time filter must come **before** `summarize`!).
- [ ] Caught **C:** `summarize` dropped `IPAddress` → add `IPAddress` to `by` or use `make_set(IPAddress)`.
