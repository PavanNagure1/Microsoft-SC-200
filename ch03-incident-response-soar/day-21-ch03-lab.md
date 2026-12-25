# Day 21 — Chapter 3 Capstone & Check

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 20](./day-20-soar-playbooks.md) · [🧪 Today's Lab](./labs/day-21-lab-ch03-capstone.md) · [Next: Day 22 (Ch 4) →](../ch04-kql-threat-hunting/day-22-kql-core.md) · [📘 Ch 3 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 3 — Incident Response & SOAR Automation (Capstone) |
| **Domain Weight** | Respond to security incidents (35–40%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch03-incident-response-soar/day-21-ch03-lab.md` |

---

## Step 1 — Capstone End-to-End IR & SOAR Matrix (Days 15–20 Recap)

Before heading into KQL & Threat Hunting (Chapter 4), lock in **the exact containment button at every attack stage**:

| Surface | Day | Investigation Tool | Containment Button(s) | Classic Persistence Trap to Check! |
| --- | :---: | --- | --- | --- |
| **Queue / Governance** | 15 | Unified Incident Queue, Graph, Activity Log | Assign, SLA triage, classify **TP / BP / FP** | Confusing **BP** (authorized test) with **FP** (rule bug) |
| **Endpoint** | 16 | MDE Device Timeline + Live Response | Collect IR pkg → **Full vs Selective Isolation**, Quarantine file | Scheduled tasks, Run keys, services before releasing isolation |
| **Email & Collab** | 17 | Threat Explorer (Plan 2) + `UrlClickEvents` | **Soft-delete** cluster + Submit + TABL block + Attack Disruption | Users who **already clicked**, internal forwards, Teams links |
| **Identity & SaaS** | 18 | Entra ID Protection + MDI + MDCA | **Confirm compromised + Revoke sessions** + Reset pwd + Ban OAuth | **Active tokens**, rogue MFA methods, inbox forwarding rules |
| **Cloud & Data** | 19 | Defender for Cloud + Purview DLP/Audit | Isolate pod/VM, rotate Key Vault secrets, block service acct | Disabled **CWPP plans** + missing Purview sensitivity impact |
| **SOAR Automation** | 20 | Sentinel Automation Rules + Logic Apps | Ordered tags/tasks + Teams/SNOW/enrichment Playbooks | Missing **`Automation Contributor`**, Alert vs Incident trigger |

```mermaid
flowchart LR
    E["Email\n(Soft-Delete +\nUrlClickEvents)"] --> I["Identity\n(Confirm Compromised +\nRevoke Tokens + OAuth)"]
    I --> EP["Endpoint\n(IR Pkg + Isolate +\nLive Response)"]
    EP --> CD["Cloud & Data\n(Defender for Cloud +\nPurview Impact)"]
    CD --> S["SOAR Closure\n(Playbook Ticket + TP/BP/FP +\nPost-Mortem)"]
```

---

## Step 2 — Map a Full Kill Chain Across All 4 Surfaces

Draw the attack path AND your containment button at each stage: **`Email → Identity → Endpoint → Cloud/Data`**:

```text
Your kill-chain & containment map:


```

---

## Step 3 — Capstone Lab (BEC + Ransomware Tabletop)

Open the dedicated lab sheet: **[🧪 Day 21 Capstone Lab — Contain Multi-Stage BEC + Ransomware →](./labs/day-21-lab-ch03-capstone.md)**

---

## Step 4 — Review & Score Check

| Weak Area Identified | Fix Applied | Ready for Ch 4? |
| --- | --- | :---: |
| | | [ ] |

---

## Step 5 — End of Chapter 3 Checklist

- [ ] Finish **[ch03-incident-response-soar/99-chapter-summary.md](./99-chapter-summary.md)**
- [ ] Take the **10-question Chapter 3 Quiz**
- [ ] Log your **Week 3 score** in **[weekly-scores.md](../weekly-scores.md)**
- [ ] Commit & push Week 3 work to GitHub:

```powershell
git add .
git commit -m "ch03: complete chapter 3 capstone, summary, and week 3 quiz"
git push
```

- [ ] Advance to **[Chapter 4 / Day 22 — KQL Core Fundamentals →](../ch04-kql-threat-hunting/day-22-kql-core.md)**
