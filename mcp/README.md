# Connect ChatGPT, Claude, Gemini & Copilot to Fidmatic (MCP)

Fidmatic exposes an OAuth 2.1 + PKCE (`S256`) Streamable HTTP Model Context Protocol (MCP) server so small US CPA firms, independent insurance agencies, and solo/small RIAs can check missing client documents, review new leads, and draft replies inside the AI app they already use. Every client-facing send stays behind explicit human approval gates.

## Live Endpoints & Discovery Manifests

| Resource | URL |
| :--- | :--- |
| Curated Intake MCP (21 tools, recommended) | `https://api.fidmatic.com/mcp/intake` |
| Full Firm Operations MCP | `https://api.fidmatic.com/mcp` |
| MCP Server Card | `https://fidmatic.com/.well-known/mcp/server-card.json` |
| Legacy Discovery Manifest | `https://fidmatic.com/.well-known/mcp.json` |
| OAuth Protected Resource Metadata | `https://fidmatic.com/.well-known/oauth-protected-resource` |
| OAuth Authorization Server Metadata | `https://api.fidmatic.com/.well-known/oauth-authorization-server` |
| Setup Guide | `https://fidmatic.com/connect-ai?utm_source=github&utm_medium=repo&utm_campaign=firm-intake-ops-kit` |
| Claude Directory Listing | `https://claude.ai/directory/fidmatic` |

## Supported MCP Protocol Versions

Streamable HTTP accepts: `2026-07-28`, `2025-11-25`, `2025-06-18`, and `2025-03-26`.

## Starter Prompt Recipes (Once Connected)

1. **CPA missing-doc check:** `"List clients with overdue tax documents and draft a friendly T-3 reminder for my review. Do not send anything yet."`
2. **Insurance quiet-lead triage:** `"Show new quote inquiries waiting over 24 hours and prepare draft replies asking for renewal date and current carrier."`
3. **Weekly approval queue:** `"Summarize every pending drafted reminder and inquiry reply waiting for my approval today."`

## Safety Boundaries

- Client-facing sends require explicit confirmation showing the recipient and drafted message.
- Billing, domain, and DNS controls stay locked inside Fidmatic.
- Social Security numbers are masked and raw document contents are not returned in Claude connector lookups.
- Does not provide tax, legal, investment, or insurance coverage advice.

See live plan details (Free `$0` for 5 clients/year and 14-day full-product window; paid plans with unlimited clients) at [fidmatic.com/pricing](https://fidmatic.com/pricing?utm_source=github&utm_medium=repo&utm_campaign=firm-intake-ops-kit).
