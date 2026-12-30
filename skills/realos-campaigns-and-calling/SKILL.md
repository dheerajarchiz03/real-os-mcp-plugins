---
name: realos-campaigns-and-calling
description: Build conditional Voicebot/WhatsApp/Email outreach campaigns (with Wait nodes and custom per-retry intervals), inspect Voice Calling agents/caller IDs, require user confirmation before launching live calls, review transcripts, and sync Sales Pipeline Kanban stages.
---

# Real-OS Omnichannel Campaigns, Calling & Pipeline Sync

Use this workflow when configuring buyer outreach workflows, inspecting call transcripts or message logs, and updating Sales Pipeline stages.

## Safety Gate

Launching a campaign contacts real buyer phone numbers and emails using the user's connected credentials. Never invoke `launch_campaign(..., confirm=true)` without presenting the audience count, workflow nodes, caller number, retry intervals, and obtaining explicit user confirmation.

## Step-by-Step Workflow

1. **Verify Channel Readiness & Calling Assets:**
   - Call `get_integrations_status` to ensure required channels (`voice_calling`, `whatsapp`, `email`) are connected.
   - If the workflow includes Voicebot calls, call `list_voice_calling_agents` and `list_caller_phone_numbers` so the user selects a real `voice_agent_id`, `voice_phone_number_id`, and `voice_from_number`.
   - Use `list_incoming_voice_links`, `link_incoming_voice_webhook`, and `unlink_incoming_voice_webhook` when managing inbound call routing (never mention internal webhook callback URLs or backend ports in user replies).

2. **Prepare Target Audience & Draft Campaign:**
   - Call `get_campaign_audience_leads(property_id=...)` to inspect available buyer leads.
   - Call `create_campaign` with:
     - Ordered `nodes` (supporting `voicebot`, `whatsapp`, `email`, and `condition` nodes with `subtype='wait'`, `'no_answer'`, `'answered'`, `'replied'`, `'interested'`).
     - Retry configuration: `retry_enabled=true`, `max_retries` (1–3), and custom per-retry delays `retry_intervals_minutes` (each between `15` and `1440` minutes).
     - Optional `scheduled_start_time`, `whatsapp_template_name`, `whatsapp_message`, `email_subject`, `email_body`.

3. **Present Preview & Confirm Live Launch:**
   - Summarize campaign name, property scope, lead count, channels enabled, caller number, and retry intervals.
   - Ask for user confirmation, then call `launch_campaign(campaign_id, confirm=true)`.

4. **Monitor Logs & Update Sales Pipeline Kanban:**
   - Review call outcomes, AI summaries, transcripts, and recordings via `get_call_logs` and `get_call_detail(call_id)` (or stop a ringing call via `hangup_active_call`).
   - Review messaging telemetry via `get_whatsapp_logs` and `get_email_logs`.
   - Run `sync_campaign_pipeline(campaign_id)` to process completed call outcomes into Kanban stages, inspect `get_pipeline_board`, or shift individual leads via `move_lead_pipeline_stage`.
