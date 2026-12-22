# Day 15 — Unified Incident Lifecycle (Triage, Entities, Queue, Assignment, Classification)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 14 (Ch 2)](../ch02-sentinel-and-detections/day-14-ch02-lab.md) · [🧪 Today's Lab](./labs/day-15-lab-incident-lifecycle.md) · [Next: Day 16 →](./day-16-endpoint-ir.md) · [📘 Ch 3 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 3 — Incident Response & SOAR Automation |
| **Domain Weight** | Respond to security incidents (35–40%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch03-incident-response-soar/day-15-incident-lifecycle.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

An **Alert** is a single suspicious signal; an **Incident** is a correlated story grouping related alerts, entities, and evidence. In the **unified SOC experience** (Defender XDR + Sentinel), statuses and assignments sync **bidirectionally**!

### Incident Lifecycle States & Classifications
- **Statuses:** `New` → `Active` → `Resolved` (Sentinel) / `In Progress` → `Resolved` (Defender XDR)
- **Closing Classifications (SC-200 Favorite!):**
  - **True Positive (TP):** Confirmed malicious activity (sub-classifications: ransomware, phishing, multi-stage attack, etc.).
  - **Benign Positive (BP):** Alert fired correctly on *real* suspicious behavior, **but it was authorized** (e.g., red team / pen test / approved IT admin script!).
  - **False Positive (FP):** Alert fired incorrectly on normal activity — needs rule tuning!
  - **Undetermined:** Insufficient evidence to confirm.

### Incident Lifecycle Flow

```mermaid
flowchart LR
    A["Correlated Alerts\n(Email + Identity + Endpoint)"] --> B["New Incident\n(SLA Timer Starts)"]
    B --> C["Assign & Set Active\n(Check Entity Graph & Blast Radius)"]
    C --> D["Contain, Remediate\n& Document Comments"]
    D --> E{"Final Classification"}
    E -->|"Malicious"| TP["True Positive\n(Lessons Learned + IOC Block)"]
    E -->|"Authorized Test / Admin"| BP["Benign Positive\n(Tag Pen Test / Scope Exception)"]
    E -->|"Incorrect Detection"| FP["False Positive\n(Tune Analytics Rule!)"]
```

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
- **Benign Positive** ≠ **False Positive**! An authorized **penetration test** is **Benign Positive** (the detection worked accurately!).
- Always inspect the **Attack Story / Investigation Graph** + **Impacted Assets** (not just alert title!) to prioritize SLA order.
- Document triage steps in **Activity Log / Comments** so Shift Handover and audits stay clean.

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
