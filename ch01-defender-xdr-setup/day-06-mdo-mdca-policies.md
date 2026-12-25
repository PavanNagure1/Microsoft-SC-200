# Day 6 — Defender for Office 365 & Defender for Cloud Apps Policies

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 5](./day-05-air-action-center.md) · [🧪 Today's Lab](./labs/day-06-lab-mdo-mdca-policies.md) · [Next: Day 7 →](./day-07-ch01-lab.md) · [📘 Ch 1 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 1 — Foundations & Microsoft Defender XDR Setup |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch01-defender-xdr-setup/day-06-mdo-mdca-policies.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 6.1 Why Email (MDO) & SaaS (MDCA) Are Prime Entry Points
Over 70% of enterprise breaches start outside the endpoint OS — either through a **phished/spoofed email, malicious Teams link, or attachment (MDO)** or via **compromised SaaS logins, rogue OAuth apps, and shadow IT file uploads (MDCA)**.

### 6.2 Microsoft Defender for Office 365 (MDO) Core Policies
Configure under **`security.microsoft.com` → Email & collaboration → Policies & rules → Threat policies**:

1. **Anti-Phishing Policy:**
   - **User Impersonation Protection:** Add high-value targets (CEO, CFO, HR/Payroll leads — max 350 users per policy). Flags external senders displaying a VIP's name!
   - **Domain Impersonation Protection:** Protects your **owned domains** and **custom lookalike domains** (e.g., catches `cont0so.com` mimicking `contoso.com`!).
   - **Mailbox Intelligence:** AI learns *who* each user normally emails to detect unusual first-time impersonators!
   - **Spoof Intelligence:** Evaluates **SPF, DKIM, and DMARC** authentication results — blocks unauthorized senders forging your exact domain.
   - **Recommended Action:** Quarantine (NOT leave in Inbox or just warn!) for high-confidence phishing/impersonation.

2. **Safe Links Policy (Time-of-Click Protection):**
   - Rewrites URLs and verifies them **at the exact moment the user clicks** — stopping *weaponized-later* links that looked clean when delivered!
   - Covers **Email (Exchange), Microsoft Teams, and Office 365 apps** (Word/Excel/PowerPoint).
   - **Best Practice Toggles:** Enable *Track user clicks* (populates `UrlClickEvents` for IR!) and ***Do NOT let users click through to the original URL***!

3. **Safe Attachments Policy (Sandboxing):**
   | Mode | What Happens to Email | Delay? | Best For |
   | --- | --- | :---: | --- |
   | **Off / Monitor** | Delivers attachment immediately; only logs | None | Never for production |
   | **Block** | Blocks entire email until scan finishes; blocks bad | Moderate delay | Strict/compliance mailboxes |
   | **Replace** | Removes attachment during scan, reattaches if clean | Minimal | Moderate balance |
   | **Dynamic Delivery** *(Exam Favorite!)* | **Delivers email body immediately** with placeholder while sandboxing attachment! | **Zero body delay** | **Best UX + security for Exchange mailboxes!** |
   - Also toggle **Safe Attachments for SharePoint, OneDrive, and Microsoft Teams** globally!

4. **Preset Security Policies & Precedence (HIGH-YIELD EXAM RULE!):**
   - **Standard** vs **Strict** Preset policies apply Microsoft's continuously updated best-practice baselines automatically!
   - **Policy Precedence Order (Highest Wins!):**
     `Strict Preset` → `Standard Preset` → `Custom Policies (by Priority 0, 1, 2…)` → `Default Policy`
   - *Tip:* Put **Execs, Finance, and Admins** in **Strict Preset**; regular users in **Standard Preset**!

5. **Tenant Allow/Block Lists (TABL):**
   - Manually allow/block **Domains & email addresses**, **URLs**, **Files (hashes)**, and **Spoofed senders**.
   - **Critical Hygiene:** **NEVER** add your own domain (`contoso.com`) as an unrestricted *Allow* entry — you open the door to trivial domain spoofing!

### 6.3 Microsoft Defender for Cloud Apps (MDCA) Core Policies (CASB)
Configure under **`security.microsoft.com` → Cloud apps**:

| Policy Type | What It Does | Requires Entra CA App Control? | Typical SC-200 Example |
| --- | --- | :---: | --- |
| **Cloud Discovery (Shadow IT)** | Parses firewall/proxy/**MDE telemetry** to score SaaS apps (0–10 risk score!) | No | Discover users uploading payroll CSVs to an unsanctioned PDF converter |
| **Activity Policy** | Evaluates user/admin actions in connected SaaS apps via API | No | Alert when someone creates an external inbox forwarding rule or downloads > 50 files in 5 min |
| **Anomaly Detection Policy** | Built-in ML behavior detections (on automatically!) | No | Impossible travel, ransomware upload, suspicious OAuth app, anonymous IP activity |
| **Access Policy** | Allows/blocks app sign-in via Conditional Access proxy | **Yes** | Block legacy/unmanaged access to Salesforce |
| **Session Policy** | **Real-time inline control** inside an active browser session (reverse proxy) | **Yes** | **Allow *view* of *Confidential* SharePoint files, BLOCK *download/print/copy* on unmanaged laptops!** |

> **Remote Laptop Shadow IT Trick:** Corporate firewalls only see on-premises traffic! To discover AND **block Unsanctioned SaaS apps on remote laptops working from home**, integrate **MDE → MDCA (Enforce app access)** — MDE's **Network Protection** blocks the unsanctioned domain anywhere in the world!

### 6.4 Email & SaaS Defense Pipeline Diagram

```mermaid
flowchart LR
    E["Inbound Email"] --> P1["Anti-Spam / Spoof\n(SPF / DKIM / DMARC)"]
    P1 --> P2["Anti-Phishing\n(Impersonation + Mailbox Intel)"]
    P2 --> P3["Safe Attachments\n(Dynamic Delivery Sandbox)"]
    P3 --> P4["Safe Links\n(Time-of-Click: Mail + Teams + Office)"]
    S["User → SaaS App"] --> CA["Entra ID Conditional Access\n(Use CA App Control)"]
    CA -->|"Reverse Proxy"| MC["MDCA Session Policy\n(Block Download / Monitor / Protect)"]
    L["Remote Laptop → Unsanctioned SaaS"] --> MDE["MDE Network Protection\n(Blocks Unsanctioned Tag!)"]
```

### 6.5 Common Exam Traps
- **Trap 1:** Believing **SPF/DKIM/DMARC** catches **lookalike domains** (`cont0so.com`) — **NO!** Attackers own `cont0so.com` and configure valid SPF/DKIM/DMARC on it! You need **Domain Impersonation Protection** + **Mailbox Intelligence**!
- **Trap 2:** Expecting an **MDCA Session Policy** to block downloads **without** configuring **Entra ID Conditional Access ("Use Conditional Access App Control")**!
- **Trap 3:** Thinking a **Custom Anti-Phishing policy** overrides the **Strict Preset** security policy — **Preset ALWAYS wins over Custom**!
- **Trap 4:** Blocking **Unsanctioned apps** at the office firewall only and forgetting remote workers (enable **MDCA ↔ MDE integration**!).

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** List **3 common email attack paths** and **3 risky shadow-IT / SaaS behaviors**.

```text
3 Email Attack Paths:
1.
2.
3.

3 Risky Shadow-IT / Cloud App Behaviors:
1.
2.
3.
```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 6 Lab — MDO + MDCA Policies & Spoofing Break-It →](./labs/day-06-lab-mdo-mdca-policies.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Safe Links** = time-of-click protection across Email, Teams, and Office apps (**don't allow click-through!**).
- **Dynamic Delivery** = Safe Attachments mode with zero email-body delay during sandboxing.
- **Policy Precedence:** `Strict Preset` > `Standard Preset` > `Custom` > `Default`.
- **MDCA Session Policy** requires **Entra Conditional Access App Control**; **remote Unsanctioned app blocking** requires **MDE integration**.

### Verified Official Microsoft Learn Links
- [Microsoft Defender for Office 365 Documentation](https://learn.microsoft.com/en-us/defender-office-365/)
- [Microsoft Defender for Cloud Apps Documentation](https://learn.microsoft.com/en-us/defender-cloud-apps/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch01-defender-xdr-setup/day-06-mdo-mdca-policies.md ch01-defender-xdr-setup/labs/day-06-lab-mdo-mdca-policies.md weekly-scores.md
git commit -m "day-06: complete MDO and MDCA policies notes and lab"
git push
```

- [ ] Move to **[Day 7 Capstone →](./day-07-ch01-lab.md)**
