---
name: orelynx-sample-chain-of-custody
description: "Audit exploration sample chain-of-custody records, laboratory dispatch logs, and assay QA/QC exceptions using OreLynx evidence-first standards. Use when the user asks to review drillhole/sample logs, lab submissions, CRMs, blanks, duplicates, or offline field sync conflicts."
---

# OreLynx Exploration Sample Chain-of-Custody & QA/QC Review

Apply this evidence-first review protocol when analyzing exploration sample logs, laboratory dispatch batches, assay returns, or field synchronization records.

## 1. Verify Provenance & Continuity

Check every sample batch for unbroken record-level provenance:
- **Unique Sample IDs:** Flag duplicate IDs, missing intervals, sequence gaps, or inconsistent naming conventions.
- **Custody Transfers:** Confirm timestamped handoffs from field collection -> core shed/staging -> courier -> laboratory receipt, noting any missing signatures, seal numbers, or unexplained elapsed time.
- **Offline Field Sync Conflicts:** When reviewing field captures synced from remote sites, flag conflicting GPS coordinates, duplicate photo/observation attachments, or overridden edits so a reviewer can resolve them without losing immutable history.

## 2. Assay QA/QC Exception Triage

Inspect control samples included in the batch:
- **Certified Reference Materials (CRMs / Standards):** Flag drift or bias exceeding tolerance limits.
- **Blanks:** Flag contamination spikes above detection-limit thresholds.
- **Field & Pulp Duplicates:** Flag excessive variance indicating sampling, preparation, or analytical issues.
- **Batch Hold Criteria:** Clearly distinguish minor annotations from batch-level failures requiring lab re-assay or supervisory sign-off.

## 3. Deliverable Format

- **Batch Integrity Verdict:** `Pass`, `Conditional (Minor Gaps)`, or `Hold for Investigation`.
- **Exception Register Table:** `Sample/Batch ID`, `Check Type`, `Severity`, `Observed Issue`, `Required Corrective Action`, and `Owner Sign-Off Needed`.
- Never fabricate assay values, detection limits, or lab accreditation details; flag any missing source fields explicitly.
