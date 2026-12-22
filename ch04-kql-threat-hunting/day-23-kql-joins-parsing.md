# Day 23 — KQL Joins, Unions, `let` & Parsing (`parse`, `extract`, `mv-expand`, JSON)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 22](./day-22-kql-core.md) · [🧪 Today's Lab](./labs/day-23-lab-kql-joins-parsing.md) · [Next: Day 24 →](./day-24-sc200-schemas.md) · [📘 Ch 4 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 4 — KQL & Proactive Threat Hunting |
| **Domain Weight** | Perform threat hunting (20–25%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch04-kql-threat-hunting/day-23-kql-joins-parsing.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

Real SOC hunts **correlate across tables** (`join`, `union`), store reusable variables (`let`), and unpack messy JSON/string logs (`parse_json`, `mv-expand`, `parse`, `extract`).

### Join Kinds You MUST Know on SC-200
*(Remember: KQL default join is **`innerunique`**, NOT `inner`! Always specify `kind=` explicitly!)*

| Join Kind | Returns | Classic SOC Use Case |
| --- | --- | --- |
| `inner` | Only rows matching in **both** tables | Alerted users who *also* signed in |
| `leftouter` | **All left rows** + matching right (blank if none) | All phishing recipients + optional click |
| `leftanti` | Left rows with **NO match** in right | Devices running an app *NOT* in approved list! |
| `rightanti` | Right rows with **NO match** in left | Expected servers *missing* Heartbeat! |

### Performance Golden Rule for Joins
> Put the **SMALLER table on the LEFT** (and filter *both* tables by time **before** joining!).

### JSON & Text Parsing Operators
- **`let varName = ...;`** — Define scalar, list, or subquery table.
- **`parse_json(Col)` / `todynamic(Col)`** — Turn JSON string into queryable object (`obj.field`).
- **`mv-expand ArrayCol`** — Flatten JSON array into **one row per element** (e.g., `Entities` inside `SecurityAlert`!).
- **`parse Field with "User=" User " IP=" IP`** — Extract patterned text.
- **`extract(@"regex", 1, Field)`** — Regex extraction for complex command lines/URLs.

```mermaid
flowchart LR
    L["Left Table\n(Small: Alerts / Watchlist)"] --> J{"join kind=?"}
    R["Right Table\n(Large: SigninLogs)"] --> J
    J --> I["inner = Matches only"]
    J --> LO["leftouter = All Left + Matches"]
    J --> LA["leftanti = Left NOT in Right\n(Great for anomaly hunting!)"]
```

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** Draw what **`inner`**, **`leftouter`**, and **`leftanti`** return when joining:
> - Left = `{Alice, Bob, Carol}`
> - Right = `{Bob, Dave}`

```text
inner:
leftouter:
leftanti:
```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 23 Lab — Correlate Alerts + Flatten JSON + Fix Bad Join →](./labs/day-23-lab-kql-joins-parsing.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Never trust KQL's default join (`innerunique`)** — always write `join kind=inner`, `leftouter`, or `leftanti`!
- **`mv-expand`** is essential for unpacking **`Entities`** (JSON arrays) in `SecurityAlert` or `AdditionalFields`.
- For join performance: **time-filter BOTH sides** and put the **smaller dataset on the left**.

### Verified Official Microsoft Learn Links
- [Kusto Query Language (KQL) Documentation](https://learn.microsoft.com/en-us/kusto/query/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch04-kql-threat-hunting/day-23-kql-joins-parsing.md ch04-kql-threat-hunting/labs/day-23-lab-kql-joins-parsing.md weekly-scores.md
git commit -m "day-23: complete KQL joins, let, and JSON parsing lab"
git push
```

- [ ] Move to **[Day 24 Notes →](./day-24-sc200-schemas.md)**
