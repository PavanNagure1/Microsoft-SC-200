# Day 3 Lab — Onboarding Plan, Device Groups & Mis-Grouped Server Incident

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 3 Notes](../day-03-mde-onboarding.md) · [← Day 2 Lab](./day-02-lab-xdr-roles-tuning.md) · [Next Lab: Day 4 →](./day-04-lab-asr-and-policies.md)

## Objective
Design an enterprise MDE onboarding plan, enable the right Advanced Features, rank Device Groups safely, and simulate what happens when a **production server lands in the wrong device group**.

---

## Task 1 — Choose the Right Onboarding Method

| Device Fleet | Count | Environment | Best Onboarding Method | Why? |
| --- | :---: | --- | --- | --- |
| Corporate Windows 11 Laptops | 850 | Entra ID joined | | |
| Legacy On-Prem Win 10 PCs | 200 | AD Domain + SCCM | | |
| Azure & On-Prem Windows Servers | 60 | Arc-enabled + Defender for Cloud | | |
| Linux Web Servers (Ubuntu) | 40 | AWS / On-Prem | | |
| Non-Persistent Citrix VDI | 150 | Pool reset on logoff | | |
| SOC Analyst Test VM | 2 | Standalone lab | | |

---

## Task 2 — Rank Your Device Groups & Automation Levels

Fill in **Rank Order (1 = top)**, **Matching Rule**, **Automation Level**, and **RBAC Owner**:

| Rank | Group Name | Matching Rule (Tag / OS / Name / Domain) | Automation Level (Full / Semi) | RBAC Role Allowed |
| :---: | --- | --- | --- | --- |
| | `Domain-Controllers` | | | |
| | `Exec-Laptops` | | | |
| | `Prod-Servers` | | | |
| | `Test-VMs` | | | |
| | `Standard-Workstations` | | | |

Check the Advanced Features you should enable for a typical enterprise tenant:
- [ ] Live Response (unsigned scripts: Enabled / Disabled? Why?)
- [ ] Automated Investigation
- [ ] EDR in Block Mode
- [ ] Tamper Protection
- [ ] Custom Network Indicators
- [ ] Allow or Block File

---

## Task 3 — Intentionally Break It! (Mis-Grouped Server)

**Scenario:** A server named `TEST-PAYROLL-DB01` is actually hosting **live production payroll** because nobody renamed it after UAT. Your `Test-VMs` rule is:
- `Name starts with TEST-` (Rank **1**)
- `Automation = Full (Auto-remediate immediately)`
- `RBAC = SOC Interns can run Live Response`

One night, a payroll backup script triggers a suspicious-behavior alert.

1. **Which group does `TEST-PAYROLL-DB01` match, and why didn't it match `Prod-Servers`?**
2. **What happens to payroll processing because of `Full` automation?**
3. **What RBAC violation happened?**
4. **Fix it in two ways:** (a) rule ranking fix, and (b) device tagging / naming hygiene fix.

```text
Your diagnosis & fix:


```

## Self-Check Rubric
- [ ] Matched each fleet to its official MDE onboarding tool.
- [ ] Ranked high-sensitivity groups (`Domain-Controllers`, `Prod-Servers`, `Exec-Laptops`) **above** broad/test groups.
- [ ] Explained the **first-match-wins** bug and gave both a ranking fix and a tagging fix.
