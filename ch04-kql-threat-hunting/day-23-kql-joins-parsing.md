# Day 23 — KQL Joins, Unions, `let` & Parsing (`parse`, `extract`, `mv-expand`, JSON)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 22](./day-22-kql-core.md) · [🧪 Today's Lab](./labs/day-23-lab-kql-joins-parsing.md) · [Next: Day 24 →](./day-24-sc200-schemas.md) · [📘 Ch 4 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 4 — KQL & Proactive Threat Hunting |
| **Domain Weight** | Perform threat hunting (20–25%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch04-kql-threat-hunting/day-23-kql-joins-parsing.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 23.1 Using `let` Statements (Readable, Reusable KQL)
A **`let`** statement stores a **scalar value**, **dynamic list**, or **sub-table** at the top of a query (every `let` **must end with a semicolon `;`**!):
```kql
let Lookback = 24h;
let BadTools = dynamic(["certutil.exe", "bitsadmin.exe", "mshta.exe"]);
let AlertedHosts = SecurityAlert | where TimeGenerated > ago(Lookback) | distinct CompromisedEntity;
DeviceProcessEvents
| where Timestamp > ago(Lookback) and FileName in~ (BadTools)
```
*(Bonus: **Functions** — `let Normalize = (s:string) { tolower(trim(" ", s)) };`!)*

### 23.2 `union` vs `join` (Don't Confuse Them!)
- **`union`** stacks tables **vertically** (more **rows**, same/combined columns) — great for searching an IP across *multiple* tables at once (`union isfuzzy=true SigninLogs, AuditLogs | search "198.51.100.42"`).
- **`join`** merges tables **horizontally** (more **columns**, matching on a **shared key**) — e.g., attaching VIP `RiskTier` from a Watchlist to `SigninLogs`!

### 23.3 Every KQL `join kind=` You Need for SC-200
> **WARNING — Default Join Trap:** If you omit `kind=`, KQL uses **`innerunique`** (which silently **deduplicates the left table** and can **hide duplicate attacks**!). **ALWAYS write `kind=` explicitly!**

| Join Kind | Rows Returned | Columns Returned | Classic SOC / SC-200 Use Case |
| --- | --- | --- | --- |
| **`inner`** | Only rows matching in **BOTH** left & right | Both | Alerted users who *also* had a successful sign-in |
| **`innerunique`** *(default!)* | Deduplicates left key first, then matches right | Both | Rarely wanted — can silently drop rows! |
| **`leftouter`** | **ALL left rows** + right matches (null if unmatched) | Both | All phishing recipients + *optional* URL click |
| **`rightouter`** | All right rows + left matches | Both | Inverse of `leftouter` |
| **`fullouter`** | All rows from **both** tables | Both | Reconciling two inventories |
| **`leftanti`** *(Exam Star!)* | Left rows with **NO match** in right | **Left only** | Servers in inventory **missing `Heartbeat`**; logins **NOT** from approved scanner! |
| **`rightanti`** | Right rows with **NO match** in left | **Right only** | Newly appeared devices/apps **NOT** in baseline |
| **`leftsemi`** | Left rows that **DO** match right (no duplicates from right) | **Left only** | Filter huge log table to only matching Watchlist users |

### 23.4 The 4 Join Performance & Accuracy Rules
1. **Put the SMALLER table on the LEFT!** (`Watchlist | join kind=inner SigninLogs` — NOT the reverse!)
2. **Filter TIME (and project needed columns) on BOTH tables BEFORE joining!**
3. **Normalize join keys!** `UserPrincipalName` (`alice@contoso.com`) will **NOT** match `DOMAIN\ALICE` or `ALICE@CONTOSO.COM` — use `tolower()`, `split()`, or matching IDs (`DeviceId`, `AccountObjectId`, `NetworkMessageId`)!
4. **Syntax for different column names:** `on $left.AccountUPN == $right.UserPrincipalName`.

### 23.5 Parsing Unstructured Strings & Nested JSON
Security logs love burying critical clues inside **JSON blobs** (`Entities`, `AdditionalFields`, `DeviceDetails`) or **messy command lines**:

| Operator | Input Format | Example | Output |
| --- | --- | --- | --- |
| **`parse_json(Col)`** | JSON string | `\| extend E = parse_json(Entities)` | Dynamic object (`E.Type`, `E.Name`, `E[0].Address`) |
| **`mv-expand Col`** | Dynamic **array** | `\| mv-expand E = parse_json(Entities)` | **1 row per array element!** *(Essential for `SecurityAlert.Entities`!)* |
| **`parse`** | Predictable text pattern | `\| parse Cmd with "User=" User " IP=" IP` | Clean `User` & `IP` columns |
| **`extract(regex, group, Col)`** | Complex / messy text | `\| extend Url = extract(@"(https?://\S+)", 1, Cmd)` | Regex capture group `1` |
| **`split(Col, delim)`** | Delimited string | `\| extend UserOnly = tostring(split(Account, "\\")[1])` | Array of substrings (`"alice"`) |
| **`parse_csv()` / `base64_decode_tostring()`** | CSV row / Encoded PS | `\| extend Decoded = base64_decode_tostring(B64)` | Decoded plain text! |

> **Remember `tostring()`!** Fields pulled from `parse_json()` are type **`dynamic`** — wrap them in **`tostring(...)`** before joining, `tolower()`, or sorting!

### 23.6 Join Venn Flow Diagram

```mermaid
flowchart LR
    L["Left Table\n(SMALL: Watchlist / Alerts)\n{Alice, Bob, Carol}"] --> J{"join kind=?"}
    R["Right Table\n(LARGE: SigninLogs)\n{Bob, Dave}"] --> J
    J --> I["inner → {Bob}"]
    J --> LO["leftouter → {Alice(null), Bob, Carol(null)}"]
    J --> LA["leftanti → {Alice, Carol}\n(Find MISSING / UNEXPECTED!)"]
    J --> LS["leftsemi → {Bob}\n(Left cols only, no right dupes)"]
```

### 23.7 Common Exam Traps
- **Trap 1:** Omitting **`kind=`** (silently defaults to **`innerunique`**!).
- **Trap 2:** Putting the **50-million-row `SigninLogs` table on the LEFT** of a join with a 100-row Watchlist — slow & risks memory limit errors!
- **Trap 3:** Joining on **un-normalized keys** (case difference `"Alice"` vs `"alice"`, or UPN vs `DOMAIN\user`).
- **Trap 4:** Trying to filter `Entities.Type == "account"` **before** calling **`parse_json()`** + **`mv-expand`**!
- **Trap 5:** Forgetting **`tostring()`** when joining on a field extracted from `parse_json()`!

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
- **`let` statements end with `;`**; **`union`** stacks rows vertically; **`join`** merges columns horizontally.
- **Always specify `kind=`** (`inner`, `leftouter`, `leftanti`, `leftsemi`) — never rely on default `innerunique`!
- **Performance:** Small table LEFT + time-filter BOTH sides + normalize keys!
- **JSON:** `parse_json()` → `mv-expand` → `tostring()`!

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
