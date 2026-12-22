# Day 3 — Defender for Endpoint Onboarding, Advanced Features & Device Groups

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 2](./day-02-xdr-roles-tuning.md) · [🧪 Today's Lab](./labs/day-03-lab-mde-onboarding.md) · [Next: Day 4 →](./day-04-asr-and-policies.md) · [📘 Ch 1 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 1 — Foundations & Microsoft Defender XDR Setup |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch01-defender-xdr-setup/day-03-mde-onboarding.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

**Onboarding** gets devices sending EDR telemetry into Defender for Endpoint (MDE). **Device Groups** control *who can manage a device* (RBAC) AND *what automation level* (AIR) applies to it.

### Key Onboarding Methods (Exam Favorites)
| Environment | Recommended Method |
| --- | --- |
| Windows 10/11 (cloud-joined) | **Microsoft Intune** |
| Domain-joined Windows (legacy/on-prem) | **Group Policy (GPO)** or **MECM / SCCM** |
| Small lab / 1–10 test machines | **Local script** (`WindowsDefenderATPLocalOnboardingScript.cmd`) |
| Windows Servers / Azure Arc | **Defender for Cloud** auto-provisioning or **Direct Onboarding** |
| Linux / macOS | Intune / Jamf (macOS), **Ansible / Chef / Puppet / Bash** (Linux) |
| VDI (non-persistent) | Dedicated VDI onboarding script (`OnboardNonPersistentMachine`) |

### Advanced Features to Know
- **Live Response** (remote shell for IR — enabled per settings; separate unsigned scripts toggle!)
- **Automated Investigation** & **Auto-remediation**
- **Endpoint Attack Notifications** & **Tamper Protection**
- **Custom Network Indicators** & **Web Content Filtering**
- **Enable EDR in Block Mode** (catches threats even when a 3rd-party AV is primary!)
- **Device Discovery** (passive/active discovery of unmanaged devices on the network)

### Device Group Matching Order Diagram

```mermaid
flowchart TD
    D["Onboarded Device"] --> R1{"Rank 1: Exec-Laptops\n(Tag: EXEC)"}
    R1 -->|"Match"| G1["Semi-auto AIR\nTier 2 RBAC only"]
    R1 -->|"No"| R2{"Rank 2: Prod-Servers\n(OS: Windows Server)"}
    R2 -->|"Match"| G2["No Auto-Remediation /\nApproval Required"]
    R2 -->|"No"| R3{"Rank 3: Test-VMs\n(Name starts with TEST-)"}
    R3 -->|"Match"| G3["Full Auto AIR\nLab Analysts RBAC"]
    R3 -->|"No"| DEF["Ungrouped Devices\n(Default Fallback)"]
```

> **Exam Rule:** Device groups are evaluated **top-to-bottom by rank**. A device belongs to the **FIRST matching group only**!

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
- **First-match-wins** ranking on Device Groups! Always put specific high-risk rules (e.g., `EXEC` tag or `Domain Controllers`) **above** broad rules (e.g., `OS = Windows`).
- **EDR in Block Mode** allows MDE to remediate post-breach detections even when MDE is in **passive mode** behind a third-party antivirus.
- **Offboarding package** is required to cleanly remove a device from MDE (separate from onboarding package).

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
