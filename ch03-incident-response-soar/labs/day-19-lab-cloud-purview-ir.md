# Day 19 Lab — Triage Cloud VM/Container Alert + Purview Signal & Missing Plan

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 19 Notes](../day-19-cloud-purview-ir.md) · [← Day 18 Lab](./day-18-lab-identity-ir.md) · [Next Lab: Day 20 →](./day-20-lab-soar-playbooks.md)

## Objective
Correlate a **Defender for Cloud container/VM alert** with a **Purview DLP exfiltration signal**, then spot the **missing workload plan** leaving Azure Storage blind.

---

## Task 1 — Correlate Both Signals Into One Impact Assessment

- **Signal A (Defender for Cloud — Containers):** *"Suspicious cryptomining binary & reverse shell detected inside AKS pod `finance-etl-7f9`."*
- **Signal B (Defender for Cloud — Key Vault):** *"Unusual secret list operation from pod managed identity."*
- **Signal C (Microsoft Purview DLP / Audit):** *"4,200 rows containing Credit Card numbers (`PCI-Confidential` label) downloaded from SharePoint using same service account."*

Answer:
1. **What is the attacker's infrastructure pivot?**
2. **Why does Signal C raise this from "Medium cryptominer" to "Critical Data Breach"?**
3. **Which 3 immediate actions stop the blast radius?** *(Hint: isolate/kill pod + rotate Key Vault secret + block service account token/access!)*

---

## Task 2 — Intentionally Break It! (Missing Workload Plan Blind Spot)

An attacker dumps **200 GB** from an **Azure Blob Storage account** right after stealing the Key Vault secret — yet **NO Defender for Cloud Storage alert fired**.

1. **Check Defender for Cloud → Environment Settings:** Which specific plan was probably **OFF**?
2. Fill in the missing workload plan mapping:

| Azure Resource Attacked | Required Defender for Cloud Plan |
| --- | --- |
| Linux / Windows VM | |
| AKS Kubernetes Cluster | |
| Azure Blob Storage / Data Lake | |
| Azure Key Vault | |
| Azure SQL Database | |
| Azure Management Plane (ARM) | |

```text
Your answers:


```

## Self-Check Rubric
- [ ] Connected the **infra compromise (AKS/Key Vault)** to **sensitive data impact (Purview PCI label)**.
- [ ] Mapped every Azure resource to its exact **Defender for Cloud CWPP plan**.
