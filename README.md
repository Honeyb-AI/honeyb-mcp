# Honeyb MCP server

[![mcptry](https://mcptry.com/badge/ai.honeyb/honeyb)](https://mcptry.com/servers/ai.honeyb/honeyb)

Turn any AI agent into an SEO and AI visibility expert. Real answers from the live AI apps your buyers use, not model APIs.

Honeyb asks ChatGPT, Gemini, Claude, Perplexity, Grok, Google AI Mode, Google AI Overviews, DeepSeek, Copilot, Naver AI Briefing, Naver AI Mode and ERNIE the questions your buyers ask, and reads which brands and sources each answer names. It also checks Google rankings, Google result pages and AI Overviews, keyword volume and difficulty, and backlinks.

This is a hosted remote server. There is no code to install or run. Add one URL to Claude Code, Cursor, Codex or any MCP client and send your Honeyb API key. This repository holds the setup guide and the registry entry, `server.json`.

## Features

- **AI search visibility on 12 engines.** Ask ChatGPT, Google AI Mode, Google AI Overviews, Gemini, Claude, Perplexity and 6 more the questions your buyers ask. Every answer comes from the live app, not a model API.
- **Brand mentions, competitors and sentiment.** See whether each answer names your brand, which competitors it names beside you, and how it talks about you.
- **Every cited source.** Get each page an engine cited, with its domain, its position and whether the citing answer named your brand.
- **Google rank tracking.** Check up to 1,000 keywords at once, at any Google location, with SERP features and whether the AI Overview cites your domain.
- **Live Google result pages and AI Overviews** for any keyword and location.
- **Keyword volume and difficulty** for a list of keywords.
- **Backlinks.** A domain's backlink totals and the list of links pointing at it.
- **Built for agents.** 22 tools with MCP annotations. The agent can quote the cost before it spends, and failed answers are never charged.
- **One URL, one key.** A hosted remote server over Streamable HTTP. Nothing to install.

## Best for

- SEO and GEO teams tracking how AI search engines describe their brand.
- Agencies reporting AI search visibility and Google rankings for clients.
- Content teams finding the pages AI engines cite, so they know where to earn a mention.
- Developers building AI visibility dashboards, reports and agents.

## Try asking your agent

- "Which brands does ChatGPT recommend for project management software, and which pages does it cite?"
- "Compare how Gemini, Perplexity and Google AI Mode answer our top 20 buyer questions."
- "Where do we rank on Google for these 200 keywords, and which AI Overviews cite us?"
- "Find the keyword volume and difficulty for these terms, then list the backlinks of the top-ranking competitor."

| | |
| --- | --- |
| Endpoint | `https://platform.honeyb.ai/mcp` |
| Transport | Streamable HTTP, stateless, one JSON-RPC message per request |
| Auth | `Authorization: Bearer hb_live_...` |
| Registry name | `ai.honeyb/honeyb` |
| Docs | https://www.honeyb.ai/platform/api/mcp |

## Get a key

Create a key at https://app.honeyb.ai/auth/developer. Keys start with `hb_live_`.

Keep the key in the `HONEYB_API_KEY` environment variable. The configs below read it from there (VS Code asks for it once instead), so the key never sits in a file.

```bash
export HONEYB_API_KEY="hb_live_..."
```

## Set it up

### Claude Code

Add this to `.mcp.json` in your project:

```json
{
  "mcpServers": {
    "honeyb": {
      "type": "http",
      "url": "https://platform.honeyb.ai/mcp",
      "headers": { "Authorization": "Bearer ${HONEYB_API_KEY}" }
    }
  }
}
```

Or add it from the terminal:

```bash
claude mcp add --transport http --scope project honeyb https://platform.honeyb.ai/mcp --header 'Authorization: Bearer ${HONEYB_API_KEY}'
```

### Cursor

Add this to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "honeyb": {
      "url": "https://platform.honeyb.ai/mcp",
      "headers": { "Authorization": "Bearer ${env:HONEYB_API_KEY}" }
    }
  }
}
```

Or install it in one click: [Add to Cursor](https://cursor.com/en/install-mcp?name=honeyb&config=eyJ1cmwiOiJodHRwczovL3BsYXRmb3JtLmhvbmV5Yi5haS9tY3AiLCJoZWFkZXJzIjp7IkF1dGhvcml6YXRpb24iOiJCZWFyZXIgJHtlbnY6SE9ORVlCX0FQSV9LRVl9In19). The link writes the config above, and Cursor reads the key from `HONEYB_API_KEY`.

### Codex

Add this to `~/.codex/config.toml`:

```toml
[mcp_servers.honeyb]
url = "https://platform.honeyb.ai/mcp"
bearer_token_env_var = "HONEYB_API_KEY"
```

### VS Code

Add this to `.vscode/mcp.json`. VS Code asks for the key once and stores it securely:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "honeyb-api-key",
      "description": "Honeyb API key",
      "password": true
    }
  ],
  "servers": {
    "honeyb": {
      "type": "http",
      "url": "https://platform.honeyb.ai/mcp",
      "headers": { "Authorization": "Bearer ${input:honeyb-api-key}" }
    }
  }
}
```

### Gemini CLI

Add this to `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "honeyb": {
      "httpUrl": "https://platform.honeyb.ai/mcp",
      "headers": { "Authorization": "Bearer $HONEYB_API_KEY" }
    }
  }
}
```

### Any other MCP client

Connect to `https://platform.honeyb.ai/mcp` over Streamable HTTP and send `Authorization: Bearer <your key>` with every request. `initialize` and `tools/list` answer without a key, so a client can discover all 22 tools before it is set up. Tool calls need the key, except the two free lookups `find_brands_ai_recommends` and `get_check`. A tool call that needs a key and has none gets a 401 with a `WWW-Authenticate: Bearer realm="honeyb"` challenge.

### Let your agent set it up

Paste this prompt into Claude Code, Cursor or Codex. It holds no key. The agent adds the server, reads the key from the environment and runs a first task.

```text
Set up the Honeyb API in this project and run a first task.
My Honeyb API key is in the HONEYB_API_KEY environment variable. Read it from there every time. Never write the key into a file, a commit or this chat.
1. Add the Honeyb MCP server at https://platform.honeyb.ai/mcp (streamable HTTP) with the header "Authorization: Bearer" followed by the value of HONEYB_API_KEY.
- Claude Code: add a "honeyb" server to .mcp.json with "type": "http", "url": "https://platform.honeyb.ai/mcp" and "headers": { "Authorization": "Bearer ${HONEYB_API_KEY}" }
- Cursor: add a "honeyb" server to .cursor/mcp.json with "url": "https://platform.honeyb.ai/mcp" and "headers": { "Authorization": "Bearer ${env:HONEYB_API_KEY}" }
- Codex: add [mcp_servers.honeyb] to ~/.codex/config.toml with url = "https://platform.honeyb.ai/mcp" and bearer_token_env_var = "HONEYB_API_KEY"
2. Call list_engines_and_prices and show me the engines.
3. Ask me for my brand name, my website and one question my buyers ask AI. Ask me to confirm, because it spends credits, then call create_visibility_task with that brand, that question as the prompt, and the engines chatgpt, google_ai_overviews and google_ai_mode.
4. Poll get_task until the status is completed or failed.
5. Call get_task_results and get_task_citations, then tell me which brands each engine named and which sources it cited.
```

## Tools

Twenty-two tools. Eight spend credits; the fourteen that read, list, poll or look up are free. `list_engines_and_prices` lets the agent quote the cost before it spends anything, and `get_balance` shows what the balance leaves. The task, rank check, keyword, backlink and Google tools run the same operations as the REST API, on the same key, and every tool carries MCP annotations (`readOnlyHint` true on the free tools).

| Tool | What it does | Credits |
| --- | --- | --- |
| `list_engines_and_prices` | Lists the engines, every live operation, its price and its limits, so the agent can quote a cost before it spends. | Free |
| `get_balance` | Returns the account's prepaid credit balance, so the agent can check it before a large task. | Free |
| `create_visibility_task` | Asks the engines you pick a set of prompts about a brand and reads every answer: whether the brand is named, the competitors beside it, the sentiment and the pages cited. | Spends credits |
| `get_task` | Returns a task's status, its answer counts and the credits held and charged. | Free |
| `get_task_summary` | Returns a task's totals: how often answers name and recommend the brand, its rank and sentiment, per engine and per prompt, the brands named most and the domains cited most. | Free |
| `get_task_results` | Returns every answer, one row per prompt and engine, with the brand and competitor mentions and the sentiment. | Free |
| `get_task_citations` | Returns every page the engines cited, with its domain, classification, position and whether the citing answer named the brand. | Free |
| `get_task_recommendations` | Returns up to five concrete next steps for a finished task, drawn from its own answers: content gaps, source gaps, engine gaps and tone risks. | Free |
| `export_task` | Returns a download link to every answer of a task as an xlsx or csv spreadsheet. | Free |
| `create_rank_check` | Checks where a domain ranks on Google for up to 1,000 keywords, with the AI Overview citation. | Spends credits |
| `get_rank_check` | Returns a rank check's status and keyword counts. | Free |
| `get_rank_check_results` | Returns one row per keyword: position, ranking URL, SERP features and whether the AI Overview cited the domain. | Free |
| `get_keyword_volume` | Returns Google search volume for a list of keywords. | Spends credits |
| `get_keyword_difficulty` | Returns Google keyword difficulty for a list of keywords. | Spends credits |
| `get_backlink_summary` | Returns a domain's backlink totals. | Spends credits |
| `list_backlinks` | Lists the backlinks pointing at a domain. | Spends credits |
| `create_google_serp` | Fetches a live Google result page for a keyword and location. | Spends credits |
| `get_google_serp` | Returns a Google result page that was requested. | Free |
| `create_google_ai_overview` | Fetches the Google AI Overview for a keyword, with the pages it cites. | Spends credits |
| `get_google_ai_overview` | Returns an AI Overview that was requested. | Free |
| `get_check` | Reads the progress and results of an AI visibility check by its `check_id`. Runs without a key. | Free |
| `find_brands_ai_recommends` | Looks up which brands ChatGPT named for real buying questions in a category, from dated captures, with the pages it cited. Runs without a key. | Free |

## Engines and prices

Twelve engines: ChatGPT (`chatgpt`), Gemini (`gemini`), Claude (`claude`), Perplexity (`perplexity`), Grok (`grok`), Google AI Mode (`google_ai_mode`), Google AI Overviews (`google_ai_overviews`), DeepSeek (`deepseek`), Copilot (`copilot`), Naver AI Briefing (`naver_ai_briefing`), Naver AI Mode (`naver_ai_mode`) and ERNIE (`ernie`). All twelve are captured from the live apps and search pages people use, not from model APIs, with no memory and no personalization.

Raw is the answer text and every source it cited. Enriched is the same answer read into the brands detected, the competitors named, the sentiment and every source classified.

Tool calls spend the same prepaid credits at the same prices as the REST API. Failed answers and unmeasured keywords are never charged, and credits do not expire. Live prices: https://www.honeyb.ai/platform/api/pricing, or ask the agent to call `list_engines_and_prices`.

## Limits

- Up to 300 prompts a task, each up to 500 characters, on any engine.
- Up to 10 competitors a task, always counted when named.
- Up to 1,000 keywords a rank check, at any Google location code, from a country down to a city.
- AI answers are requested for the country, state or city you set with `location_code` (`find_location` looks one up by name), at the finest level each engine supports. Without one, the United States is used. Gemini and the two Naver engines serve only some countries, and ERNIE takes no location.
- 3,000 requests an hour per key, shared with the REST API.
- Results are kept 30 days after submission.

## Links

- MCP server docs: https://www.honeyb.ai/platform/api/mcp
- Honeyb API: https://www.honeyb.ai/platform/api
- Pricing: https://www.honeyb.ai/platform/api/pricing
- Privacy policy: https://www.honeyb.ai/privacy-policy
- Terms of service: https://www.honeyb.ai/terms-of-service
- Contact: hello@honeyb.ai

## About this repository

The server runs at `platform.honeyb.ai`, so this repository holds no server code. `server.json` is the entry Honeyb publishes to the official MCP Registry under `ai.honeyb/honeyb`. Open an issue here or write to hello@honeyb.ai with questions.
