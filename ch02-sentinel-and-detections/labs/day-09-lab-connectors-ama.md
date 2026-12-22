# Day 9 Lab — Data Collection Plan, DCR Filtering & Broken Heartbeat

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 9 Notes](../day-09-connectors-ama.md) · [← Day 8 Lab](./day-08-lab-sentinel-workspace.md) · [Next Lab: Day 10 →](./day-10-lab-ti-and-watchlists.md)

## Objective
Build a complete **Content Hub + Data Connector + DCR filtering plan**, then diagnose a **broken AMA heartbeat / silent CEF connector**.

---

## Task 1 — Data Collection Plan

| Source | Content Hub Solution | Connector Type | Target Table | DCR Filter Strategy |
| --- | --- | --- | --- | --- |
| Entra ID Sign-ins & Audits | | | `SigninLogs`, `AuditLogs` | N/A (cloud connector) |
| Microsoft Defender XDR | | | `SecurityIncident`, `SecurityAlert`, `Device*` | |
| On-Prem Windows DCs (x4) | | | `SecurityEvent` | |
| Linux Web Servers (Ubuntu) | | | `Syslog` | |
| Palo Alto / Fortinet Firewall | | | `CommonSecurityLog` | |

---

## Task 2 — DCR Cost-Cutting Filter (XPath Example)

Suppose you only want **Logon Success (4624)**, **Logon Failure (4625)**, **Account Lockout (4740)**, and **Process Creation (4688)** from Windows Security Event Logs instead of `All Events`:

```xml
Security!*[System[(EventID=4624 or EventID=4625 or EventID=4740 or EventID=4688)]]
```
*Question:* Why is filtering inside the **DCR XPath** better than ingesting everything and filtering it out inside a Sentinel Analytics Rule?

---

## Task 3 — Intentionally Break It! (Silent Connector / Dead Heartbeat)

**Scenario:** Yesterday, `CommonSecurityLog` ingested 5,000 events/hour from Linux forwarder `lx-cef-01`. Today at **03:00 UTC**, ingestion dropped to **0**.

Run this KQL diagnostic query mentally (or in `https://aka.ms/LADemo` / your workspace):

```kql
Heartbeat
| where TimeGenerated > ago(24h)
| summarize LastSeen = max(TimeGenerated) by Computer, OSType, Version
| extend MinutesSilent = datetime_diff('minute', now(), LastSeen)
| where MinutesSilent > 30
| sort by MinutesSilent desc
```

1. **Case A:** `lx-cef-01` has **NO heartbeat for 4 hours**. Check what 3 things? *(Hint: VM state, AMA service, outbound HTTPS 443 / proxy.)*
2. **Case B:** `lx-cef-01` **IS sending fresh Heartbeats**, but `CommonSecurityLog` is **0**. What broke? *(Hint: `rsyslog`/UDP 514, firewall export, or DCR association!)*

```text
Your diagnostic checklist:


```

## Self-Check Rubric
- [ ] Selected **AMA** (never legacy MMA) and **Azure Arc** for on-prem servers.
- [ ] Distinguished **agent-level failure** (no Heartbeat) from **pipeline/DCR/rsyslog failure** (Heartbeat OK, target table 0).
