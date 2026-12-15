# Installing the Honeyb MCP server

Instructions for an AI agent (Cline, Claude Code, Cursor, Codex or any MCP client) setting up Honeyb for a user.

Honeyb is a hosted remote MCP server. There is nothing to clone, build, install or run. Setup is one server entry that points at a URL and sends the user's API key.

| | |
| --- | --- |
| Endpoint | `https://platform.honeyb.ai/mcp` |
| Transport | Streamable HTTP |
| Auth header | `Authorization: Bearer <HONEYB_API_KEY>` |
| Key format | starts with `hb_live_` |

## Step 1: get the key

Ask the user for their Honeyb API key. If they have none, send them to https://app.honeyb.ai/auth/developer, where a key is created in a few clicks. Never invent a key, never print it back in chat, and never write it into a project file or a commit.

## Step 2: add the server

### Cline

Open Cline's MCP settings file (`cline_mcp_settings.json`, from the MCP Servers panel, "Configure MCP Servers") and add this entry inside `mcpServers`, with the user's key in place of `hb_live_YOUR_KEY`:

```json
{
  "mcpServers": {
    "honeyb": {
      "type": "streamableHttp",
      "url": "https://platform.honeyb.ai/mcp",
      "headers": {
        "Authorization": "Bearer hb_live_YOUR_KEY"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

This settings file lives in the editor's own storage, outside the project, so the key does not end up in the repository.

Leave `autoApprove` empty, or list only free tools (see the table below). Tools that spend credits should ask the user first.

### Claude Code

`.mcp.json` in the project, reading the key from the environment:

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

### Cursor

`.cursor/mcp.json`:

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

### Codex

`~/.codex/config.toml`:

```toml
[mcp_servers.honeyb]
url = "https://platform.honeyb.ai/mcp"
bearer_token_env_var = "HONEYB_API_KEY"
```

## Step 3: check it works

1. Call `list_engines_and_prices`. It is free and returns the 12 engines and every price. If it answers, setup is done.
2. A 401 with `WWW-Authenticate: Bearer realm="honeyb"` means the key is missing or wrong. Check the `Authorization` header spelling and the `Bearer ` prefix.

## Step 4: first task (optional, spends credits)

Ask the user for a brand name, its website and one question their buyers ask AI. Quote the cost from `list_engines_and_prices` and ask the user to confirm, then call `create_visibility_task` with the engines `chatgpt`, `google_ai_overviews` and `google_ai_mode`. Poll `get_task` until the status is `completed` or `failed`, then call `get_task_results` and `get_task_citations` and report which brands each engine named and which sources it cited.

## Tools

22 tools.

Free (14): `list_engines_and_prices`, `get_balance`, `get_task`, `get_task_summary`, `get_task_results`, `get_task_citations`, `get_task_recommendations`, `export_task`, `get_rank_check`, `get_rank_check_results`, `get_google_serp`, `get_google_ai_overview`, `get_check`, `find_brands_ai_recommends`. `get_check` and `find_brands_ai_recommends` also run without a key.

Spend credits (8): `create_visibility_task`, `create_rank_check`, `get_keyword_volume`, `get_keyword_difficulty`, `get_backlink_summary`, `list_backlinks`, `create_google_serp`, `create_google_ai_overview`.

Full reference: https://www.honeyb.ai/platform/api/mcp
