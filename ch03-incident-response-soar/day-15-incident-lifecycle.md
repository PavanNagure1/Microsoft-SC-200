# Day 15 — Unified Incident Lifecycle (Triage, Entities, Queue, Assignment, Classification)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 14 (Ch 2)](../ch02-sentinel-and-detections/day-14-ch02-lab.md) · [🧪 Today's Lab](./labs/day-15-lab-incident-lifecycle.md) · [Next: Day 16 →](./day-16-endpoint-ir.md) · [📘 Ch 3 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 3 — Incident Response & SOAR Automation |
| **Domain Weight** | Respond to security incidents (35–40%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch03-incident-response-soar/day-15-incident-lifecycle.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 15.1 Alert vs Incident (Why Correlation Saves the SOC)
- An **Alert** is a *single* suspicious detection (e.g., *"Suspicious PowerShell execution"* or *"Impossible travel activity"*).
- An **Incident** is a **correlated container** grouping related alerts, **entities** (users, hosts, IPs, mailboxes, files, cloud apps, URLs), **evidence**, **automated investigations**, and **investigation tasks** into one coherent **Attack Story**!
- With **Unified SOC Operations** (Defender XDR + Sentinel integrated in `security.microsoft.com`), **status, severity, owner assignment, comments, tags, and closing classifications sync bidirectionally** — analysts never close the same incident twice in two portals!

### 15.2 Incident Queue Triage & SLA Prioritization
Never work the queue strictly *"oldest first"* or *"alphabetically"*. Always prioritize by combining **3 factors**:
1. **Alert Severity:** `High` > `Medium` > `Low` > `Informational`
2. **Asset / User Criticality (Blast Radius):** Domain Controller, Production SQL/ERP, CEO/CFO/Global Admin (`VIPUsers` Watchlist!) > Single test VM!
3. **Attack Stage & Active Status:** Active **Lateral Movement / Credential Access / Exfiltration / Impact** > Already-blocked `Initial Access` spam!

**Typical Enterprise SOC SLAs (Example Targets):**
- **High / Critical:** Acknowledge in `≤ 15 min` · Contain in `≤ 1 hr`
- **Medium:** Acknowledge in `≤ 1 hr` · Triage in `≤ 4 hrs`
- **Low:** Acknowledge in `≤ 24 hrs` (or batch-review)

### 15.3 Incident States & Closing Classifications (SC-200 High-Yield!)
- **Lifecycle Statuses:** `New` → `Active` (`In progress` in Defender XDR) → `Resolved` (`Closed` in Sentinel)
- **Closing Classifications — Know the Exact Difference!**

| Classification | Meaning | Real Example | Follow-Up Action |
| --- | --- | --- | --- |
| **True Positive (TP)** | **Confirmed malicious** security incident | Real phishing → stolen token → ransomware drop | Contain, eradicate, recover, block IoCs, post-mortem! |
| **Benign Positive (BP)** | Detection **worked correctly** on real suspicious behavior, **but it was authorized/expected** | Approved **Red Team / Pen Test**, authorized IT admin running `PsExec` | Tag ticket/change ID, verify scope, no panic! |
| **False Positive (FP)** | Detection fired **erroneously** on completely normal activity | Bad KQL regex matching a benign backup service log | **Tune / refine rule** or add narrow exclusion so it stops repeating! |
| **Undetermined** | Not enough evidence to confirm or rule out | Offlined/wiped device with missing logs before telemetry upload | Document gap & improve onboarding/retention |

> **Sub-Classifications in Sentinel / Defender XDR:** `True Positive - Suspicious activity`, `True Positive - Compromised account`, `Benign Positive - Security testing`, `False Positive - Incorrect alert logic`, `False Positive - Inaccurate data`.

### 15.4 Using the Entities & Attack Story / Investigation Graph
Inside every incident, inspect these tabs in order:
1. **Attack Story / Alerts Tab:** Shows the chronological kill chain + which MITRE tactics fired.
2. **Graph / Investigation Tab:** Visually pivots from one compromised **User** → connected **Devices** → **IPs** → **Files** → **Mailboxes** → **Related Incidents**.
3. **Evidence & Response Tab:** Shows verdicts (`Malicious`, `Suspicious`, `Remediated`, `No threats found`) across files, processes, emails, and OAuth apps.
4. **Tasks Tab:** Step-by-step analyst runbook checkboxes (can be pre-populated automatically by **Automation Rules**!).
5. **Activity Log & Comments:** Immutable audit record of who changed status, added tags, or ran actions — vital for **shift handoffs** and **compliance audits**!

### 15.5 Incident Lifecycle Flow Diagram

```mermaid
flowchart LR
    A["Correlated Alerts\n(Email + Identity + Endpoint + Cloud)"] --> B["New Incident\n(SLA Timer Starts)"]
    B --> C["Assign Owner & Set Active\n(Inspect Entities, Blast Radius & Tasks)"]
    C --> D["Contain, Eradicate & Document\n(Activity Log + Comments)"]
    D --> E{"Final Classification"}
    E -->|"Confirmed Malicious"| TP["True Positive (TP)\n(Block IoCs + Post-Mortem)"]
    E -->|"Authorized Test / Admin"| BP["Benign Positive (BP)\n(Attach Change Ticket ID)"]
    E -->|"Erroneous Rule Logic"| FP["False Positive (FP)\n(Tune Rule / Narrow Filter!)"]
    E -->|"Insufficient Logs"| UN["Undetermined\n(Fix Logging Gap!)"]
```

### 15.6 Common Exam Traps
- **Trap 1:** Closing an **authorized penetration test / red-team drill** as **`False Positive`** → **NO!** The rule caught real attacker-like behavior accurately, so it is **`Benign Positive`**!
- **Trap 2:** Closing a **Medium** incident involving a **CFO / Domain Controller** *after* a **High** alert on a **blocked spam email** — always weigh **blast radius + asset criticality**!
- **Trap 3:** Closing an incident as `True Positive` **without** documenting root cause/remediation comments or checking **linked/related entities**!
- **Trap 4:** Expecting Sentinel & Defender XDR incidents to stay synced **without** enabling the **Defender XDR connector / Unified Portal integration**!

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** Sketch the **incident flow** from alert correlation → triage → containment → closing classification (**TP vs BP vs FP**).

```text
Your rough sketch:


```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 15 Lab — Triage Queue, SLA Priority & Misclassification →](./labs/day-15-lab-incident-lifecycle.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Benign Positive ≠ False Positive** (authorized pen test = **BP**; broken rule logic = **FP**).
- Prioritize incidents by **Severity × Asset Criticality × Active Attack Stage**, not FIFO!
- Always inspect **Attack Story**, **Entity Graph**, and **Evidence** tabs — and record actions in **Activity Log / Comments**.
- Note bidirectional sync between Sentinel & Defender XDR under Unified SOC Operations.

### Verified Official Microsoft Learn Links
- [Microsoft Defender XDR Documentation](https://learn.microsoft.com/en-us/defender-xdr/)
- [Microsoft Sentinel Documentation](https://learn.microsoft.com/en-us/azure/sentinel/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch03-incident-response-soar/day-15-incident-lifecycle.md ch03-incident-response-soar/labs/day-15-lab-incident-lifecycle.md weekly-scores.md
git commit -m "day-15: complete unified incident lifecycle notes and lab"
git push
```

- [ ] Move to **[Day 16 Notes →](./day-16-endpoint-ir.md)**
