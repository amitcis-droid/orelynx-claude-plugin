# OreLynx Claude Plugin (v1.1.0)

Official Claude plugin for **OreLynx** (`https://www.orelynx.com`), bundling our live OAuth 2.1 Remote MCP server (`https://web.orelynx.com/api/mcp`, 13 tools), mining operations skills, and slash commands.

## MCP Tools (Single-Tenant FORCE RLS + Active Paid Entitlements)
- **Read (`mcp.read`):** `list_tenants`, `get_tenant_billing_entitlements`, `list_projects`, `get_project_summary`, `list_sites`, `list_mineral_rights`, `list_samples`, `list_lab_requests`, `list_work_queue`, `search_workspace`.
- **Write (`mcp.write`, paid workspace access):** `create_corrective_action`, `complete_corrective_action`, `verify_corrective_action` (enforces owner/verifier governance).
- **User approval required:** Every tenant-scoped call requires an explicit `tenant_slug` and executes inside PostgreSQL 18 `FORCE RLS`. Claude must present exact action details to the user and wait for explicit approval before calling any write tool.
