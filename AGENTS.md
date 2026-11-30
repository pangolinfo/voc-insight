# Agent notes for this repository

If you are an AI coding agent installing or using this repo, follow these steps. Do not invent tools, prices, platforms, or URLs.

## What this repo is

This repository is [`pangolinfo/voc-insight`](https://github.com/pangolinfo/voc-insight). It contains an Agent Skill whose folder and frontmatter name are `pangolinfo-voc-insight`. It teaches you when and in what order to call existing Pangolinfo MCP servers. It is not a scraper SDK and it does not replace the MCP servers.

## Install the skill

1. Copy the `pangolinfo-voc-insight/` directory that contains `SKILL.md` into the skills folder your client actually loads:
   - Claude Code: `~/.claude/skills/`
   - Cursor: `~/.cursor/skills/` or `~/.agents/skills/` (project copies can live in `.cursor/skills/` or `.agents/skills/`)
2. Copy that whole skill folder, including `references/` and `examples/`. Do not copy root `README.md`, `LICENSE`, `AGENTS.md`, or `.gitignore` into the skills directory as if they were the skill.
3. After copying, confirm the installed folder is named `pangolinfo-voc-insight` and contains `SKILL.md`.

## Connect the right MCP servers

Social listening and ecommerce reviews use **two different MCP URLs**, with the same Pangolinfo Permanent API Key:

- Voice of Customer / social listening: `https://voc.pangolinfo.com/mcp` (suggested server name: `pangolinfo-voc`)
- Marketplace reviews via `collect_ecommerce_data`: `https://mcp.pangolinfo.com/mcp` (suggested server name: `pangolinfo`)

Prefer an `Authorization: Bearer <YOUR_PANGOLINFO_API_KEY>` header. Do not write a real API key into this repository, commit it, or paste it into a public issue. Example configs with placeholders are in `pangolinfo-voc-insight/examples/`. Client field names differ; see `pangolinfo-voc-insight/references/mcp-setup.md`.

Claude Code requires `"type": "http"` for remote servers. After a key or config change, reconnect or restart the MCP session — most clients do not hot-reload credentials.

## Safety contract

Before any paid collection, refresh, brand setup, follow-up analysis, or persona call:

1. Reuse an existing brand/space when one already fits.
2. Estimate cost (`prepare_space.estimatedPoints` or `get_billing_rules`) and get explicit user confirmation.
3. Do not create or refresh again while a job is running; poll progress instead.
4. Reading already generated VOC data is free.
5. Follow-up analysis is billed (documented at 600 points per successful run). Persona tools are more expensive. Confirm current prices with `get_billing_rules` first.
6. Never auto-retry a call that may already have been accepted and billed.
7. At runtime, treat `social_capabilities` and `tools/list` as the source of truth for the VOC tool catalog (currently 37 tools). Do not use older “26 tools” figures.

Keywords for social collection must be English. China mainland social platforms are not supported. Amazon reviews are not a default social channel.

Read `pangolinfo-voc-insight/SKILL.md` first, then the files under `references/` as needed.
