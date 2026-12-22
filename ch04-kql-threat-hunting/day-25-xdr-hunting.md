# Day 25 — Threat Hunting in Defender XDR (Advanced Hunting, TI & Hunting Graphs)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 24](./day-24-sc200-schemas.md) · [🧪 Today's Lab](./labs/day-25-lab-xdr-hunting.md) · [Next: Day 26 →](./day-26-sentinel-hunting.md) · [📘 Ch 4 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 4 — KQL & Proactive Threat Hunting |
| **Domain Weight** | Perform threat hunting (20–25%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch04-kql-threat-hunting/day-25-xdr-hunting.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

**Advanced Hunting** in Microsoft Defender XDR gives you **30 days** of raw cross-workload telemetry (`Device*`, `Email*`, `Identity*`, `CloudAppEvents`, `AlertInfo`, `AlertEvidence`) in one fast KQL workbench!

### Blast-Radius Pivoting
Start with **one clue** (e.g., compromised account `alice@`) and pivot across every table to map the **full blast radius**:
- **Devices** she logged into (`DeviceLogonEvents` → `DeviceId`)
- **Processes / Files** spawned (`DeviceProcessEvents`, `DeviceFileEvents` → `SHA256`)
- **Network C2** contacted (`DeviceNetworkEvents` → `RemoteIP`)
- **Emails** she received or forwarded (`EmailEvents` → `NetworkMessageId`)
- **Cloud apps / downloads** touched (`CloudAppEvents` → `Application`, `IPAddress`)

Also use **Defender Threat Intelligence (TI) context** & **Attack Paths / Hunting Graphs** in the portal to visually trace entity relationships and jump directly to **"Take actions"** (isolate, quarantine, disable)!

```mermaid
flowchart TD
    U["Compromised User\nalice@contoso.example"] --> D["DeviceLogonEvents\n(WKSTN-14, SRV-FILE02)"]
    U --> E["EmailEvents\n(Forwarded 12 mails)"]
    U --> C["CloudAppEvents\n(Bulk SharePoint download)"]
    D --> P["DeviceProcessEvents\n(powershell → update.exe)"]
    P --> N["DeviceNetworkEvents\n(C2 IP: 203.0.113.77)"]
```

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** Sketch how **one compromised user account** maps outward to a **"blast radius" graph** across Email, Devices, Network, and Cloud Apps.

```text
Your rough sketch:


```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 25 Lab — Multi-Table XDR Blast-Radius Hunt →](./labs/day-25-lab-xdr-hunting.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Advanced Hunting retention** in Defender XDR is **30 days** by default (export/connect to Sentinel for longer!).
- Pivot using **strong unique keys:** `DeviceId`, `SHA256`, `NetworkMessageId`, `AccountObjectId`.
- You can promote any Advanced Hunting query straight into a **Custom Detection Rule** (remember `Timestamp`, `ReportId`, entity ID!) or click **Take actions** directly from results.

### Verified Official Microsoft Learn Links
- [Microsoft Defender XDR Documentation](https://learn.microsoft.com/en-us/defender-xdr/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch04-kql-threat-hunting/day-25-xdr-hunting.md ch04-kql-threat-hunting/labs/day-25-lab-xdr-hunting.md weekly-scores.md
git commit -m "day-25: complete Defender XDR Advanced Hunting and blast radius lab"
git push
```

- [ ] Move to **[Day 26 Notes →](./day-26-sentinel-hunting.md)**
