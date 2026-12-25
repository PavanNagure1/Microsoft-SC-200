# Day 2 — Defender XDR Roles, Notifications & Alert Tuning/Suppression

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 1](./day-01-soc-ecosystem.md) · [🧪 Today's Lab](./labs/day-02-lab-xdr-roles-tuning.md) · [Next: Day 3 →](./day-03-mde-onboarding.md) · [📘 Ch 1 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 1 — Foundations & Microsoft Defender XDR Setup |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch01-defender-xdr-setup/day-02-xdr-roles-tuning.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 2.1 Why Access Control & Alert Hygiene Matter
Poorly configured Defender XDR tenants fail in two predictable ways:
1. **Over-privileged analysts:** Giving every Tier 1 analyst *Security Administrator* lets a single compromised account or fat-finger mistake delete policies, disable AIR, or hide real alerts.
2. **Alert fatigue:** Sending hundreds of noisy, low-value alerts (or emailing every analyst for *Low/Informational* events) trains humans to skim and click **Resolve** blindly — exactly how real intrusions slip through!

### 2.2 Microsoft Defender XDR Unified RBAC
**Unified RBAC** replaces the need to configure separate roles in MDE, MDO, MDI, and MDCA individually by granting permissions in **one central model** inside **Settings → Microsoft Defender XDR → Permissions & roles**:

- **Permission Groups / Custom Roles:** Combine specific permissions across:
  - **Security Operations:** Security data basics (read), Alerts/Incidents (manage), Threat intelligence, Vulnerability management.
  - **Response:** Remediation actions, Live Response (basic vs advanced / unsigned scripts), Device isolation.
  - **Authorization & Settings:** Manage security settings, onboard/offboard, configure integrations.
- **Scopes (Least Privilege!):** Restrict a role so it applies **only** to specific **Device Groups**, **Microsoft Entra user groups**, or **Workloads** (for example, *Branch-A analysts can manage alerts on Branch-A laptops only — never Domain Controllers!*).
- **Activation Flow:** Remember that **Unified RBAC workload activation** must be toggled **ON** per workload (e.g., *Endpoint*, *Email & collaboration*, *Identity*, *Cloud apps*) — once activated, permissions come from Unified RBAC instead of legacy Entra-only roles for that workload.

| Built-In / Persona Role | Read Incidents & Data | Triage / Assign / Comment | Isolate / Live Response | Edit Suppressions & Policies | Manage RBAC / Connectors |
| --- | :---: | :---: | :---: | :---: | :---: |
| **Security Reader** | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Tier 1 SOC Analyst** | ✅ | ✅ | Scoped / Limited | ❌ | ❌ |
| **Tier 2 / IR Lead** | ✅ | ✅ | ✅ | Request / Limited | ❌ |
| **Security Administrator** | ✅ | ✅ | ✅ | ✅ | ✅ *(Use PIM!)* |

> **Best Practice:** Protect *Security Administrator* and *Global Administrator* with **Microsoft Entra Privileged Identity Management (PIM)** (just-in-time elevation + MFA + justification), never standing daily accounts!

### 2.3 Email Notification Rules (Avoid Inbox Spam)
Navigate to **Settings → Microsoft Defender XDR → Email notifications** to configure targeted alerts:
- **Incidents vs Alerts:** Prefer **Incident-level notifications** for High/Critical correlation rather than flooding mailboxes with every individual raw alert.
- **Alert Severity Filter:** Typically email/page on **High** (and optionally **Medium** for VIP/DC groups); keep **Low & Informational** in the portal queue/dashboard only!
- **Scope:** Filter by **Device Group** (e.g., send `Domain-Controllers` alerts immediately to the 24×7 On-Call DL) and **Service/Workload**.
- **Recipients:** Use **shared mailboxes, distribution lists, or Teams channel email addresses** — never hardcode a single engineer's personal inbox (vacation/turnover = blind spot!).
- **Privacy Toggle:** Optionally include/exclude **organization name** or **alert title** depending on email confidentiality policy.

### 2.4 Alert Tuning (Suppression Rules) — Resolve vs Hide
Alert Tuning lets you automatically handle **verified, recurring known-good alerts** (such as an approved IT deployment tool or authorized internal scanner):

| Action Option | What Happens to Matching Alert | Visibility & Auditability | Best Used For |
| --- | --- | --- | --- |
| **Resolve alert** | Alert still appears in the portal marked **Resolved** (and retains evidence) | **Higher transparency** — easy to audit what fired & spot anomalies | Approved admin scripts, verified recurring false positives |
| **Hide alert** | Alert is **suppressed from the active queue/incident view** | **Higher risk** if over-scoped — analysts may forget it exists! | Very narrowly scoped, high-volume benign noise after formal sign-off |

**Safe Suppression Conditions (AND logic — Stack Multiple Specifics!):**
- Exact **Alert Title** (or Rule ID)
- Exact **File Path** + **SHA-1 / SHA-256 hash** (or **trusted digital signer/publisher**)
- Specific **Parent Process** + **Command Line pattern**
- Specific **Device Group** (e.g., `Servers-Patching`, NOT `All devices`!)
- Documented **Owner, Reason, Ticket ID, and 90-day Review Date**

### 2.5 Real-World SOC Example
An IT management agent (`ccmexec.exe`) runs a signed PowerShell patch verification script every Sunday at 02:00 UTC across `Servers-Patch`, triggering **300 Medium alerts/week**. Analysts start bulk-closing `"Suspicious PowerShell command line"` alerts without reading them.
- **Wrong Fix:** Suppress `"Suspicious PowerShell command line"` across **all devices** with action **Hide**. *(Now real attacker PowerShell disappears completely!)*
- **Right Fix:** Create an alert tuning rule matching **exact alert title** + **`Device Group = Servers-Patch`** + **exact script path & SHA-256/signer** + **`Parent Process = ccmexec.exe`**, set to **Resolve** with a **90-day review reminder**!

### 2.6 Access & Tuning Flow Diagram

```mermaid
flowchart TD
    A["Incoming Alert"] --> B{"Matches narrow\nAlert Tuning Rule?\n(Title + Path + Hash/Signer + Group)"}
    B -->|"Yes (known-good exact match)"| C["Resolve (Preferred) or Hide\n(Review every 90 days!)"]
    B -->|"No"| D["Unified Incident Queue\n(Filtered by RBAC Scope)"]
    D --> E{"Severity & Device Group"}
    E -->|"High / Critical"| F["Immediate Email / Teams +\nTier 2 / On-Call DL"]
    E -->|"Medium"| G["Queue Triage +\nTier 1 Analyst"]
    E -->|"Low / Informational"| H["Dashboard / Hunting Only\n(No email page!)"]
```

### 2.7 Portal Path Quick Reference
- **Unified RBAC:** `security.microsoft.com` → **Settings → Microsoft Defender XDR → Permissions & roles**
- **Email Notifications:** `security.microsoft.com` → **Settings → Microsoft Defender XDR → Email notifications**
- **Alert Tuning / Suppressions:** `security.microsoft.com` → **Settings → Microsoft Defender XDR → Alert tuning** (or directly from an alert → **Tune alert**)

### 2.8 Common Exam Traps
- **Trap 1:** Giving a Tier 1 analyst *Security Admin* just so they can triage alerts or add comments.
- **Trap 2:** Suppressing by **alert title only** (no file hash, path, signer, or device group) — major blind-spot risk!
- **Trap 3:** Not recognizing that **Defender XDR email notifications** should target **shared DLs/Teams** and **exclude Low/Informational** alerts to prevent fatigue.
- **Trap 4:** Forgetting that **alert tuning rules** are different from **Defender Antivirus exclusions** (tuning hides/resolves alerts *after* detection; AV exclusions disable scanning/prevention *before* detection — AV exclusions carry even higher risk!).

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** Sketch **who gets notified** for **High vs Low** alerts in a 24×7 SOC, and explain **two reasons** alert fatigue leads to a missed breach.

```text
Your rough sketch:


```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 2 Lab — RBAC Matrix & Over-Suppression Risk →](./labs/day-02-lab-xdr-roles-tuning.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Unified RBAC in Defender XDR** centralizes least-privilege permissions and scoping across MDE, MDO, MDI, and MDCA.
- **Email notifications** → High/Critical incidents to a shared on-call DL/mailbox, never Low/Informational spam.
- **Alert tuning rules** → Always narrow by **device group + path + hash/signer + parent process**; prefer **Resolve** over **Hide** for auditability; review periodically!
- **AV Exclusion ≠ Alert Tuning Rule:** Never confuse hiding an alert with disabling antivirus scanning.

### Verified Official Microsoft Learn Links
- [Microsoft Defender XDR Documentation](https://learn.microsoft.com/en-us/defender-xdr/)
- [Microsoft Defender for Endpoint Documentation](https://learn.microsoft.com/en-us/defender-endpoint/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch01-defender-xdr-setup/day-02-xdr-roles-tuning.md ch01-defender-xdr-setup/labs/day-02-lab-xdr-roles-tuning.md weekly-scores.md
git commit -m "day-02: complete Defender XDR RBAC, notifications, and alert tuning lab"
git push
```

- [ ] Move to **[Day 3 Notes →](./day-03-mde-onboarding.md)**
