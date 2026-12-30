---
name: realos-broker-alliances
description: Manage real estate channel partner brokerages (RERA IDs, tiers, multi-currency volume estimates), perform two-way CRM broker sync, lock buyer clients with 60-day protection, and coordinate B2B partner outreach campaigns.
---

# Real-OS Broker Alliances & Channel Partner Network

Use this workflow when onboarding broker partners, registering conflict-free clients under 60-day protection, or launching B2B partner campaigns.

## Step-by-Step Workflow

1. **Inspect & Maintain Broker Directory:**
   - Call `list_brokers(tier='all', search=...)` to review partners, RERA verification status, active deals, currency, and estimated annual volume.
   - Use `create_broker` (always passing accurate `currency`: `INR`, `AED`, or `USD` alongside `estimated_volume`) or `update_broker` to update partner details.
   - Run `sync_brokers_from_crm` to synchronize partners two-way with Connected CRM.

2. **60-Day Client Anti-Conflict Registration:**
   - Call `register_broker_client` with `partner_id`, `client_name`, `client_phone`, target `property_id`, `budget`, `preferred_unit`, and `visit_date`.
   - The server enforces a 60-day anti-conflict window and returns a `409` duplicate notice if the buyer is already locked under another partner or direct team.

3. **B2B Partner Outreach Campaign:**
   - Call `launch_broker_campaign` with `property_id`, `campaign_objective`, `commission_base`, `commission_tier1`, `commission_contest`, and `target_tiers`.
   - If `send_whatsapp=true` or `send_email=true`, explicitly confirm with the user first and pass `confirm=true` because live external broker messages will be dispatched.
   - Track progress with `wait_for_task(task_id=task_id, section='brokers', property_id=property_id, max_wait_seconds=30)` and fetch the final commission & pitch summary via `get_broker_campaign_result(property_id)`.
