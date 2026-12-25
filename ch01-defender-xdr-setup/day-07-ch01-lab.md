# Day 7 — Chapter 1 Capstone & Check

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 6](./day-06-mdo-mdca-policies.md) · [🧪 Today's Lab](./labs/day-07-lab-ch01-capstone.md) · [Next: Day 8 (Ch 2) →](../ch02-sentinel-and-detections/day-08-sentinel-workspace.md) · [📘 Ch 1 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 1 — Foundations & Microsoft Defender XDR Setup (Capstone) |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch01-defender-xdr-setup/day-07-ch01-lab.md` |

---

## Step 1 — Capstone Architecture Integration (Days 1–6 Recap)

Today locks in **every Defender XDR configuration layer** as one complete blueprint before moving into Microsoft Sentinel (Chapter 2):

| Layer | Day | Question It Answers | Non-Negotiable Best Practice |
| --- | :---: | --- | --- |
| **1. Ecosystem** | 1 | Which Microsoft tool owns each signal? | XDR = M365 correlation + disruption; Sentinel = SIEM/3rd-party; Cloud = CSPM/CWPP; Purview = DLP/labels |
| **2. Governance & Tuning** | 2 | Who can act, who gets paged, what's suppressed? | Unified RBAC + PIM; High/Critical email to shared DL; **narrow** Resolve tuning rules |
| **3. Onboarding & Groups** | 3 | How do devices report & get grouped? | Intune/GPO/Arc (never local script at scale); **first-match-wins** ranking (`DC/Exec/Prod` on top!) |
| **4. ASR & Hardening** | 4 | How do we stop risky app behaviors pre-breach? | **Audit (`2`) → `DeviceEvents` → per-rule exclusion → Warn (`6`) / Block (`1`)** |
| **5. AIR & Action Center** | 5 | Should Defender auto-remediate or wait? | **Full** for laptops/test; **Semi** for DCs/prod servers; **History → Undo** for FPs |
| **6. MDO & MDCA** | 6 | How do we protect email & SaaS/shadow IT? | Safe Links (no click-through), Dynamic Delivery, Impersonation, **Strict > Standard > Custom**, MDCA CA App Control + MDE |

```mermaid
flowchart TB
    G["Governance: Unified RBAC + PIM + Alert Tuning + Email Alerts"] --> O["Coverage: MDE Onboarding + Device Discovery + Ranked Device Groups"]
    O --> P["Prevention: ASR (Audit→Block) + MDO (Safe Links/Attach/Impersonation) + MDCA (Session/Shadow IT)"]
    P --> R["Automation: AIR (Full vs Semi) + Action Center (Pending / History)"]
    R --> S["Handoff to Ch 2: Defender XDR → Microsoft Sentinel Connector"]
```

---

## Step 2 — White-Board From Memory (No Peeking!)

Draw the **full Defender XDR configuration stack** from top (RBAC/governance) to bottom (onboarding/telemetry/policies):

```text
Your memory whiteboard:


```

---

## Step 3 — Capstone Lab (Fix the Misconfigured Tenant)

Open the dedicated lab sheet: **[🧪 Day 7 Capstone Lab — Rescue the Broken Defender XDR Tenant →](./labs/day-07-lab-ch01-capstone.md)**

---

## Step 4 — Review & Score Check

| Weak Area Identified | Fix Applied | Ready for Ch 2? |
| --- | --- | :---: |
| | | [ ] |
| | | [ ] |

---

## Step 5 — End of Chapter 1 Checklist

- [ ] Finish **[ch01-defender-xdr-setup/99-chapter-summary.md](./99-chapter-summary.md)**
- [ ] Take the **10-question Chapter 1 Quiz** (inside `99-chapter-summary.md`)
- [ ] Log your **Week 1 score** in **[weekly-scores.md](../weekly-scores.md)**
- [ ] Commit & push Week 1 work to GitHub:

```powershell
git add .
git commit -m "ch01: complete chapter 1 capstone, summary, and week 1 quiz"
git push
```

- [ ] Advance to **[Chapter 2 / Day 8 — Sentinel Workspace →](../ch02-sentinel-and-detections/day-08-sentinel-workspace.md)**
