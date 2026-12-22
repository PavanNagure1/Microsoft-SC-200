# Microsoft SC-200 — 30-Day Study Plan (Chain Preparation Repo)

> **Goal:** Pass **Exam SC-200: Microsoft Security Operations Analyst** (`700 / 1000`, target `80%+` practice score) in 30 structured days using a chained **Notes + Hands-On Lab + Break-It + Git Commit** workflow.

## Official Exam References

- [Study guide for Exam SC-200: Microsoft Security Operations Analyst](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)
- [Microsoft Certified: Security Operations Analyst Associate](https://learn.microsoft.com/en-us/credentials/certifications/security-operations-analyst-associate/)
- **Passing Score:** `700 / 1000`
- **Score Tracker:** [weekly-scores.md](./weekly-scores.md)
- **Daily Workflow Guide:** [WORKFLOW.md](./WORKFLOW.md)

---

## Exam Domains & Time Allocation

| Domain | Exam Weight | Covered Primarily In | Chapter Folder |
| --- | :---: | --- | --- |
| Manage a security operations environment | 40–45% | Chapters 1 & 2 (Days 1–14) | `ch01-defender-xdr-setup/` · `ch02-sentinel-and-detections/` |
| Respond to security incidents | 35–40% | Chapter 3 (Days 15–21) | `ch03-incident-response-soar/` |
| Perform threat hunting | 20–25% | Chapter 4 (Days 22–28) | `ch04-kql-threat-hunting/` |
| Full Exam Simulation & Review | 100% | Chapter 5 (Days 29–30) | `ch05-exam-readiness/` |

---

## 30-Day Learning Chain Roadmap

```mermaid
flowchart LR
    C1["Ch 1: Days 1-7\nDefender XDR Setup\n(40-45% domain)"] --> C2["Ch 2: Days 8-14\nSentinel & Detections\n(40-45% domain)"]
    C2 --> C3["Ch 3: Days 15-21\nIncident Response & SOAR\n(35-40% domain)"]
    C3 --> C4["Ch 4: Days 22-28\nKQL & Threat Hunting\n(20-25% domain)"]
    C4 --> C5["Ch 5: Days 29-30\nExam Readiness\n(Target 80%+)"]
```

### Every Day Follows the 5-Step Chain

```mermaid
flowchart LR
    S1["Step 1\nShort Theory +\nDiagram"] --> S2["Step 2\nYour Rough\nSketch / Idea"]
    S2 --> S3["Step 3\nHands-On Lab +\nBreak-It Challenge"]
    S3 --> S4["Step 4\nCheck & Fix\nTogether"]
    S4 --> S5["Step 5\nFinalize .md Notes +\nCommit & Push"]
```

Start the chain right now: **[Begin Day 1 Notes →](./ch01-defender-xdr-setup/day-01-soc-ecosystem.md)** | **[Day 1 Lab →](./ch01-defender-xdr-setup/labs/day-01-lab-soc-ecosystem.md)**

---

## Full 30-Day Study & Lab Chain Index

### Chapter 1: Foundations & Microsoft Defender XDR Setup (Days 1–7)
| Day | Topic | Notes | Lab | Done |
| :---: | --- | --- | --- | :---: |
| 1 | SOC Fundamentals & SC-200 Ecosystem | [Notes](./ch01-defender-xdr-setup/day-01-soc-ecosystem.md) | [Lab](./ch01-defender-xdr-setup/labs/day-01-lab-soc-ecosystem.md) | [ ] |
| 2 | Defender XDR Roles, Notifications & Alert Tuning/Suppression | [Notes](./ch01-defender-xdr-setup/day-02-xdr-roles-tuning.md) | [Lab](./ch01-defender-xdr-setup/labs/day-02-lab-xdr-roles-tuning.md) | [ ] |
| 3 | Defender for Endpoint Onboarding, Advanced Features & Device Groups | [Notes](./ch01-defender-xdr-setup/day-03-mde-onboarding.md) | [Lab](./ch01-defender-xdr-setup/labs/day-03-lab-mde-onboarding.md) | [ ] |
| 4 | Attack Surface Reduction (ASR) Rules & Security Policies | [Notes](./ch01-defender-xdr-setup/day-04-asr-and-policies.md) | [Lab](./ch01-defender-xdr-setup/labs/day-04-lab-asr-and-policies.md) | [ ] |
| 5 | Automated Investigation & Response (AIR) & Action Center | [Notes](./ch01-defender-xdr-setup/day-05-air-action-center.md) | [Lab](./ch01-defender-xdr-setup/labs/day-05-lab-air-action-center.md) | [ ] |
| 6 | Defender for Office 365 & Defender for Cloud Apps Policies | [Notes](./ch01-defender-xdr-setup/day-06-mdo-mdca-policies.md) | [Lab](./ch01-defender-xdr-setup/labs/day-06-lab-mdo-mdca-policies.md) | [ ] |
| 7 | Chapter 1 Capstone & Check | [Notes](./ch01-defender-xdr-setup/day-07-ch01-lab.md) | [Lab](./ch01-defender-xdr-setup/labs/day-07-lab-ch01-capstone.md) | [ ] |
| — | **Chapter 1 Summary & 10-Q Quiz** | [99-chapter-summary.md](./ch01-defender-xdr-setup/99-chapter-summary.md) | — | [ ] |

### Chapter 2: Microsoft Sentinel SIEM Setup & Detections (Days 8–14)
| Day | Topic | Notes | Lab | Done |
| :---: | --- | --- | --- | :---: |
| 8 | Microsoft Sentinel Workspace Design, RBAC & Table Tiers | [Notes](./ch02-sentinel-and-detections/day-08-sentinel-workspace.md) | [Lab](./ch02-sentinel-and-detections/labs/day-08-lab-sentinel-workspace.md) | [ ] |
| 9 | Content Hub, Solutions & Data Connectors (M365, Entra, AMA, Syslog/CEF) | [Notes](./ch02-sentinel-and-detections/day-09-connectors-ama.md) | [Lab](./ch02-sentinel-and-detections/labs/day-09-lab-connectors-ama.md) | [ ] |
| 10 | Threat Intelligence Integration & Watchlists | [Notes](./ch02-sentinel-and-detections/day-10-ti-and-watchlists.md) | [Lab](./ch02-sentinel-and-detections/labs/day-10-lab-ti-and-watchlists.md) | [ ] |
| 11 | Sentinel Analytics Rules (Scheduled, NRT, MS Security, Fusion/ML, TI) | [Notes](./ch02-sentinel-and-detections/day-11-analytics-rules.md) | [Lab](./ch02-sentinel-and-detections/labs/day-11-lab-analytics-rules.md) | [ ] |
| 12 | Custom Detection Rules in Defender XDR | [Notes](./ch02-sentinel-and-detections/day-12-custom-detections.md) | [Lab](./ch02-sentinel-and-detections/labs/day-12-lab-custom-detections.md) | [ ] |
| 13 | Anomalies & MITRE ATT&CK Coverage Analysis | [Notes](./ch02-sentinel-and-detections/day-13-mitre-anomalies.md) | [Lab](./ch02-sentinel-and-detections/labs/day-13-lab-mitre-anomalies.md) | [ ] |
| 14 | Chapter 2 Capstone & Check | [Notes](./ch02-sentinel-and-detections/day-14-ch02-lab.md) | [Lab](./ch02-sentinel-and-detections/labs/day-14-lab-ch02-capstone.md) | [ ] |
| — | **Chapter 2 Summary & 10-Q Quiz** | [99-chapter-summary.md](./ch02-sentinel-and-detections/99-chapter-summary.md) | — | [ ] |

### Chapter 3: Incident Response & SOAR Automation (Days 15–21)
| Day | Topic | Notes | Lab | Done |
| :---: | --- | --- | --- | :---: |
| 15 | Unified Incident Lifecycle (Triage, Entities, Queue, Assignment, Classification) | [Notes](./ch03-incident-response-soar/day-15-incident-lifecycle.md) | [Lab](./ch03-incident-response-soar/labs/day-15-lab-incident-lifecycle.md) | [ ] |
| 16 | Endpoint Investigation & Remediation (Defender for Endpoint) | [Notes](./ch03-incident-response-soar/day-16-endpoint-ir.md) | [Lab](./ch03-incident-response-soar/labs/day-16-lab-endpoint-ir.md) | [ ] |
| 17 | Email & Collaboration IR (Defender for Office 365 & Attack Disruption) | [Notes](./ch03-incident-response-soar/day-17-email-ir.md) | [Lab](./ch03-incident-response-soar/labs/day-17-lab-email-ir.md) | [ ] |
| 18 | Identity & Cloud App IR (Entra ID Protection, Defender for Identity, Cloud Apps) | [Notes](./ch03-incident-response-soar/day-18-identity-ir.md) | [Lab](./ch03-incident-response-soar/labs/day-18-lab-identity-ir.md) | [ ] |
| 19 | Defender for Cloud & Microsoft Purview Incident Context | [Notes](./ch03-incident-response-soar/day-19-cloud-purview-ir.md) | [Lab](./ch03-incident-response-soar/labs/day-19-lab-cloud-purview-ir.md) | [ ] |
| 20 | Sentinel Automation Rules & Playbooks (Logic Apps & Ticketing) | [Notes](./ch03-incident-response-soar/day-20-soar-playbooks.md) | [Lab](./ch03-incident-response-soar/labs/day-20-lab-soar-playbooks.md) | [ ] |
| 21 | Chapter 3 Capstone & Check | [Notes](./ch03-incident-response-soar/day-21-ch03-lab.md) | [Lab](./ch03-incident-response-soar/labs/day-21-lab-ch03-capstone.md) | [ ] |
| — | **Chapter 3 Summary & 10-Q Quiz** | [99-chapter-summary.md](./ch03-incident-response-soar/99-chapter-summary.md) | — | [ ] |

### Chapter 4: KQL & Proactive Threat Hunting (Days 22–28)
| Day | Topic | Notes | Lab | Done |
| :---: | --- | --- | --- | :---: |
| 22 | KQL Core Fundamentals (`where`, `project`, `extend`, `sort`, `summarize`, `ago()`) | [Notes](./ch04-kql-threat-hunting/day-22-kql-core.md) | [Lab](./ch04-kql-threat-hunting/labs/day-22-lab-kql-core.md) | [ ] |
| 23 | KQL Joins, Unions, `let` & Parsing (`parse`, `extract`, `mv-expand`, JSON) | [Notes](./ch04-kql-threat-hunting/day-23-kql-joins-parsing.md) | [Lab](./ch04-kql-threat-hunting/labs/day-23-lab-kql-joins-parsing.md) | [ ] |
| 24 | Key SC-200 Tables & Schema Mastery | [Notes](./ch04-kql-threat-hunting/day-24-sc200-schemas.md) | [Lab](./ch04-kql-threat-hunting/labs/day-24-lab-sc200-schemas.md) | [ ] |
| 25 | Threat Hunting in Defender XDR (Advanced Hunting, TI & Hunting Graphs) | [Notes](./ch04-kql-threat-hunting/day-25-xdr-hunting.md) | [Lab](./ch04-kql-threat-hunting/labs/day-25-lab-xdr-hunting.md) | [ ] |
| 26 | Threat Hunting in Sentinel (Hypotheses, Bookmarks, Livestream & Workbooks) | [Notes](./ch04-kql-threat-hunting/day-26-sentinel-hunting.md) | [Lab](./ch04-kql-threat-hunting/labs/day-26-lab-sentinel-hunting.md) | [ ] |
| 27 | Turning TI & IoCs into Hunting Queries → Custom Detections | [Notes](./ch04-kql-threat-hunting/day-27-ti-to-detection.md) | [Lab](./ch04-kql-threat-hunting/labs/day-27-lab-ti-to-detection.md) | [ ] |
| 28 | Chapter 4 Capstone & Check | [Notes](./ch04-kql-threat-hunting/day-28-ch04-lab.md) | [Lab](./ch04-kql-threat-hunting/labs/day-28-lab-ch04-capstone.md) | [ ] |
| — | **Chapter 4 Summary & 10-Q Quiz** | [99-chapter-summary.md](./ch04-kql-threat-hunting/99-chapter-summary.md) | — | [ ] |

### Chapter 5: Exam Readiness & Final Sprint (Days 29–30)
| Day | Topic | Notes | Lab | Done |
| :---: | --- | --- | --- | :---: |
| 29 | Full Practice Exam Simulation & Weak-Area Triage | [Notes](./ch05-exam-readiness/day-29-mock-exam-review.md) | [Lab](./ch05-exam-readiness/labs/day-29-lab-mock-exam-drill.md) | [ ] |
| 30 | Final Rapid Review & Exam Day Playbook | [Notes](./ch05-exam-readiness/day-30-final-review.md) | [Lab](./ch05-exam-readiness/labs/day-30-lab-rapid-fire-drill.md) | [ ] |
| — | **Chapter 5 Final Cheat Sheet & Readiness Gate** | [99-chapter-summary.md](./ch05-exam-readiness/99-chapter-summary.md) | — | [ ] |

---

## Repository Structure

```text
sc-200-prep/
├── .gitignore
├── README.md
├── WORKFLOW.md
├── weekly-scores.md
├── ch01-defender-xdr-setup/
│   ├── day-01-soc-ecosystem.md ... day-07-ch01-lab.md
│   ├── labs/day-01-lab-*.md ... day-07-lab-*.md
│   └── 99-chapter-summary.md
├── ch02-sentinel-and-detections/
│   ├── day-08-sentinel-workspace.md ... day-14-ch02-lab.md
│   ├── labs/day-08-lab-*.md ... day-14-lab-*.md
│   ├── sample-data/vip-watchlist.csv
│   └── 99-chapter-summary.md
├── ch03-incident-response-soar/
│   ├── day-15-incident-lifecycle.md ... day-21-ch03-lab.md
│   ├── labs/day-15-lab-*.md ... day-21-lab-*.md
│   └── 99-chapter-summary.md
├── ch04-kql-threat-hunting/
│   ├── day-22-kql-core.md ... day-28-ch04-lab.md
│   ├── labs/day-22-lab-*.md ... day-28-lab-*.md
│   ├── sample-data/mock-attack-logs.json
│   └── 99-chapter-summary.md
└── ch05-exam-readiness/
    ├── day-29-mock-exam-review.md
    ├── day-30-final-review.md
    ├── labs/day-29-lab-mock-exam-drill.md
    ├── labs/day-30-lab-rapid-fire-drill.md
    └── 99-chapter-summary.md
```

---

## GitHub Quickstart (Push Your Repo)

If using **Git CLI**:
```powershell
git init
git add .
git commit -m "chore: scaffold 30-day SC-200 notes and labs chain"
git branch -M main
git remote add origin https://github.com/<your-username>/sc-200-prep.git
git push -u origin main
```

If using **GitHub Desktop**:
1. Open GitHub Desktop → **File → Add Local Repository**.
2. Select this folder (`MicrosofT SC-200`).
3. If prompted *"This directory does not appear to be a Git repository"*, click **Create a Repository**.
4. Commit with message `chore: scaffold 30-day SC-200 notes and labs chain`, then click **Publish repository** (set to Public or Private).
