# Day 13 — Anomalies & MITRE ATT&CK Coverage Analysis

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 12](./day-12-custom-detections.md) · [🧪 Today's Lab](./labs/day-13-lab-mitre-anomalies.md) · [Next: Day 14 →](./day-14-ch02-lab.md) · [📘 Ch 2 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 2 — Microsoft Sentinel SIEM Setup & Detections |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch02-sentinel-and-detections/day-13-mitre-anomalies.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 13.1 What Are Sentinel Anomalies? (Signals, NOT Alerts!)
**Anomaly rules** in Microsoft Sentinel apply built-in **Machine Learning (ML)** to baseline normal behavior (e.g., normal daily login count, normal PowerShell volume, normal Azure deletions, normal outbound bytes) and flag statistical outliers.

- **Key Difference From Analytics Rules:** Anomaly rules **do NOT create incidents directly!** Instead, they write lightweight behavioral rows into the **`Anomalies`** table (including a `Score`, `AnomalyReasons`, `Tactics`, `Entities`, and `AnomalyDetails`).
- **3 Ways SOC Teams Use the `Anomalies` Table:**
  1. **Threat Hunting:** Spot subtle outliers that never tripped a static threshold rule!
  2. **Scheduled Rule Enrichment:** Join `Anomalies` with `SigninLogs`, `SecurityEvent`, or `SecurityAlert` to raise confidence & priority!
  3. **Fusion Multi-Stage Detection:** **Fusion automatically consumes `Anomalies`** to connect weak signals across kill-chain stages into High-severity incidents!

### 13.2 Tuning Anomaly Rules Safely — Production vs Flighting Mode!
Every customizable Anomaly rule can run in two modes:
| Mode | Purpose | Affects Live Production Table / Fusion? |
| --- | --- | :---: |
| **Production** | Live baseline rule feeding `Anomalies` (`RuleStatus == "Production"`) & Fusion | ✅ Yes |
| **Flighting** | **Test/sandbox clone** running side-by-side so you can experiment with new **thresholds** and **exclusions** without breaking Production! (`RuleStatus == "Flighting"`) | ❌ No (compare results safely first!) |

- **How to Tune:**
  1. Duplicate the default Anomaly rule in **Flighting** mode.
  2. Adjust **Threshold** (e.g., standard deviations / minimum baseline multiplier) or **Parameters** (e.g., exclude an approved CI/CD service principal or scanner IP).
  3. Compare `Production` vs `Flighting` row counts in KQL for 7–14 days.
  4. Once validated (high signal, low noise), promote **Flighting → Production**!

### 13.3 MITRE ATT&CK Matrix & Coverage Analysis in Sentinel
**MITRE ATT&CK** is the industry-standard catalog of adversary **Tactics** (the *WHY* — e.g., `Initial Access`, `Lateral Movement`) and **Techniques / Sub-techniques** (the *HOW* — e.g., `T1059.001 PowerShell`).

Open **Microsoft Sentinel → Threat management → MITRE ATT&CK**:
- **Active Coverage (Darker cell shading):** Techniques currently covered by **enabled** Analytics Rules, Near-Real-Time rules, and Hunting Queries you tagged!
- **Simulated Coverage (Toggle):** Shows **available templates** in Content Hub / Sentinel *that you have NOT enabled yet* — lets detection engineers immediately plan their next sprint to close gaps!
- **Layer Export:** Export directly to **MITRE ATT&CK Navigator JSON** for executive briefings and purple-team testing!

### 13.4 The 14 MITRE ATT&CK Enterprise Tactics (Quick Memorizer)
| Phase | Tactics | Typical SC-200 Signal |
| --- | --- | --- |
| **Pre-Attack** | Reconnaissance, Resource Development | External scans, lookalike domain registration |
| **Entry & Run** | **Initial Access** (`T1566` Phishing), **Execution** (`T1059` PowerShell/Cmd) | `EmailEvents`, `DeviceProcessEvents`, `SecurityEvent` (4688) |
| **Stay & Hide** | **Persistence** (`T1053` Task / Run key), **Privilege Escalation**, **Defense Evasion** (`T1070` Clear log `1102`) | `DeviceRegistryEvents`, `AuditLogs`, `SecurityEvent` (1102) |
| **Spread** | **Credential Access** (`T1003` LSASS, `T1110` Brute Force, Kerberoasting), **Discovery**, **Lateral Movement** (`T1021` RDP/SMB) | `SigninLogs`, `IdentityLogonEvents`, `IdentityQueryEvents`, `DeviceNetworkEvents` |
| **Mission** | **Collection**, **Command & Control**, **Exfiltration**, **Impact** (`T1486` Ransomware) | `CloudAppEvents`, `CommonSecurityLog`, Purview DLP, Defender for Cloud |

### 13.5 Phishing-to-Ransomware MITRE Chain Diagram

```mermaid
flowchart LR
    T1["Initial Access\n(T1566 Phishing)"] --> T2["Execution\n(T1059 PowerShell)"]
    T2 --> T3["Persistence\n(T1053 Scheduled Task)"]
    T3 --> T4["Credential Access\n(T1003 LSASS Dump)"]
    T4 --> T5["Lateral Movement\n(T1021 RDP/SMB)"]
    T5 --> T6["Exfiltration & Impact\n(T1486 Encryption)"]
```

### 13.6 Common Exam Traps
- **Trap 1:** Assuming **Anomaly rules directly open Sentinel Incidents** — they write to **`Anomalies` table** only!
- **Trap 2:** Tuning an Anomaly rule straight in **Production** instead of duplicating/testing in **Flighting** mode!
- **Trap 3:** Confusing **Simulated coverage** (templates you *could* turn on) with **Active coverage** (rules *actually enabled* right now!).
- **Trap 4:** Cranking anomaly thresholds so high that `Anomalies` drops to **0 rows** — starves **Fusion** and **Threat Hunting** of weak-signal context!

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** From memory, map each step of a **phishing-to-ransomware attack** to its **MITRE ATT&CK Tactic** (`Initial Access`, `Execution`, `Credential Access`, `Lateral Movement`, `Impact`, etc.).

```text
1. User opens malicious .docm attachment         → Tactic:
2. Macro launches encoded PowerShell             → Tactic:
3. Attacker dumps passwords from lsass.exe       → Tactic:
4. Attacker copies tools to DC over SMB/ADMIN$   → Tactic:
5. Attacker deletes shadow copies & encrypts     → Tactic:
```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 13 Lab — MITRE Gap Audit & Anomaly Rule Tuning →](./labs/day-13-lab-mitre-anomalies.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Anomalies** = low-fidelity ML signals stored in the **`Anomalies`** table (enrich rules, hunt, feed **Fusion**).
- Always test tuned Anomaly parameters in **Flighting** mode before switching **Production**.
- In **MITRE ATT&CK blade**, check **Active vs Simulated** coverage to close real blind spots (don't stack 5 brute-force rules while leaving Persistence, Lateral Movement, and Exfiltration at zero!).

### Verified Official Microsoft Learn Links
- [Microsoft Sentinel Documentation](https://learn.microsoft.com/en-us/azure/sentinel/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch02-sentinel-and-detections/day-13-mitre-anomalies.md ch02-sentinel-and-detections/labs/day-13-lab-mitre-anomalies.md weekly-scores.md
git commit -m "day-13: complete Sentinel Anomalies and MITRE ATT&CK lab"
git push
```

- [ ] Move to **[Day 14 Capstone →](./day-14-ch02-lab.md)**
