# Day 26 — Threat Hunting in Sentinel (Hypotheses, Bookmarks, Livestream & Workbooks)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 25](./day-25-xdr-hunting.md) · [🧪 Today's Lab](./labs/day-26-lab-sentinel-hunting.md) · [Next: Day 27 →](./day-27-ti-to-detection.md) · [📘 Ch 4 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 4 — KQL & Proactive Threat Hunting |
| **Domain Weight** | Perform threat hunting (20–25%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch04-kql-threat-hunting/day-26-sentinel-hunting.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

**Proactive Threat Hunting** assumes the attacker bypassed existing alerts! Microsoft Sentinel gives you a structured hunting workbench:

1. **Hunting Hypothesis:** A clear, testable statement tied to a MITRE tactic (e.g., *"An attacker is using `certutil.exe` to download payloads onto Windows servers."*).
2. **Run Hunting Query:** Built-in MITRE-tagged queries (from Content Hub) or custom KQL.
3. **Hunting Bookmarks:** Pin suspicious result rows (with **entity mapping** + **notes/tags**) to preserve evidence — stored in the **`HuntingBookmark`** table!
4. **Promote Bookmark → Incident:** Attach bookmarked rows to an **existing incident** or create a **new incident**!
5. **Livestream:** Test a hunting query **in real time** (runs continuously while open, sends **browser notification** on hit!) — great for testing a new detection idea **before** promoting to an Analytics Rule!
6. **Workbooks:** Interactive dashboards built on KQL charts (trends, spikes, executive & hunting visuals — exportable as templates!).

```mermaid
flowchart LR
    H["1. Testable\nHypothesis"] --> Q["2. KQL Hunting Query\n(Run All / Custom)"]
    Q --> B["3. Save Bookmark\n(HuntingBookmark table)"]
    B --> I["4. Promote to New /\nExisting Incident"]
    Q --> LS["Livestream\n(Test live hits!)"]
    LS --> AR["5. Promote to Scheduled\nAnalytics Rule"]
    Q --> WB["Workbook Visual\n(Dashboard / Trend)"]
```

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** Write **2 testable hunting hypotheses** for **Living-off-the-Land Binaries (LOLBins)** (e.g., `certutil.exe`, `rundll32.exe`, `bitsadmin.exe`, `regsvr32.exe`, `mshta.exe`).

```text
Hypothesis 1:
Hypothesis 2:
```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 26 Lab — LOLBin Hunt, Bookmarks, Livestream & Workbook →](./labs/day-26-lab-sentinel-hunting.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Bookmarks** live in the **`HuntingBookmark`** table and can be promoted into **new or existing incidents** (with entity mapping!).
- **Livestream** is for **temporary real-time testing / active watching** (browser alerts) — **not** permanent production alerting (promote to **Analytics Rule** for 24×7 alerting!).
- **Workbooks** visualize hunting trends and SOC KPIs using Azure Monitor Workbooks (`| render timechart` / `barchart` / `piechart`).

### Verified Official Microsoft Learn Links
- [Microsoft Sentinel Documentation](https://learn.microsoft.com/en-us/azure/sentinel/)
- [Kusto Query Language (KQL) Documentation](https://learn.microsoft.com/en-us/kusto/query/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch04-kql-threat-hunting/day-26-sentinel-hunting.md ch04-kql-threat-hunting/labs/day-26-lab-sentinel-hunting.md weekly-scores.md
git commit -m "day-26: complete Sentinel hunting, bookmarks, and livestream lab"
git push
```

- [ ] Move to **[Day 27 Notes →](./day-27-ti-to-detection.md)**
