# Day 8 Lab — Workspace Architecture, Table Tiers & Wrong-Tier Cost Calculation

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 8 Notes](../day-08-sentinel-workspace.md) · [← Day 7 Lab (Ch 1)](../../ch01-defender-xdr-setup/labs/day-07-lab-ch01-capstone.md) · [Next Lab: Day 9 →](./day-09-lab-connectors-ama.md)

## Objective
Choose the right **Sentinel Log Analytics tier** for 6 telemetry types, assign **Sentinel RBAC roles**, and calculate the impact of dumping verbose firewall logs into the wrong tier.

---

## Task 1 — Assign Log Table Tiers

| Table / Log Source | Volume / Day | Needs Real-Time Analytics Rule? | Chosen Tier (`Analytics` / `Basic` / `Auxiliary`) | Interactive Retention | Archive Retention |
| --- | :---: | :---: | :---: | :---: | :---: |
| `SigninLogs` (Entra ID) | 8 GB | Yes | | | |
| `SecurityAlert` / `SecurityIncident` | 1 GB | Yes | | | |
| `SecurityEvent` (Win DCs) | 12 GB | Yes (4624/4625/4688) | | | |
| Verbose Firewall Allow Logs (`CommonSecurityLog`) | 180 GB | No (compliance only) | | | |
| Raw Proxy / DNS Debug Logs | 250 GB | No (spot hunts only) | | | |
| `AuditLogs` (Entra ID admin changes) | 2 GB | Yes | | | |

---

## Task 2 — Assign Sentinel RBAC Roles

| Team Member | Minimum Built-In Role | Extra Role Needed? |
| --- | --- | --- |
| External Auditor (read incidents only) | | |
| Tier 1 SOC Analyst (triage & close) | | |
| Tier 2 Analyst who runs Logic App playbooks | | |
| Detection Engineer (build KQL rules & DCRs) | | |

---

## Task 3 — Intentionally Break It! (Wrong Tier Cost & Capability Trap)

**Illustrative Math Challenge** *(using hypothetical unit pricing for comparison: Analytics = `$4.30 / GB`, Basic = `$0.65 / GB`)*:
1. A junior engineer puts **180 GB/day** of verbose Firewall Allow logs into **Analytics** instead of **Basic**:
   - Monthly (30 days) cost in **Analytics** = `180 × 30 × $4.30 = $______`
   - Monthly (30 days) cost in **Basic** = `180 × 30 × $0.65 = $______`
   - **Monthly waste** = `$______`
2. **Reverse break:** Now suppose they put `SigninLogs` into **Basic** tier to save money. What **immediately breaks** in Sentinel?

```text
Your math + Reverse break answer:


```

## Self-Check Rubric
- [ ] Kept detection-critical tables in **Analytics** and verbose raw logs in **Basic / Auxiliary**.
- [ ] Assigned **Playbook Operator** separately when a Responder needs to run Logic Apps.
- [ ] Correctly calculated the 30-day savings and explained why `SigninLogs` in Basic breaks Scheduled/NRT analytics rules.
