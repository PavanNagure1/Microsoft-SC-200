# Day 5 Lab — Full vs Semi Automation & False Positive in Action Center

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 5 Notes](../day-05-air-action-center.md) · [← Day 4 Lab](./day-04-lab-asr-and-policies.md) · [Next Lab: Day 6 →](./day-06-lab-mdo-mdca-policies.md)

## Objective
Assign the correct **AIR automation level** to every asset tier and walk through handling a **false positive** in both **Semi** and **Full** modes using the **Action Center**.

---

## Task 1 — Assign Automation Levels

| Device Group | Chosen Automation Level | Why This Level? |
| --- | --- | --- |
| General Sales Laptops | | |
| CEO / CFO Laptops | | |
| SQL / ERP Production Servers | | |
| Domain Controllers | | |
| IT Sandbox / Test VMs | | |

---

## Task 2 — Walk Through Action Center (Pending vs History)

Suppose an internal unsigned tool `C:\Program Files\Billing\BillSync.exe` triggers a **Suspicious file** AIR verdict on **12 Accounting PCs**.

1. In **Semi-automated** mode:
   - Which Action Center tab holds the remediation?
   - What exact analyst action stops `BillSync.exe` from being quarantined?
2. In **Full** mode:
   - Where do you verify what AIR already removed?
   - How do you recover `BillSync.exe` if it was already quarantined?
   - What follow-up step prevents this **same false positive** from repeating tomorrow?

---

## Task 3 — Intentionally Break It! (FP Hits Full Auto on Production)

**Scenario:** An intern leaves a critical database cluster in a group set to **`Full — remediate threats automatically`**. A nightly patching tool triggers AIR, which deletes a helper service binary in `C:\Program Files\App\`.

Answer:
1. **What tab in Action Center proves AIR did it (not an attacker)?**
2. **List your 3-step recovery + prevention plan.**
3. **Which Semi level would have blocked auto-deletion of `C:\Program Files\App\` while still cleaning `%TEMP%`?**

```text
Your answers:


```

## Self-Check Rubric
- [ ] Correctly mapped **Full** vs **Semi** (non-temp / core / any) levels.
- [ ] Distinguished **Pending actions** from **History** tab.
- [ ] Identified **Undo/Restore** + **Indicator Allow / Suppression** to prevent repeat false positives.
