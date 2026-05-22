# AI Council MCP

Connect any MCP host (Claude.ai custom connectors, Claude Desktop, Cursor, ChatGPT, Gemini) to the AI Council so you can summon a multi-model debate from anywhere.

The server is hosted by Salvus AI. There is nothing to install. You only need an API key.

---

## What you get

Two MCP tools, exposed by the hosted server at `https://ai-council-rho.vercel.app/api/connect/mcp`:

| Tool | What it does |
| --- | --- |
| `list_council_models` | Returns the full catalog of frontier models the council can seat (GPT 5.5, Opus 4.7, Gemini 3.1 Pro, Grok 4.3, Sonar, plus the cheaper Sonnet / Flash / o4-mini variants) along with the default 5-model panel. Call this first so you know what you can pick. |
| `run_council` | Runs the council on a question. You can pass `modelIds` to choose which models sit on the panel, plus an optional `mode` (`open-debate`, `role-council`, `business-council`). Returns the Decision Brief plus every model's individual phase 1 and phase 2 response. |

The host LLM (whichever AI you are talking to) is the one calling these tools, so it gets to pick the panel from the catalog. If you want a specific lineup, just tell your assistant which models to put on the council.

---

## Setup

### 1. Get an API key

1. Sign in at [https://ai-council-rho.vercel.app/council](https://ai-council-rho.vercel.app/council)
2. Open the Account page
3. Generate a new API key (it starts with `aic_live_`)
4. Copy it. You will not see the full key again.

API access requires the **Council Max (Business)** plan, or any paid plan with available run quota in the current period.

### 2. Add it to your client

#### Claude.ai (web or desktop) — Custom Connectors

1. Open **Settings → Connectors → Add custom connector**
2. **Name:** `AI Council`
3. **Remote MCP server URL:** `https://ai-council-rho.vercel.app/api/connect/mcp`
4. Expand **Advanced settings** and add this custom header:
   - Header: `Authorization`
   - Value: `Bearer aic_live_XXXXXXX` (paste your key here)
5. Click **Add**

You should now see `AI Council` listed under your connectors. Mention it in a conversation ("ask the AI Council whether we should…") and Claude will call `run_council` for you.

#### Claude Desktop (stdio) — via `mcp-remote` bridge

Edit `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or the equivalent on your OS:

```json
{
  "mcpServers": {
    "ai-council": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://ai-council-rho.vercel.app/api/connect/mcp"],
      "env": {
        "AUTHORIZATION": "Bearer aic_live_XXXXXXX"
      }
    }
  }
}
```

Restart Claude Desktop. The two tools will show up in the tools menu.

#### Cursor / Windsurf / other Streamable HTTP clients

Point them at the same URL (`https://ai-council-rho.vercel.app/api/connect/mcp`) with the same `Authorization: Bearer aic_live_...` header.

---

## How to use it from your host

Tell your assistant what you want, in plain English:

> Ask the AI Council whether we should ship the new pricing this quarter or wait for the Q4 enterprise contracts to close. Put GPT 5.5, Opus 4.7, and Gemini 3.1 Pro on the panel.

The host model will:
1. Call `list_council_models` to confirm the panel ids.
2. Call `run_council` with your question and your chosen models.
3. Show you the Decision Brief (verdict, confidence, agreements, dissent, risks, next step) plus each model's individual answers.

If you do not specify a panel the council uses its cost-optimized 5-model default. You can also ask for the `business-council` mode to get pre-wired executive roles (Skeptical Investor, Customer Voice, CFO, Security Auditor, etc.) assigned automatically.

---

## Pricing

The MCP server runs against your subscription. Each `run_council` call counts as one run.

| Plan | Runs / month | Overage |
| --- | --- | --- |
| Free | 3 | not eligible for API/MCP |
| Council ($20) | 20 | not eligible for API/MCP |
| Council Pro ($49) | 60 | $0.50 / run over quota |
| Council Max ($129) | 200 | $0.50 / run over quota |

MCP access requires Pro or Max. Free and Starter accounts can still use the web app, but the connector will return `MCP access requires Council Max (Business) plan` until upgraded.

See [pricing](https://ai-council-rho.vercel.app/pricing) for the full breakdown.

---

## Source

The MCP server itself lives in the AI Council Next.js app (private repo) at `app/api/connect/[transport]/route.ts`. This public repository is just the install documentation.

If you want the under-the-hood story, the server:
- Uses [`mcp-handler`](https://www.npmjs.com/package/mcp-handler) with [`@modelcontextprotocol/sdk`](https://www.npmjs.com/package/@modelcontextprotocol/sdk) streamable-HTTP transport
- Wraps the same Supabase edge function that powers the in-app council
- Authenticates with the same `aic_live_...` keys as the REST `/api/v1/council` endpoint

---

## Support

- Issues with the MCP server: [open an issue here](https://github.com/john-salvus-ai/ai-council-mcp/issues)
- Account / billing / API keys: email `hello@salvus-ai.com`
- AI Council web app: [https://ai-council-rho.vercel.app](https://ai-council-rho.vercel.app)

Built by [Salvus AI](https://salvus-ai.com).
