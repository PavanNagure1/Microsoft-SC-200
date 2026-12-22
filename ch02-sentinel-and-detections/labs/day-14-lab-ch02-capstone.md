# Day 14 Capstone Lab — Deploy Sentinel Design for "Fabrikam Health"

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 14 Notes](../day-14-ch02-lab.md) · [← Day 13 Lab](./day-13-lab-mitre-anomalies.md) · [Next Lab: Day 15 (Ch 3) →](../../ch03-incident-response-soar/labs/day-15-lab-incident-lifecycle.md)

## Scenario — "Fabrikam Health"
- 1,500 employees across **US only** (no multi-region residency split).
- Sources: Entra ID, Defender XDR, 12 on-prem Windows DCs, 2 Palo Alto firewalls (verbose allow + deny logs), 1 TAXII 2.1 TI feed.
- Goal: Build a **cost-optimized, high-coverage Sentinel + XDR detection blueprint**.

## Deliverable 1 — Architecture & Connectors
- How many workspaces? Why?
- Which **Content Hub solutions** & **connectors** (specify AMA/DCR for on-prem & firewalls!)?
- Which tables go in **Analytics** vs **Basic**?

## Deliverable 2 — Watchlist + Analytics Rules + Custom Detection
1. Name **1 Watchlist** you upload (e.g., `ClinicalVIPs` or `HL7CriticalServers`) + `SearchKey`.
2. Draft **1 Sentinel Scheduled Rule** (frequency, lookback, entity mapping, MITRE tactic).
3. Draft **1 Sentinel NRT Rule** (single-event urgent condition).
4. Draft **1 Defender XDR Custom Detection** (verify `Timestamp`, `ReportId`, entity ID + native action!).

## Deliverable 3 — MITRE Gap Report
List **2 remaining MITRE ATT&CK gaps** even after Deliverables 1–2, and explain what next connector/rule closes them.

```text
Your complete Fabrikam Health blueprint:


```

## Completion Gate
- [ ] All 3 deliverables completed clearly with no legacy MMA or lookback bugs.
- [ ] Completed the **10-Question Quiz** in [99-chapter-summary.md](../99-chapter-summary.md) and logged Week 2 score in [weekly-scores.md](../../weekly-scores.md).
