# Day 1 Lab — Map a Ransomware Scenario & Break One Telemetry Link

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 1 Notes](../day-01-soc-ecosystem.md) · [Next Lab: Day 2 →](./day-02-lab-xdr-roles-tuning.md)

## Objective
Map a realistic multi-stage ransomware attack across all 5 core SC-200 tools, then intentionally **break one telemetry link** and document exactly what visibility and response capability goes blind.

## Prerequisites
- No paid Azure tenant required (architecture mapping + SOC triage exercise).
- Optional: Explore the unified portal layout (`security.microsoft.com`) if you have an M365 dev/trial tenant.

---

## Task 1 — Map the Ransomware Kill Chain Across All 5 Tools

Fill in the blank columns for each stage of the attack:

| Stage | Attacker Action | Primary Tool Detecting It | Telemetry / Table Example | Automated Action Possible? |
| --- | --- | --- | --- | --- |
| 1. Initial Access | Spoofed PDF invoice phishing email hits Finance | *Microsoft Defender for Office 365 (MDO)* | `EmailEvents`, `EmailUrlInfo` | |
| 2. Identity Abuse | Attacker replays stolen session cookie from foreign IP | *Entra ID Protection + MDI / MDCA* | `SigninLogs`, `IdentityLogonEvents` | |
| 3. Execution | Macro launches encoded PowerShell & drops `.exe` | *Defender for Endpoint (MDE)* | `DeviceProcessEvents`, `DeviceFileEvents` | |
| 4. Lateral Movement & Cloud | Attacker uses RDP/SSH to reach an Azure VM & tries disabling backups | *Defender for Cloud* | `SecurityAlert` | |
| 5. Data Staging / Exfil | 15 GB of *Confidential* HR spreadsheets copied to personal cloud | *Microsoft Purview + MDCA* | `CloudAppEvents`, DLP alerts | |
| 6. Correlation & Ticketing | SOC needs one unified view + firewall egress check | *Microsoft Sentinel* | `CommonSecurityLog`, `SecurityIncident` | |

---

## Task 2 — Intentionally Break It! (Blind-Spot Analysis)

Pick **one** link below to break (or do all three for bonus mastery):

- **Scenario A:** Disconnect the **Defender XDR → Sentinel connector**.
- **Scenario B:** Turn off **Defender for Endpoint** onboarding on the Finance server VLAN.
- **Scenario C:** Do not onboard **Purview DLP / sensitivity labels** signals.

Answer these 4 questions for your chosen break:
1. **Which link broke?**
2. **Which attack stage(s) go blind or lose correlation?**
3. **Can the SOC still contain the attack? Why or why not?**
4. **How would you detect that this link is broken before an attack happens?** *(Hint: ingestion latency / health / missing alerts.)*

```text
Your Break-It analysis:


```

---

## Task 3 — Your Lab Output / Evidence (Paste for Step 4 Review)

```text
Paste your completed Task 1 table + Task 2 answers here (or send them in chat):


```

## Self-Check Rubric
- [ ] Every stage maps to the **right** Microsoft product (no confusing Purview with Defender for Cloud).
- [ ] Named at least 1 realistic table/signal source per tool.
- [ ] Explained both the **visibility loss** and the **operational containment impact** of the broken link.
- [ ] Updated [Day 1 Notes](../day-01-soc-ecosystem.md) Step 4 & Step 5.
