# Day 24 — Key SC-200 Tables & Schema Mastery

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 23](./day-23-kql-joins-parsing.md) · [🧪 Today's Lab](./labs/day-24-lab-sc200-schemas.md) · [Next: Day 25 →](./day-25-xdr-hunting.md) · [📘 Ch 4 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 4 — KQL & Proactive Threat Hunting |
| **Domain Weight** | Perform threat hunting (20–25%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch04-kql-threat-hunting/day-24-sc200-schemas.md` |

---

## Step 1 — Detailed Theory, Complete Table Catalog & Join Keys

### 24.1 The Golden Time-Column Split
Before memorizing tables, memorize **the single biggest schema rule on SC-200**:
- **Microsoft Defender XDR Advanced Hunting tables** (`Device*`, `Email*`, `Identity*`, `CloudAppEvents`, `AlertInfo`, `AlertEvidence`, `UrlClickEvents`) → use **`Timestamp`**!
- **Microsoft Sentinel / Azure Monitor tables** (`SigninLogs`, `AuditLogs`, `SecurityEvent`, `CommonSecurityLog`, `Syslog`, `SecurityAlert`, `SecurityIncident`, `OfficeActivity`, `AzureActivity`, `Heartbeat`, `Anomalies`, `HuntingBookmark`, `ThreatIntelligenceIndicator`) → use **`TimeGenerated`**!

### 24.2 Complete Defender XDR Schema Reference (`Timestamp`)
| Table | What Lives Inside | Key Columns to Know |
| --- | --- | --- |
| **`DeviceProcessEvents`** | Process launches & command lines (parent + child!) | `DeviceId`, `DeviceName`, `FileName`, `ProcessCommandLine`, `InitiatingProcessFileName`, `InitiatingProcessCommandLine`, `SHA256`, `AccountName` |
| **`DeviceFileEvents`** | File create, modify, rename, delete, USB copies | `ActionType`, `FileName`, `FolderPath`, `SHA256`, `InitiatingProcessFileName`, `PreviousFileName` |
| **`DeviceNetworkEvents`** | Outbound/inbound TCP/UDP sockets, DNS, HTTP | `RemoteIP`, `RemotePort`, `RemoteUrl`, `RemoteIPType` (`Public`/`Private`), `LocalIP`, `ActionType` |
| **`DeviceEvents`** | Miscellaneous OS security events (**ASR**, **USB mount**, **Antivirus**, **PowerShell script blocks**) | `ActionType` (`Asr*`, `UsbDriveMounted`, `AntivirusDetection`), `AdditionalFields` (JSON!) |
| **`DeviceRegistryEvents`** | Registry key/value changes (**Run keys** persistence!) | `RegistryKey`, `RegistryValueName`, `RegistryValueData`, `ActionType` |
| **`DeviceLogonEvents`** | Local/network/RDP logons on endpoints | `LogonType` (`Interactive`, `RemoteInteractive`, `Network`), `RemoteIP`, `AccountDomain`, `ActionType` |
| **`DeviceInfo` / `DeviceTvm*`** | Device OS metadata, tags, exposure, CVEs | `OnboardingStatus`, `DeviceType`, `OSPlatform`, `ExposureLevel` |
| **`EmailEvents`** | Every email sent/received, delivery verdict, threat type | `NetworkMessageId`, `SenderFromAddress`, `SenderFromDomain`, `RecipientEmailAddress`, `Subject`, `DeliveryAction`, `ThreatTypes` |
| **`EmailUrlInfo`** | URLs extracted from email bodies/headers | `NetworkMessageId`, `Url`, `UrlDomain`, `UrlLocation` |
| **`EmailAttachmentInfo`** | Attachment names, types, hashes | `NetworkMessageId`, `FileName`, `FileType`, `SHA256`, `FileSize` |
| **`UrlClickEvents`** | **Actual user clicks** on rewritten Safe Links URLs! | `NetworkMessageId`, `AccountUpn`, `Url`, `ActionType` (`ClickAllowed`/`ClickBlocked`), `IsClickedThrough` |
| **`IdentityLogonEvents`** | On-prem AD + Entra sign-ins in XDR | `AccountUpn`, `ActionType`, `FailureReason`, `IPAddress`, `LogonType`, `Protocol` |
| **`IdentityQueryEvents`** | Active Directory LDAP/DNS/SMB recon (**Kerberoasting!**) | `ActionType`, `QueryType`, `QueryTarget`, `AccountName`, `DeviceName` |
| **`IdentityDirectoryEvents`** | AD object changes (password resets, group adds, DCSync) | `ActionType`, `TargetAccountUpn`, `DestinationDeviceName` |
| **`CloudAppEvents`** | SaaS user/admin activity (M365, OAuth, forwarding rules!) | `Application`, `ActionType`, `AccountUpn`, `IPAddress`, `RawEventData` (JSON!), `IsAdminOperation` |
| **`AlertInfo` & `AlertEvidence`** | Alerts & impacted entities in XDR | `AlertId`, `Title`, `Severity`, `ServiceSource`, `EntityType`, `EvidenceRole` |

### 24.3 Complete Sentinel / Azure Monitor Schema Reference (`TimeGenerated`)
| Table | Source / Connector | Key Columns to Know |
| --- | --- | --- |
| **`SigninLogs`** | Entra ID interactive user sign-ins | `UserPrincipalName`, `IPAddress`, `Location`, `AppDisplayName`, `ResultType` (`0` = success, `50126` = bad pwd, `50074` = MFA required!), `ConditionalAccessStatus` |
| **`AADNonInteractiveUserSignInLogs`** | Token refreshes / background app sign-ins | High volume! Great for detecting **stolen refresh token replay!** |
| **`AuditLogs`** | Entra ID directory changes (user add, MFA add, role assign, OAuth consent!) | `OperationName`, `Category`, `InitiatedBy`, `TargetResources` (JSON!) |
| **`AADRiskyUsers` / `AADUserRiskEvents`** | Entra ID Protection detections | `RiskLevel`, `RiskState`, `RiskEventType` |
| **`SecurityEvent`** | Windows Security Event Logs (via **AMA + DCR**) | `EventID` (`4624`/`4625`/`4688`/`4720`/`4740`/`1102`), `Computer`, `Account`, `CommandLine`, `IpAddress` |
| **`CommonSecurityLog`** | **CEF** network/firewall appliances (Palo Alto, Fortinet, Check Point) | `DeviceVendor`, `DeviceProduct`, `DeviceAction`, `SourceIP`, `DestinationIP`, `DestinationPort`, `SentBytes` |
| **`Syslog`** | Standard Linux OS / RFC Syslog (via AMA + DCR) | `Computer`, `Facility`, `SeverityLevel`, `SyslogMessage`, `HostIP` |
| **`OfficeActivity`** | Exchange, SharePoint, OneDrive, Teams (**FREE ingestion!**) | `OfficeWorkload`, `Operation` (`FileDownloaded`, `New-InboxRule`), `UserId`, `ClientIP`, `SourceFileName` |
| **`AzureActivity`** | Azure subscription control plane (**FREE ingestion!**) | `OperationNameValue`, `Caller`, `ActivityStatusValue`, `ResourceGroup` |
| **`SecurityAlert` / `SecurityIncident`** | Alerts & incidents from Sentinel/Defender | `AlertName`, `AlertSeverity`, `ProductName`, `Entities` (JSON!), `Status`, `Classification` |
| **`ThreatIntelligenceIndicator`** | TAXII / MDTI / TI Upload API | `IndicatorId`, `NetworkIP`, `DomainName`, `FileHashValue`, `Active`, `ExpirationDateTime`, `ConfidenceScore` |
| **`Heartbeat`** | Agent health check (AMA) | `Computer`, `OSType`, `Version`, `ComputerIP`, `TimeGenerated` |
| **`Anomalies`** | Sentinel ML anomaly signals | `RuleName`, `RuleStatus` (`Production`/`Flighting`), `Score`, `AnomalyReasons`, `Entities` |
| **`HuntingBookmark`** | Analyst-saved Sentinel hunting bookmarks | `EventTime`, `Query`, `Tags`, `Notes`, `Entities` |

### 24.4 Essential Cross-Table Join Keys (Memorize These!)
- **Email chain (`EmailEvents` ↔ `EmailUrlInfo` ↔ `EmailAttachmentInfo` ↔ `UrlClickEvents`):** **`NetworkMessageId`** *(+ `RecipientEmailAddress` if disambiguating multi-recipient!)*
- **Device chain (`DeviceProcessEvents` ↔ `DeviceFileEvents` ↔ `DeviceNetworkEvents` ↔ `DeviceRegistryEvents` ↔ `DeviceEvents`):** **`DeviceId`**
- **Alert chain (`AlertInfo` ↔ `AlertEvidence`):** **`AlertId`**
- **Identity chain (`SigninLogs` ↔ `AuditLogs`):** **`UserPrincipalName` / `CorrelationId`**

### 24.5 Quick Lookup Diagram

```mermaid
flowchart TD
    Q["What Are You Hunting?"] --> E["Process / File / USB / Socket / Registry"] --> DT["DeviceProcessEvents / DeviceFileEvents\nDeviceEvents / DeviceNetworkEvents / DeviceRegistryEvents"]
    Q --> M["Phishing / Attachment / URL Click"] --> MT["EmailEvents / EmailAttachmentInfo\nEmailUrlInfo / UrlClickEvents (Join: NetworkMessageId)"]
    Q --> I["Cloud Sign-in / AD / OAuth / MFA"] --> IT["SigninLogs / AuditLogs / IdentityLogonEvents\nIdentityQueryEvents / CloudAppEvents"]
    Q --> F["Firewall CEF / Linux Syslog / Agent Health"] --> FT["CommonSecurityLog / Syslog / Heartbeat"]
```

### 24.6 Common Exam Traps
- **Trap 1:** Using **`TimeGenerated`** on `DeviceProcessEvents` or **`Timestamp`** on `SigninLogs`!
- **Trap 2:** Looking for **URL click confirmation** in `EmailUrlInfo` or `EmailAttachmentInfo` instead of **`UrlClickEvents`**!
- **Trap 3:** Looking for **USB drive mounts** or **ASR events** in `DeviceProcessEvents` instead of **`DeviceEvents`** (`UsbDriveMounted`, `Asr*`)!
- **Trap 4:** Looking for **Palo Alto CEF logs** in `Syslog` instead of **`CommonSecurityLog`**!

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
- **XDR = `Timestamp`** · **Sentinel = `TimeGenerated`**.
- **Email join key:** **`NetworkMessageId`** · **Device join key:** **`DeviceId`**.
- Memorize key `SigninLogs` `ResultType` codes: **`0`** (success), **`50126`** (invalid password), **`50074`** (MFA required), **`50053`** (locked out / smart lockout).
- **`OfficeActivity`** and **`AzureActivity`** are **free** to ingest in Sentinel!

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
