# Day 2 Lab — RBAC Matrix, Notification Rule & Over-Suppression Break-It

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 2 Notes](../day-02-xdr-roles-tuning.md) · [← Day 1 Lab](./day-01-lab-soc-ecosystem.md) · [Next Lab: Day 3 →](./day-03-lab-mde-onboarding.md)

## Objective
Design a least-privilege **Defender XDR RBAC role matrix**, draft an **alert notification rule** and a **narrow alert suppression rule**, then deliberately **over-suppress** and discover the hidden attack.

---

## Task 1 — Build the Least-Privilege RBAC Matrix

Fill in **Yes / No / Scoped** for each persona:

| Permission | SOC Intern (Read-Only) | Tier 1 Analyst | Tier 2 / IR Lead | Security Admin |
| --- | :---: | :---: | :---: | :---: |
| View incidents & alerts | | | | |
| Triage / assign / classify alerts | | | | |
| Isolate endpoint / Live Response | | | | |
| Create/edit alert suppression rules | | | | |
| Manage tenant RBAC & connectors | | | | |

---

## Task 2 — Draft a Notification Rule & Suppression Rule

### A. Email Notification Rule (Complete the Config)
```yaml
rule_name: "SOC-High-Critical-Prod-Alerts"
severities: [ ]          # Which severities should trigger email?
device_groups: [ ]       # Which groups?
recipients: [ ]          # Shared mailbox / on-call DL (not individual!)
include_org_name: true
```

### B. Alert Tuning / Suppression Rule (Narrow vs Broad)
Scenario: IT runs `C:\Tools\PatchCheck.ps1` via PowerShell every Sunday on `Servers-Patch` devices, triggering `Suspicious PowerShell command line`.
Draft the **safest** suppression condition set:
```yaml
rule_name: "Suppress-IT-PatchCheck-Servers"
action: "Resolve"        # Resolve vs Hide? Why?
scope:
  alert_title: "Suspicious PowerShell command line"
  device_group: ""       # Fill in
  file_path: ""          # Fill in
  sha256_or_signer: ""   # Fill in
  expiry_review_date: "" # Good hygiene!
```

---

## Task 3 — Intentionally Break It! (Over-Suppression Test)

Imagine a lazy admin edits Task 2B to:
```yaml
alert_title: "Suspicious PowerShell command line"
scope: "ALL devices, ANY process path, NO hash/signer check"
action: "Hide alert"
```
Answer:
1. **What real attack now passes completely unseen?** Give a concrete example.
2. **Why is `Hide alert` worse than `Resolve alert` during an audit?**
3. **What KQL / periodic review practice catches dangerous suppression rules?**

```text
Your answers:


```

## Self-Check Rubric
- [ ] No Tier 1 analyst has global RBAC/connector management rights.
- [ ] Low/Informational alerts do **not** spam the on-call email mailbox.
- [ ] Suppression rule checks **device group + path + signer/hash**, never just alert title.
- [ ] Clearly explained the blind spot caused by over-suppression.
