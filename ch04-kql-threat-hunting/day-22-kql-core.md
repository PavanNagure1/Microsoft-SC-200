# Day 22 — KQL Core Fundamentals (`where`, `project`, `extend`, `sort`, `summarize`, `ago()`)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 21 (Ch 3)](../ch03-incident-response-soar/day-21-ch03-lab.md) · [🧪 Today's Lab](./labs/day-22-lab-kql-core.md) · [Next: Day 23 →](./day-23-kql-joins-parsing.md) · [📘 Ch 4 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 4 — KQL & Proactive Threat Hunting |
| **Domain Weight** | Perform threat hunting (20–25%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch04-kql-threat-hunting/day-22-kql-core.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

**KQL (Kusto Query Language)** reads top-to-bottom like a data pipeline separated by pipes (`|`). Every operator narrows or reshapes the table flowing into the next line!

### Essential Core Operators
| Operator | Purpose | Example |
| --- | --- | --- |
| `where` | Filter rows (**time filter FIRST for speed!**) | `| where TimeGenerated > ago(24h)` |
| `project` | Keep *only* selected columns | `| project TimeGenerated, UserPrincipalName, IPAddress` |
| `extend` | Add a calculated column | `| extend IsExternal = not(IPAddress startswith "10.")` |
| `summarize` | Aggregate / group rows | `| summarize Fails = count() by UserPrincipalName` |
| `sort by` / `order by` | Sort results | `| sort by Fails desc` |
| `take` / `top` | Sample rows / top N | `| top 10 by Fails desc` |

### Case Sensitivity Trap (Exam Favorite!)
- `==` and `contains` (Wait: `contains` is case-**insensitive**! `contains_cs` is case-**sensitive**! `==` is case-**sensitive**, `=~` is case-**insensitive**!)
- **`has` vs `contains`:** Prefer **`has`** for whole tokens (faster, indexed!) over `contains` (substring scan).

```mermaid
flowchart LR
    T["Raw Table\n(SigninLogs)"] --> F["| where TimeGenerated > ago(24h)\n(Always filter time FIRST!)"]
    F --> S["| where ResultType != 0"]
    S --> G["| summarize Fails = count()\nby UserPrincipalName"]
    G --> O["| sort by Fails desc\n| take 10"]
```

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** Write the plain-English logic (and rough KQL if you want!) for: **"Find failed logins in the last 24 hours, grouped by user, sorted highest first."**

```text
Your plain-English / rough KQL logic:


```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 22 Lab — Build, Run & Break 8 Starter KQL Queries →](./labs/day-22-lab-kql-core.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Always put your time filter (`ago()`) first** — slashes scanned bytes and prevents query timeouts!
- **`==`** = case-sensitive; **`=~`** = case-insensitive; **`has`** = fast indexed whole-word match; **`contains`** = slower substring match.
- Remember table time columns differ: **Sentinel** mostly uses **`TimeGenerated`**, **Defender XDR Advanced Hunting** uses **`Timestamp`**.

### Verified Official Microsoft Learn Links
- [Kusto Query Language (KQL) Documentation](https://learn.microsoft.com/en-us/kusto/query/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch04-kql-threat-hunting/day-22-kql-core.md ch04-kql-threat-hunting/labs/day-22-lab-kql-core.md weekly-scores.md
git commit -m "day-22: complete KQL core fundamentals notes and lab"
git push
```

- [ ] Move to **[Day 23 Notes →](./day-23-kql-joins-parsing.md)**
