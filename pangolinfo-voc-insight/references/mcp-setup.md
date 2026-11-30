# Connect Pangolinfo MCP servers

This skill calls hosted remote MCP servers over Streamable HTTP. There is nothing to compile or run locally unless the client cannot speak remote HTTP.

Get a Permanent API Key first: sign up at [Pangolinfo](https://www.pangolinfo.com/), then open the [Console](https://tool.pangolinfo.com/) → Profile → API Key and copy the Permanent Key. Official materials also describe a Free plan with 60 credits per month and no credit card required; confirm the current allowance in the Console. You can also exchange email and password for a long-lived token via the [Auth API](https://docs.pangolinfo.com/en-api-reference/authApi/authApi).

Prefer a header:

```http
Authorization: Bearer <YOUR_PANGOLINFO_API_KEY>
```

If a client cannot set custom headers, the hosted VOC endpoint accepts `?api_key=<YOUR_PANGOLINFO_API_KEY>` on the URL. Prefer the header when the client supports it — a key in the URL is more likely to appear in logs and history.

Never commit a real key. After you change a key, reconnect or restart the MCP session; most clients do not hot-reload credentials. A health check for the VOC server is available at `https://voc.pangolinfo.com/health`.

## Which URL to add

| Need | MCP URL | Suggested server name | Start here |
| --- | --- | --- | --- |
| Brand social listening, sentiment, share of voice, risk, source posts | `https://voc.pangolinfo.com/mcp` | `pangolinfo-voc` | `social_capabilities`, `get_context`, `get_billing_rules` |
| TikTok Shop, Walmart, Costco, Best Buy, Sam’s Club, Target, or Naver Shopping product reviews / product details | `https://mcp.pangolinfo.com/mcp` | `pangolinfo` | `pangolinfo_capabilities` (if listed), then `collect_ecommerce_data` |

Many VOC workflows need **both** servers. They share one API Key, but they are not interchangeable:

- `voc.pangolinfo.com` does not collect Walmart or TikTok Shop reviews.
- `mcp.pangolinfo.com` does not expose the social VOC catalog. Official Pangolinfo MCP docs state that social media, V3 APIs, asynchronous submission, callbacks, and job polling are outside that tool catalog.

The official VOC landing page lists these remote Streamable HTTP clients: Claude Code, Cursor, Cline, Windsurf, Codex, Hermes, and OpenClaw. Do not claim ChatGPT is a supported official remote MCP client. The [Pangolinfo MCP client setup guide](https://docs.pangolinfo.com/en-help-center/mcp/agents) also documents Gemini for `https://mcp.pangolinfo.com/mcp`; that guide is written for the general Pangolinfo MCP, not as a VOC Insight client list.

Placeholder configs for the clients below live in [../examples/](../examples/).

## Cursor

Config locations:

- Project: `.cursor/mcp.json`
- Global: `~/.cursor/mcp.json` (macOS/Linux) or `%USERPROFILE%\.cursor\mcp.json` (Windows)

```json
{
  "mcpServers": {
    "pangolinfo-voc": {
      "url": "https://voc.pangolinfo.com/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_PANGOLINFO_API_KEY>"
      }
    },
    "pangolinfo": {
      "url": "https://mcp.pangolinfo.com/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_PANGOLINFO_API_KEY>"
      }
    }
  }
}
```

Cursor infers HTTP transport from `url`. Refresh the Settings → MCP panel or restart Cursor.

## Claude Code

Config locations:

- Project: `.mcp.json` in the project root
- User: `~/.claude.json` (macOS/Linux) or `%USERPROFILE%\.claude.json` (Windows)

Claude Code requires `"type": "http"`. Without it, the client may treat the entry as stdio and fail.

```json
{
  "mcpServers": {
    "pangolinfo-voc": {
      "type": "http",
      "url": "https://voc.pangolinfo.com/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_PANGOLINFO_API_KEY>"
      }
    },
    "pangolinfo": {
      "type": "http",
      "url": "https://mcp.pangolinfo.com/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_PANGOLINFO_API_KEY>"
      }
    }
  }
}
```

Restart with `/exit` and relaunch `claude`, or open a new session.

## Cline (VS Code)

Open the command palette and run **Cline: Open MCP Settings**. Cline uses `transportType` with the full value `streamableHttp`.

```json
{
  "mcpServers": {
    "pangolinfo-voc": {
      "transportType": "streamableHttp",
      "url": "https://voc.pangolinfo.com/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_PANGOLINFO_API_KEY>"
      }
    }
  }
}
```

Typical settings paths: macOS `~/Library/Application Support/Code/User/globalStorage/saoudrizwan.claude-dev/settings/cline_mcp_settings.json`; Linux `~/.config/Code/User/globalStorage/saoudrizwan.claude-dev/settings/cline_mcp_settings.json`; Windows `%APPDATA%\Code\User\globalStorage\saoudrizwan.claude-dev\settings\cline_mcp_settings.json`.

## Windsurf

Config: `~/.codeium/windsurf/mcp_config.json` (macOS/Linux) or `%USERPROFILE%\.codeium\windsurf\mcp_config.json` (Windows). Windsurf uses `serverUrl` instead of `url`.

```json
{
  "mcpServers": {
    "pangolinfo-voc": {
      "serverUrl": "https://voc.pangolinfo.com/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_PANGOLINFO_API_KEY>"
      }
    }
  }
}
```

## Codex CLI

Config: `~/.codex/config.toml` (TOML, not JSON).

```toml
[mcp_servers.pangolinfo-voc]
url = "https://voc.pangolinfo.com/mcp"

[mcp_servers.pangolinfo-voc.headers]
Authorization = "Bearer <YOUR_PANGOLINFO_API_KEY>"
```

## Hermes

Hermes uses a top-level `servers` object and a structured `auth` field. Config may be edited in Settings → Integrations → MCP Servers or in `~/.hermes/mcp.json`.

```json
{
  "servers": {
    "pangolinfo-voc": {
      "url": "https://voc.pangolinfo.com/mcp",
      "auth": {
        "type": "bearer",
        "token": "<YOUR_PANGOLINFO_API_KEY>"
      }
    }
  }
}
```

## OpenClaw

Config: `~/.openclaw/config.json`. OpenClaw uses `endpoint` plus `apiKey` and builds the Bearer header itself.

```json
{
  "mcpServers": {
    "pangolinfo-voc": {
      "endpoint": "https://voc.pangolinfo.com/mcp",
      "apiKey": "<YOUR_PANGOLINFO_API_KEY>"
    }
  }
}
```

## Clients that cannot speak remote HTTP

If the client only launches local stdio servers, use the stdio bridge at [Pangolin-spg/voc-insight-mcp](https://github.com/Pangolin-spg/voc-insight-mcp). It forwards tool discovery and calls to `https://voc.pangolinfo.com/mcp`. It does not implement its own scraper or sentiment model, and it does not automatically retry failed tool calls.

## Troubleshooting

- Empty tool list: check the URL, confirm you used a Permanent Key, and fully restart or reconnect the client.
- 401 / AUTH: the key is missing, wrong, or the session was not reconnected after a change. Do not keep retrying the same bad key.
- Timeout reaching `mcp.pangolinfo.com` or `voc.pangolinfo.com`: check proxy or VPN connectivity.
- Field-name errors: copy the snippet for that client (`url` vs `serverUrl` vs `endpoint`; `type` vs `transportType`).
- Connected only one server: social questions will fail without VOC Insight MCP; Walmart / TikTok Shop / other marketplace reviews will fail without Pangolinfo MCP.

More client detail for the general Pangolinfo MCP is in the [Client Setup](https://docs.pangolinfo.com/en-help-center/mcp/agents) and [Quick start](https://docs.pangolinfo.com/en-help-center/mcp/quickstart) docs. Use those field names, but point social VOC at `https://voc.pangolinfo.com/mcp`.
