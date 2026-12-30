# Real-OS MCP Plugin (Claude & Codex)

Connect **Claude** (Claude Code, Claude Desktop, Claude Web) and **OpenAI Codex** (Codex CLI, Codex Plugins) directly to your **Real-OS** workspace via **OAuth 2.1 + Streamable HTTP** and domain-specific **Workflow Skills**.

## Why Bundle Skills Alongside MCP?

- **MCP gives authenticated tools** strictly scoped to the signed-in user's account, properties, leads, campaigns, and integrations.
- **Skills teach agents the operational rules** so Claude and Codex automatically:
  - Poll long-running AI jobs safely via `wait_for_task` (25–45s windows) instead of timing out or re-launching duplicate tasks.
  - Keep discovered AI Lead Finder prospects in staging until the user explicitly approves promoting them to Connected CRM.
  - Present cost/impact previews and require confirmation before live calling campaigns, WhatsApp/Email sends, Meta Ads publishing, or credential updates.
  - Coordinate end-to-end multi-section playbooks across Research, Creative Studios, Outreach, and Sales Pipeline updates.

## OAuth 2.1 Security & Account Isolation

- Supports **RFC 9728** (`/.well-known/oauth-protected-resource`), **RFC 8414** (`/.well-known/oauth-authorization-server`), **RFC 7591** Dynamic Client Registration (`/register`), **Client ID Metadata Documents (CIMD)**, **Mandatory PKCE (`S256`)**, and **RFC 8707 Resource Indicators**.
- Users sign in with their own Real-OS credentials on `/oauth/consent`, approve scoped permissions (`realos:read`, `realos:write`, `realos:launch`, `realos:account`), and receive user-isolated tokens.
- Viewer accounts are automatically restricted to read-only `realos:read`.
- Plaintext API keys and secrets are never returned by MCP tools.

## Connection Setup

Replace `https://YOUR_REAL_OS_DOMAIN` with your HTTPS Real-OS backend URL (or `http://localhost:8000` for local development).

### Option 1: Install as a Full Plugin (MCP + Skills)

1. Update the URL inside `.mcp.json` and `mcp.json` to your Real-OS server URL.
2. **Claude Desktop / ChatGPT Desktop ZIP Upload:**
   Package the `real-os-mcp-plugin` folder into a `.zip` archive (`real-os-mcp-plugin/...`) and upload it under **Plugins**. Ensure the live backend `/favicon.ico` and `/favicon-128x128.png` routes are deployed on your server host as well.
3. **Claude Code:**
   ```bash
   claude --plugin-dir ./real-os-mcp-plugin
   ```
4. **OpenAI Codex:**
   Load `./real-os-mcp-plugin` as a plugin directory (or copy `skills/` into your Codex/project skills folder and add the MCP server below).

### Option 2: Connect the Remote OAuth MCP Directly

- **Claude Code:**
  ```bash
  claude mcp add --transport http real-os https://YOUR_REAL_OS_DOMAIN/mcp
  ```
- **Codex CLI:**
  ```bash
  codex mcp add real-os --url https://YOUR_REAL_OS_DOMAIN/mcp
  ```
- **Claude Web / ChatGPT Connectors:**
  Add `https://YOUR_REAL_OS_DOMAIN/mcp` as an OAuth-authenticated custom MCP connector. Built-in MCP Prompts (`realos_account_onboarding`, `realos_gtm_launch`, `realos_lead_discovery_and_qualification`, `realos_broker_alliance_blitz`) provide automatic workflow guidance even without local skill files.
- **Postman (MCP Client or Standard OAuth 2.0 Authorization):**
  - **Postman MCP Request:** Enter `https://YOUR_REAL_OS_DOMAIN/mcp` — Postman automatically discovers OAuth 2.1 metadata and opens the Real-OS sign-in screen.
  - **Postman HTTP OAuth 2.0 Tab:** Set Auth Type to `OAuth 2.0`, Grant Type to `Authorization Code (With PKCE)` (`SHA-256`), Callback URL `https://oauth.pstmn.io/v1/callback`, Auth URL `https://YOUR_REAL_OS_DOMAIN/authorize`, Access Token URL `https://YOUR_REAL_OS_DOMAIN/token`, Client ID `postman` (leave Client Secret empty), and Scope `realos:read realos:write realos:launch realos:account`.

