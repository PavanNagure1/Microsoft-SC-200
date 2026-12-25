# Chapter 5 Summary — Master SC-200 Cheat Sheet & Exam Day Playbook

> **Navigation:** [🏠 README](../README.md) · [← Day 30](./day-30-final-review.md) · [📊 Weekly Scores](../weekly-scores.md)

## Complete SC-200 Master Cheat Sheet

### 1. Exam Blueprint
- **Manage a security operations environment:** `40–45%` (Ch 1–2)
- **Respond to security incidents:** `35–40%` (Ch 3)
- **Perform threat hunting:** `20–25%` (Ch 4)
- **Passing Score:** **`700 / 1000`** *(Target **`80%+`** before booking!)*

### 2. Core Platform Boundaries
| Platform | One-Line Purpose |
| --- | --- |
| **Microsoft Defender XDR** | Native cross-M365 XDR (MDE + MDO + MDI + MDCA), **30-day** Advanced Hunting, AIR, Automatic Attack Disruption |
| **Microsoft Sentinel** | Cloud SIEM + SOAR on Log Analytics, 3rd-party logs (CEF/Syslog/API), up to **12 yr Archive**, Logic Apps Playbooks |
| **Defender for Cloud** | CSPM (Secure Score, Attack Paths) + CWPP plans (**Servers, Containers, Storage, SQL, Key Vault, App Service, ARM**) |
| **Defender for Cloud Apps (MDCA)** | CASB — Cloud Discovery (Shadow IT), Activity/Anomaly policies, OAuth governance, **CA App Control Session Proxy** |
| **Entra ID Protection** | Cloud identity risk (User Risk & Sign-in Risk; P2 for automated risk-based Conditional Access) |
| **Defender for Identity (MDI)** | On-prem AD / AD FS / AD CS attacks (**Kerberoasting, PtH, PtT, Golden Ticket, DCSync**) |
| **Microsoft Purview** | Data security — **Sensitivity labels, DLP, Endpoint DLP, Insider Risk Management, Unified Audit Log** |

### 3. Configuration & Detection Golden Rules
- **Unified RBAC + PIM:** Least privilege scoped by Device Group / workload; never standing Global/Security Admin.
- **Alert Tuning:** Narrow conditions (title + path + hash/signer + device group); prefer **Resolve** over **Hide**; AV exclusions ≠ alert tuning!
- **MDE Onboarding:** Intune (modern Win), GPO/SCCM (AD), Arc + Defender for Cloud (Servers), VDI script (non-persistent), **max ~10** for local script; signed **offboarding package** required to remove.
- **Device Groups:** **First-match-wins** top-to-bottom rank → **`DC` / `Exec` / `Prod-Servers` ALWAYS above `Test` / `All`!**
- **ASR Rules:** Requires **active Defender AV**. Roll out: **`Audit (2)` → `DeviceEvents` → per-rule exclusions → `Warn (6)` / `Block (1)`**.
- **AIR:** **Full** auto-remediates (`History` tab → **Undo**); **Semi** waits in **`Pending actions`** (`any`, `non-temp`, `core`).
- **MDO Policies:** Safe Links (time-of-click, Mail + Teams + Office, **no click-through**), Safe Attachments (**Dynamic Delivery**), Anti-Phishing (user/domain impersonation + Mailbox Intelligence). **Precedence: `Strict Preset` > `Standard Preset` > `Custom` > `Default`!**
- **MDCA:** Real-time **Session Policy** requires **Entra CA App Control**; remote **Unsanctioned app blocking** requires **MDE Network Protection** integration.
- **Sentinel Workspaces:** **Single workspace** by default; split only for **data residency, tenant isolation, or legal billing**.
- **Log Tiers:** **Analytics** (90d free, full KQL + alerts/rules) vs **Basic/Auxiliary** (30d interactive, **no direct Scheduled/NRT rules!**); **Archive** up to **12 yrs** (`Search Jobs` / `Restore`).
- **Connectors:** **Content Hub → Solutions**. Always **AMA + DCR (XPath)** (+ **Azure Arc** non-Azure) — **never legacy MMA**! Firewall CEF → Linux forwarder **:514 (TLS :6514)** → `CommonSecurityLog`. Debug with **`Heartbeat`** vs target table!
- **TI vs Watchlists:** TI = external IoCs (`ThreatIntelligenceIndicator` via **STIX/TAXII 2.x**, MDTI, API — always `arg_max` + `Active == true` + unexpired + `ConfidenceScore`). Watchlist = internal CSV with unique **`SearchKey`** (`_GetWatchlist('Alias')`).
- **Sentinel Rules:** **Scheduled** (`5m–14d`, **`Lookback >= Frequency + latency buffer`**) · **NRT** (`1m`, NO `join`/`union`/cross-ws) · **MS Security** · **Fusion** (AI/ML multi-stage) · **TI Map**. **Always map entities!**
- **XDR Custom Detections:** Free + native auto-actions on XDR tables only; **MUST return `Timestamp`, `ReportId`, and ≥ 1 Entity ID**! (Preserve after `summarize` using `arg_max(Timestamp, *)`!)
- **Anomalies & MITRE:** Anomalies write to **`Anomalies`** table (tune in **Flighting** before **Production**!). Check **Active vs Simulated** MITRE coverage!

### 4. Incident Response & SOAR Golden Rules
- **Classifications:** **TP** (malicious) · **BP** (authorized test/red team/admin) · **FP** (rule bug → tune!).
- **Endpoint IR:** Preserve evidence (`Collect investigation package`) → **Full Isolation** (blocks all except Defender) vs **Selective** (keeps **Outlook, Teams, Skype**) → **Live Response** (`processes`, `connections`, `scheduledtasks`, `persistence`, `getfile`, `remediate`) → **Stop & Quarantine** → Clean Full AV Scan → Release!
- **Email IR:** Threat Explorer (**MDO Plan 2**) → **Soft-delete** (Recoverable Items, legal-hold safe) vs **Hard-delete** (`Purges`) → **ZAP** (~48h retroactive) → Submit FN + TABL block → **ALWAYS check `UrlClickEvents`!**
- **Identity IR (Token Theft):** Password reset alone fails! **`Confirm compromised` → `Revoke sign-in sessions` → Reset password → Remove rogue MFA methods + rogue OAuth apps + malicious inbox rules!** (**Golden Ticket** → reset **`krbtgt` TWICE**!)
- **Sentinel SOAR:** Free ordered **Automation Rules** (`1, 2, 10…`) for simple actions; **Logic App Playbooks** for external APIs/ticketing/enrichment (use **Managed Identity + Key Vault**!).
  - **`Microsoft Sentinel Automation Contributor`** = lets Sentinel trigger Playbooks on RG.
  - **`Microsoft Sentinel Playbook Operator`** = lets analysts run Playbooks manually.
  - **Trigger MUST match:** `Incident` trigger for Incident rule; `Alert` trigger for Alert rule!

### 5. KQL & Threat Hunting Fast Reference
- **Time Columns:** **XDR = `Timestamp`** · **Sentinel = `TimeGenerated`**
- **Core Join Keys:** Email = **`NetworkMessageId`** · Device = **`DeviceId`** · Alert = **`AlertId`**
- **Key `SigninLogs` Codes:** `0` = success · `50126` = bad password · `50074` = MFA required · `50053` = locked out
- **Default Retention:** **XDR Advanced Hunting = 30 days** · **Sentinel Analytics = 90 days free** (up to 2 yrs interactive, 12 yrs Archive)
- **Sentinel Hunting:** Hypotheses → **`HuntingBookmark`** → promote to **new/existing incident** · **Livestream** = temporary real-time watch (NOT 24×7!) · **Workbooks** = visual KQL dashboards (`{TimeRange}` parameter).

```kql
let Lookback = 24h;
let FreshTI =
    ThreatIntelligenceIndicator
    | where TimeGenerated > ago(14d)
    | summarize arg_max(TimeGenerated, *) by IndicatorId
    | where Active == true and ExpirationDateTime > now() and ConfidenceScore >= 75
    | project NetworkIP, ThreatType;
FreshTI                                         // Small table on LEFT!
| join kind=inner (                             // Always specify kind= explicitly!
    CommonSecurityLog
    | where TimeGenerated > ago(Lookback)       // Time filter FIRST on both sides!
    | project TimeGenerated, SourceIP, DestinationIP, DeviceAction
) on $left.NetworkIP == $right.DestinationIP
| summarize Hits = count(), Sources = make_set(SourceIP, 10) by NetworkIP, ThreatType
| top 20 by Hits desc
```

### 6. Key Ports Cheat Sheet
| Port / Protocol | Use in SC-200 |
| :---: | --- |
| **TCP `443` (HTTPS)** | AMA/MDE cloud upload, TAXII 2.x, Sentinel REST API |
| **UDP / TCP `514`** | Syslog / CEF forwarding to Linux AMA forwarder |
| **TCP `6514`** | Encrypted Syslog / CEF over TLS |
| **TCP `3389` / `22`** | RDP / SSH (protect with Defender for Cloud **JIT VM Access**!) |

---

## Exam Day Playbook
- [ ] **Night before:** Lightly skim this cheat sheet — **no late-night cramming!** Get 7–8 hours of sleep.
- [ ] **Check-in (30 min early):** Government-issued ID, clean desk, close extra apps, stable internet (online proctored).
- [ ] **During the exam:** Read constraint words (`FIRST`, `LEAST`, `LOWEST COST`), eliminate the 10 classic distractors, use Microsoft Learn *only* for quick fact lookups, watch case-study section locks!
- [ ] **Final Gate:** Verify **80%+** readiness score logged in [weekly-scores.md](../weekly-scores.md) and pushed to GitHub.
