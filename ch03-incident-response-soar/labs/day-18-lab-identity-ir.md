# Day 18 Lab — Token Theft, Malicious OAuth App & VIP Lockout Trade-Off

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 18 Notes](../day-18-identity-ir.md) · [← Day 17 Lab](./day-17-lab-email-ir.md) · [Next Lab: Day 19 →](./day-19-lab-cloud-purview-ir.md)

## Objective
Investigate a **risky VIP user** with impossible travel + a rogue OAuth app, pick the **exact containment sequence**, and weigh **security vs executive lockout**.

---

## Task 1 — Evidence Snapshot
- **08:00 UTC:** `cfo@contoso.example` signs in from **London, UK** (corporate managed laptop).
- **08:14 UTC:** `cfo@contoso.example` signs in from **Tor exit node** (unmanaged browser, session cookie replay — **MFA skipped!**).
- **08:16 UTC:** Consents to third-party OAuth app **`DocuReader Pro`** with `Mail.ReadWrite` & `Files.ReadWrite.All`.
- **08:19 UTC:** Creates hidden Outlook rule forwarding `"wire transfer"` emails to external Gmail.

---

## Task 2 — Order Your Containment Checklist (1–6)

Put these actions in the **safest, most effective order**:
- `[ ]` Ban/disable **`DocuReader Pro`** OAuth app & revoke its permissions
- `[ ]` Confirm user compromised + **Revoke sign-in sessions**
- `[ ]` Check **Security Info (MFA methods)** & remove unknown Authenticator/phone
- `[ ]` Delete malicious Outlook inbox forwarding rule
- `[ ]` Require password reset (via IT/out-of-band verified phone call!)
- `[ ]` Hunt `AuditLogs` / `CloudAppEvents` for any emails sent or files downloaded

---

## Task 3 — Intentionally Break It! (VIP Lockout vs Active Breach)

The CFO is about to present to the Board in 15 minutes and says: *"Don't lock me out — just reset my password later tonight!"*
1. **Why is "just wait until tonight" unacceptable?** *(Mention token replay + OAuth app persistence!)*
2. **How do you balance containment AND board meeting uptime?** *(Think: revoke sessions + remove OAuth + block rogue rule + out-of-band call + re-auth from managed corporate laptop with fresh MFA!)*
3. **If someone *did* only reset the CFO's password, what 2 backdoors remain open?**

```text
Your answers:


```

## Self-Check Rubric
- [ ] Explicitly included **Revoke sessions** (password reset alone isn't enough!).
- [ ] Removed **both** the rogue OAuth app **and** the inbox forwarding rule.
- [ ] Checked **rogue MFA methods** and gave a realistic executive-handling plan.
