# Day 20 Lab — Design Automation Rule + Playbook & Debug Broken Trigger/RBAC

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 20 Notes](../day-20-soar-playbooks.md) · [← Day 19 Lab](./day-19-lab-cloud-purview-ir.md) · [Next Lab: Day 21 →](./day-21-lab-ch03-capstone.md)

## Objective
Design an ordered set of **Sentinel Automation Rules** calling a **Logic App Playbook**, then debug **3 classic broken Playbook failures** tested heavily on SC-200.

---

## Task 1 — Design Your Automation Rules & Playbook Spec

| Rule Order | Rule Name | Trigger | Conditions | Action (`Automation` vs `Playbook`) |
| :---: | --- | --- | --- | --- |
| `1` | `Auto-Close-RedTeam-Test` | Incident Created | Tag/Title contains `[TEST-REDTEAM]` | *Change status = Closed (Benign Positive)* |
| `10` | `Enrich-and-Notify-High` | Incident Created | Severity = `High` | *Assign Tier 2 + Run Playbook `PB-Enrich-Teams-SNOW`* |
| `20` | `Add-Containment-Tasks` | Incident Created | Tactic = `CredentialAccess` | *Add incident tasks: Revoke tokens, Check MFA* |

**Playbook `PB-Enrich-Teams-SNOW` Steps:**
1. Trigger: **`Microsoft Sentinel incident`** *(NOT "alert"!)*
2. Get entities (`IP`, `Account`, `Host`).
3. Call Threat Intel API / VirusTotal via Managed Identity/Key Vault secret.
4. Post Adaptive Card to Teams SOC channel.
5. Create ServiceNow incident ticket & write ticket ID back as a **Sentinel Incident comment**.

---

## Task 2 — Intentionally Break It! (Debug 3 Playbook Failures)

| Broken Symptom | Root Cause (RBAC / Trigger / Order) | Exact Fix |
| --- | --- | --- |
| **1.** Playbook is grayed out / "Permission denied" when creating the Automation Rule | | |
| **2.** Playbook `PB-Block-IP` doesn't show up in the dropdown for an *"Incident Created"* Automation Rule | | |
| **3.** `Auto-Close-RedTeam-Test` ran AFTER `Enrich-and-Notify-High`, so Teams got paged for a red-team drill! | | |

---

## Task 3 — Bonus Least-Privilege Check
Which Azure role does a **Sentinel Responder** need to *manually* run a Playbook on an incident?
*(Answer: `Microsoft Sentinel Playbook Operator` on the Playbook RG!)*

```text
Your Task 2 answers:


```

## Self-Check Rubric
- [ ] Used **Automation Rules** for simple actions and **Logic App Playbooks** for external APIs.
- [ ] Named **`Microsoft Sentinel Automation Contributor`** for Sentinel's trigger permission.
- [ ] Caught the **Incident vs Alert trigger mismatch** and **Rule Order** bug.
