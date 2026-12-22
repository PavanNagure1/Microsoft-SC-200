# Day 24 Lab — Map & Query Core SC-200 Tables

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 24 Notes](../day-24-sc200-schemas.md) · [← Day 23 Lab](./day-23-lab-kql-joins-parsing.md) · [Next Lab: Day 25 →](./day-25-lab-xdr-hunting.md)

## Objective
Write one clean KQL query for each of the **6 core SC-200 tables** and catch **schema/column-name mismatches** between Defender XDR and Sentinel.

---

## Task 1 — Fill In the Missing Table Name

1. **`____________`**: `| where ActionType == "UsbDriveMounted"`
2. **`____________`**: `| where InitiatingProcessFileName =~ "winword.exe" and FileName =~ "powershell.exe"`
3. **`____________`**: `| where ResultType == "50074"` *(Strong auth/MFA required)*
4. **`____________`**: `| where ActionType == "LogonFailed"` *(On-prem AD logons)*
5. **`____________`**: `| where DeviceVendor == "Palo Alto Networks"`
6. **`____________`**: `| where AlertSeverity == "High"` *(Sentinel alerts)*

---

## Task 2 — Break-It! (Wrong Time Column & Wrong Table)

Fix all 3 queries below:
```kql
// Bug 1:
DeviceProcessEvents | where TimeGenerated > ago(1d) | take 5

// Bug 2:
SigninLogs | where Timestamp > ago(1d) | take 5

// Bug 3 (Trying to find clicked URLs in EmailAttachmentInfo):
EmailAttachmentInfo | where IsClickedThrough == true
```

```text
Your 3 fixes:
1.
2.
3.
```

## Self-Check Rubric
- [ ] Zero mix-ups between **`Timestamp`** (XDR) and **`TimeGenerated`** (Sentinel).
- [ ] Correctly identified `DeviceEvents`, `DeviceProcessEvents`, `SigninLogs`, `IdentityLogonEvents`, `CommonSecurityLog`, `SecurityAlert`, and `UrlClickEvents`.
