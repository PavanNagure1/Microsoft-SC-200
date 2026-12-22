# Chapter 1 Summary — Foundations & Microsoft Defender XDR Setup

> **Navigation:** [🏠 README](../README.md) · [← Day 7](./day-07-ch01-lab.md) · [Next: Chapter 2 / Day 8 →](../ch02-sentinel-and-detections/day-08-sentinel-workspace.md) · [📊 Weekly Scores](../weekly-scores.md)

## Quick-Review Cheat Sheet (Days 1–7)

| Day | Core Topic | Must-Know Exam Rule |
| :---: | --- | --- |
| 1 | SC-200 Ecosystem | Defender XDR = deep Microsoft 365 correlation + disruption; Sentinel = SIEM/SOAR + 3rd-party logs; Defender for Cloud = CNAPP; Purview = DLP/data risk. |
| 2 | RBAC, Notifications & Tuning | Least privilege via Unified RBAC; email only High/Critical; narrow suppression rules (hash + path + device group). |
| 3 | MDE Onboarding & Device Groups | Intune (Win 10/11), GPO/SCCM (AD legacy), Defender for Cloud/Arc (Servers); Device Groups are **first-match-wins** by rank! |
| 4 | ASR Rules | Always start in **Audit** (`2`) → inspect `DeviceEvents` → add **per-rule exclusions** → move to **Warn/Block**. |
| 5 | AIR & Action Center | **Full** auto-remediates (workstations); **Semi** holds in **Pending actions** (servers/DCs). Check **History** tab to undo FPs. |
| 6 | MDO & MDCA | Anti-Phishing (impersonation), Safe Links (time-of-click), Safe Attachments (Dynamic Delivery), MDCA Session Policy (via Entra CA App Control). |

---

## Chapter 1 Quiz (10 SC-200 Style Questions)

Answer all 10 **before** expanding the answer key!

1. **You need to ingest Palo Alto firewall Syslog traffic alongside Microsoft 365 alerts for 2-year compliance retention and run Logic Apps playbooks. Which tool leads this?**
   A) Defender for Endpoint  B) Microsoft Purview  C) Microsoft Sentinel  D) Defender for Identity

2. **An alert suppression rule is configured to hide all alerts with title `"Suspicious PowerShell command line"` globally. What is the primary risk?**
   A) Higher Sentinel cost  B) Real malicious PowerShell attacks are silently hidden  C) Device offboarding  D) Live Response disabled

3. **A device matches both Rank 1 (`Exec-Laptops`, Semi-auto) and Rank 2 (`All-Workstations`, Full-auto). Which automation level applies?**
   A) Full-auto (most aggressive wins)  B) Semi-auto (Rank 1 wins)  C) Both run sequentially  D) Neither

4. **Your organization uses a third-party primary antivirus on Windows servers but wants Defender for Endpoint to still remediate post-breach threats. Which feature enables this?**
   A) Tamper Protection  B) EDR in Block Mode  C) Safe Attachments  D) Device Discovery

5. **Before switching an ASR rule from disabled to Block across 2,000 developer laptops, what should you deploy first?**
   A) Disabled mode with exclusions  B) Audit mode and review `DeviceEvents`  C) Full AIR mode  D) Global `C:\` exclusion

6. **An IT admin's unsigned script was mistakenly quarantined by AIR on a laptop in a Full-automation device group. Where do you inspect and undo the action?**
   A) Action Center → Pending actions  B) Action Center → History  C) Alert Tuning → Suppressions  D) Content Hub

7. **Which Safe Attachments mode delivers the email body right away while scanning the attachment in the background?**
   A) Monitor  B) Block  C) Replace  D) Dynamic Delivery

8. **Which feature protects users when a legitimate-looking URL is weaponized *after* the email was delivered to the inbox?**
   A) SPF/DKIM  B) Safe Links (time-of-click)  C) Safe Attachments  D) Anti-spam inbound policy

9. **You want to block downloading *Confidential*-labeled files from SharePoint Online in real time on unmanaged personal laptops. Which integration is required with MDCA?**
   A) Defender for Identity sensor  B) Entra ID Conditional Access App Control (Session Policy)  C) Syslog AMA agent  D) MDE Local Onboarding script

10. **You must scope RBAC so Tier 1 analysts can triage alerts for `Branch-A` devices only, without touching `Domain-Controllers`. What controls this in Defender XDR?**
    A) Watchlists  B) Device Groups paired with Unified RBAC  C) Threat Intelligence Indicators  D) Safe Links policies

<details>
<summary>✅ Reveal Answer Key & Explanations</summary>

1. **C** — Microsoft Sentinel handles third-party logs, long-term SIEM retention, and Logic Apps SOAR.
2. **B** — Overly broad suppression rules hide legitimate *and* malicious activity; always scope narrowly.
3. **B** — Device Groups are **first-match-wins** top-to-bottom; Rank 1 applies.
4. **B** — **EDR in Block Mode** allows remediation even when Defender AV is passive behind a 3rd-party AV.
5. **B** — Roll out ASR in **Audit** mode first, analyze `DeviceEvents` (`ActionType startswith "Asr"`), then add per-rule exclusions.
6. **B** — Completed/auto-remediated actions sit in **Action Center → History**, where supported actions can be undone.
7. **D** — **Dynamic Delivery** delivers the message body immediately with a placeholder while scanning the attachment.
8. **B** — **Safe Links** checks rewritten URLs at **time of click**.
9. **B** — Real-time **Session Policies** in MDCA require **Entra ID Conditional Access App Control** to proxy traffic.
10. **B** — **Device Groups + Unified RBAC** enforce least-privilege scoping per fleet.

</details>

---

## Week 1 Completion Checklist
- [ ] Score logged in [weekly-scores.md](../weekly-scores.md): `___ / 10`
- [ ] Weakest topic noted for Chapter 5 review
- [ ] Pushed to GitHub (`git commit -m "ch01: complete chapter 1 summary and week 1 quiz"`)
