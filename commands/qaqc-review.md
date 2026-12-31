---
description: "Audit an exploration sample batch or chain-of-custody log for QA/QC exceptions and traceability gaps"
---

Review the exploration sample log, dispatch sheet, or assay QA/QC data provided by the user using the `orelynx-sample-chain-of-custody` skill.

Return:
1. Overall batch integrity verdict (`Pass`, `Conditional`, or `Hold for Investigation`).
2. Chain-of-custody and sample ID continuity gaps.
3. QA/QC exception register (CRMs, blanks, duplicates) with recommended corrective actions and sign-off gates.

Do not invent missing laboratory values or thresholds; flag missing metadata explicitly.
