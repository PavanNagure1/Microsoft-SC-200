# Day 6 Lab — MDO & MDCA Policy Config + Spoofing Break-It Test

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 6 Notes](../day-06-mdo-mdca-policies.md) · [← Day 5 Lab](./day-05-lab-air-action-center.md) · [Next Lab: Day 7 →](./day-07-lab-ch01-capstone.md)

## Objective
Design production-ready **MDO (Anti-Phishing, Safe Links, Safe Attachments)** and **MDCA (Session + Anomaly)** policies, then break the email policy with a **CEO spoofing test**.

---

## Task 1 — Configure Your MDO Policies (High-Risk Exec/Finance Group)

| Policy | Key Setting to Enable | Action Taken |
| --- | --- | --- |
| **Anti-Phishing** | Protected users (CEO/CFO), protected domains, Mailbox intelligence, Spoof intelligence | Move to Junk / Quarantine? |
| **Safe Links** | Apply to Email + Teams + Office apps, Track user clicks, *Do NOT allow click-through* | Block malicious URLs at click |
| **Safe Attachments** | Mode = **Dynamic Delivery** vs **Block** — which do you pick for Finance? | Quarantine / Replace |

---

## Task 2 — Configure MDCA Shadow IT & Session Policy

1. **Shadow IT Rule:** Finance users are uploading spreadsheets to `FreePDFConvert-Sketchy.io`.
   - How do you discover it? (Log source!)
   - How do you block it for **remote laptops** not behind the corporate firewall? *(Hint: MDE integration!)*
2. **Session Policy:** Block downloading files labeled **Confidential** from SharePoint Online when accessed on an **unmanaged personal laptop**:
   ```yaml
   policy_type: "Session policy"
   requires_entra_ca: true   # Yes/No?
   app: "Microsoft SharePoint Online"
   device_filter: "Unmanaged / Not compliant"
   file_filter: "Sensitivity Label = Confidential"
   action: ""                # Block download / Protect / Monitor?
   ```

---

## Task 3 — Intentionally Break It! (Spoofing Test)

**Scenario:** An attacker registers `cont0so.com` (zero instead of `o`) and sends a fake wire-transfer email posing as the CEO (`ceo@cont0so.com`) to Accounts Payable.
- **Why did SPF/DKIM/DMARC PASS?**
- **Which MDO feature should have caught it — and what misconfiguration let it slip through?**
- **Bonus:** Why did adding `contoso.com` to Tenant Allow/Block Lists *incorrectly* as an "Allow" create a huge spoofing hole?

```text
Your answers:


```

## Self-Check Rubric
- [ ] Enabled **impersonation protection** + **do not allow click-through** on Safe Links.
- [ ] Explained why **Dynamic Delivery** beats blind Block for user experience (or justified Block for strict compliance).
- [ ] Connected **MDCA Session Policy** to **Entra ID Conditional Access App Control**.
- [ ] Explained lookalike domain (`cont0so.com`) vs exact domain spoofing (`contoso.com`).
