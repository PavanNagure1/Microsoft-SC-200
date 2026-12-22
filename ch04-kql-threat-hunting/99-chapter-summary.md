# Chapter 4 Summary — KQL & Proactive Threat Hunting

> **Navigation:** [🏠 README](../README.md) · [← Day 28](./day-28-ch04-lab.md) · [Next: Chapter 5 / Day 29 →](../ch05-exam-readiness/day-29-mock-exam-review.md) · [📊 Weekly Scores](../weekly-scores.md)

## Quick-Review Cheat Sheet (Days 22–28)

| Day | Core Topic | Must-Know Exam Rule |
| :---: | --- | --- |
| 22 | KQL Core | Put **`where ago()` FIRST**; `==` case-sensitive, `=~` case-insensitive; prefer fast token **`has`** over `contains`. |
| 23 | Joins & Parsing | Default join is `innerunique` → always write `kind=`; small table on **LEFT**; `parse_json` + `mv-expand` flatten JSON arrays; `extract` for regex. |
| 24 | Core Tables | XDR = **`Timestamp`** (`Device*`, `Email*`, `Identity*`, `CloudAppEvents`); Sentinel = **`TimeGenerated`** (`SigninLogs`, `SecurityEvent`, `CommonSecurityLog`, `SecurityAlert`). |
| 25 | XDR Hunting | **30-day default retention**; pivot across `DeviceId`, `SHA256`, `NetworkMessageId`; correlate with short time windows! |
| 26 | Sentinel Hunting | Hypotheses → **`HuntingBookmark`** → promote to Incident; **Livestream** = temporary real-time watch; **Workbooks** = visual KQL dashboards. |
| 27 | TI → Detection | Always dedupe TI (`arg_max`), filter **`Active == true`**, **unexpired**, and **`ConfidenceScore`**; prefer **TTP detections** over brittle hardcoded IPs! |

---

## Chapter 4 Quiz (10 SC-200 Style Questions)

1. **Which KQL filter is FASTEST and recommended for matching the whole word `"powershell"` inside `CommandLine`?**
   A) `contains`  B) `has`  C) `matches regex`  D) `endswith`

2. **Which join kind returns rows from the LEFT table that have NO matching row in the RIGHT table?**
   A) `inner`  B) `leftouter`  C) `leftanti`  D) `fullouter`

3. **Which operator turns a JSON array column (such as `Entities` in `SecurityAlert`) into one row per element?**
   A) `project`  B) `extend`  C) `mv-expand`  D) `bin()`

4. **To optimize a KQL `join` between a 200-row Watchlist and a 50-million-row `SigninLogs` table, where should the Watchlist go?**
   A) On the RIGHT  B) On the LEFT (smaller table first, time-filter both sides!)  C) Inside `render`  D) After `sort`

5. **Which Defender XDR table records whether a user actually clicked a URL inside an email?**
   A) `EmailAttachmentInfo`  B) `UrlClickEvents`  C) `DeviceFileEvents`  D) `AuditLogs`

6. **What is the default retention period for raw event data inside Defender XDR Advanced Hunting?**
   A) 7 days  B) 30 days  C) 180 days  D) 7 years

7. **In Microsoft Sentinel, which table stores rows pinned by analysts as hunting bookmarks?**
   A) `SecurityIncident`  B) `HuntingBookmark`  C) `Anomalies`  D) `ThreatIntelligenceIndicator`

8. **Which Sentinel hunting feature runs a query continuously for real-time browser notifications while you test a new detection idea?**
   A) Workbook  B) Livestream  C) Watchlist  D) Content Hub

9. **When querying `ThreatIntelligenceIndicator`, why should you include `summarize arg_max(TimeGenerated, *) by IndicatorId`?**
   A) To sort alphabetically  B) To get only the latest updated state of each indicator before filtering `Active == true` & expiry  C) To convert JSON to CSV  D) To bypass RBAC

10. **What is the key difference between the timestamp column in `DeviceProcessEvents` vs `SigninLogs`?**
    A) Both use `EventTime`  B) `DeviceProcessEvents` uses `Timestamp`; `SigninLogs` uses `TimeGenerated`  C) `DeviceProcessEvents` uses `CreatedAt`  D) Neither has a time column

<details>
<summary>✅ Reveal Answer Key & Explanations</summary>

1. **B** — **`has`** uses term indexing for whole-token matches and is significantly faster than substring `contains`.
2. **C** — **`leftanti`** returns unmatched left rows (great for finding missing baselines or unexpected apps!).
3. **C** — **`mv-expand`** expands dynamic arrays into individual rows.
4. **B** — Always place the **smaller dataset on the left** and apply time filters to both sides before joining.
5. **B** — **`UrlClickEvents`** captures Safe Links clicks and `IsClickedThrough`.
6. **B** — Defender XDR Advanced Hunting retains raw telemetry for **30 days** by default.
7. **B** — Saved bookmarks are persisted in **`HuntingBookmark`**.
8. **B** — **Livestream** watches new events live in the portal for interactive hunting/testing (promote to Analytics Rules for 24×7 alerts).
9. **B** — TI feeds frequently update indicators (deactivate or change expiry); `arg_max(TimeGenerated, *)` keeps only the freshest record per `IndicatorId`.
10. **B** — Defender XDR Advanced Hunting tables use **`Timestamp`**, while Azure Monitor / Sentinel tables use **`TimeGenerated`**.

</details>

---

## Week 4 Completion Checklist
- [ ] Score logged in [weekly-scores.md](../weekly-scores.md): `___ / 10`
- [ ] Weakest topic noted for Chapter 5 review
- [ ] Pushed to GitHub (`git commit -m "ch04: complete chapter 4 summary and week 4 quiz"`)
