# AI Council MCP

Connect any MCP host (Claude.ai custom connectors, Claude Desktop, Claude Code, Cursor, Windsurf) to the AI Council. Summon a multi-model debate from anywhere.

The server is hosted by Salvus AI. **Nothing to install.** Just paste a URL.

---

## What you get

Two MCP tools exposed by the hosted server at `https://ai-council-rho.vercel.app/api/connect/mcp`:

| Tool | What it does |
| --- | --- |
| `list_council_models` | Returns the full catalog of frontier models (GPT 5.5, Opus 4.7, Gemini 3.1 Pro, Grok 4.3, Sonar, plus cheaper Sonnet / Flash / o4-mini variants) and the default 5-model panel. The host LLM calls this first so it knows what to pick. |
| `run_council` | Runs the council on a question. Pass `modelIds` to choose your panel, plus optional `mode` (`open-debate`, `role-council`, `business-council`). Returns the Decision Brief plus each model's individual phase 1 and phase 2 transcripts. |

Whichever AI you're talking to (Claude, Cursor's model, ChatGPT, etc.) calls these tools, so it picks the panel. If you want a specific lineup, just tell your assistant — *"Use the council with GPT 5.5, Opus 4.7, and Gemini 3.1 Pro on the panel."*

---

## Setup

### Claude.ai (web or desktop) — Custom Connectors

1. Open **Settings → Connectors → Add custom connector**
2. **Name:** `AI Council`
3. **Remote MCP server URL:** `https://ai-council-rho.vercel.app/api/connect/mcp`
4. Leave **OAuth Client ID / Secret blank** — the server registers Claude.ai automatically via Dynamic Client Registration
5. Click **Add**

Click the new connector. Claude.ai will pop a browser window to `https://ai-council-rho.vercel.app/api/connect/authorize`. Sign into Salvus AI (Google or email), click **Authorize**, and you're done. Claude.ai stores a 30-day OAuth token; it'll refresh by re-prompting when it expires.

Then in a conversation, just say:

> Ask the AI Council whether we should ship the new pricing this quarter. Put GPT 5.5, Opus 4.7, and Gemini 3.1 Pro on the panel.

### Claude Desktop — via `mcp-remote` bridge

Claude Desktop only speaks stdio. Use [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) to bridge:

Edit `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or the equivalent:

```json
{
  "mcpServers": {
    "ai-council": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://ai-council-rho.vercel.app/api/connect/mcp"]
    }
  }
}
```

Restart Claude Desktop. First tool call opens your browser for OAuth sign-in.

### Claude Code — CLI

```sh
claude mcp add ai-council -- npx -y mcp-remote https://ai-council-rho.vercel.app/api/connect/mcp
```

First tool call opens your browser.

### Cursor / Windsurf — Streamable HTTP

`mcp.json`:

```json
{
  "mcpServers": {
    "ai-council": {
      "url": "https://ai-council-rho.vercel.app/api/connect/mcp"
    }
  }
}
```

First request bounces to the browser for OAuth.

---

## How auth works

OAuth 2.1 with PKCE per the MCP spec:

1. Client hits `/api/connect/mcp` with no token → 401 + `WWW-Authenticate` pointing at `/.well-known/oauth-protected-resource`
2. Client fetches that → finds the auth server (us)
3. Client fetches `/.well-known/oauth-authorization-server` → finds `/authorize`, `/token`, `/register` endpoints
4. Client `POST /register` → gets `client_id` (no DB persistence, all stateless JWT)
5. Client opens `/authorize?client_id=...&code_challenge=...` in the user's browser
6. User signs into Salvus (Google or email), clicks Authorize on the consent screen
7. We `302` back to the client's `redirect_uri?code=<jwt>`
8. Client `POST /token` with code + PKCE verifier → gets a 30-day access token
9. Client uses that as `Authorization: Bearer ...` on every MCP call

Tokens are self-signed JWTs (HS256). Nothing is stored in your account except the council runs the host LLM triggers.

---

## Pricing

The MCP server runs against your subscription. Each `run_council` call counts as one run.

| Plan | Runs / month | MCP / API access |
| --- | --- | --- |
| Free | 3 | not eligible |
| Council ($20) | 20 | not eligible |
| Council Pro ($49) | 60 | yes ($0.50 / run over quota) |
| Council Max ($129) | 200 | yes ($0.50 / run over quota) |

See [pricing](https://ai-council-rho.vercel.app/pricing) for the full breakdown.

---

## Source

This repo is documentation only. The MCP server itself lives in the AI Council Next.js app (private):

- `app/api/connect/[transport]/route.ts` — the streamable-HTTP MCP endpoint (mcp-handler + @modelcontextprotocol/sdk)
- `app/api/connect/{authorize,token,register}/route.ts` — OAuth 2.1 endpoints
- `app/.well-known/oauth-{protected-resource,authorization-server}/route.ts` — RFC 9728 + RFC 8414 metadata
- `lib/mcp-oauth.ts` — JWT signing + PKCE verification

---

## Support

- MCP install issues: [open an issue](https://github.com/john-salvus-ai/ai-council-mcp/issues)
- Billing / account: `hello@salvus-ai.com`
- App: [https://ai-council-rho.vercel.app](https://ai-council-rho.vercel.app)

Built by [Salvus AI](https://salvus-ai.com).
