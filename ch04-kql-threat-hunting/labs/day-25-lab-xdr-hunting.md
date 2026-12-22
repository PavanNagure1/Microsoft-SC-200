# Day 25 Lab — Multi-Table Defender XDR Blast-Radius Hunt

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 25 Notes](../day-25-xdr-hunting.md) · [← Day 24 Lab](./day-24-lab-sc200-schemas.md) · [Next Lab: Day 26 →](./day-26-lab-sentinel-hunting.md)

## Objective
Write a **3-step multi-table Advanced Hunting pivot** starting from a single suspicious **email sender** → **device execution** → **C2 network connection**, and spot **where a 30-day retention break** hides older activity.

---

## Task 1 — Multi-Table XDR Pivot Query

Follow the chain: `EmailEvents` → `DeviceProcessEvents` (Office spawning script) → `DeviceNetworkEvents`:

```kql
let Lookback = 7d;
let SusRecipients =
    EmailEvents
    | where Timestamp > ago(Lookback)
    | where SenderFromDomain =~ "cont0so-billing.example"
    | distinct RecipientEmailAddress;
DeviceProcessEvents
| where Timestamp > ago(Lookback)
| where InitiatingProcessFileName in~ ("winword.exe", "excel.exe", "outlook.exe")
| where FileName in~ ("powershell.exe", "cmd.exe", "mshta.exe", "wscript.exe")
| project Timestamp, DeviceId, DeviceName, AccountName, FileName, ProcessCommandLine, InitiatingProcessAccountUpn
| join kind=inner (
    DeviceNetworkEvents
    | where Timestamp > ago(Lookback)
    | where RemoteIPType == "Public"
    | project NetTime = Timestamp, DeviceId, RemoteIP, RemotePort, RemoteUrl
) on DeviceId
| where NetTime between (Timestamp .. (Timestamp + 5m))
```

*Questions:*
1. What does **`where NetTime between (Timestamp .. (Timestamp + 5m))`** accomplish? *(Why is a time window critical here?)*
2. Which **entity pivot** would you run next if `RemoteIP = 198.51.100.77` shows up on **3 OTHER laptops**?

---

## Task 2 — Intentionally Break It! (30-Day Retention Wall)

An attacker initially breached a laptop **45 days ago** and lay dormant until today. You run Advanced Hunting in Defender XDR with `where Timestamp > ago(60d)`.
1. **Why do zero rows appear from 45 days ago?**
2. **Where MUST you look instead if you forward Defender logs long-term?** *(Hint: Sentinel / Log Analytics workspace retention!)*

```text
Your answers:


```

## Self-Check Rubric
- [ ] Explained the **5-minute correlation window** (prevents matching unrelated network events days apart!).
- [ ] Pivoted outward from `RemoteIP` to discover *other* affected devices.
- [ ] Caught the **30-day Advanced Hunting retention limit** vs Sentinel long-term retention.
