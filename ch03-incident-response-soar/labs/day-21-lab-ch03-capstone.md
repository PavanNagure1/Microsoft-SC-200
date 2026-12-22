# Day 21 Capstone Lab — Tabletop: Multi-Stage BEC + Ransomware Incident

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 21 Notes](../day-21-ch03-lab.md) · [← Day 20 Lab](./day-20-lab-soar-playbooks.md) · [Next Lab: Day 22 (Ch 4) →](../../ch04-kql-threat-hunting/labs/day-22-lab-kql-core.md)

## Scenario — "Midnight Multi-Stage Incident"
At 02:15 UTC, a **Unified Incident** fires with 4 linked alerts:
1. **MDO:** 35 employees received a spoofed payroll PDF email; 2 clicked (`hr-lead@`, `dev-01@`).
2. **Entra ID + MDCA:** `hr-lead@` signed in from an anonymous VPN IP, registered an unknown Authenticator app, and consented to an OAuth app.
3. **MDE:** `dev-01`'s laptop ran encoded PowerShell and dropped `locker.exe` (`Full` threat, active C2 outbound).
4. **Defender for Cloud + Purview:** Same compromised identity tried accessing Azure Key Vault & downloaded *Confidential* employee SSN files.

## Your Complete IR Runbook (Fill In Every Stage)

| Phase | Tool Used | Exact Action(s) Taken | Automation / Playbook Help |
| --- | --- | --- | --- |
| **1. Triage & Priority** | Defender XDR / Sentinel | | |
| **2. Email Containment** | MDO (Threat Explorer) | | |
| **3. Identity Containment** | Entra ID + MDCA | | |
| **4. Endpoint Containment** | MDE (Isolation + Live Response) | | |
| **5. Cloud & Data Impact** | Defender for Cloud + Purview | | |
| **6. Recovery & Closure** | Unified Incident + SOAR | *(Classification + Tasks + Post-Mortem)* | |

```text
Your brief executive summary (5 bullet points max):


```

## Completion Gate
- [ ] Contained **all 4 surfaces** with zero missed persistence (tokens, MFA, OAuth, scheduled tasks, inbox rules).
- [ ] Completed the **10-Question Quiz** in [99-chapter-summary.md](../99-chapter-summary.md) and logged Week 3 score in [weekly-scores.md](../../weekly-scores.md).
