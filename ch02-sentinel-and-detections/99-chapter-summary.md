# Chapter 2 Summary — Microsoft Sentinel SIEM Setup & Detections

> **Navigation:** [🏠 README](../README.md) · [← Day 14](./day-14-ch02-lab.md) · [Next: Chapter 3 / Day 15 →](../ch03-incident-response-soar/day-15-incident-lifecycle.md) · [📊 Weekly Scores](../weekly-scores.md)

## Quick-Review Cheat Sheet (Days 8–14)

| Day | Core Topic | Must-Know Exam Rule |
| :---: | --- | --- |
| 8 | Workspace, RBAC & Tiers | Single workspace unless residency/boundary forces split; **Analytics** for alerts/joins, **Basic/Aux** for verbose logs; Playbook Operator separate. |
| 9 | Content Hub & AMA/DCR | Always use **AMA + DCR** (never legacy MMA); XPath filters cut cost at source; check **`Heartbeat`** vs target table to debug drops. |
| 10 | TI & Watchlists | TI = external IoCs (`ThreatIntelligenceIndicator` via TAXII/API — filter Active + Unexpired + Confidence); Watchlist = internal CSV context (`SearchKey`). |
| 11 | Analytics Rules | Scheduled (custom KQL, `Lookback >= Frequency + latency`), NRT (1 min, no joins), MS Security, Fusion (multi-stage ML), TI Map. |
| 12 | XDR Custom Detections | Native auto-actions (isolate/quarantine); **must return `Timestamp`, `ReportId`, and an entity ID column**; XDR tables only! |
| 13 | Anomalies & MITRE | Anomalies write to `Anomalies` table (not standalone incidents); use **Flighting** to tune; close active MITRE tactic gaps. |

---

## Chapter 2 Quiz (10 SC-200 Style Questions)

1. **Your org has 200 GB/day of verbose firewall allow logs kept purely for 1-year compliance audits, with no analytics rules needed on them. Which Log Analytics tier minimizes cost?**
   A) Analytics  B) Basic or Auxiliary  C) Premium  D) Hot Blob only

2. **Which built-in Sentinel role allows an analyst to triage, assign, and comment on incidents without editing analytics rules or connectors?**
   A) Sentinel Reader  B) Sentinel Responder  C) Sentinel Contributor  D) Global Administrator

3. **You must collect Windows Security Events 4624 and 4625 from on-prem Domain Controllers while dropping noisy events before ingestion. What should you deploy?**
   A) Legacy MMA agent  B) Azure Arc + AMA + DCR with XPath filter  C) Safe Links policy  D) Defender TI feed

4. **A Linux forwarder VM sends fresh `Heartbeat` events every minute, yet `CommonSecurityLog` shows zero events today. What is the MOST likely cause?**
   A) VM is powered off  B) `rsyslog`/CEF forwarding or DCR association broke  C) Wrong Azure region  D) Workspace deleted

5. **Which KQL function loads an uploaded CSV Watchlist named `VIPUsers` inside an analytics rule?**
   A) `externaldata()`  B) `_GetWatchlist('VIPUsers')`  C) `ThreatIntelligenceIndicator`  D) `watchlist()`

6. **A Scheduled Analytics rule runs every `1 hour` with a `lookback period` of `20 minutes`. What happens to attacks occurring 35 minutes before the rule runs?**
   A) Detected twice  B) Completely missed (blind gap)  C) Sent to Anomalies  D) Auto-closed as FP

7. **Which Sentinel Analytics rule runs every 1 minute for urgent single-event detections but does NOT support `join` or cross-workspace queries?**
   A) Fusion  B) Scheduled  C) NRT (Near-Real-Time)  D) Threat Intelligence

8. **When converting an Advanced Hunting query into a Defender XDR Custom Detection, which two columns are ALWAYS mandatory (alongside an entity column)?**
   A) `DeviceName` and `Severity`  B) `Timestamp` and `ReportId`  C) `TimeGenerated` and `TenantId`  D) `SourceIP` and `ActionType`

9. **What table stores Microsoft Sentinel's low-fidelity behavioral anomaly signals without automatically opening incidents?**
   A) `SecurityIncident`  B) `SecurityAlert`  C) `Anomalies`  D) `AuditLogs`

10. **You want to test a tighter threshold on a Sentinel Anomaly rule without overwriting the live rule. Which mode should you use?**
    A) Audit mode  B) Flighting mode  C) Block mode  D) Selective Isolation

<details>
<summary>✅ Reveal Answer Key & Explanations</summary>

1. **B** — **Basic / Auxiliary** tiers dramatically reduce ingestion costs for high-volume compliance/raw logs that don't need scheduled KQL analytics.
2. **B** — **Microsoft Sentinel Responder** covers incident triage/assignment/comments without Contributor rule-editing privileges.
3. **B** — **Azure Arc + AMA + DCR (XPath)** is Microsoft's modern replacement for legacy MMA, filtering at the source to cut cost.
4. **B** — A healthy `Heartbeat` proves the VM and AMA agent are alive; the break is in `rsyslog`/port 514 forwarding, firewall export, or the DCR config.
5. **B** — `_GetWatchlist('<alias>')` queries Sentinel Watchlists directly in KQL.
6. **B** — Lookback must always be `>=` frequency (+ latency buffer); a 20m lookback on a 1h schedule misses 40 minutes every hour!
7. **C** — **NRT** rules evaluate every 1 minute but cannot use `join`, `union`, or cross-workspace queries.
8. **B** — **`Timestamp`**, **`ReportId`**, and at least one entity identifier (`DeviceId`, `AccountSid`, `SHA1`, etc.) are required.
9. **C** — Sentinel writes behavioral anomaly signals to the **`Anomalies`** table for enrichment, hunting, and Fusion.
10. **B** — **Flighting** lets you run a tuned anomaly rule side-by-side against **Production** before switching over.

</details>

---

## Week 2 Completion Checklist
- [ ] Score logged in [weekly-scores.md](../weekly-scores.md): `___ / 10`
- [ ] Weakest topic noted for Chapter 5 review
- [ ] Pushed to GitHub (`git commit -m "ch02: complete chapter 2 summary and week 2 quiz"`)
