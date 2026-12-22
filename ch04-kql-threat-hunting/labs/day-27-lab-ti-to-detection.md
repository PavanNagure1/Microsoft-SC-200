# Day 27 Lab — Mock Threat Report → Parameterized Hunt → Analytics Rule

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 27 Notes](../day-27-ti-to-detection.md) · [← Day 26 Lab](./day-26-lab-sentinel-hunting.md) · [Next Lab: Day 28 →](./day-28-lab-ch04-capstone.md)

## Objective
Convert a realistic **mock threat advisory** into a **parameterized KQL hunt** using **`_GetWatchlist`** + **`ThreatIntelligenceIndicator`**, then promote it to a **Scheduled Rule**.

---

## Mock Threat Report — "APT-SAMPLE (FinStealer)"
- **C2 IPs:** `198.51.100.200`, `203.0.113.88`
- **Dropper SHA256:** `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` *(placeholder demo hash)*
- **Registry Persistence:** `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\HealthUpdater`
- **Behavior (TTP):** `rundll32.exe` executing a `.dll` from `C:\Users\Public\`

---

## Task 1 — Parameterized TI Hunt Query

```kql
let ActiveBadIPs =
    ThreatIntelligenceIndicator
    | where TimeGenerated > ago(14d)
    | summarize arg_max(TimeGenerated, *) by IndicatorId
    | where Active == true and ExpirationDateTime > now()
    | where ConfidenceScore >= 75
    | where isnotempty(NetworkIP)
    | project NetworkIP, ThreatType, Description, ConfidenceScore;
ActiveBadIPs
| join kind=inner (
    CommonSecurityLog
    | where TimeGenerated > ago(24h)
    | project TimeGenerated, SourceIP, DestinationIP, DeviceVendor, DeviceAction
) on $left.NetworkIP == $right.DestinationIP
```

Now write the **behavior-based (TTP)** companion query targeting `DeviceProcessEvents` + `DeviceRegistryEvents` (survives IP rotation!):

```kql
// Your TTP hunt for rundll32.exe from C:\Users\Public\ OR Run key persistence:


```

---

## Task 2 — Intentionally Break It! (Hardcoded IoCs Anti-Pattern)

Why is **hardcoding** `| where DestinationIP in ("198.51.100.200", "203.0.113.88")` inside 12 separate analytics rules a maintenance disaster?
List **2 reasons** and explain which **two features** replace hardcoding!

```text
Your answers:


```

## Self-Check Rubric
- [ ] Filtered TI indicators by **latest version (`arg_max`), `Active == true`, unexpired, and `ConfidenceScore`**.
- [ ] Built **both** an IoC-based hunt AND a durable TTP-based hunt!
- [ ] Mapped entity columns (`IP`, `Host`, `Account`) and MITRE tactic (`Persistence` / `CommandAndControl`).
