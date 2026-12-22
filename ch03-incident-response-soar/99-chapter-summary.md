# Chapter 3 Summary — Incident Response & SOAR Automation

> **Navigation:** [🏠 README](../README.md) · [← Day 21](./day-21-ch03-lab.md) · [Next: Chapter 4 / Day 22 →](../ch04-kql-threat-hunting/day-22-kql-core.md) · [📊 Weekly Scores](../weekly-scores.md)

## Quick-Review Cheat Sheet (Days 15–21)

| Day | Core Topic | Must-Know Exam Rule |
| :---: | --- | --- |
| 15 | Incident Lifecycle | **True Positive** (malicious), **Benign Positive** (authorized test/admin), **False Positive** (rule bug). Prioritize by blast radius & asset criticality! |
| 16 | Endpoint IR (MDE) | **Full** vs **Selective** isolation (Selective keeps Outlook/Teams/Skype); collect investigation package before wipe; Live Response for deep triage. |
| 17 | Email IR (MDO) | Threat Explorer cluster + **Soft-delete** (Recoverable Items) vs **Hard-delete** (Purges); check **who clicked** (`UrlClickEvents`)! |
| 18 | Identity IR | Password reset alone does **NOT** kill active tokens → **Confirm Compromised + Revoke Sessions** + remove rogue MFA, OAuth app & inbox rules! |
| 19 | Cloud & Purview | **Defender for Cloud** needs matching CWPP plan enabled; **Purview** shows sensitive-data/DLP/PCI impact. |
| 20 | Sentinel SOAR | **Automation Rules** (ordered, fast built-in actions) call **Logic App Playbooks**; grant **`Microsoft Sentinel Automation Contributor`**; match Incident vs Alert trigger! |

---

## Chapter 3 Quiz (10 SC-200 Style Questions)

1. **An authorized red-team exercise triggered a High-severity Kerberoasting alert accurately. How should you classify the closed incident?**
   A) False Positive  B) Benign Positive  C) True Positive  D) Undetermined

2. **You need to isolate a compromised laptop immediately while still letting the user chat with IT on Microsoft Teams and Outlook. Which MDE action fits?**
   A) Full Isolation  B) Selective Isolation  C) Restrict App Execution  D) Offboard Device

3. **Which Live Response command pulls a suspicious executable off a remote endpoint for offline malware analysis?**
   A) `processes`  B) `connections`  C) `getfile`  D) `library`

4. **A phishing email was delivered to 40 mailboxes and you want it hidden from users while keeping it recoverable for legal hold / eDiscovery. Which action should you pick?**
   A) Hard-delete  B) Soft-delete  C) Move to Inbox  D) Ignore

5. **You deleted a phishing email across all mailboxes using Threat Explorer. Why must you STILL query `UrlClickEvents`?**
   A) To count disk usage  B) To identify users who clicked before deletion and revoke their credentials/sessions  C) To update AMA  D) To train Safe Attachments

6. **An attacker stole a valid session cookie and logged in as your CFO. Which action MUST you take alongside resetting the CFO's password?**
   A) Only update Watchlist  B) Revoke sign-in sessions (and check MFA/OAuth/inbox rules)  C) Run a Quick AV scan only  D) Switch ASR to Audit

7. **Which Microsoft product provides on-premises Active Directory detections like Pass-the-Hash, Golden Ticket, and DCSync?**
   A) Defender for Office 365  B) Defender for Identity  C) Microsoft Purview  D) Azure Policy

8. **Your AKS cluster shows suspicious containers, yet an Azure Blob Storage dump triggered zero alerts. What is the most likely reason?**
   A) Defender for Storage plan is not enabled  B) Safe Links is off  C) Device Group rank is wrong  D) Live Response disabled

9. **You want a Sentinel Automation Rule to trigger an Azure Logic App Playbook in another resource group, but you get a permissions error. Which role does Sentinel need on that resource group?**
   A) Security Reader  B) Microsoft Sentinel Automation Contributor  C) Billing Reader  D) Owner on tenant

10. **Why won't a newly created Logic App appear in the dropdown when configuring an `"Incident Created"` Sentinel Automation Rule?**
    A) It uses the **Alert** trigger instead of the **Incident** trigger  B) It doesn't use YAML  C) It's in Analytics tier  D) It lacks an XPath filter

<details>
<summary>✅ Reveal Answer Key & Explanations</summary>

1. **B** — **Benign Positive**: the alert correctly detected real suspicious behavior, which turned out to be authorized (e.g., red team).
2. **B** — **Selective Isolation** blocks general network access while keeping **Outlook, Teams, and Skype for Business** open.
3. **C** — **`getfile`** retrieves a file from the remote device in Live Response.
4. **B** — **Soft-delete** moves messages to **Recoverable Items** (still recoverable for legal/audit needs).
5. **B** — Deleting mail doesn't undo credential capture; `UrlClickEvents` reveals victims needing token revocation and password resets.
6. **B** — Resetting a password alone leaves existing **session/refresh tokens** active; always **revoke sessions** and check MFA/OAuth/inbox rules!
7. **B** — **Microsoft Defender for Identity (MDI)** monitors on-prem Domain Controllers / ADFS for Kerberoasting, Pass-the-Hash, Golden Ticket, and DCSync.
8. **A** — Each Azure resource type requires its corresponding **Defender for Cloud CWPP plan** enabled (e.g., Defender for Storage).
9. **B** — Sentinel requires **`Microsoft Sentinel Automation Contributor`** on the Playbook's resource group to execute it.
10. **A** — Trigger types must match: an **Incident-created** Automation Rule can only invoke a Logic App with the **Microsoft Sentinel incident** trigger.

</details>

---

## Week 3 Completion Checklist
- [ ] Score logged in [weekly-scores.md](../weekly-scores.md): `___ / 10`
- [ ] Weakest topic noted for Chapter 5 review
- [ ] Pushed to GitHub (`git commit -m "ch03: complete chapter 3 summary and week 3 quiz"`)
