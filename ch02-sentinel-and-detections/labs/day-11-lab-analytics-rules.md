# Day 11 Lab — Build Scheduled & NRT Rules + Break the Lookback Window

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 11 Notes](../day-11-analytics-rules.md) · [← Day 10 Lab](./day-10-lab-ti-and-watchlists.md) · [Next Lab: Day 12 →](./day-12-lab-custom-detections.md)

## Objective
Design one **Scheduled** brute-force rule and one **NRT** Break-Glass rule with full **entity mapping**, then break the **lookback window** to see how attackers slip straight through the gap.

---

## Task 1 — Draft a Scheduled Analytics Rule

```yaml
name: "Entra ID - Password Spray / Brute Force Threshold"
rule_type: "Scheduled"
severity: "High"
tactics: ["CredentialAccess"]
query_frequency: "1h"          # Runs every 1 hour
lookback_period: "1h15m"       # Why the +15m buffer?
trigger_threshold: "is greater than 0"
event_grouping: "Single alert" # vs Trigger alert per event
entity_mapping:
  - entity: "Account"
    identifier: "FullName"
    column: "UserPrincipalName"
  - entity: "IP"
    identifier: "Address"
    column: "IPAddress"
```

```kql
SigninLogs
| where ResultType == "50126" // Invalid username or password
| summarize FailedCount = count(), Apps = make_set(AppDisplayName)
    by UserPrincipalName, IPAddress
| where FailedCount >= 15
```

---

## Task 2 — Draft an NRT Analytics Rule (Break-Glass Login)

```kql
SigninLogs
| where UserPrincipalName =~ "breakglass@contoso.example"
| project TimeGenerated, UserPrincipalName, IPAddress, Location, ResultType, AppDisplayName
```

Check:
- Does this query use `join`, `union`, or cross-workspace? (`Yes / No`)
- Why does **NRT** fit here better than a 1-hour Scheduled rule?

---

## Task 3 — Intentionally Break It! (Lookback Gap Timeline)

Suppose an admin misconfigures the **Scheduled Rule** in Task 1 to:
- **`query_frequency` = `1 hour`** (runs at 01:00, 02:00, 03:00…)
- **`lookback_period` = `15 minutes`** (scans only `00:45–01:00`, `01:45–02:00`, `02:45–03:00`!)

An attacker launches a brute-force spray at **`01:10 → 01:30 UTC`**.

1. **Will the rule EVER detect the attack?**
2. **Draw the timeline showing the 45-minute blind gap every single hour.**
3. **Also:** What happens if `lookback_period` is `1h`, frequency is `1h`, AND a log arrives **8 minutes late** due to ingestion latency?

```text
Your timeline & fix:


```

## Self-Check Rubric
- [ ] Mapped at least `Account` and `IP` entities in Task 1.
- [ ] Kept Task 2 NRT query free of unsupported operators (`join`, cross-workspace).
- [ ] Clearly proved why **`lookback_period` must be `>= query_frequency` + latency buffer**.
