# Day 11 — Sentinel Analytics Rules (Scheduled, NRT, MS Security, Fusion/ML, TI)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 10](./day-10-ti-and-watchlists.md) · [🧪 Today's Lab](./labs/day-11-lab-analytics-rules.md) · [Next: Day 12 →](./day-12-custom-detections.md) · [📘 Ch 2 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 2 — Microsoft Sentinel SIEM Setup & Detections |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch02-sentinel-and-detections/day-11-analytics-rules.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

Microsoft Sentinel gives you **5 main Analytics Rule types** — picking the **right type** is a classic SC-200 exam question!

| Rule Type | Speed / Schedule | Best Used For | Key Constraint |
| --- | --- | --- | --- |
| **Scheduled** | Every `5 min` to `14 days` | Custom KQL detections, thresholds, joins, aggregations | Supports full KQL, lookback window, event grouping |
| **NRT (Near-Real-Time)** | Every **1 minute** | Critical single-event alerts (e.g., Break-Glass login, Defender disabled) | **No `join`/`union`**, no cross-workspace, lower lookback (<= ~1 min window)! |
| **Microsoft Security** | Real-time (built-in) | Turning Defender XDR / Cloud / Purview alerts into Sentinel incidents | Requires connector; zero KQL needed |
| **Fusion / ML Behavior** | Automatic AI/ML | Multi-stage cross-source attack chains (e.g., phishing + impossible travel + exfil) | Built-in; detects low-and-slow combos |
| **Threat Intelligence** | Automatic | Matching `ThreatIntelligenceIndicator` IoCs against logs | Built-in TI Map templates |

### Crucial Scheduled Rule Tuning Knobs
- **Query Frequency:** How often the rule runs (e.g., every `1h`).
- **Lookback Period:** How far back the query scans (usually `>=` Frequency! e.g., `1h` or `1h10m` buffer for **ingestion latency**).
- **Entity Mapping:** Maps columns (`Account`, `IP`, `Host`, `FileHash`, `URL`) so incidents get graphs, SOAR enrichment, and deduplication!
- **Alert Grouping:** Group multiple alerts into **one incident** (reduces noise) vs **trigger alert per event**.
- **Suppression:** Pause re-triggering for the same entity for e.g. `5 hours`.

```mermaid
flowchart LR
    Q["Detection Need"] --> S{"Single-event\n< 1 min urgent?"}
    S -->|"Yes (no join)"| NRT["NRT Rule"]
    S -->|"No"| M{"Needs custom KQL\n& lookback?"}
    M -->|"Yes"| SCH["Scheduled Rule\n(Lookback >= Frequency + latency buffer)"]
    M -->|"No"| BI["MS Security / Fusion / TI Map"]
```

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
- **Rule of Thumb:** Lookback period must be **>=** Run Frequency (+ small buffer for ingestion latency!). If **Lookback < Frequency**, you create blind time gaps!
- **Entity Mapping** is mandatory for Sentinel **investigation graphs** and smart **incident grouping**.
- **NRT** rules run every 1 minute — know their limitations (no joins, no cross-workspace queries, limited syntax).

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
