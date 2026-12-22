# Day 4 — Attack Surface Reduction (ASR) Rules & Security Policies

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 3](./day-03-mde-onboarding.md) · [🧪 Today's Lab](./labs/day-04-lab-asr-and-policies.md) · [Next: Day 5 →](./day-05-air-action-center.md) · [📘 Ch 1 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 1 — Foundations & Microsoft Defender XDR Setup |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch01-defender-xdr-setup/day-04-asr-and-policies.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

**Attack Surface Reduction (ASR) rules** target *risky app behaviors* commonly abused by malware and ransomware — **before** a payload runs! They live in Defender Antivirus and are deployed via **Intune**, **Group Policy**, **MECM**, or **PowerShell** (`Set-MpPreference`).

### ASR Rule Modes
| Mode | Value | What It Does | When to Use |
| --- | :---: | --- | --- |
| **Disabled** | `0` | Rule off | Only if incompatible |
| **Block** | `1` | Stops the behavior & alerts | Production after audit passes |
| **Audit** | `2` | Logs event **without blocking** | **Always test here first!** |
| **Warn** | `6` | Prompts user with bypass option | Gradual rollout for Office/user-facing apps |

### High-Value ASR Rules on SC-200
- Block executable content from email client and webmail
- Block all Office applications from creating child processes
- Block credential stealing from the Windows local security authority subsystem (`lsass.exe`)
- Block process creations originating from PSExec and WMI commands
- Use advanced protection against ransomware
- Block Office applications from injecting code into other processes

### Safe Rollout Lifecycle

```mermaid
flowchart LR
    A["1. Audit Mode\n(14-30 days)"] --> B["2. Review Events\nDeviceEvents table in KQL"]
    B --> C{"False positives\nfor devs/apps?"}
    C -->|"Yes"| D["Add targeted Per-Rule\nASR Exclusion"]
    D --> E["3. Warn Mode\n(Optional)"]
    C -->|"No"| E
    E --> F["4. Block Mode\n(Monitor Defender Portal)"]
```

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
- **Always roll out ASR in Audit mode first**, then inspect `DeviceEvents` (`ActionType startswith "Asr"`) in Advanced Hunting before flipping to **Block**.
- Use **per-rule ASR exclusions** (`AttackSurfaceReductionOnlyExclusions` or Intune per-rule exclusion) instead of broad antivirus exclusions or disabling the whole rule!
- Also know **Controlled Folder Access** (anti-ransomware folder lock) and **Network Protection** (blocks known bad domains/IPs across apps).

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
