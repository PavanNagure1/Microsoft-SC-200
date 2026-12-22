# Day 17 Lab — Threat Explorer Cluster, ZAP & Containment Gap Analysis

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 17 Notes](../day-17-email-ir.md) · [← Day 16 Lab](./day-16-lab-endpoint-ir.md) · [Next Lab: Day 18 →](./day-18-lab-identity-ir.md)

## Objective
Trace a 50-mailbox phishing attack using **Threat Explorer + KQL**, choose **Soft-delete vs Hard-delete**, and spot the **containment gaps** analysts commonly miss.

---

## Task 1 — KQL Blast-Radius Check (Who Received + Who Clicked?)

```kql
let BadUrl = "login-cont0so-verify.example";
EmailUrlInfo
| where Timestamp > ago(24h)
| where Url has BadUrl
| join kind=inner (EmailEvents | where Timestamp > ago(24h)) on NetworkMessageId
| join kind=leftouter (UrlClickEvents | where Timestamp > ago(24h) | project NetworkMessageId, AccountUpn, ActionType, IsClickedThrough) on NetworkMessageId
| project Timestamp, RecipientEmailAddress, SenderFromAddress, Subject, Url, IsClickedThrough
```

*Question:* Why did we use `join kind=leftouter` for `UrlClickEvents` instead of `inner`?

---

## Task 2 — Remediation Decision Table

| Action | Do It? (`Yes/No`) | Reason |
| --- | :---: | --- |
| Soft-delete matching 50-email cluster | | |
| Hard-delete immediately before checking legal hold | | |
| Block sender IP/URL in Tenant Allow/Block Lists | | |
| Submit missed phishing email to Microsoft | | |
| Leave clicked users' active sessions alone | | |

---

## Task 3 — Intentionally Break It! (Spot 3 Containment Gaps)

A junior analyst sees 50 phishing emails, clicks **Soft-delete**, marks the incident **Resolved**, and goes to lunch.
**Identify the 3 containment gaps that leave the attacker INSIDE the company:**
1. *(Hint: What about users who **already clicked** and entered their password before Soft-delete?)*
2. *(Hint: What about **internal forwards** or **Teams messages** sharing the same link?)*
3. *(Hint: What about **malicious inbox rules** or **OAuth apps** created after login?)*

```text
Your 3 containment gaps + fixes:
1.
2.
3.
```

## Self-Check Rubric
- [ ] Used `leftouter` join to keep **non-clicked** recipients visible too.
- [ ] Chose **Soft-delete** + **Submit to Microsoft** + **Tenant Block**.
- [ ] Caught clicked-user token revocation, internal forwards/Teams, and inbox-rule checks.
