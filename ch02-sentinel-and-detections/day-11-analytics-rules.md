# Day 11 — Sentinel Analytics Rules (Scheduled, NRT, MS Security, Fusion/ML, TI)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 10](./day-10-ti-and-watchlists.md) · [🧪 Today's Lab](./labs/day-11-lab-analytics-rules.md) · [Next: Day 12 →](./day-12-custom-detections.md) · [📘 Ch 2 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 2 — Microsoft Sentinel SIEM Setup & Detections |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch02-sentinel-and-detections/day-11-analytics-rules.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 11.1 All 5 Microsoft Sentinel Analytics Rule Types (Exam Comparison)
Choosing the **right rule type** for a scenario is one of the highest-frequency SC-200 exam patterns:

| Rule Type | Evaluation Cadence | Custom KQL? | Best For | Key Limits / Exam Gotchas |
| --- | :---: | :---: | --- | --- |
| **Scheduled** | Every **`5 min` to `14 days`** | ✅ Full KQL | Thresholds, joins, Watchlists, aggregations, behavioral rules | Lookback `5 min` to `14 days`; **keep Lookback >= Frequency (+ latency buffer)**! |
| **NRT (Near-Real-Time)** | Every **`1 minute`** | ⚠️ Restricted KQL | Urgent single-event hits (Break-Glass login, Defender disabled, audit log cleared `1102`) | **NO `join`**, **NO `union`**, **NO cross-workspace**, **NO `_GetWatchlist` join!** Fixed ~1-min sliding window! |
| **Microsoft Security** | Real-time (built-in) | ❌ No KQL | Converting Defender XDR / Cloud / Purview alerts directly into Sentinel incidents | Needs matching connector; filters by severity/alert text only *(Avoid duplicating alerts if Unified XDR sync is already active!)* |
| **Fusion (Advanced Multistage)** | Continuous AI/ML | ❌ Built-in | **Low-and-slow multi-stage attacks** correlating alerts & anomalies across products (e.g., phishing + risky sign-in + exfil) | On by default; **120+ multi-stage scenarios** — can tune source severity/connectors |
| **Threat Intelligence** | Automatic | ❌ Built-in | Matching `ThreatIntelligenceIndicator` IoCs (IP, domain, hash, email) against logs | Uses built-in **TI Map** logic; remember you can also use **Scheduled rules** for custom confidence filters! |

*(Bonus: **ML Behavior Analytics** templates — e.g., anomalous SSH/RDP logins — run proprietary ML models behind the scenes without exposing editable KQL.)*

### 11.2 Every Crucial Tuning Knob on a Scheduled Rule
1. **Query Frequency:** How often the rule executes (e.g., `1h`).
2. **Lookup Data From the Last (Lookback Period):** How far back the query looks (e.g., `1h15m`).
   - **CRITICAL RULE:** `Lookback >= Frequency + Ingestion Latency Buffer`!
   - If `Frequency = 1h` and `Lookback = 15m`, **45 minutes out of every hour are completely blind!**
   - Even if `Frequency = 1h` and `Lookback = 1h`, a log arriving **6 minutes late** falls outside the window forever! Add a small overlap buffer (e.g., `+5m` to `+15m`) AND enable **Alert Grouping / Suppression** to handle any duplicate hit cleanly!
3. **Alert Threshold:** `Trigger alert if query results > 0` (most common when using `summarize` + `where Count >= 15` inside KQL).
4. **Event Grouping:**
   - **Group all events into a single alert:** Best for noise control (1 alert listing 20 failed attempts).
   - **Trigger an alert for each event:** Max **150 alerts per run** — use sparingly when each row truly represents a separate incident (e.g., 5 different compromised hosts).
5. **Entity Mapping (MANDATORY for Good SOC Ops!):**
   Maps query columns to standard entity types (`Account`, `Host`, `IP`, `URL`, `File`, `FileHash`, `Process`, `RegistryKey`, `Mailbox`, `CloudApplication`). **Without Entity Mapping:**
   - Investigation graphs are empty!
   - Incident grouping by entity fails!
   - Playbooks (Logic Apps) can't extract IPs/Users to enrich or block!
6. **Incident Settings & Alert Grouping:**
   - **Group related alerts into incidents** within a time window (e.g., `5h`) when matching **all entities** or **selected entities** (e.g., same `Account` + `IP`). Dramatically reduces queue clutter!
7. **Suppression:** *"Stop running query after alert is generated for X hours"* — pauses duplicate alerts during an ongoing burst (careful: don't suppress too long or you hide follow-on escalation!).
8. **Custom Details & Alert Details Override:** Surface custom columns (e.g., `AppName`, `FailCount`) and dynamic titles (`Brute force on {{UserPrincipalName}}`) directly in the incident queue so Tier 1 triages faster!

### 11.3 Rule Selection Flowchart

```mermaid
flowchart LR
    Q["Detection Requirement"] --> A{"Multi-stage cross-product\ncorrelation (no custom KQL)?"}
    A -->|"Yes"| FUS["Fusion Rule"]
    A -->|"No"| B{"Single-event urgent\n< 1 min, NO join?"}
    B -->|"Yes"| NRT["NRT Rule (1 min)"]
    B -->|"No"| C{"Custom KQL, join,\nthreshold, or Watchlist?"}
    C -->|"Yes"| SCH["Scheduled Rule\n(Lookback >= Frequency + Latency Buffer)"]
    C -->|"No"| BI["MS Security / TI Rule"]
```

### 11.4 Lookback Window Bug Visualized
```text
BAD CONFIG: Frequency = 1h, Lookback = 15m
[00:45-01:00 SCAN] ... 01:00-01:45 BLIND GAP! ... [01:45-02:00 SCAN] ... 02:00-02:45 BLIND GAP!
                         ↑ Attack at 01:15 = MISSED FOREVER! ↑

GOOD CONFIG: Frequency = 1h, Lookback = 1h15m (overlap buffer for late logs!)
[23:45-01:00 SCAN]
      [00:45-02:00 SCAN]  ← overlaps 15m so late-arriving logs are NEVER dropped!
            [01:45-03:00 SCAN]
```

### 11.5 Common Exam Traps
- **Trap 1:** Picking **NRT** for a query that uses **`join`**, **`union`**, or **`workspace()`** — **NRT does NOT support them!** Use **Scheduled (every `5 min`)**!
- **Trap 2:** Setting **`Lookback < Frequency`** — creates guaranteed blind gaps!
- **Trap 3:** Skipping **Entity Mapping** and then wondering why **SOAR Playbooks / Investigation Graph / Entity Grouping** don't work!
- **Trap 4:** Expecting **Fusion** to run custom user KQL — **Fusion is built-in AI/ML**!

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** Match these **5 scenarios** to the best rule type (`Scheduled`, `NRT`, `MS Security`, `Fusion`, or `TI`) **before** opening the lab:
> 1. Alert within 60 seconds whenever the `BreakGlass-Admin` logs in.
> 2. Detect > 15 failed logins followed by 1 success over 2 hours.
> 3. Auto-correlate a suspicious email + risky sign-in + anomalous SharePoint download across products.
> 4. Bring Defender for Cloud alerts straight into Sentinel incident queue.
> 5. Flag any firewall connection to a freshly synced TAXII C2 IP.

```text
Your 5 picks:
1.
2.
3.
4.
5.
```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 11 Lab — Draft Scheduled + NRT Rules & Break Lookback →](./labs/day-11-lab-analytics-rules.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Scheduled** = full KQL (`5m–14d`), **`Lookback >= Frequency + latency buffer`**.
- **NRT** = `1 min` urgent single-event (NO `join`, `union`, cross-workspace!).
- **Fusion** = automatic AI/ML multi-stage attack correlation.
- Always configure **Entity Mapping** + **MITRE ATT&CK Tactics** + **Alert/Incident Grouping**.

### Verified Official Microsoft Learn Links
- [Microsoft Sentinel Documentation](https://learn.microsoft.com/en-us/azure/sentinel/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch02-sentinel-and-detections/day-11-analytics-rules.md ch02-sentinel-and-detections/labs/day-11-lab-analytics-rules.md weekly-scores.md
git commit -m "day-11: complete Sentinel analytics rules and lookback lab"
git push
```

- [ ] Move to **[Day 12 Notes →](./day-12-custom-detections.md)**
