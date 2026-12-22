# Day 13 — Anomalies & MITRE ATT&CK Coverage Analysis

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 12](./day-12-custom-detections.md) · [🧪 Today's Lab](./labs/day-13-lab-mitre-anomalies.md) · [Next: Day 14 →](./day-14-ch02-lab.md) · [📘 Ch 2 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 2 — Microsoft Sentinel SIEM Setup & Detections |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch02-sentinel-and-detections/day-13-mitre-anomalies.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

**Anomalies** in Microsoft Sentinel are **low-fidelity behavioral signals** written to the **`Anomalies`** table — they do **NOT** directly create noisy alerts! Instead, analysts use them to:
- **Enrich** Scheduled Analytics Rules (correlate an anomaly with a real alert/event).
- **Hunt** for stealthy outliers (e.g., unusual Azure resource deletion, spike in failed sign-ins, rare process).
- **Feed Fusion** multi-stage attack detection!

You can run Anomaly rules in **Flighting mode** (test new thresholds side-by-side without replacing the Production rule!) before tuning parameters like **thresholds** and **exclusions**.

### MITRE ATT&CK Blade in Sentinel
Sentinel maps every Analytics Rule (and Hunting Query) to **MITRE ATT&CK Tactics & Techniques** so you can visually spot **coverage gaps**:
- **Simulated vs Active coverage** (active rules = what actually detects attacks today; simulated = templates available in Content Hub you haven't deployed yet!).

### Phishing-to-Ransomware MITRE Chain

```mermaid
flowchart LR
    T1["Initial Access\n(T1566 Phishing)"] --> T2["Execution\n(T1059 PowerShell)"]
    T2 --> T3["Persistence\n(T1053 Scheduled Task)"]
    T3 --> T4["Credential Access\n(T1003 LSASS Dump)"]
    T4 --> T5["Lateral Movement\n(T1021 RDP/SMB)"]
    T5 --> T6["Exfiltration & Impact\n(T1486 Encryption)"]
```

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
- **Anomaly rules write to the `Anomalies` table** — they are **signals**, NOT standalone incidents!
- Use **Flighting** mode to test tuned anomaly thresholds safely alongside the default Production rule.
- In Sentinel's **MITRE ATT&CK** view, prioritize **active coverage** across high-impact tactics (`Initial Access`, `Execution`, `Persistence`, `Credential Access`, `Lateral Movement`, `Exfiltration`, `Impact`).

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
