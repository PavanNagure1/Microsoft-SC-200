# Day 26 Lab — LOLBin Hypothesis, Bookmark Promotion, Livestream & Workbook

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 26 Notes](../day-26-sentinel-hunting.md) · [← Day 25 Lab](./day-25-lab-xdr-hunting.md) · [Next Lab: Day 27 →](./day-27-lab-ti-to-detection.md)

## Objective
Turn a LOLBin hunting hypothesis into a **Sentinel hunting workflow** covering **Bookmarks**, **Livestream**, **Incident promotion**, and a **Workbook visualization**.

---

## Task 1 — LOLBin Hunting Query

```kql
SecurityEvent
| where TimeGenerated > ago(7d)
| where EventID == 4688
| where Process has_any ("certutil.exe", "bitsadmin.exe", "mshta.exe", "regsvr32.exe")
| where CommandLine has_any ("http://", "https://", "scrobj", "-urlcache", "/transfer")
| project TimeGenerated, Computer, Account, Process, ParentProcessName, CommandLine
```

**Visualize it as a Workbook chart** (add one line!):
```kql
| summarize Hits = count() by bin(TimeGenerated, 1d), Process
| render timechart
```

---

## Task 2 — Bookmark & Promote Checklist

1. Select a suspicious hit (`SRV-APP02`, `certutil.exe -urlcache -split -f http://...`) → click **Add bookmark**.
2. Which **Entities** must you map inside the bookmark? (`Host`, `Account`, `IP`/`URL`)
3. How do you verify saved bookmarks via KQL? *(Table name: **`HuntingBookmark`**!)*
4. Promote it to a **New Incident** (vs attaching to an existing incident).

---

## Task 3 — Intentionally Break It! (Livestream Misuse Trap)

An analyst leaves a **Livestream** running on their laptop for an active attacker and goes home for the weekend, assuming it works just like an **Analytics Rule**.
1. **What happens when they close their browser tab / log out?**
2. **Which Sentinel feature replaces Livestream for permanent 24×7 detection?**
3. **Also:** What **extra step** happens in a Workbook if you want leadership to filter by **last 7d vs 30d** without editing KQL? *(Hint: **Workbook TimeRange Parameter**!)*

```text
Your answers:


```

## Self-Check Rubric
- [ ] Built a testable LOLBin KQL hunt + `render timechart` Workbook visual.
- [ ] Mapped bookmark entities and named the **`HuntingBookmark`** table.
- [ ] Explained why **Livestream** is NOT a substitute for a **Scheduled/NRT Analytics Rule**.
