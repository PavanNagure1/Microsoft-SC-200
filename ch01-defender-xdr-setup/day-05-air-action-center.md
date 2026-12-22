# Day 5 — Automated Investigation & Response (AIR) & Action Center

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 4](./day-04-asr-and-policies.md) · [🧪 Today's Lab](./labs/day-05-lab-air-action-center.md) · [Next: Day 6 →](./day-06-mdo-mdca-policies.md) · [📘 Ch 1 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 1 — Foundations & Microsoft Defender XDR Setup |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch01-defender-xdr-setup/day-05-air-action-center.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

**Automated Investigation & Response (AIR)** mimics a Tier-1 analyst automatically whenever a supported alert fires:
- Collects evidence (files, processes, services, drivers, scheduled tasks, registry, emails).
- Determines verdict: **Malicious**, **Suspicious**, or **No threats found**.
- Depending on the **Device Group's Automation Level**, either **remediates immediately** or places actions in the **Action Center (Pending actions)** for human approval!

### Automation Levels (Memorize for SC-200!)
| Level | What AIR Does When Threats Are Found | Typical Use |
| --- | --- | --- |
| **Full — remediate threats automatically** | Executes remediation *without* waiting for approval | Standard laptops, lab/test VMs |
| **Semi — require approval for any remediation** | Holds **all** remediation in Action Center | Prod servers, Domain Controllers |
| **Semi — require approval for non-temp folders remediation** | Auto-cleans temp folders; holds system/app folders | Sensitive workstations |
| **Semi — require approval for core folders remediation** | Auto-cleans most; holds core OS/system folders | Balanced workstations |
| **No automated response** | Investigates only — never auto-remediates | High-risk OT / legacy systems |

### Action Center Decision Tree

```mermaid
flowchart TD
    A["Alert Triggers AIR"] --> B["Evidence Collected & Analyzed"]
    B --> C{"Verdict"}
    C -->|"No threats found"| D["Close Investigation\n(No Action)"]
    C -->|"Malicious / Suspicious"| E{"Device Group\nAutomation Level"}
    E -->|"Full"| F["Auto-Remediate\n(Logged in History Tab)"]
    E -->|"Semi"| G["Pending Actions Queue\n(Analyst Approve / Reject)"]
    F --> H["Rollback / Undo Possible\nfor Supported Actions"]
    G -->|"Approve"| I["Execute Remediation"]
    G -->|"Reject"| J["Close Action & Tune FP"]
```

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
- **Action Center** has two core views: **Pending actions** (waiting on approval) and **History** (completed/rejected actions + undo/rollback).
- You can **group/approve multiple pending actions** across devices in bulk — and **reject** a false positive before it causes downtime!
- AIR also works across **email (MDO)** (soft-deleting malicious emails from mailboxes).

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
