# LeadStream for AI assistants

Official connector package for [LeadStream](https://leadstreamapp.com/), the real estate CRM by OXC Tech. It connects your AI assistant to the hosted LeadStream MCP server so it can work in your LeadStream organization on your behalf.

**Server URL:** `https://api.leadstreamapp.com/mcp`
**Authentication:** OAuth 2.0 with PKCE. You sign in with your LeadStream account and approve permissions per area. No API keys, and nothing to install or run locally.

## What it can do

- **CRM records:** find and manage properties, people, relationships, tags, saved lists, contacts and vendors.
- **Deals and pipeline:** deal workspaces, boards, stages, custom fields and deal finances.
- **Tasks and notes:** create, update and complete tasks; add and edit notes.
- **Team chat:** read conversations you belong to and post as yourself.
- **SMS:** read your inbox and templates, manage threads, and send or schedule one-to-one texts as yourself.
- **Campaigns, sequences and drips:** review and manage non-calling follow-up.
- **Documents and imports:** list, download and upload attachments; run CSV imports and resolve review items.
- **Research:** review IRIS property reports, and start research after confirming the cost.
- **Dashboards and reports:** KPIs, SMS performance, activity and notifications.
- **Settings and team:** preferences, lead sources, roles, invitations, partner network, account setup.
- **Billing usage:** read-only usage and wallet views, plus admin auto-recharge settings. No payments.

The exact tool list is served live by the server and grows over time.

## Safety

- Every SMS send or schedule, and every destructive change, requires your explicit confirmation immediately before it runs.
- Texts are blocked during the recipient's quiet hours unless you override that one specific send.
- No phone calls or calling automation.
- Research that may cost money asks you to confirm the target and expected cost first.
- Access is limited to your current LeadStream organization and your role, and you choose which areas to allow.
- Each data or view call writes one redacted security-audit record. Your AI provider processes your prompts and the results you request. Connecting starts no background sync.

## Setup

### ChatGPT
Install **LeadStream** from the ChatGPT plugin directory, or add a custom connector with the server URL above, then sign in.

### Claude (claude.ai, Desktop, mobile)
Find **LeadStream** in the Connectors Directory, or go to **Customize → Connectors → Add custom connector** and paste the server URL. Then sign in.

### Claude Code
```bash
claude mcp add --transport http leadstream https://api.leadstreamapp.com/mcp
```
Then run `/mcp` to sign in.

### Cursor and Grok Bot
Install **LeadStream** from the plugin marketplace (Settings → Plugins), or add a custom remote MCP server with the URL above and choose OAuth sign-in.

### Grok
Go to grok.com/connectors → **New Connector → Custom**, paste the server URL, and sign in.

## Disconnecting

Disconnect in your AI app, or revoke the connection in LeadStream under **Settings → Connected AI apps**. Either way, future access stops.

## Network endpoints

- `https://api.leadstreamapp.com/mcp`: the MCP server
- `https://api.leadstreamapp.com/oauth/*` and `/.well-known/*`: OAuth discovery, authorization and tokens
- `https://leadstreamapp.com/mcp/oauth/authorize`: the LeadStream sign-in and consent page

## Support and policies

- Support: [leadstreamapp.com/support](https://leadstreamapp.com/support) · support@leadstreamapp.com
- Privacy: [leadstreamapp.com/privacy](https://leadstreamapp.com/privacy)
- Terms: [leadstreamapp.com/terms](https://leadstreamapp.com/terms)
