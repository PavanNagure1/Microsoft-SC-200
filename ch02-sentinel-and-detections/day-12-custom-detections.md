# Day 12 — Custom Detection Rules in Microsoft Defender XDR

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 11](./day-11-analytics-rules.md) · [🧪 Today's Lab](./labs/day-12-lab-custom-detections.md) · [Next: Day 13 →](./day-13-mitre-anomalies.md) · [📘 Ch 2 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 2 — Microsoft Sentinel SIEM Setup & Detections |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch02-sentinel-and-detections/day-12-custom-detections.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

You can create KQL detection rules in **both** Defender XDR (**Custom Detections**) and Sentinel (**Analytics Rules**). On SC-200, know *when* to pick each!

| Dimension | Defender XDR Custom Detection | Sentinel Analytics Rule |
| --- | --- | --- |
| **Data Scope** | **Defender XDR tables only** (`Device*`, `Email*`, `Identity*`, `CloudAppEvents`) | **Any Log Analytics table** (M365 + Azure + Firewalls + AWS + Syslog!) |
| **Native Auto-Action** | ✅ **Direct native actions!** Isolate device, quarantine file, collect IR package, mark user compromised, soft-delete email! | Needs **Automation Rule → Logic App Playbook** |
| **Lookback Window** | Runs **continuous (NRT)**, `1h`, `3h`, `12h`, `24h` | `1m (NRT)` up to `14d` |
| **Required Columns** | **`Timestamp`**, **`ReportId`**, and at least one **entity column** (`DeviceId`, `AccountObjectId`, `SHA1`/`SHA256`, `NetworkMessageId`, etc.) | Any columns + Entity Mapping UI |

### Mandatory Columns Rule (Memorize!)

```mermaid
flowchart LR
    AH["Advanced Hunting\nKQL Query"] --> CHK{"Includes:\n1. Timestamp\n2. ReportId\n3. Entity ID column?"}
    CHK -->|"Yes!"| CD["Custom Detection Rule\n(Can auto-isolate / quarantine!)"]
    CHK -->|"No (e.g. summarize dropped them)"| ERR["Button Disabled / Fails!\nMust preserve Timestamp + ReportId"]
```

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
- **Required columns for Defender XDR Custom Detection:** `Timestamp`, `ReportId`, AND at least one entity identifier (`DeviceId`, `SHA1`, `AccountSid`, `NetworkMessageId`, `RecipientEmailAddress`, etc.).
- **Gotcha with `summarize`!** If you aggregate with `summarize count() by DeviceName`, you **drop `Timestamp` and `ReportId`** — use `arg_max(Timestamp, ReportId, DeviceId, ...)` or `take_any()` to keep them!
- Use **Defender Custom Detection** for fast **native containment** on XDR data; use **Sentinel** when joining **third-party/Azure/firewall logs** or custom Logic Apps.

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
