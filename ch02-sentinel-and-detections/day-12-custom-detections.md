# Day 12 — Custom Detection Rules in Microsoft Defender XDR

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 11](./day-11-analytics-rules.md) · [🧪 Today's Lab](./labs/day-12-lab-custom-detections.md) · [Next: Day 13 →](./day-13-mitre-anomalies.md) · [📘 Ch 2 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 2 — Microsoft Sentinel SIEM Setup & Detections |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch02-sentinel-and-detections/day-12-custom-detections.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 12.1 Defender XDR Custom Detection vs Sentinel Analytics Rule
Both let you turn KQL queries into automated alerts — knowing **where to place each rule** saves cost, latency, and engineering complexity!

| Dimension | **Defender XDR Custom Detection** | **Sentinel Analytics Rule** |
| --- | --- | --- |
| **Allowed Tables** | **Defender XDR tables ONLY** (`Device*`, `Email*`, `Identity*`, `CloudAppEvents`, `Alert*`) | **ALL Log Analytics tables** (Azure, Entra, Firewalls, AWS, GCP, Syslog/CEF, *plus* synced XDR tables!) |
| **Extra Ingestion Cost?** | **Free!** Included with Defender XDR license | Pays Log Analytics ingestion (unless free connector) |
| **Direct Automated Response Actions** | ✅ **Native, zero-code!** Isolate device, collect IR package, run AV scan, quarantine/allow/block file, mark user compromised, revoke/force reset, soft-delete email! | Needs **Automation Rule → Logic App Playbook** (extra build + RBAC) |
| **Run Frequency** | **`Continuous (NRT)`**, `1h`, `3h`, `12h`, `24h` | `1m (NRT)` or `5m–14d (Scheduled)` |
| **Lookback Window** | Max **30 days** (Advanced Hunting retention!) | Up to **14 days** (on Analytics tier) |
| **Mandatory Output Columns** | **`Timestamp`**, **`ReportId`**, and **≥ 1 entity column** (`DeviceId`, `AccountObjectId`/`AccountSid`, `SHA1`/`SHA256`, `NetworkMessageId`, `RecipientEmailAddress`, etc.) | Any columns + UI Entity Mapping |
| **NRT Limitations** | Single-table only (no `join`/`union`!), limited operators | No `join`/`union`, no cross-workspace |

### 12.2 The 3 Mandatory Columns (SC-200 Number-One Gotcha!)
Whenever you click **"Create detection rule"** inside Advanced Hunting, Defender XDR validates your query output for **three required fields**:
1. **`Timestamp`** — exact event time (not renamed!).
2. **`ReportId`** — unique event identifier used for deduplication/correlation.
3. **At least ONE supported Entity ID** matching the **Impacted Assets** you pick:
   - Device → `DeviceId` (or `DeviceName`)
   - User / Account → `AccountObjectId`, `AccountSid`, `AccountUpn`, or `InitiatingProcessAccountObjectId`
   - File → `SHA1`, `SHA256`, or `InitiatingProcessSHA1`/`SHA256`
   - Email → `NetworkMessageId` **AND** `RecipientEmailAddress`

> **The `summarize` Trap (How Everyone Breaks It!):**
> Running `| summarize Count = count() by DeviceName, FileName` **destroys both `Timestamp` and `ReportId`** — and Defender greys out *"Create detection rule"*!
> **Clean Fix:** Use **`arg_max(Timestamp, *)`** inside `summarize` (preserves `Timestamp`, `ReportId`, and entity columns cleanly!) or drop `summarize` if counting isn't required:
> ```kql
> DeviceProcessEvents
> | where FileName =~ "certutil.exe" and ProcessCommandLine has_any ("-urlcache", "http")
> | summarize arg_max(Timestamp, *), Hits = count() by DeviceId
> | project Timestamp, ReportId, DeviceId, DeviceName, AccountName, FileName, ProcessCommandLine, Hits
> ```

### 12.3 Native Automated Actions You Can Attach Directly
Depending on the **Impacted Entity** mapped in the rule wizard, Defender XDR can automatically fire:
- **On Device (`DeviceId`):** *Isolate device* (Full/Selective), *Collect investigation package*, *Run antivirus scan*, *Initiate Automated Investigation (AIR)*, *Restrict app execution*.
- **On File (`SHA1` / `SHA256`):** *Allow/Block file indicator*, *Quarantine file*.
- **On User (`AccountObjectId` / `UPN`):** *Mark user as compromised*, *Disable user*, *Force password reset*.
- **On Email (`NetworkMessageId` + `RecipientEmailAddress`):** *Move to Junk/Deleted Items (Soft-delete)*, *Delete email (Hard-delete)*.

### 12.4 Query Validation Flow Diagram

```mermaid
flowchart LR
    AH["Advanced Hunting\nKQL Query\n(XDR Tables Only)"] --> CHK{"Returns ALL 3?\n1. Timestamp\n2. ReportId\n3. Entity ID column"}
    CHK -->|"Yes!"| CD["Custom Detection Rule\n(Continuous NRT / 1h / 3h / 12h / 24h)"]
    CD --> ACT["Direct Native Action:\nIsolate / Quarantine / Soft-Delete / Mark Compromised"]
    CHK -->|"No (dropped by summarize!)"| FIX["Fix with arg_max(Timestamp, *)\nor remove summarize"]
    FIX --> CHK
```

### 12.5 Common Exam Traps
- **Trap 1:** Trying to build a Defender XDR Custom Detection on **`CommonSecurityLog`**, **`SigninLogs`**, or **`AzureActivity`** — those are **Sentinel/Log Analytics tables**, NOT XDR tables!
- **Trap 2:** Forgetting **`ReportId`** when projecting custom columns (`| project Timestamp, DeviceId, FileName` fails — add **`ReportId`**!).
- **Trap 3:** Picking **`Continuous (NRT)`** on a query containing a **`join`** — XDR NRT supports single-table queries only! Switch frequency to `1h` (or rewrite single-table).
- **Trap 4:** Selecting **"Isolate device"** as an automated action on a **noisy, un-tuned** custom detection — could isolate 200 employee laptops from one false positive!

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** Explain in plain English **when** you should create a **Defender XDR Custom Detection** instead of a **Sentinel Analytics Rule** (and vice versa).

```text
Your rule of thumb:


```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 12 Lab — Convert Hunting Query & Break Required Columns →](./labs/day-12-lab-custom-detections.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Mandatory columns:** `Timestamp` + `ReportId` + at least one supported **Entity ID** (`DeviceId`, `SHA1`/`SHA256`, `AccountObjectId`/`Sid`, `NetworkMessageId`+`RecipientEmailAddress`).
- Preserve dropped columns after `summarize` with **`arg_max(Timestamp, *)`**.
- **Custom Detection** = XDR tables only + **free + native auto-remediation**. **Sentinel Analytics Rule** = third-party/Azure/cross-source logs + Logic Apps SOAR.

### Verified Official Microsoft Learn Links
- [Microsoft Defender XDR Documentation](https://learn.microsoft.com/en-us/defender-xdr/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch02-sentinel-and-detections/day-12-custom-detections.md ch02-sentinel-and-detections/labs/day-12-lab-custom-detections.md weekly-scores.md
git commit -m "day-12: complete Defender XDR custom detections lab"
git push
```

- [ ] Move to **[Day 13 Notes →](./day-13-mitre-anomalies.md)**
