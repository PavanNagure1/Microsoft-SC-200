# Day 3 — Defender for Endpoint Onboarding, Advanced Features & Device Groups

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 2](./day-02-xdr-roles-tuning.md) · [🧪 Today's Lab](./labs/day-03-lab-mde-onboarding.md) · [Next: Day 4 →](./day-04-asr-and-policies.md) · [📘 Ch 1 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 1 — Foundations & Microsoft Defender XDR Setup |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch01-defender-xdr-setup/day-03-mde-onboarding.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 3.1 What Onboarding Actually Does
**Onboarding** connects an operating system's built-in **EDR sensor** (for modern Windows, the `Sense` service is already built into the OS!) or installed **MDE agent** (for Linux, macOS, and older Windows Server) to your tenant's Microsoft Defender cloud endpoint. Once onboarded, the device streams continuous process, file, network, registry, logon, and alert telemetry into **Defender for Endpoint** (and Defender XDR Advanced Hunting).

- **Important:** **Offboarding** requires a **separate, signed offboarding package** (valid temporarily, e.g., 7 days or 30 days depending on package) to prevent attackers from trivially disconnecting MDE sensors!

### 3.2 Choosing the Right Onboarding Method (Exam Matrix)
| Fleet / OS | Best Production Method | Notes / Exam Key Details |
| --- | --- | --- |
| **Windows 10 / 11 (Entra-joined / Modern)** | **Microsoft Intune** (MDM) | Zero-touch profile deployment; best for cloud-managed & remote laptops |
| **Windows 10 / 11 (On-prem AD Domain)** | **Group Policy (GPO)** or **MECM / SCCM** | Uses `.cmd`/onboarding package distributed via GPO/Configuration Manager |
| **Small lab / Pilot (1–10 devices)** | **Local Script** (`WindowsDefenderATPLocalOnboardingScript.cmd`) | **Max 10 devices** recommended — never enterprise-scale |
| **Windows Server 2012 R2 / 2016** | **Unified Modern Solution** (MSI installer) + onboarding script | Replaces old MMA dependency! |
| **Windows Server 2019 / 2022 / 2025** | **Direct Onboarding** / **Microsoft Defender for Cloud** auto-provisioning | Defender for Cloud + **Azure Arc** covers Azure & multi-cloud/on-prem servers |
| **Non-persistent VDI (Citrix / AVD)** | **VDI Onboarding Script** (`OnboardNonPersistentMachine`) | Prevents thousands of duplicate ghost device records after pool resets |
| **Linux (Ubuntu, RHEL, CentOS, etc.)** | **Bash / Ansible / Chef / Puppet / Intune** | Installs `mdatp` package + applies JSON onboarding file |
| **macOS** | **Intune / Jamf Pro / Kandji** | Requires MDM privacy/system extension approvals |
| **Mobile (iOS / Android)** | **Microsoft Intune** (Defender for Endpoint app) | Anti-phishing, malicious URL, OS vulnerability posture |

> **Verifying Sensor Health:** Check **Device Inventory** (`Active` vs `Inactive` vs `No sensor data`), run `sc query sense` on Windows, `mdatp health` on Linux/macOS, or query `DeviceInfo` in Advanced Hunting (`OnboardingStatus == "Onboarded"`).

### 3.3 Advanced Features — What Each Toggle Controls
Under **Settings → Endpoints → Advanced features**:
- **Enable EDR in Block Mode:** Crucial when a **third-party AV** is primary (Defender AV runs in *passive mode*). Lets MDE **remediate and block post-breach behavioral threats** that the 3rd-party AV missed!
- **Automated Investigation:** Enables AIR (covered in depth on Day 5).
- **Live Response (+ separate unsigned scripts toggle):** Grants analysts a remote forensic shell. **Keep unsigned scripts OFF** unless explicitly required & tightly RBAC-restricted!
- **Custom Network Indicators:** Allows blocking/alerting on custom IPs, domains, and URLs across endpoints via **Network Protection**.
- **Web Content Filtering:** Blocks categories like *Gambling*, *Adult*, *Newly Registered Domains* without a separate proxy.
- **Allow or Block File (File Indicators):** Lets SOC instantly ban or allow hashes (`SHA1`/`SHA256`) and certificates tenant-wide.
- **Tamper Protection:** Stops local admins or malware from disabling Defender AV, real-time protection, or removing signatures!
- **Endpoint Attack Notifications / Auto-Resolve Alerts / Device Discovery:** Device Discovery passively (or actively) finds **unmanaged/unboarded devices** on your corporate LAN (printers, rogue laptops, IoT, forgotten servers) so you can close onboarding gaps!

### 3.4 Device Groups — Ranking, Tagging & First-Match-Wins
**Device Groups** control **two critical things simultaneously**:
1. **RBAC Access Scope:** *Which analysts/user groups can view and manage devices in this group?*
2. **AIR Remediation Level:** *Full auto-remediation vs Semi-automated approval required?*

**How Membership Is Evaluated:**
- Rules can match on **Device Name**, **Domain**, **OS**, or **Device Tags** (assigned manually in portal, via Intune/GPO registry key `Group`, or via **Dynamic Tagging Rules** in Defender!).
- **CRITICAL EXAM RULE — FIRST-MATCH-WINS (Top-to-Bottom Rank):**
  - Defender checks Rank `1`, then Rank `2`, then Rank `3`…
  - The moment a device matches a group, evaluation **STOPS** — it belongs **only** to that highest-ranked group!
  - Therefore, **ALWAYS place narrow, high-criticality groups (`Domain-Controllers`, `Prod-Servers`, `Exec-Laptops`) ABOVE broad or test groups (`Test-VMs`, `All-Workstations`)!**

```mermaid
flowchart TD
    D["Onboarded Device"] --> R1{"Rank 1: Domain-Controllers\n(Tag: DC)"}
    R1 -->|"Match"| G1["Semi-auto AIR\n(Tier 2 / SecAdmin Only)"]
    R1 -->|"No"| R2{"Rank 2: Exec-Laptops\n(Tag: EXEC)"}
    R2 -->|"Match"| G2["Semi-auto AIR\n(Tier 2 Only)"]
    R2 -->|"No"| R3{"Rank 3: Prod-Servers\n(Tag: PROD or OS: Server)"}
    R3 -->|"Match"| G3["Semi-auto AIR\n(No unexpected restarts)"]
    R3 -->|"No"| R4{"Rank 4: Test-VMs\n(Name starts with TEST-)"}
    R4 -->|"Match"| G4["Full Auto AIR\n(Lab Analysts RBAC)"]
    R4 -->|"No"| DEF["Ungrouped Devices\n(Default Fallback)"]
```

### 3.5 Common Exam Traps
- **Trap 1:** Putting `Test-VMs (Name starts with TEST-)` at Rank 1 above `Prod-Servers (Tag: PROD)` — any misnamed production server like `TEST-PAYROLL-DB01` gets Full-auto remediation & intern RBAC!
- **Trap 2:** Forgetting **EDR in Block Mode** requires Defender AV to be in **Passive Mode** alongside a 3rd-party AV (and Cloud-delivered protection turned ON).
- **Trap 3:** Picking the **Local Script** for 500 laptops (it's capped for small pilots, max ~10 devices — use Intune/GPO/SCCM!).
- **Trap 4:** Thinking **uninstalling MDE** is like uninstalling a normal app — Windows needs a **signed offboarding package**!

### 3.6 Portal Path Quick Reference
- **Onboarding Packages:** `security.microsoft.com` → **Settings → Endpoints → Onboarding**
- **Offboarding Packages:** `security.microsoft.com` → **Settings → Endpoints → Offboarding**
- **Advanced Features:** `security.microsoft.com` → **Settings → Endpoints → Advanced features**
- **Device Groups:** `security.microsoft.com` → **Settings → Endpoints → Device groups**

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** Sketch how you separate **Exec laptops**, **Production Servers**, and **Test VMs** using device groups, tags, and remediation levels — and explain which one should be ranked **#1**.

```text
Your rough sketch:


```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 3 Lab — MDE Onboarding & Mis-Grouped Server →](./labs/day-03-lab-mde-onboarding.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **First-match-wins** ranking on Device Groups! Specific/critical groups always go **above** broad/test groups.
- **EDR in Block Mode** protects post-breach even behind a 3rd-party antivirus.
- **Device Discovery** finds unmanaged/unboarded network devices; **Dynamic Tagging** keeps groups accurate.
- **Offboarding** requires a signed offboarding package (prevents tampering).

### Verified Official Microsoft Learn Links
- [Microsoft Defender for Endpoint Documentation](https://learn.microsoft.com/en-us/defender-endpoint/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch01-defender-xdr-setup/day-03-mde-onboarding.md ch01-defender-xdr-setup/labs/day-03-lab-mde-onboarding.md weekly-scores.md
git commit -m "day-03: complete MDE onboarding, advanced features, and device groups lab"
git push
```

- [ ] Move to **[Day 4 Notes →](./day-04-asr-and-policies.md)**
