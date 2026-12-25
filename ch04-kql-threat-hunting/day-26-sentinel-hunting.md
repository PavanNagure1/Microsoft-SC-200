# Day 26 — Threat Hunting in Sentinel (Hypotheses, Bookmarks, Livestream & Workbooks)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 25](./day-25-xdr-hunting.md) · [🧪 Today's Lab](./labs/day-26-lab-sentinel-hunting.md) · [Next: Day 27 →](./day-27-ti-to-detection.md) · [📘 Ch 4 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 4 — KQL & Proactive Threat Hunting |
| **Domain Weight** | Perform threat hunting (20–25%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch04-kql-threat-hunting/day-26-sentinel-hunting.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 26.1 What Makes Threat Hunting Different From Alert Triage?
Alert triage is **reactive** (wait for a rule to fire). **Proactive Threat Hunting** operates on the assumption of **compromise** (*"An attacker is already inside and evaded our rules!"*). Microsoft Sentinel turns hunting into a **repeatable, collaborative workflow** with **4 core tools**:

1. **Hypotheses & Hunting Queries (`Hunting` blade):**
   - A **good hypothesis** is **specific, testable, and mapped to a MITRE ATT&CK tactic** (e.g., *"Attacker uses `certutil.exe -urlcache` to pull payloads onto servers."* — NOT vague *"look for hackers"*!).
   - Click **Run all queries** to execute dozens of built-in MITRE-tagged queries at once and sort by **highest/unusual hit counts**!
   - **Prevalence Hunting:** Sort by **lowest/rarest count** (`sort by Count asc`) to spot **outliers** (a process seen on **1 host out of 2,000** is often more suspicious than one seen on all 2,000!).

2. **Hunting Bookmarks (`HuntingBookmark` table):**
   - When a query reveals a suspicious row, click **Add bookmark**!
   - Attach **Entity mappings** (`Account`, `Host`, `IP`, `URL`, etc.), **Notes**, and **Tags** (e.g., `LOLBin`, `case-42`).
   - Bookmarks are **persisted permanently in the `HuntingBookmark` table**, survive session close, and can be:
     - **Viewed inside the Investigation Graph** alongside alerts!
     - **Promoted to a NEW Incident** OR **attached to an EXISTING Incident**!
     - Shared with teammates during shift handoff!

3. **Livestream (Interactive Real-Time Testing!):**
   - Turns any KQL hunting query into a **live continuous watcher** (executes every ~30 seconds while your browser tab/session is open!).
   - Pops an **Azure/browser notification** whenever new matching events hit!
   - **Best Used For:**
     - **Testing a brand-new detection idea live** (e.g., during a red-team exercise or active attack) *before* creating a permanent Analytics Rule!
     - Actively watching for a specific attacker IoC while you respond!
   - **CRITICAL LIMIT:** Livestream is **NOT** a permanent 24×7 alerting tool — **when you stop it or leave, it stops notifying!** Always promote proven queries to a **Scheduled or NRT Analytics Rule**!

4. **Microsoft Sentinel Workbooks (Visual Dashboards):**
   - Built on **Azure Monitor Workbooks**, combining **KQL queries + Parameters (e.g., `{TimeRange}`, `{Subscription}`, `{DeviceGroup}`) + Charts (`timechart`, `barchart`, `piechart`, maps, grids)**!
   - Used for **SOC health KPIs** (MTTD/MTTR, open incidents by severity), **data ingestion cost tracking**, **zero-trust/Entra sign-in trends**, AND **interactive threat-hunting dashboards**!
   - Can be **cloned from Content Hub templates**, customized, and **exported/versioned as JSON** in GitHub!

### 26.2 Quick Comparison — When to Use Each Sentinel Hunting Feature
| Need | Right Sentinel Feature |
| --- | --- |
| Save & preserve suspicious log rows with entity mapping + notes | **Hunting Bookmark** (`HuntingBookmark` table) |
| Escalate suspicious hunted rows into the SOC incident queue | **Promote Bookmark → New/Existing Incident** |
| Watch a query hit **live for the next 2 hours** while testing a rule | **Livestream** |
| Alert **24×7 permanently** even when analysts are asleep | **Scheduled / NRT Analytics Rule** |
| Share interactive charts & dropdown time filters with managers | **Workbook** (with TimeRange parameter!) |
| Run deep Python/ML statistical hunts with Jupyter notebooks | **Microsoft Sentinel Notebooks** (Azure ML!) |

### 26.3 Sentinel Threat Hunting Lifecycle Diagram

```mermaid
flowchart LR
    H["1. Testable\nMITRE Hypothesis"] --> Q["2. KQL Hunting Query\n(Run All / Custom / Rarity)"]
    Q --> B["3. Save Bookmark\n(HuntingBookmark table\n+ Entity Mapping)"]
    B --> I["4. Promote to New or\nExisting Incident"]
    Q --> LS["Livestream\n(Temporary Real-Time Watch)"]
    LS -->|"Proven Signal!"| AR["5. Promote to Scheduled /\nNRT Analytics Rule (24×7)"]
    Q --> WB["Workbook Visual\n(TimeRange Parameter + Charts)"]
```

### 26.4 Common Exam Traps
- **Trap 1:** Using **Livestream** expecting 24×7 production alerting after closing the browser — **NO!** Use a **Scheduled or NRT Analytics Rule**!
- **Trap 2:** Forgetting which table stores saved bookmarks → **`HuntingBookmark`**!
- **Trap 3:** Creating a Workbook dashboard with hardcoded `ago(7d)` instead of a **`{TimeRange}` Parameter** when stakeholders need a selectable dropdown filter (`24h / 7d / 30d`)!
- **Trap 4:** Thinking **Bookmarks** can only open *new* incidents — they can also attach to **existing incidents**!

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
- **Hypotheses** → testable + MITRE-mapped (hunt for **rarity/outliers** too!).
- **Bookmarks (`HuntingBookmark`)** preserve evidence + entities → promote to **new or existing incidents**.
- **Livestream** = temporary real-time testing; **Analytics Rule** = permanent 24×7 detection.
- **Workbooks** = interactive KQL dashboards with **parameters** (`{TimeRange}`) + `| render` charts.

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
