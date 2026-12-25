# Day 4 — Attack Surface Reduction (ASR) Rules & Security Policies

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 3](./day-03-mde-onboarding.md) · [🧪 Today's Lab](./labs/day-04-lab-asr-and-policies.md) · [Next: Day 5 →](./day-05-air-action-center.md) · [📘 Ch 1 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 1 — Foundations & Microsoft Defender XDR Setup |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch01-defender-xdr-setup/day-04-asr-and-policies.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 4.1 What Are Attack Surface Reduction (ASR) Rules?
Traditional antivirus hunts *known bad files*. **Attack Surface Reduction (ASR)** blocks **risky software behaviors** that attackers and malware routinely abuse — even **fileless** or **zero-day** attacks using legitimate built-in apps like Office, PowerShell, WMI, and Adobe Reader!

- **Requirement:** ASR rules require **Microsoft Defender Antivirus as the primary AV** (active mode, real-time protection ON, cloud-delivered protection recommended for full efficacy).
- **Deployment Tools:** **Microsoft Intune** (Endpoint Security → Attack surface reduction), **Group Policy (GPO)**, **MECM / SCCM**, or **PowerShell** (`Set-MpPreference`).

### 4.2 The 4 ASR Rule Modes (Memorize Numbers for PowerShell!)
| Mode | Int Value | Behavior | Alert/Event Logged? | When to Use |
| --- | :---: | --- | :---: | --- |
| **Disabled** | `0` | Rule turned off | ❌ | Only for verified incompatible legacy systems |
| **Block** | `1` | **Stops the action** immediately | ✅ (`*Blocked`) | Production after Audit shows zero surprises |
| **Audit** | `2` | **Allows action** but logs what *would* have been blocked | ✅ (`*Audited`) | **ALWAYS start here (14–30 days)!** |
| **Warn** | `6` | Prompts user with **"Allow/Bypass"** dialog | ✅ (`*Warned`) | Transition step for user-facing apps (e.g., Office) |

*(Tip: `Not Configured` = `0` default/unset. Never confuse `Audit` (`2`) with `Warn` (`6`)!)*

### 4.3 Top SC-200 ASR Rules to Recognize
| ASR Rule | Attack It Stops | False-Positive Risk |
| --- | --- | :---: |
| **Block executable content from email client & webmail** | `.exe`/`.js`/`.vbs` launched from Outlook/webmail | Low |
| **Block all Office applications from creating child processes** | Word/Excel macros spawning `cmd.exe` or `powershell.exe` | Medium (ERP macros!) |
| **Block Office apps from injecting code into other processes** | Process hollowing / memory injection from Office | Low |
| **Block credential stealing from `lsass.exe`** | Mimikatz / credential dumping tools reading LSASS | Low–Medium (some older AV/agents) |
| **Block process creations from PSExec & WMI commands** | Lateral movement via PSExec/WMI | **High** (SCCM/IT admins!) |
| **Block untrusted & unsigned processes running from USB** | Malicious autorun/portable binaries on thumb drives | Medium (IT field techs!) |
| **Block execution of potentially obfuscated scripts** | Base64/obfuscated PowerShell, JS, VBS | Medium (dev build scripts!) |
| **Use advanced protection against ransomware** | Cloud-backed behavioral anti-ransomware heuristic | Low |
| **Block Adobe Reader from creating child processes** | Exploited PDF launching shell | Low |
| **Block abuse of exploited vulnerable signed drivers** | BYOVD (Bring Your Own Vulnerable Driver) killing EDR | Low |

### 4.4 Companion Endpoint Security Policies (Often Tested Alongside ASR!)
- **Controlled Folder Access (CFA):** Locks protected folders (`Documents`, `Desktop`, custom folders) so **only trusted/allow-listed apps** can write/encrypt files — strong anti-ransomware layer!
- **Network Protection:** Uses Defender SmartScreen/TI to block outbound connections to **malicious/phishing IPs and domains across ALL apps** (not just Edge!). Required for **Custom Network Indicators** and **MDCA Unsanctioned App blocking**.
- **Exploit Protection:** Memory-level mitigations (DEP, ASLR, CFG) configurable via XML/Intune.
- **Custom Data Collection / Indicators:** Manage allowed/blocked file hashes, certificates, IPs, domains, and URLs via **Settings → Endpoints → Indicators**.

### 4.5 Per-Rule Exclusions vs Dangerous Broad Exclusions
When an app breaks in Audit or Block mode:
- ❌ **WRONG:** Turn off the ASR rule globally for the whole company.
- ❌ **WRONG:** Add `C:\` or `powershell.exe` as a **global Defender Antivirus exclusion** (disables *all* AV scanning!).
- ✅ **RIGHT:** Use a **Per-Rule ASR Exclusion** (only excludes that exact file path/binary for *that specific ASR rule GUID* — other AV scans and all other ASR rules keep protecting it!).
- ✅ **EVEN BETTER:** Scope policies by **Entra ID / Intune group** (e.g., strict policy for Finance/General users; adjusted rule/exclusion for `Dev-Workstations` or `SCCM-Targets`).

### 4.6 Safe Rollout Lifecycle Diagram

```mermaid
flowchart LR
    A["1. Deploy in Audit Mode (2)\n(14-30 days baseline)"] --> B["2. Query DeviceEvents\n(ActionType startswith 'Asr')"]
    B --> C{"Legitimate business\napp or dev tool hit?"}
    C -->|"Yes"| D["Add Per-Rule ASR Exclusion\n(Exact binary path / signed tool)"]
    D --> E["3. Optional Warn Mode (6)\n(User-facing Office rules)"]
    C -->|"No"| E
    E --> F["4. Promote to Block Mode (1)\n& Monitor Attack Surface Report"]
```

### 4.7 Quick KQL Audit Query
```kql
DeviceEvents
| where Timestamp > ago(14d)
| where ActionType startswith "Asr"
| summarize Hits = count(), Devices = dcount(DeviceName)
    by ActionType, InitiatingProcessFileName, FileName, FolderPath
| sort by Hits desc
```
*(In the Defender Portal, also check **Reports → Attack surface reduction rules** for a visual chart of audited/blocked detections and exclusions!)*

### 4.8 Common Exam Traps
- **Trap 1:** Deploying `"Block PSExec and WMI"` straight to **Block** without checking if IT admins use SCCM/MECM or remote WMI tools!
- **Trap 2:** Confusing **Warn (`6`)** (lets user click bypass once/for 24h) with **Audit (`2`)** (silent logging only — no popup!).
- **Trap 3:** Using a **global AV exclusion** instead of a **per-rule ASR exclusion**!
- **Trap 4:** Expecting ASR rules to enforce when **Defender AV is in passive mode** behind a 3rd-party AV!

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** Predict **3 risky behaviors** ASR should block on corporate laptops **without breaking developers' workflows** (e.g., VS Code, Git, local builds).

```text
Your 3 behaviors & why devs stay productive:
1.
2.
3.
```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 4 Lab — ASR Policy, Break a Dev App & Fix Exclusion →](./labs/day-04-lab-asr-and-policies.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Always roll out ASR in Audit (`2`) first** → review **`DeviceEvents`** (`ActionType startswith "Asr"`) → apply **per-rule exclusions** → **Warn (`6`) / Block (`1`)**.
- ASR requires **Microsoft Defender Antivirus active (primary)** mode.
- Know **Controlled Folder Access** (anti-ransomware folder lock) and **Network Protection** (system-wide bad-domain/IP blocker + MDCA unsanctioned app enforcement).

### Verified Official Microsoft Learn Links
- [Microsoft Defender for Endpoint Documentation](https://learn.microsoft.com/en-us/defender-endpoint/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch01-defender-xdr-setup/day-04-asr-and-policies.md ch01-defender-xdr-setup/labs/day-04-lab-asr-and-policies.md weekly-scores.md
git commit -m "day-04: complete ASR rules policy and break-it lab"
git push
```

- [ ] Move to **[Day 5 Notes →](./day-05-air-action-center.md)**
