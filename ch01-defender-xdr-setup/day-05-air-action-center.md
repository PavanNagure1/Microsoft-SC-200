# Day 5 — Automated Investigation & Response (AIR) & Action Center

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 4](./day-04-asr-and-policies.md) · [🧪 Today's Lab](./labs/day-05-lab-air-action-center.md) · [Next: Day 6 →](./day-06-mdo-mdca-policies.md) · [📘 Ch 1 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 1 — Foundations & Microsoft Defender XDR Setup |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch01-defender-xdr-setup/day-05-air-action-center.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 5.1 What Automated Investigation & Response (AIR) Does
When a supported alert triggers (on an endpoint in **MDE** or a mailbox/email in **MDO**), **AIR** acts like a tireless virtual Tier-1 analyst 24×7:
1. **Triggers automatically** on supported alerts (and can also be launched **manually** from an incident/device if needed!).
2. **Collects evidence** automatically: files, running processes, Windows services, drivers, scheduled tasks, registry keys, persistence mechanisms, network connections, and email clusters.
3. **Expands scope:** Checks whether the *same* suspicious file/hash/email exists on **other devices or mailboxes** across the organization!
4. **Assigns a Verdict** per artifact and overall investigation:
   - **Malicious** (confirmed bad — queued for remediation)
   - **Suspicious** (needs closer look / depending on policy)
   - **No threats found** (auto-closes investigation cleanly)
   - **Remediated** (action executed successfully)
5. **Executes OR Holds Remediation** strictly based on the **Device Group's Automation Level**!

### 5.2 All 5 Automation Levels (SC-200 High-Yield Table!)
| Automation Level | Temp Folders (`%TEMP%`, Downloads cache) | Core / System / App Folders | Approval Required? | Recommended Asset Tier |
| --- | :---: | :---: | :---: | --- |
| **Full — remediate threats automatically** | Auto-remediate | Auto-remediate | **No** | Standard employee laptops, Test/Sandbox VMs |
| **Semi — require approval for any remediation** | **Hold** | **Hold** | **Yes (ALL actions)** | Domain Controllers, Critical Prod SQL/ERP Servers |
| **Semi — require approval for non-temp folders** | Auto-remediate | **Hold** | Partial | Sensitive engineering/finance workstations |
| **Semi — require approval for core folders** | Auto-remediate | Hold core OS/system only | Partial | Balanced corporate workstations |
| **No automated response** | Investigate only | Investigate only | Never auto-acts | Legacy/OT/sensitive medical servers |

> **Remember:** Even under **Semi-automated**, AIR **still runs the full investigation automatically** — it simply pauses **before executing remediation** and waits for a human analyst in **Action Center → Pending actions**!

### 5.3 Action Center — Pending Actions vs History
Navigate to **`security.microsoft.com` → Actions & submissions → Action center**:
- **`Pending actions` tab:** Remediation actions paused by **Semi-automated** groups (or manual queued tasks) waiting for an analyst to click **Approve** or **Reject**. You can **group/filter and bulk-approve** dozens of identical pending actions across devices in one click!
- **`History` tab:** Complete audit trail of **all** completed, auto-remediated (`Full`), approved, and rejected actions — including **who/what triggered it**, target device, artifact, and timestamp.
  - **Undo / Rollback:** For supported actions (such as a quarantined file removed by AIR!), click the action in **History** → **Undo** to restore the file!

### 5.4 AIR in Defender for Office 365 (Email) Too!
Don't forget — AIR isn't just endpoints! In **MDO (Plan 2)**, when a user reports a phishing email or an alert triggers:
- AIR builds an **email cluster**, inspects URLs/attachments, checks **who clicked**, detects malicious mailbox rules, and queues **pending email soft-deletes** into the **exact same unified Action Center**!

### 5.5 Action Center Decision Tree

```mermaid
flowchart TD
    A["Supported Alert Triggers AIR"] --> B["Collect Evidence\n(Files, Processes, Tasks, Mailboxes)"]
    B --> C{"Investigation Verdict"}
    C -->|"No threats found"| D["Close Investigation\n(Logged in Investigations tab)"]
    C -->|"Malicious / Suspicious"| E{"Device Group\nAutomation Level"}
    E -->|"Full"| F["Auto-Remediate Immediately\n(Logged in Action Center → History)"]
    E -->|"Semi (Any / Non-Temp / Core)"| G["Pause in Action Center\n→ Pending Actions Queue"]
    F --> H["If False Positive:\nClick Undo in History + Tune Rule / Allow Indicator"]
    G -->|"Analyst Approves"| I["Execute Remediation\n(Moves to History)"]
    G -->|"Analyst Rejects"| J["Block Action + Tune FP\n(Zero Downtime!)"]
```

### 5.6 Real-World SOC Example
At 03:00 UTC, an internal finance updater `BillSync.exe` (unsigned) drops into `C:\Program Files\Billing\` across 12 Accounting PCs and trips a suspicious heuristic alert.
- On **Accounting PCs (`Semi — require approval for non-temp folders`)**: AIR pauses deletion in **Pending actions**. The morning analyst recognizes `BillSync.exe`, clicks **Reject**, and adds its SHA-256 + signer rule so it never triggers again. **Zero downtime!**
- On a **misconfigured server (`Full`)**: AIR quarantines `BillSync.exe` automatically. The analyst opens **Action Center → History**, proves AIR (not an attacker!) removed it, clicks **Undo** to restore the binary, moves the server to a **Semi** group, and creates a narrow indicator/tuning exception.

### 5.7 Common Exam Traps
- **Trap 1:** Thinking **`Pending actions`** shows actions already executed by **Full** automation → **NO!** Completed/Full actions live in **`History`**!
- **Trap 2:** Confusing **`Semi — require approval for any remediation`** (holds even `%TEMP%`) with **`Semi — require approval for non-temp folders`** (cleans `%TEMP%`, holds `Program Files`/`Windows`).
- **Trap 3:** Thinking **AIR requires a Logic App playbook** → AIR is **built-in natively** to Defender XDR (no Logic Apps needed!).
- **Trap 4:** Restoring a false-positive file via **Undo** *without* fixing the underlying indicator/suppression → AIR will just quarantine it all over again on the next run!

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** Draw your own decision tree from **"alert triggers"** → **"auto-remediate immediately OR wait for human approval in Action Center?"**

```text
Your rough sketch:


```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 5 Lab — Full vs Semi AIR & False Positive Rollback →](./labs/day-05-lab-air-action-center.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Action Center** = **Pending actions** (waiting on approval) + **History** (done/rejected + **Undo** for supported actions).
- **Full** = fast zero-touch laptops/test VMs; **Semi (any)** = DCs/critical servers; **Semi (non-temp / core)** = balanced workstations.
- Always pair **Undo** on a false positive with **tuning / Allow indicator** so it doesn't loop.
- AIR works natively across **both Endpoints (MDE) and Email (MDO Plan 2)**.

### Verified Official Microsoft Learn Links
- [Microsoft Defender XDR Documentation](https://learn.microsoft.com/en-us/defender-xdr/)
- [Microsoft Defender for Endpoint Documentation](https://learn.microsoft.com/en-us/defender-endpoint/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch01-defender-xdr-setup/day-05-air-action-center.md ch01-defender-xdr-setup/labs/day-05-lab-air-action-center.md weekly-scores.md
git commit -m "day-05: complete AIR and Action Center notes and lab"
git push
```

- [ ] Move to **[Day 6 Notes →](./day-06-mdo-mdca-policies.md)**
