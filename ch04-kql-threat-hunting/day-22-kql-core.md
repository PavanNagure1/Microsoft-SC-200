# Day 22 — KQL Core Fundamentals (`where`, `project`, `extend`, `sort`, `summarize`, `ago()`)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 21 (Ch 3)](../ch03-incident-response-soar/day-21-ch03-lab.md) · [🧪 Today's Lab](./labs/day-22-lab-kql-core.md) · [Next: Day 23 →](./day-23-kql-joins-parsing.md) · [📘 Ch 4 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 4 — KQL & Proactive Threat Hunting |
| **Domain Weight** | Perform threat hunting (20–25%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch04-kql-threat-hunting/day-22-kql-core.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 22.1 How KQL Thinks (The Pipe Pipeline)
**KQL (Kusto Query Language)** is a **read-only**, super-fast analytics language powering **Microsoft Sentinel**, **Defender XDR Advanced Hunting**, **Azure Monitor**, and **Log Analytics**. Every query reads **top-to-bottom**, passing the output table of one line through a pipe (`|`) into the next operator:
- Start with the **table name** (`SigninLogs`, `DeviceProcessEvents`, `SecurityEvent`, `CommonSecurityLog`).
- **Narrow rows FIRST** (`where` time filter + exact filters) before shaping or aggregating — scans fewer bytes and runs **10× faster**!

### 22.2 Essential Core Operators (Complete Reference)
| Operator | What It Does | Clean SC-200 Example | Key Gotcha |
| --- | --- | --- | --- |
| **`where`** | Filters **rows** | `\| where TimeGenerated > ago(24h)` | Always put **time filter first**! |
| **`project`** | Keeps **only** named columns (can rename too) | `\| project Time = TimeGenerated, User = UserPrincipalName` | Drops every column you don't list! |
| **`project-away`** | Keeps all columns **except** listed ones | `\| project-away TenantId, SourceSystem` | Great when exploring noisy tables |
| **`project-rename`** | Renames columns without dropping others | `\| project-rename TargetUser = UserPrincipalName` | Safer than `project` |
| **`extend`** | Creates new **calculated columns** | `\| extend IsExternal = not(IPAddress startswith "10.")` | Keeps all existing columns |
| **`summarize`** | Aggregates/groups rows (`count()`, `dcount()`, `make_set()`, `sum()`, `avg()`, `min()`, `max()`, `arg_max()`) | `\| summarize Fails = count() by UserPrincipalName, bin(TimeGenerated, 1h)` | **Drops every column NOT in `by` or aggregation!** |
| **`sort by` / `order by`** | Sorts rows (`desc` default!) | `\| sort by Fails desc` | Always specify `asc`/`desc` clearly |
| **`take` / `limit`** | Returns N arbitrary sample rows | `\| take 10` | Unsorted! Use `top` for ranked results |
| **`top`** | Returns top N rows **sorted by** column | `\| top 10 by Fails desc` | Faster than `sort \| take`! |
| **`distinct`** | Returns unique combinations | `\| distinct IPAddress, Location` | Drops other columns |

### 22.3 String Comparison & Case Sensitivity (SC-200 Favorite!)
KQL string matching trips up almost every beginner — memorize this table!

| Operator | Case-Sensitive? | Match Type | Indexed / Speed | Best Use |
| :---: | :---: | --- | :---: | --- |
| **`==`** | **YES** (`"CMD" != "cmd"`) | Exact match | Very fast | Exact IDs, Event codes, known casing |
| **`=~`** | **NO** (`"CMD" == "cmd"`) | Exact match | Fast | **Filenames, domains, emails, users!** |
| **`!=` / `!~`** | Yes / No | Not equal | Fast | Exclusions |
| **`has`** | **NO** | **Whole word/token** (split on punctuation!) | **Very fast (indexed!)** | `CommandLine has "powershell"` |
| **`has_cs`** | **YES** | Whole word/token | Very fast | Case-sensitive token |
| **`contains`** | **NO** | **Substring** (even mid-word!) | **Slower!** | When substring needed (`"pass"` in `"mypassword"`) |
| **`contains_cs`** | **YES** | Substring | Slower | Rarely needed |
| **`startswith` / `endswith`** | **NO** *(add `_cs` for CS)* | Prefix / suffix | Fast | Paths, domains (`endswith ".exe"`) |
| **`in (...)` / `in~ (...)`** | **YES** / **NO** | Matches list of exact strings | Fast | `FileName in~ ("cmd.exe", "powershell.exe")` |
| **`has_any (...)`** | **NO** | Matches any whole token in list | **Very fast** | `CommandLine has_any ("-enc", "-encodedcommand", "downloadstring")` |

> **Why `has` Beats `contains`:**
> `"C:\Windows\System32\powershell.exe"` contains token **`powershell`** (split on `\` and `.`). **`has`** jumps straight to the index; **`contains`** scans every character of every row! Use `has` / `has_any` whenever possible!

### 22.4 Date/Time Helpers (`ago()`, `bin()`, `between()`)
- **`ago(1h)`**, **`ago(24h)`**, **`ago(7d)`**, **`ago(30d)`**, **`ago(15m)`** — relative timestamps!
- **`between (datetime(2026-12-01) .. datetime(2026-12-07))`** — fixed historical range!
- **`bin(TimeGenerated, 1h)`** — rounds timestamps into 1-hour buckets (perfect for detecting spikes or `| render timechart`!).
- **CRITICAL REMINDER:**
  - **Microsoft Sentinel / Log Analytics tables** almost always use **`TimeGenerated`**!
  - **Microsoft Defender XDR Advanced Hunting tables** use **`Timestamp`**!

### 22.5 Essential `summarize` Functions for SOC Analysts
- `count()` — number of rows
- `dcount(Col)` — number of **distinct/unique** values (e.g., *how many unique users failed login from 1 IP?* = password spray!)
- `make_set(Col, 20)` — builds a **deduplicated JSON array** (max 20 items shown here) — great for listing all `AppDisplayName`s touched!
- `make_list(Col)` — keeps duplicates (ordered list)
- `arg_max(TimeGenerated, *)` — returns the **entire most recent row** per group! *(Essential for Defender Custom Detections & TI deduplication!)*
- `countif(Condition)` — conditional count in a single pass! (e.g., `Fails = countif(ResultType != 0), Successes = countif(ResultType == 0)`)

### 22.6 KQL Pipeline Diagram

```mermaid
flowchart LR
    T["Raw Table\n(SigninLogs)"] --> F["1. | where TimeGenerated > ago(24h)\n(Always filter TIME FIRST!)"]
    F --> S["2. | where ResultType != 0\n(Keep only failures)"]
    S --> G["3. | summarize Fails = count(),\nIPs = make_set(IPAddress, 5)\nby UserPrincipalName"]
    G --> O["4. | where Fails >= 10\n| top 20 by Fails desc"]
```

### 22.7 Common Exam Traps
- **Trap 1:** Filtering `FileName == "POWERSHELL.EXE"` — `==` is **case-sensitive** and returns 0 rows when logged as `powershell.exe`! Use **`=~`**!
- **Trap 2:** Putting `| where TimeGenerated > ago(24h)` **after** `summarize` — both slower AND throws an error because `summarize` dropped `TimeGenerated`!
- **Trap 3:** Selecting `IPAddress` inside `| project` **after** `| summarize count() by UserPrincipalName` — column no longer exists! Include `IPAddress` in `by` or wrap in `make_set(IPAddress)`!
- **Trap 4:** Thinking `contains` is faster than `has`, or forgetting **`countif()`** for *"failed AND succeeded from same IP"* password-spray rules!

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
- **Time filter FIRST (`ago()`).**
- **`==`** = case-sensitive; **`=~`** = case-insensitive; **`has` / `has_any`** = fast indexed whole-token matching.
- **`summarize` drops unlisted columns** — use `by`, `make_set()`, `countif()`, or `arg_max(TimeGenerated, *)`.
- **Sentinel = `TimeGenerated`** · **Defender XDR = `Timestamp`**.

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
