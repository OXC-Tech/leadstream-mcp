# LeadStream for AI assistants

Official connector package for [LeadStream](https://leadstreamapp.com/), the real estate CRM by OXC Tech. It connects your AI assistant to the hosted LeadStream MCP server so it can work in your LeadStream organization on your behalf.

**Server URL:** `https://api.leadstreamapp.com/mcp`
**Authentication:** OAuth 2.0 with PKCE. You sign in with your LeadStream account and approve the connection. No API keys, and nothing to install or run locally.

## What it can do

- **CRM records:** find and manage properties, people, relationships, tags, saved lists, contacts and vendors.
- **Deals and pipeline:** deal workspaces, boards, stages, custom fields and deal finances.
- **Tasks and notes:** create, update and complete tasks; add and edit notes.
- **Team chat:** read conversations you belong to and post as yourself.
- **Texts (SMS):** read your inbox and templates, manage conversations, and send or schedule one-to-one texts after you approve them.
- **Campaigns, sequences and drips:** review, set up and manage follow-up.
- **Calls:** read call history, notes and transcripts.
- **Documents and imports:** list, download and upload attachments; run CSV imports and resolve review items.
- **Dashboards and reports:** KPIs, SMS performance, activity and notifications.
- **Settings and team:** preferences, lead sources, roles, invitations and account setup.
- **Billing:** view usage and your wallet. Admins can change auto-recharge settings.

The exact tool list is served live by the server and grows over time.

## Safety and costs

- **What needs your approval:** sending texts, starting campaigns or sequences that can send them, inviting teammates, sending documents for signature, permanent deletions and extra import charges all wait until a person approves them. If nobody approves, they don't happen.
- **What it costs:** your normal LeadStream usage charges apply. Extra imports and added paid users can cost more. A person has to approve either one before anything is charged.
- **What it can't do:** it can't place phone calls or start the dialer.
- **Access:** it only sees and changes what your role allows, in the LeadStream organization you connect.
- **Your data:** the company that makes your AI app receives what you ask and the LeadStream results needed to answer. We keep a security record of each request for 90 days, without your prompts, contact details, notes or message text. If an admin turns on "Save AI app activity", we also save what the app asks for and what LeadStream sends back for 30 days.

## Setup

### ChatGPT
Install **LeadStream** from the ChatGPT plugin directory, or add a custom connector with the server URL above, then sign in.

### Claude (claude.ai, Desktop, mobile)
Add a custom connector, paste the server URL, and sign in.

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

Remove LeadStream in your AI app, or open **Settings → AI Apps** in LeadStream and disconnect it. It loses access right away.

## Network endpoints

- `https://api.leadstreamapp.com/mcp`: the MCP server
- `https://api.leadstreamapp.com/oauth/*` and `/.well-known/*`: OAuth discovery, authorization and tokens
- `https://leadstreamapp.com/mcp/oauth/authorize`: the LeadStream sign-in and consent page

## Support and policies

- Support: [leadstreamapp.com/support](https://leadstreamapp.com/support) · team@oxctech.com
- Privacy: [leadstreamapp.com/privacy](https://leadstreamapp.com/privacy)
- Terms: [leadstreamapp.com/terms](https://leadstreamapp.com/terms)
