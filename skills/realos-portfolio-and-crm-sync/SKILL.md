---
name: realos-portfolio-and-crm-sync
description: Manage Real-OS real estate property listings (Sale or Rent/Lease, unit configurations, carpet/super area, multi-currency INR/AED/USD, GPS geocoding) and synchronize properties with Connected CRM.
---

# Real-OS Property Portfolio & CRM Sync

Use this workflow when adding, searching, inspecting, updating, geocoding, or synchronizing real estate projects.

## Step-by-Step Workflow

1. **Discover & Inspect Existing Properties:**
   - Call `list_properties` (optionally filtered by `property_type` or `search`).
   - Call `get_property(property_id)` to retrieve exact pricing, currency (`INR`, `AED`, `USD`), `transaction_type` (`Sale` or `Rent`), `unit_configurations` (BHK, super area, carpet area, facing, price brackets), RERA ID, highlights, and uploaded brochures/images/videos.

2. **Create or Update a Property:**
   - Before calling `create_property` or `update_property`:
     - Confirm whether `transaction_type` is `Sale` (set `rate`) or `Rent` (set `rent_price` and `rental_type`).
     - Match `currency` cleanly (`INR`, `AED`, `USD`).
     - Include structured `unit_configurations` whenever per-unit BHK, super area (`sqft_total`), and carpet area (`sqft_heated`) specs are provided.
   - If GPS coordinates are missing, call `geocode_property_address` and store clean locality/city details.

3. **Two-Way Sync with Connected CRM:**
   - Call `sync_properties_from_crm` to pull updated property records from the user's Connected CRM (only when CRM integration is configured).
   - Never assume CRM is configured; check `get_integrations_status` if sync reports unconfigured credentials.

4. **Safe Deletion:**
   - Deleting a property via `delete_property` removes it from workspace storage and Connected CRM (if linked). Always summarize the property name/ID and ask for user confirmation before calling `delete_property(..., confirm=true)`.
