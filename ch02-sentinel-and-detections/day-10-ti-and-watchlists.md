# Day 10 — Threat Intelligence Integration & Watchlists

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 9](./day-09-connectors-ama.md) · [🧪 Today's Lab](./labs/day-10-lab-ti-and-watchlists.md) · [Next: Day 11 →](./day-11-analytics-rules.md) · [📘 Ch 2 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 2 — Microsoft Sentinel SIEM Setup & Detections |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch02-sentinel-and-detections/day-10-ti-and-watchlists.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 10.1 Threat Intelligence (TI) vs Watchlists — Core Distinction
Analysts often mix these up because *both* enrich KQL queries. Keep them crystal clear:

| Feature | **Threat Intelligence (`ThreatIntelligenceIndicator`)** | **Watchlists (`_GetWatchlist('Alias')`)** |
| --- | --- | --- |
| **Core Purpose** | External/internal **bad indicators (IoCs)** attackers use | **Internal business context** (good, sensitive, or special assets/users) |
| **Typical Data** | Malicious IPv4/IPv6, domains, URLs, file hashes (`MD5`/`SHA1`/`SHA256`), sender emails | VIP execs, break-glass accounts, critical servers, approved vuln scanners, terminated employees, subnet→site map |
| **Ingestion Methods** | **TAXII 2.0 / 2.1**, **TI Upload API**, **Microsoft Defender TI (MDTI)**, Logic Apps, **Manual portal entry** | **CSV upload** (or Azure Storage URL), **Sentinel REST API / Logic App**, manual UI |
| **Lifecycle Metadata** | `Active`, `ExpirationDateTime` (`ValidUntil`), `ConfidenceScore` (`0–100`), `Tags`, `ThreatType`, `TLP` | `SearchKey` (required unique indexed column!), `_DTItemId`, `LastUpdatedTimeUTC` |
| **Built-In Rules** | **TI Map Analytics Rule templates** (auto-match IP/Domain/URL/Hash!) | Referenced inside custom KQL via **`_GetWatchlist('Alias')`** |
| **Max Scale** | Millions of indicators supported | Up to ~3.8 MB / ~50k rows per CSV upload (use Blob/externaldata if huge) |

### 10.2 Deep Dive: Threat Intelligence Feeds & Lifecycle
- **STIX / TAXII:** Standard open-source protocol pair! **STIX** is the *JSON data format* describing threats/IoCs; **TAXII 2.0 / 2.1** is the *HTTPS transport protocol* pulling them into Sentinel!
- **TLP (Traffic Light Protocol):** Controls sharing sensitivity:
  - `TLP:RED` (named recipients only) · `TLP:AMBER` (org + need-to-know clients) · `TLP:GREEN` (community) · `TLP:CLEAR` (public).
- **Mandatory Hygiene When Querying `ThreatIntelligenceIndicator`:**
  Every time an indicator is updated (e.g., confidence lowered or deactivated), Sentinel appends a **new row** with the same `IndicatorId`! Therefore **always** run this 3-step cleanup:
  ```kql
  ThreatIntelligenceIndicator
  | where TimeGenerated > ago(14d)
  | summarize arg_max(TimeGenerated, *) by IndicatorId   // 1. Keep ONLY latest state!
  | where Active == true                                  // 2. Drop deactivated IoCs!
  | where ExpirationDateTime > now()                      // 3. Drop expired/stale IoCs!
  | where ConfidenceScore >= 75                           // 4. Filter low-confidence noise!
  ```
- **Why Stale IPs Destroy Signal:** Cloud IPs (AWS, Azure, Cloudflare) get **reassigned constantly**. An IP hosting malware 6 months ago might host a legitimate customer API today! Always set realistic expiration windows (e.g., **7–30 days for IPs**, **30–90 days for domains**, **longer for file hashes**).

### 10.3 Deep Dive: Sentinel Watchlists
- **Watchlist Alias:** Internal name passed to KQL (`_GetWatchlist('VIPUsers')`) — *case-sensitive* and no spaces!
- **`SearchKey` (Exam Favorite!):** The **indexed column** Sentinel requires during creation (e.g., `UserPrincipalName`, `IPAddress`, `HostName`). Pick a **unique, frequently joined column** for fast lookups!
- **Three Common SC-200 Watchlist Patterns:**
  1. **Prioritization (Enrichment):** Join `SigninLogs` against `VIPUsers` → bump severity from Medium to **High** if CEO/CFO/BreakGlass!
  2. **Allow-Listing / Exclusion:** Use **`leftanti`** join against `ApprovedScanners` so vulnerability scanners don't flood the queue!
  3. **Investigation Context:** Map internal CIDR/subnet IPs to `OfficeLocation` + `OwnerTeam` + `Criticality`.
- **Note on Size / Limits:** Keep `Watchlist` joins efficient by putting `_GetWatchlist()` inside a **`let` variable on the LEFT side** of the join!

### 10.4 Watchlist & TI Enrichment Diagram

```mermaid
flowchart LR
    T["TI Feeds\n(TAXII 2.x / MDTI / API)"] --> TI["ThreatIntelligenceIndicator\n(arg_max + Active + Unexpired + Confidence)"]
    C["Internal CSV\n(SearchKey = UPN / IP / Host)"] --> WL["Watchlist\n(_GetWatchlist('VIPUsers'))"]
    L["Raw Log Event\n(SigninLogs / CommonSecurityLog)"] --> J["KQL Analytics Rule / Hunt"]
    TI --> J
    WL --> J
    J --> A["Enriched High-Priority Alert\n(Low False Positives!)"]
```

### 10.5 Common Exam Traps
- **Trap 1:** Using a **Watchlist** to ingest 100,000 live threat-feed IPs (use **TI / TAXII / MDTI**!).
- **Trap 2:** Querying `ThreatIntelligenceIndicator` **without** `arg_max(TimeGenerated, *) by IndicatorId`, `Active == true`, and `ExpirationDateTime > now()` — triggers massive **stale IoC false positives**!
- **Trap 3:** Confusing **STIX** (data format) with **TAXII** (transport server/connector)!
- **Trap 4:** Forgetting that **`SearchKey`** is mandatory when creating a Sentinel Watchlist!

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** In 2–3 sentences, explain how a **malicious IP from a TI feed** differs from a **VIP Executive Watchlist**.

```text
Your explanation:


```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 10 Lab — Watchlist CSV, TI Lifecycle & Stale IoCs →](./labs/day-10-lab-ti-and-watchlists.md)**  
Sample file ready to inspect/edit: **[vip-watchlist.csv](./sample-data/vip-watchlist.csv)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **TI (`ThreatIntelligenceIndicator`)** = bad external/internal IoCs (STIX format over **TAXII 2.0/2.1**, API, MDTI). Always apply **`arg_max` + `Active == true` + `ExpirationDateTime > now()` + `ConfidenceScore`**.
- **Watchlists (`_GetWatchlist('Alias')`)** = internal reference CSV with a mandatory **`SearchKey`** column.
- Use **IP expirations wisely** (cloud IPs rotate rapidly!).

### Verified Official Microsoft Learn Links
- [Microsoft Sentinel Documentation](https://learn.microsoft.com/en-us/azure/sentinel/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch02-sentinel-and-detections/day-10-ti-and-watchlists.md ch02-sentinel-and-detections/labs/day-10-lab-ti-and-watchlists.md ch02-sentinel-and-detections/sample-data/vip-watchlist.csv weekly-scores.md
git commit -m "day-10: complete TI indicators and Watchlists lab"
git push
```

- [ ] Move to **[Day 11 Notes →](./day-11-analytics-rules.md)**
