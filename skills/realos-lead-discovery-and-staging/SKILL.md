---
name: realos-lead-discovery-and-staging
description: Run AI Lead Finder discovery, monitor async progress safely via wait_for_task, review staged buyer prospects, and promote only approved leads into main Workspace Leads and Connected CRM.
---

# Real-OS Lead Discovery & Controlled CRM Staging

Use this workflow when sourcing new buyer leads, reviewing staged prospects, or managing main Workspace Leads.

## Critical Business Rules

- Discovered prospects from AI Lead Finder land strictly in a **staging panel** — never directly inside the main Leads table or Connected CRM.
- Never promote staged leads automatically. Always present the discovered prospects to the user and wait for explicit approval before calling `push_staged_leads_to_crm(..., confirm=true)`.

## Step-by-Step Workflow

1. **Gather Target Scope:**
   - Call `get_property(property_id)` if targeting a specific development so buyer budget, location, and property typology match accurately.
   - Confirm the **target buyer search location** (note: target buyer geography can differ from the property's physical city, e.g., sourcing NRI or metro investors).

2. **Launch Async Discovery & Track Progress:**
   - Call `launch_lead_finder` with `property_id`, `location`, `property_type`, `budget_range`, `target_personas`, `lead_count`, and optional `notes`.
   - Use the returned `task_id` with `wait_for_task(task_id=task_id, section='lead_finder', max_wait_seconds=30)`.
   - If `completed=false` after the 30s wait window, check `wait_for_task` again or inform the user of the live stage cleanly without re-launching `launch_lead_finder` (preventing duplicate runs).

3. **Review & Manually Promote Staged Leads:**
   - Call `list_staged_leads(property_id=property_id, crm_status='pending')` to list verified prospects, contact completeness, buyer persona match, buying signals, and intent scores.
   - Present a clean summary table (ID, Name, City, Phone/Email availability, Budget, Intent Score).
   - Once the user selects specific lead IDs, call `push_staged_leads_to_crm(lead_ids=[...], confirm=true)`.
   - Rejected staged entries can be removed via `delete_staged_leads(lead_ids=[...], confirm=true)`.

4. **Main Workspace Leads & CRM Sync:**
   - Use `list_leads`, `get_lead`, `get_lead_stats`, `create_lead`, `update_lead_status`, and `sync_leads_from_crm` to manage approved buyer records.
