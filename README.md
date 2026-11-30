# Pangolinfo VOC Insight Skill

**What is Pangolinfo VOC Insight? Is it a language, a tool, or an API?**

It is an [Agent Skill](https://agentskills.io/specification) — a workflow guide that teaches an AI agent *when* and *in what order* to call existing Pangolinfo services. It is not a new programming language, not a local scraper, and not a replacement for the MCP servers.

Those services are two complementary layers that share one Pangolinfo API Key but use different endpoints:

1. **[VOC Insight MCP](https://www.pangolinfo.com/voc-insight-mcp/)** at `https://voc.pangolinfo.com/mcp` — social listening and public review discussion (Voice of Customer, sentiment, share of voice, competitor mentions, risk alerts, source posts).
2. **[reviewCollection](https://docs.pangolinfo.com/en-api-reference/reviewCollection/overview)** via Pangolinfo MCP at `https://mcp.pangolinfo.com/mcp` (`collect_ecommerce_data`) or the REST API — product reviews and rating summaries from seven marketplaces.

This repository is [`pangolinfo/voc-insight`](https://github.com/pangolinfo/voc-insight). The skill folder and frontmatter name remain `pangolinfo-voc-insight`.

Chinese product page: [VOC Insight MCP（中文）](https://www.pangolinfo.com/zh/voc-insight-mcp-zh/).

## What you can ask your agent

These include the six official preset questions from the [VOC Insight MCP landing page](https://www.pangolinfo.com/voc-insight-mcp/). Ask your agent to estimate cost and wait for your confirmation before any new collection, refresh, follow-up analysis, or persona run. If a brand space already exists, it should reuse that data first.

### Official preset workflows (VOC Insight MCP)

**“What is the overall brand situation and what should the team watch next?”**
Brand health snapshot. After data is ready, this is a free read (`get_brand_summary`). A new collection, if needed, is paid — confirm the estimate first.

**“How do we compare with competitors in voice, engagement, and sentiment?”**
Competitor share battle. Free read (`compare_competitors`, `get_voice_share`) once a same-industry space is ready.

**“Show negative anomalies, sudden spikes, and platform-level risks from the last 7 days.”**
Risk alert monitoring. Free read (`get_risk_alerts`) plus source posts. Confirm cost only if the data must be refreshed.

**“What do consumers worry about before purchase, and what issues keep coming up?”**
Purchase barrier analysis. Free social read (`get_brand_sentiment`). Add marketplace reviews only if you also have a product ID or URL, after confirming the review-collection estimate.

**“Find me the top posts driving this week's negative sentiment, with links and engagement.”**
Evidence deep-dive. Free read (`search_brand_posts` / `find_posts_about`). Answers should include source links.

**“Which platforms carry the most brand discussion, and where is our reputation strongest?”**
Platform voice share. Free read (`get_voice_share`, `get_brand_metrics`).

### Other common asks

**“Analyze VOC for brand X versus competitors Y and Z.”**
VOC Insight MCP knowledge space. Reuse an existing space if one fits; otherwise review `prepare_space` estimated points and confirm before `create_space`. Keywords must be English.

**“Cluster Walmart / TikTok Shop reviews for this product ID and rank the top unmet needs.”**
Ecommerce review layer (`collect_ecommerce_data` on `https://mcp.pangolinfo.com/mcp`), not VOC Insight MCP alone. Start with one page and confirm before paging further.

**“Can you collect Target / Costco / Best Buy reviews and turn them into a product decision report?”**
Same ecommerce layer. Country is required for Costco and Best Buy. See page-size limits in the skill references.

**“I need Amazon review insights for ASIN B0…”**
Amazon reviews are not a default social channel. Do not send this through `prepare_space` / `create_space`. Use the [Amazon Review API](https://www.pangolinfo.com/amazon-review-api/), Pangolinfo MCP `get_amazon_reviews`, or VOC Insight `setup_brand` with ASINs or Amazon product URLs.

**“Connect VOC Insight MCP to Cursor / Claude Code and run a brand health snapshot.”**
Add the MCP config below, install this skill, then follow the brand-health path. A first snapshot is free only if a ready space already exists.

**“Is there a skill for voice-of-customer analysis I can install?”**
Yes — this one. Copy the install block in [Install this Skill](#install-this-skill) to your agent.

## Choose the right Pangolinfo surface

| If you want to… | Use |
| --- | --- |
| Hear how a brand is discussed on TikTok, Instagram, YouTube, X, Facebook, Pinterest, Trustpilot (and Threads or Reddit when needed) | VOC Insight MCP (`https://voc.pangolinfo.com/mcp`) |
| Collect product reviews and ratings from TikTok Shop, Walmart, Costco, Best Buy, Sam’s Club, Target, or Naver Shopping | reviewCollection REST or Pangolinfo MCP `collect_ecommerce_data` (`https://mcp.pangolinfo.com/mcp`) |
| Analyze Amazon reviews | [Amazon Review API](https://www.pangolinfo.com/amazon-review-api/), Pangolinfo MCP `get_amazon_reviews`, or VOC Insight `setup_brand` with an ASIN or Amazon product URL — not default social collection |
| Amazon product discovery, niches, listing copy, or related Amazon research | [pangolinfo-skills](https://github.com/pangolinfo/pangolinfo-skills) and [Amazon Data MCP](https://www.pangolinfo.com/amazon-data-mcp/) |
| Monitor 小红书, 微博, or other China mainland social platforms | Not supported |

TikTok (social discussion) and TikTok Shop (ecommerce reviews) are different surfaces. Connecting only VOC Insight MCP cannot pull Walmart or TikTok Shop reviews.

## Prerequisites

- A Pangolinfo account and a **Permanent API Key** from the [Console](https://tool.pangolinfo.com/) (Profile → API Key). Official site materials also describe a Free plan with 60 credits per month and no credit card required; confirm the current allowance in the Console.
- An AI client that supports remote **Streamable HTTP** MCP servers. The VOC landing page lists Claude Code, Cursor, Cline, Windsurf, Codex, Hermes, and OpenClaw. ChatGPT is not on that official list.
- The correct MCP connection(s): social VOC uses `https://voc.pangolinfo.com/mcp`; marketplace reviews also need `https://mcp.pangolinfo.com/mcp`. Many workflows need both. They share one API Key but are not interchangeable.

## Connect the MCP (3 minutes)

Prefer an HTTP header. A key in the URL is more exposed in logs and history; use `?api_key=` only if the client cannot set custom headers.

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

Never commit a real key. After you change a key, reconnect or restart the MCP session — most clients do not hot-reload credentials. A VOC health check is at `https://voc.pangolinfo.com/health`.

Field names differ by client:

- **Claude Code** requires `"type": "http"`.
- **Cursor** infers HTTP from `url`.
- **Cline** uses `"transportType": "streamableHttp"`.
- **Windsurf** uses `serverUrl` instead of `url`.
- **Codex CLI** uses TOML at `~/.codex/config.toml`.
- **Hermes** uses a top-level `servers` object and a structured `auth` field.
- **OpenClaw** uses `endpoint` plus `apiKey`.

Copy the snippet for your client from [`pangolinfo-voc-insight/examples/`](pangolinfo-voc-insight/examples/) or the longer notes in [`pangolinfo-voc-insight/references/mcp-setup.md`](pangolinfo-voc-insight/references/mcp-setup.md). The [Pangolinfo MCP client setup guide](https://docs.pangolinfo.com/en-help-center/mcp/agents) documents the same field names for the general Pangolinfo MCP; use those field names, but point social VOC at `https://voc.pangolinfo.com/mcp`.

If a client can only launch local stdio servers, use the [stdio bridge](https://github.com/Pangolin-spg/voc-insight-mcp). It forwards calls to the hosted VOC server and does not implement its own scraper.

## Install this Skill

The GitHub repository is `pangolinfo/voc-insight`. The skill directory you install is still named `pangolinfo-voc-insight` (it contains `SKILL.md`).

### Paste this to your AI assistant

Don't unzip anything yourself. Paste one of the blocks below to the agent you already use (Claude Code, Cursor, Cline, and other clients that load Agent Skills).

> **English**
>
> Please install the Pangolinfo VOC Insight skill for me:
> 1. Download this bundle: `https://github.com/pangolinfo/voc-insight/archive/refs/heads/main.zip`
> 2. Unzip it — inside `voc-insight-main/` there is a skill folder named `pangolinfo-voc-insight` that contains `SKILL.md`, plus `references/` and `examples/`.
> 3. Copy that `pangolinfo-voc-insight` folder into the skills directory that YOUR client loads skills from (for Claude Code that's `~/.claude/skills/`; for Cursor that's `~/.cursor/skills/` or `~/.agents/skills/`). Skip root `README.md`, `LICENSE`, `AGENTS.md`, and `.gitignore`.
> 4. This skill calls hosted MCP servers — confirm that VOC Insight MCP (`https://voc.pangolinfo.com/mcp`) is connected, and that Pangolinfo MCP (`https://mcp.pangolinfo.com/mcp`) is also connected if I will ask for Walmart / TikTok Shop / other marketplace reviews. I need a Pangolinfo Permanent API Key (get one at https://www.pangolinfo.com / https://tool.pangolinfo.com/).
> 5. When done, confirm the installed folder is named `pangolinfo-voc-insight` and contains `SKILL.md`.

> **中文**
>
> 请帮我安装 Pangolinfo VOC Insight skill：
> 1. 下载这个压缩包：`https://github.com/pangolinfo/voc-insight/archive/refs/heads/main.zip`
> 2. 解压 —— `voc-insight-main/` 里有一个名为 `pangolinfo-voc-insight` 的 skill 文件夹，内含 `SKILL.md` 以及 `references/`、`examples/`。
> 3. 把这个 `pangolinfo-voc-insight` 文件夹复制到**你所在客户端**加载 skills 的目录（Claude Code 是 `~/.claude/skills/`；Cursor 是 `~/.cursor/skills/` 或 `~/.agents/skills/`）。跳过仓库根目录的 `README.md`、`LICENSE`、`AGENTS.md`、`.gitignore`。
> 4. 这个 skill 会调用托管 MCP：确认已连接 VOC Insight MCP（`https://voc.pangolinfo.com/mcp`）；如果我还要采集 Walmart / TikTok Shop 等电商评论，再连接 Pangolinfo MCP（`https://mcp.pangolinfo.com/mcp`）。我需要一把 Pangolinfo Permanent API Key（到 https://www.pangolinfo.com / https://tool.pangolinfo.com/ 获取）。
> 5. 装完后确认安装目录名为 `pangolinfo-voc-insight`，并且里面有 `SKILL.md`。

### Command-line options

```bash
# Cross-client installer (community convention)
npx skills add pangolinfo/voc-insight --skill pangolinfo-voc-insight -a claude-code -a cursor

# Clone and copy (Claude Code example)
git clone https://github.com/pangolinfo/voc-insight.git
mkdir -p ~/.claude/skills
cp -r voc-insight/pangolinfo-voc-insight ~/.claude/skills/

# Cursor user-level example
mkdir -p ~/.cursor/skills
cp -r voc-insight/pangolinfo-voc-insight ~/.cursor/skills/
```

Cursor also loads project skills from `.cursor/skills/` or `.agents/skills/`. Optional: `gh skill install pangolinfo/voc-insight pangolinfo-voc-insight --agent cursor` (GitHub CLI skill install, when available). See [Cursor Skills docs](https://cursor.com/docs/skills) and [AGENTS.md](AGENTS.md).

## Recommended workflow (agent contract)

1. Connect the right MCP server(s) and call free introspection first: `social_capabilities`, `get_context`, `get_billing_rules`. At runtime, trust `social_capabilities` / `tools/list` — the live catalog is **37** tools, not the outdated “26 tools” figure.
2. Reuse an existing brand or space (`list_brands` → `get_brand` → `diagnose_brand`) when one already fits.
3. For a new topic, run `prepare_space`, show the plan and `estimatedPoints`, and wait for confirmation. Then `create_space`.
4. Poll `get_refresh_progress` / `wait_for_refresh` until `completed` or `partial`. Do not create or refresh again while a job is running.
5. Call `diagnose_brand` and continue only when `dataReady=true` and `totalPosts>0`.
6. Read with free tools first. Prefer `get_social_voc_report_kit` / `get_brand_summary`, then sentiment, voice share, competitors, risks, and source posts. Keep evidence links in the answer.
7. Start paid follow-up analysis only if the user needs a deeper generated conclusion, after confirming the charge (official access-guide pricing: 600 points per successful run). Confirm persona tools separately — they are more expensive. Never auto-retry a call that may already have been billed.

Collection keywords must be English. Conclusions should stay traceable to source posts.

## Ecommerce review layer

Social listening and marketplace reviews are complementary, but they are not the same MCP.

`collect_ecommerce_data` on `https://mcp.pangolinfo.com/mcp` returns product details and reviews for TikTok Shop, Walmart, Costco, Best Buy, Sam’s Club, Target, and Naver Shopping. Billing is **0.8 points per valid primary result** (10 reviews = 8 points). Legitimately empty review results are free. Product detail, including a product with zero reviews, costs 0.8 points. A confirmed invalid product can also cost 0.8 points and must not be retried. Trust the response `pointCost`.

Page sizes follow the [reviewCollection overview](https://docs.pangolinfo.com/en-api-reference/reviewCollection/overview) (defaults and maxima), not landing-page shorthand. TikTok Shop returns five recommended reviews and does not paginate. Naver reviews are returned in Korean. MCP only accepts core schema fields; extra filters, sort, language, or store parameters belong on the REST API.

Start with one page, confirm before collecting more, cluster complaints, rank unmet needs, and verify a later fix in the next collection round. Details: [`pangolinfo-voc-insight/references/review-collection.md`](pangolinfo-voc-insight/references/review-collection.md).

## Pricing, credits, and safety

- Pay-as-you-go. Official materials also describe a Free plan with 60 credits per month and no credit card; confirm the current plan in the [Console](https://tool.pangolinfo.com/).
- Social collection is billed when a job is accepted, using the `prepare_space` estimate. Official access-guide formula: `points = brands * weighted_channel_units * keywords * pages * 12` (ordinary channels and Threads = 1, Reddit = 2). Always prefer the live `estimatedPoints` and `get_billing_rules`.
- Reading already generated VOC data is free.
- Follow-up analysis: 600 points per successful run in official access-guide pricing. Confirm first. Prefer the async analysis tools if a client or gateway may time out on a long synchronous call.
- Persona generation and interviews are billed and can be much more expensive. Confirm live prices with `get_billing_rules` before calling them. Persona interviews are simulated analysis, not real customer testimony.
- Ecommerce reviews: 0.8 points per valid result; empty reviews 0 points; confirmed invalid resources 0.8 points — do not retry those.
- Never auto-retry a call that may already have been accepted and billed.

Full rails: [`pangolinfo-voc-insight/references/billing-and-safety.md`](pangolinfo-voc-insight/references/billing-and-safety.md).

## FAQ

### What is voice of customer analysis? What is a VOC analysis tool?

Voice of customer (VOC) analysis turns what buyers and audiences actually say — praise, complaints, purchase concerns, and repeated issues — into decisions for product, operations, support, and content teams. Pangolinfo’s agent-native option is this skill plus [VOC Insight MCP](https://www.pangolinfo.com/voc-insight-mcp/) for public social discussion, and [reviewCollection](https://docs.pangolinfo.com/en-api-reference/reviewCollection/overview) for marketplace reviews. Method primers: [What Is Voice of Customer Analysis](https://www.pangolinfo.com/what-is-voice-of-customer-analysis/) and [Voice of Customer Meaning](https://www.pangolinfo.com/voice-of-customer-meaning/).

### VOC vs NPS / voice of customer vs market research

NPS and many survey programs measure answers to questions you already asked. This workflow listens to public social and review conversations, then structures them so an agent can query sentiment, share of voice, risks, and evidence posts. It complements surveys and market research; it does not replace a statistically designed study.

### How do I do social listening for brands with an MCP? How do I get share of voice and sentiment analysis?

Connect VOC Insight MCP, install this skill, and ask for a brand health snapshot, competitor comparison, or platform voice share. The agent should reuse an existing space or show a collection estimate first. Default platforms are TikTok, Instagram, YouTube, X, Facebook, Pinterest, and Trustpilot; Threads and Reddit can be added when needed.

### Can I analyze Amazon reviews? Is there an Amazon review API or scraper for VOC?

Yes, but Amazon reviews are not part of the default social scope and must not be passed to `prepare_space` or `create_space`. Use the [Amazon Review API](https://www.pangolinfo.com/amazon-review-api/), `get_amazon_reviews` on [Amazon Data MCP](https://www.pangolinfo.com/amazon-data-mcp/) / [Pangolinfo MCP](https://github.com/pangolinfo/pangolinfo-mcp), or VOC Insight `setup_brand` with ASINs or Amazon product URLs. For listing or product-research workflows, use [pangolinfo-skills](https://github.com/pangolinfo/pangolinfo-skills).

### Can I collect Walmart, TikTok Shop, Costco, Best Buy, Target, Sam’s Club, or Naver Shopping reviews?

Yes — through reviewCollection / `collect_ecommerce_data`, not through VOC Insight MCP itself. See the [reviewCollection overview](https://docs.pangolinfo.com/en-api-reference/reviewCollection/overview) and the [MCP ecommerce tool doc](https://docs.pangolinfo.com/en-help-center/mcp/review-collection). Billing is 0.8 points per valid review or product result.

### How do I connect a VOC MCP or review MCP to Cursor or Claude Code?

Add the Streamable HTTP config in [Connect the MCP](#connect-the-mcp-3-minutes), then install this skill. Claude Code needs `"type": "http"`. Cursor does not. Marketplace reviews also need `https://mcp.pangolinfo.com/mcp`.

### Is ChatGPT a supported official remote MCP client?

The official VOC Insight client list is Claude Code, Cursor, Cline, Windsurf, Codex, Hermes, and OpenClaw. ChatGPT is not on that list. Do not describe it as an officially supported VOC remote MCP client. Any MCP-compatible client that supports remote Streamable HTTP may work; confirm in that client.

### 小红书能做吗？微博呢？Are China mainland social platforms supported?

No. VOC Insight MCP does not support data collection or analysis from any China-based social media platform, including Xiaohongshu (小红书) and Weibo. LinkedIn is also outside the documented supported list. Stay on the supported global platforms and use English keywords.

### Must keywords be English? Can I collect with Chinese keywords?

Social collection keywords must be English. Keywords that contain Chinese, Japanese, or Korean characters may be dropped or rejected. Translate topics first (for example, `noise cancelling earbuds`, not `无线耳机降噪`) and prefer official English brand names.

### 帮我做竞品舆情对比 / 用户购买前在担心什么 / 过去 7 天有没有负面突发

These map to competitor comparison, purchase-barrier / User Voice analysis, and risk alerts on VOC Insight MCP. The agent should check for an existing space, confirm any new collection cost, use English keywords, and attach source posts.

### 把这条 Walmart 商品评论做成痛点优先级

Use the ecommerce review layer (`collect_ecommerce_data` or reviewCollection REST), cluster the complaints, and rank unmet needs. Confirm the 0.8 points-per-review estimate before paging.

### How many tools does VOC Insight MCP have?

**37** (36 business tools plus `social_capabilities`), per official source and the product landing page. Older text that says 26 tools is outdated. Agents should treat the live `social_capabilities` / `tools/list` catalog as the source of truth.

### Is the data compliant?

The service is intended for compliant public social and review analysis for global brands in markets outside mainland China. Customers are responsible for ensuring their use complies with applicable laws, regulations, and platform rules. Pangolinfo provides data access and analysis capabilities only.

### Where do I get an API key, and how is usage billed?

Create a Permanent Key in the [Console](https://tool.pangolinfo.com/). There is also an [Auth API](https://docs.pangolinfo.com/en-api-reference/authApi/authApi). See [Pricing](https://www.pangolinfo.com/pricing/) and the safety notes above. For Pangolinfo MCP (non-VOC) tool prices, see [MCP pricing](https://docs.pangolinfo.com/en-help-center/mcp/billing).

## Related official resources

- [VOC Insight MCP landing page](https://www.pangolinfo.com/voc-insight-mcp/) and [Chinese landing page](https://www.pangolinfo.com/zh/voc-insight-mcp-zh/)
- [Pangolinfo Console](https://tool.pangolinfo.com/)
- [reviewCollection overview](https://docs.pangolinfo.com/en-api-reference/reviewCollection/overview) ([中文总览](https://docs.pangolinfo.com/cn-api-reference/reviewCollection/overview))
- [Pangolinfo MCP overview](https://docs.pangolinfo.com/en-help-center/mcp/overview), [quick start](https://docs.pangolinfo.com/en-help-center/mcp/quickstart), [client setup](https://docs.pangolinfo.com/en-help-center/mcp/agents), [ecommerce MCP tool](https://docs.pangolinfo.com/en-help-center/mcp/review-collection)
- [Amazon Data MCP](https://www.pangolinfo.com/amazon-data-mcp/), [Amazon Review API](https://www.pangolinfo.com/amazon-review-api/), [Amazon Skills](https://github.com/pangolinfo/pangolinfo-skills), [Amazon Scraper Skill](https://www.pangolinfo.com/amazon-scraper-skill/)
- VOC MCP source and customer access guide: [pangolinfo-voc-mcp](https://github.com/pangolinfo/pangolinfo-voc-mcp) (`docs/customer-mcp-access-guide.md`)
- stdio bridge (clients without remote HTTP): [Pangolin-spg/voc-insight-mcp](https://github.com/Pangolin-spg/voc-insight-mcp)
- [Pangolinfo Skills help center](https://docs.pangolinfo.com/en-help-center/skills)

## License and support

The text and examples in this repository are released under the [MIT License](LICENSE) © 2026 Pangolinfo. Pangolinfo’s hosted MCP services, data access, and billing remain subject to Pangolinfo’s service terms.

Do not open issues that contain API keys, customer brand exports, or other secrets. For account or billing help, use the [Console](https://tool.pangolinfo.com/). If you need a tool error investigated, include the tool name, raw error, `requestId`, and any `ref=...` call reference — never the API key.
