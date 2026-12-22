# Day 12 Lab — Convert Advanced Hunting Query to Custom Detection & Break It

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 12 Notes](../day-12-custom-detections.md) · [← Day 11 Lab](./day-11-lab-analytics-rules.md) · [Next Lab: Day 13 →](./day-13-lab-mitre-anomalies.md)

## Objective
Convert an Advanced Hunting KQL query into a **valid Defender XDR Custom Detection** with **native remediation actions**, then break it by dropping `Timestamp`/`ReportId` and fix it properly.

---

## Task 1 — Fix This Broken Custom Detection Query

This Advanced Hunting query **fails** when you click **"Create detection rule"**:

```kql
DeviceProcessEvents
| where FileName =~ "certutil.exe"
| where ProcessCommandLine has_any ("-urlcache", "-split", "http")
| summarize Hits = count() by DeviceName, AccountName, ProcessCommandLine
```

**Why does it fail?** List the 3 missing columns:
1. `________`
2. `________`
3. `________` *(e.g. `DeviceId` or `InitiatingProcessSHA256`)*

**Rewrite it cleanly** using `arg_max()` or removing `summarize` so Custom Detection accepts it:

```kql
// Your fixed Custom Detection query here:


```

---

## Task 2 — Pick Frequency & Automated Response Actions

For the fixed `certutil.exe` download rule:
| Setting | Your Choice | Why? |
| --- | --- | --- |
| Frequency (`Continuous (NRT)` / `1h` / `3h` / `12h` / `24h`) | | |
| Alert Severity | | |
| Impacted Entity column | `DeviceId` / `AccountObjectId` / `SHA256` | |
| Automated Action on Device | `Isolate device` / `Collect investigation package` / `Run AV scan` | |
| Automated Action on File | `Quarantine file` / `Allow/Block` | |

---

## Task 3 — Intentionally Break It! (Wrong Rule Platform)

Suppose you try to paste this query into **Defender XDR Custom Detections**:
```kql
CommonSecurityLog
| where DeviceVendor == "Palo Alto Networks"
| where DeviceAction == "deny"
| summarize Count = count() by SourceIP
```
1. **Why will Defender XDR reject it?**
2. **Where MUST this rule live instead?** *(Hint: Sentinel Scheduled rule!)*
3. **If you still want automated blocking of the attacker's IP, how do you trigger that from Sentinel?**

```text
Your answers:


```

## Self-Check Rubric
- [ ] Preserved `Timestamp`, `ReportId`, and an entity ID column (`DeviceId`/`AccountSid`/etc.).
- [ ] Chose safe, proportional native remediation actions.
- [ ] Correctly separated XDR-only tables from third-party Sentinel tables (`CommonSecurityLog`).
