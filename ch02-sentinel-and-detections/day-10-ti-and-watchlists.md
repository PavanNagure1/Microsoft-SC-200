# Day 10 — Threat Intelligence Integration & Watchlists

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 9](./day-09-connectors-ama.md) · [🧪 Today's Lab](./labs/day-10-lab-ti-and-watchlists.md) · [Next: Day 11 →](./day-11-analytics-rules.md) · [📘 Ch 2 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 2 — Microsoft Sentinel SIEM Setup & Detections |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch02-sentinel-and-detections/day-10-ti-and-watchlists.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

Analysts constantly mix up **Threat Intelligence (TI)** and **Watchlists** — on SC-200 they have **different jobs**:

| Feature | Threat Intelligence (`ThreatIntelligenceIndicator`) | Watchlists (`_GetWatchlist('Name')`) |
| --- | --- | --- |
| **Purpose** | External/internal **bad indicators** (IoCs): IPs, domains, URLs, file hashes | **Internal reference context**: VIP users, critical servers, approved scanners, terminated staff |
| **Ingestion** | **TAXII 2.0/2.1**, **Threat Intelligence Upload API**, **Defender TI / MDTI**, manual portal | **CSV file upload** (SearchKey column required!) |
| **Lifecycle** | Has **Confidence Score (0–100)**, **Expiration / ValidUntil**, **Active**, **Tags**, **TLP** | Updated by analysts/automation; static reference until modified |
| **Used In** | TI Map analytics rules + Defender custom indicators + hunting joins | Enriching rules, excluding known-good hosts, prioritizing VIP incidents |

### Watchlist & TI Enrichment Flow

```mermaid
flowchart LR
    T["TI Feeds\n(TAXII / MDTI / API)"] --> TI["ThreatIntelligenceIndicator\n(Filter: Active == true & Expiration > now())"]
    C["VIP / Asset CSV\n(SearchKey = UPN / IP)"] --> WL["Watchlist\n(_GetWatchlist('VIPUsers'))"]
    L["Raw Log Event\n(SigninLogs / Firewall)"] --> J["KQL Analytics / Hunt"]
    TI --> J
    WL --> J
    J --> A["Enriched High-Priority Alert!"]
```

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
- **TAXII** uses STIX/TAXII 2.x standard to pull external TI feeds into Sentinel's `ThreatIntelligenceIndicator` table.
- Always **filter TI indicators** for `Active == true`, **unexpired** (`ExpirationDateTime > now()`), and **high `ConfidenceScore`** (e.g., `>= 70`) — otherwise stale IPs flood your SOC!
- Watchlists require a **`SearchKey`** (unique indexed key column, e.g., `UserPrincipalName` or `IPAddress`) for fast KQL joins with `_GetWatchlist()`.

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
