# Day 27 — Turning TI & IoCs into Hunting Queries → Custom Detections

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 26](./day-26-sentinel-hunting.md) · [🧪 Today's Lab](./labs/day-27-lab-ti-to-detection.md) · [Next: Day 28 →](./day-28-ch04-lab.md) · [📘 Ch 4 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 4 — KQL & Proactive Threat Hunting |
| **Domain Weight** | Perform threat hunting (20–25%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch04-kql-threat-hunting/day-27-ti-to-detection.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

Great SOC analysts **don't stop after reading a threat report** — they turn IoCs and TTPs into **automated, repeatable detections**!

### The Threat Report → Detection Pipeline
1. **Extract IoCs + TTPs:** Separate *ephemeral IoCs* (IPs/domains — expire fast!) from *durable behaviors* (registry persistence, LOLBin patterns — Pyramid of Pain!).
2. **Retroactive Hunt (KQL):** Parameterize using **`ThreatIntelligenceIndicator`** or **`_GetWatchlist()`** so you can update indicators **without editing rule KQL**.
3. **Validate & Reduce Noise:** Check false-positive rate over the last 7–30 days.
4. **Operationalize:** Promote into a **Sentinel Scheduled Analytics Rule** (with entity mapping + MITRE tactic) AND/OR **Defender Custom Indicator** (block hash/IP/domain in MDE!).

```mermaid
flowchart LR
    R["Threat Report\n(IPs, Hashes, Reg Keys, TTPs)"] --> H["Parameterized KQL Hunt\n(_GetWatchlist / TI Table)"]
    H --> T{"True Hits or\nNoise?"}
    T -->|"Noise"| TU["Refine Filters /\nConfidence >= 75"]
    TU --> H
    T -->|"Validated!"| D1["Sentinel Scheduled Rule\n(Ongoing Alerting)"]
    T -->|"Validated!"| D2["Defender Custom Indicator\n(Proactive Block!)"]
```

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** You receive a short threat advisory mentioning: **1 C2 IP**, **1 malware SHA256 hash**, and **1 Run-key registry path**. Write the **ordered steps** you'd take to turn this report into active defense.

```text
Your ordered steps:
1.
2.
3.
4.
```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 27 Lab — Parameterized TI/Watchlist Hunt → Rule →](./labs/day-27-lab-ti-to-detection.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Never hardcode 50 changing IPs inside KQL rules** — feed them via **`ThreatIntelligenceIndicator`** or a **Watchlist (`_GetWatchlist`)**!
- **Pyramid of Pain:** Blocking hashes/IPs is quick, but **detecting attacker behaviors/TTPs** (like registry Run keys + LOLBins) survives attacker infrastructure swaps!
- Always **deduplicate `ThreatIntelligenceIndicator`** (`summarize arg_max(TimeGenerated, *) by IndicatorId`) and check `Active == true` + `ExpirationDateTime > now()`.

### Verified Official Microsoft Learn Links
- [Microsoft Sentinel Documentation](https://learn.microsoft.com/en-us/azure/sentinel/)
- [Kusto Query Language (KQL) Documentation](https://learn.microsoft.com/en-us/kusto/query/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch04-kql-threat-hunting/day-27-ti-to-detection.md ch04-kql-threat-hunting/labs/day-27-lab-ti-to-detection.md weekly-scores.md
git commit -m "day-27: complete TI-to-detection workflow lab"
git push
```

- [ ] Move to **[Day 28 Capstone →](./day-28-ch04-lab.md)**
