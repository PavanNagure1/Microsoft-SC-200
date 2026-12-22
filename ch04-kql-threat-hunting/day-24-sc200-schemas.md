# Day 24 — Key SC-200 Tables & Schema Mastery

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 23](./day-23-kql-joins-parsing.md) · [🧪 Today's Lab](./labs/day-24-lab-sc200-schemas.md) · [Next: Day 25 →](./day-25-xdr-hunting.md) · [📘 Ch 4 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 4 — KQL & Proactive Threat Hunting |
| **Domain Weight** | Perform threat hunting (20–25%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch04-kql-threat-hunting/day-24-sc200-schemas.md` |

---

## Step 1 — Short Theory + Schema Map

On SC-200, **knowing WHICH table holds the clue** saves 50% of your hunting time!

| Telemetry Area | Defender XDR Table (`Timestamp`) | Sentinel / Azure Table (`TimeGenerated`) | Key Unique Columns |
| --- | --- | --- | --- |
| **Process execution / cmdline** | `DeviceProcessEvents` | `SecurityEvent` (4688) | `FileName`, `ProcessCommandLine`, `InitiatingProcessFileName` |
| **Files / USB writes / drops** | `DeviceFileEvents`, `DeviceEvents` | — | `FolderPath`, `SHA256`, `ActionType` (`UsbDriveMounted`) |
| **Network connections** | `DeviceNetworkEvents` | `CommonSecurityLog` (CEF) | `RemoteIP`, `RemotePort`, `RemoteUrl` |
| **Email delivery & URLs** | `EmailEvents`, `EmailUrlInfo`, `UrlClickEvents` | — | `NetworkMessageId`, `SenderFromAddress`, `IsClickedThrough` |
| **Identity (on-prem & cloud)** | `IdentityLogonEvents`, `IdentityQueryEvents` | `SigninLogs`, `AuditLogs` | `AccountUpn`, `IPAddress`, `ResultType`, `ActionType` |
| **SaaS / Cloud Apps** | `CloudAppEvents` | `OfficeActivity` | `Application`, `ActionType`, `IPAddress` |
| **Alerts & Incidents** | `AlertInfo`, `AlertEvidence` | `SecurityAlert`, `SecurityIncident` | `AlertId`, `AlertSeverity`, `Entities` |
| **Threat Intel & Health** | — | `ThreatIntelligenceIndicator`, `Heartbeat` | `NetworkIP`, `ConfidenceScore`, `OSType` |

```mermaid
flowchart TD
    Q["What Are You Hunting?"] --> E["Process / USB / Socket"] --> DT["DeviceProcessEvents\nDeviceEvents / DeviceNetworkEvents"]
    Q --> M["Phishing / Clicked Link"] --> MT["EmailEvents / EmailUrlInfo\nUrlClickEvents"]
    Q --> I["Sign-in / AD / OAuth"] --> IT["SigninLogs / AuditLogs\nIdentityLogonEvents"]
    Q --> F["Firewall / CEF / Syslog"] --> FT["CommonSecurityLog / Syslog"]
```

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** Without scrolling up, guess the exact table for:
> 1. USB drive mounted / written on a laptop
> 2. User clicked a rewritten Safe Link URL
> 3. Process command line spawned by Word
> 4. Palo Alto firewall denied outbound traffic
> 5. On-prem AD Kerberoasting / logon attempt

```text
1.
2.
3.
4.
5.
```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 24 Lab — Table Mapping & Cross-Schema Queries →](./labs/day-24-lab-sc200-schemas.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **XDR tables** use **`Timestamp`**; **Sentinel/Azure Monitor tables** use **`TimeGenerated`**.
- **Join key between `EmailEvents`, `EmailUrlInfo`, and `UrlClickEvents`:** **`NetworkMessageId`**!
- **`SecurityEvent` (4688)** vs **`DeviceProcessEvents`**: XDR gives richer parent/child + SHA256 out of the box.

### Verified Official Microsoft Learn Links
- [Microsoft Defender XDR Documentation](https://learn.microsoft.com/en-us/defender-xdr/)
- [Microsoft Sentinel Documentation](https://learn.microsoft.com/en-us/azure/sentinel/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch04-kql-threat-hunting/day-24-sc200-schemas.md ch04-kql-threat-hunting/labs/day-24-lab-sc200-schemas.md weekly-scores.md
git commit -m "day-24: complete SC-200 table schemas notes and lab"
git push
```

- [ ] Move to **[Day 25 Notes →](./day-25-xdr-hunting.md)**
