---
name: corrective-action-governance
description: Review OreLynx single-tenant work queues, mineral rights, laboratory requests, and governed corrective action workflows using OreLynx MCP.
---

# OreLynx Corrective Action & Tenant Governance

1. Call `list_tenants` and confirm the exact single `tenant_slug` with the user (never mix data across tenants).
2. Call `get_tenant_billing_entitlements`, `list_projects`, `list_work_queue`, and `list_lab_requests` to audit open actions and compliance posture.
3. Before invoking `create_corrective_action`, `complete_corrective_action`, or `verify_corrective_action`, present the exact tenant, record ID, intent/priority or decision to the user and wait for explicit approval.
