---
name: realos-account-and-integrations
description: Inspect Real-OS account status, test integration health (Connected CRM, AI Operations Engine, Voice Calling, WhatsApp, Email SMTP, Ad Accounts), update credentials safely, and manage active OAuth 2.1 AI sessions.
---

# Real-OS Account & Integration Management

Use this workflow when the user wants to check their account profile, verify connected channels, configure API credentials, update workspace settings, or audit active AI OAuth sessions.

## Core Principles

- Every MCP tool operates strictly on the authenticated user's own Real-OS account and credentials.
- Plaintext API keys, tokens, and passwords are never returned by MCP tools — only boolean readiness and masked previews.
- **Never mention, infer, or expose internal webhook URLs, callback URLs, backend hostnames, or local ports (such as `localhost` or port numbers) when reporting account or channel status.** Report each channel cleanly as `Configured` or `Not configured` alongside user-facing identifiers (such as display phone number, sender email, or ad account ID).
- Always request explicit confirmation (`confirm=true`) before updating credentials, changing workspace settings, or revoking active OAuth sessions.

## Step-by-Step Workflow

1. **Audit Profile & Channel Readiness:**
   - Call `get_account_profile` to verify identity, company workspace name, and user role (`admin` vs read-only `viewer`).
   - Call `get_integrations_status` to inspect configured status across Connected CRM, AI Operations Engine, Voice Calling, WhatsApp, Email SMTP, and Ad Accounts.

2. **Test Connected Channels:**
   - Call `test_integration_connection(channel)` for any configured integration:
     - `crm` — Connected CRM sync health
     - `ai_engine` — AI Operations Engine connectivity
     - `voice` — Voice Calling account & credits connectivity
     - `whatsapp` — Meta WhatsApp Business Cloud API check
     - `email` — SMTP Email server authentication check

3. **Configure or Rotate Credentials (Only When Approved):**
   - Collect the required URL/ID/secret fields directly from the user without guessing defaults.
   - Confirm the target channel and invoke the matching tool with `confirm=true`:
     - `configure_crm_integration`
     - `configure_ai_engine_integration`
     - `configure_voice_integration`
     - `configure_whatsapp_integration`
     - `configure_email_integration`
     - `configure_ad_accounts_integration`
   - Run `test_integration_connection` immediately after saving to verify end-to-end health.

4. **Manage Connected AI Sessions:**
   - Call `list_connected_ai_sessions` to review active OAuth 2.1 sessions (`client_name`, `scopes`, `created_at`).
   - Call `revoke_connected_ai_session(session_id, confirm=true)` if the user wants to disconnect an AI client.
