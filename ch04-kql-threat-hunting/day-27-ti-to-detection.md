# Day 27 — Turning TI & IoCs into Hunting Queries → Custom Detections

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 26](./day-26-sentinel-hunting.md) · [🧪 Today's Lab](./labs/day-27-lab-ti-to-detection.md) · [Next: Day 28 →](./day-28-ch04-lab.md) · [📘 Ch 4 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 4 — KQL & Proactive Threat Hunting |
| **Domain Weight** | Perform threat hunting (20–25%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch04-kql-threat-hunting/day-27-ti-to-detection.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 27.1 Closing the Loop: Threat Report → Active Defense
Reading a threat intelligence report (from CISA, Microsoft Security Blog, ISAC, or vendor advisory) does **nothing** to protect your company until you **operationalize it**! Turn every report into **both** fast **IoC sweeps** *and* durable **behavior (TTP) detections**.

### 27.2 The Pyramid of Pain (Why TTP Detections Beat Hardcoded IPs!)
From **easiest for attackers to change** (bottom) to **hardest to change** (top):
1. **Hash Values (`SHA256`):** Trivial — change 1 byte and hash changes! *(Still great for immediate blocking!)*
2. **IP Addresses:** Easy — spin up a new cloud VPS in 30 seconds!
3. **Domain Names:** Simple — register a fresh lookalike domain!
4. **Network / Host Artifacts:** Moderate — user-agent strings, named mutexes, dropped paths (`C:\Users\Public\svc.exe`).
5. **Tools:** Tough — attackers must swap Cobalt Strike / custom loader.
6. **TTPs (Tactics, Techniques & Procedures):** **PAINFUL!** E.g., *Office spawning hidden PowerShell*, *`rundll32` executing DLL from `C:\Users\Public\`*, *HKCU Run-key persistence* — **catches the attacker even after they swap ALL IPs, domains, and hashes!**

### 27.3 Step-by-Step Operationalization Pipeline
1. **Parse & Classify the Report:**
   - Extract **ephemeral IoCs** (IPs, domains, URLs, hashes) → upload to **Threat Intelligence (`ThreatIntelligenceIndicator`)** + **Defender Custom Indicators** (proactive Block!).
   - Extract **durable TTPs** (process trees, command-line flags, registry keys, scheduled tasks) → draft **KQL behavior hunt**!
2. **Parameterize (NEVER Hardcode Changing IoCs!):**
   - Instead of pasting `where DestinationIP in ("198.51.100.1", ...)` across 12 analytics rules (nightmare to maintain and expires invisibly!), reference:
     - **`ThreatIntelligenceIndicator`** (deduped via `arg_max`, filtered by `Active == true`, `ExpirationDateTime > now()`, `ConfidenceScore >= 75`)!
     - **`_GetWatchlist('CampaignIoCs')`** (for curated, rapid analyst-managed lists!).
3. **Retroactively Hunt (Look Back 14–30+ Days!):**
   - Run the query against **historical logs** *first* to check whether the attacker **already** visited your tenant before today's report dropped!
4. **Validate Noise & Measure False Positives:**
   - Check hit volume and distinct hosts/users over 7–30 days. Tune exclusions narrowly (never broad wildcards!).
5. **Promote to Production Detection (Detection-as-Code!):**
   - **Sentinel Scheduled Analytics Rule** (with **Entity Mapping**, **MITRE Tactics**, **Lookback >= Frequency + latency buffer**, and **Playbook hook**) — for cross-source/firewall/identity detection!
   - **Defender XDR Custom Detection** (with **`Timestamp`**, **`ReportId`**, entity ID, and optional native action!) — for fast, free endpoint/email/cloud detection!
   - **Defender Custom Indicator** (Block hash/IP/URL/domain) — stops future execution proactively!

### 27.4 Threat Report → Detection Pipeline Diagram

```mermaid
flowchart LR
    R["Threat Report / Advisory\n(IPs, Hashes, Reg Keys, TTPs)"] --> S1["1. Load IoCs into TI /\nWatchlist + Block Indicators"]
    R --> S2["2. Write Parameterized\nIoC + Durable TTP KQL"]
    S1 --> S2
    S2 --> H["3. Retroactive Hunt\n(Past 14-30+ Days!)"]
    H --> V{"False Positives\nToo High?"}
    V -->|"Yes"| TU["Tune Confidence /\nAdd Narrow Exception"]
    TU --> H
    V -->|"Clean Signal!"| P1["4a. Sentinel Scheduled Rule\n(Entity Map + MITRE + SOAR)"]
    V -->|"Clean Signal!"| P2["4b. XDR Custom Detection\n(Timestamp + ReportId + Entity)"]
```

### 27.5 Common Exam Traps
- **Trap 1:** **Hardcoding 50 IP addresses** inside KQL across multiple rules instead of centralizing in **`ThreatIntelligenceIndicator`** or a **Watchlist (`_GetWatchlist`)**!
- **Trap 2:** Forgetting to **retroactively hunt** historical logs when a new threat advisory arrives (only alerting *going forward* misses an attacker who arrived last week!).
- **Trap 3:** Relying **only on SHA256 hashes & IPs** without adding a **behavior/TTP rule** (easy attacker evasion!).
- **Trap 4:** Querying `ThreatIntelligenceIndicator` **without `arg_max(TimeGenerated, *) by IndicatorId`**, `Active == true`, and `ExpirationDateTime > now()`!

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
- **Parameterize with TI / Watchlists** — never hardcode volatile IoCs across dozens of rules!
- Pair **short-lived IoC blocks/hunts** with **durable TTP detections** (Pyramid of Pain!).
- Always **hunt retroactively** first, tune noise, then promote to **Scheduled Analytics Rules / XDR Custom Detections / Custom Indicators**.
- Always dedupe **`ThreatIntelligenceIndicator`** (`arg_max` + `Active` + unexpired + `ConfidenceScore`).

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
