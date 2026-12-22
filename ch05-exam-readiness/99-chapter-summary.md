# Chapter 5 Summary — 1-Page SC-200 Cheat Sheet & Exam Day Playbook

> **Navigation:** [🏠 README](../README.md) · [← Day 30](./day-30-final-review.md) · [📊 Weekly Scores](../weekly-scores.md)

## 1-Page Master Cheat Sheet

### 1. Exam Domains
- **Manage a security operations environment:** `40–45%` (Ch 1–2)
- **Respond to security incidents:** `35–40%` (Ch 3)
- **Perform threat hunting:** `20–25%` (Ch 4)
- **Pass:** `700 / 1000` (Aim `80%+` before booking!)

### 2. Core Microsoft SOC Tools
- **Defender XDR:** Native cross-M365 correlation + automatic attack disruption + Custom Detections (**30-day** Advanced Hunting).
- **Sentinel:** Cloud SIEM + SOAR + 3rd-party logs + long retention + Logic Apps Playbooks.
- **Defender for Cloud:** CSPM + CWPP (enable matching plan per resource: Servers, Containers, Storage, SQL, Key Vault, ARM!).
- **Microsoft Purview:** Sensitivity labels, DLP, Insider Risk, Unified Audit Log.
- **Entra ID Protection / MDI / MDCA:** Cloud identity risk / On-prem AD (Kerberoasting, DCSync, PtH) / SaaS Shadow IT & Session Proxy.

### 3. Configuration Golden Rules
- **Device Groups:** First-match-wins top-to-bottom rank (put `DCs` / `Execs` / `Prod-Servers` ABOVE `Test` / `All`).
- **ASR Rules:** **Audit (`2`)** → inspect `DeviceEvents` → **per-rule exclusions** → **Warn (`6`) / Block (`1`)**.
- **AIR:** **Full** auto-remediates (`History` tab to undo); **Semi** waits in `Pending actions`.
- **MDO:** Safe Links (time-of-click), Safe Attachments (**Dynamic Delivery**), Anti-Phishing (impersonation), **Strict preset** beats custom.
- **Sentinel Tiers:** **Analytics** (alerts/joins) vs **Basic/Auxiliary** (low-cost verbose raw logs).
- **Connectors:** Always **AMA + DCR (XPath)** (never legacy MMA!); Syslog/CEF = UDP/TCP **514** (TLS 6514); TAXII 2.x for TI.
- **Analytics Rules:** `Lookback >= Frequency + latency buffer`; **NRT** = 1 min (no joins); **Custom Detection** requires `Timestamp`, `ReportId`, entity ID.
- **Sentinel SOAR:** Automation Rule (ordered, simple actions) → Logic App Playbook (`Microsoft Sentinel Automation Contributor`, match Incident vs Alert trigger!).

### 4. Incident Response Golden Rules
- **TP** (malicious) vs **BP** (authorized test/red team) vs **FP** (rule bug — tune it!).
- **Isolation:** **Full** (blocks all except Defender) vs **Selective** (keeps Outlook, Teams, Skype).
- **Email IR:** Threat Explorer + **Soft-delete** (Recoverable Items) + check **`UrlClickEvents`**.
- **Identity IR:** Password reset alone does **NOT** kill stolen tokens → **Confirm Compromised + Revoke Sessions** + remove rogue MFA, OAuth apps & inbox rules.

### 5. KQL Fast Reference
```kql
// Sentinel tables: TimeGenerated | Defender XDR tables: Timestamp
Table
| where TimeGenerated > ago(24h)            // Time filter FIRST!
| where Col has "token"                     // has > contains (speed); =~ case-insensitive
| extend NewCol = parse_json(JsonCol)       // Parse JSON string
| mv-expand Item = NewCol.items             // Flatten JSON array
| join kind=leftanti SmallTable on Key      // Always specify kind=; small table LEFT!
| summarize Hits = count(), arg_max(TimeGenerated, *) by User
| sort by Hits desc
| take 10
```

---

## Exam Day Playbook
- [ ] **Night before:** Light skim of this 1-page sheet only — get 7–8 hours of sleep!
- [ ] **Check-in (30 min early):** Government ID, clean desk, stable internet (if online proctored).
- [ ] **Pacing:** Read the **question stem first**, flag tricky multi-part cases, keep moving — never burn 10 minutes on 1 question!
- [ ] **Microsoft Learn Open-Book (if available in exam UI):** Use it sparingly to verify *one* exact table column or rule limit, not to learn topics from scratch!
- [ ] **Final Gate:** Verify score logged in [weekly-scores.md](../weekly-scores.md) and pushed to GitHub.
