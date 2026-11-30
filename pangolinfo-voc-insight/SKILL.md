---
name: pangolinfo-voc-insight
description: |
  Use when: Voice of Customer / VOC analysis, social listening, brand sentiment, share of voice, purchase barriers, risk alerts, competitor mentions; TikTok, Instagram, YouTube, X, Facebook, Pinterest, Trustpilot, Reddit, or Threads; Walmart, TikTok Shop, Costco, Best Buy, Sam's Club, Target, or Naver Shopping review pain points; connect VOC MCP to Cursor or Claude Code; install a VOC skill; analyze VOC for brand X versus Y and Z; 小红书能做吗; 竞品舆情对比; 购买前在担心什么.
  Covers: VOC Insight MCP (voc.pangolinfo.com) and Pangolinfo MCP (mcp.pangolinfo.com) reviewCollection / collect_ecommerce_data; confirm cost first; reuse spaces; no mid-job create/refresh; free sentiment, share, competitor, risk, evidence reads; confirm before 600-point analysis or persona.
  NOT for: China mainland social platforms (Xiaohongshu / 小红书, Weibo); Amazon reviews as a default social channel (Amazon Review API, get_amazon_reviews, or setup_brand+ASIN); Amazon discovery, niches, or listing copy (pangolinfo-skills); not a scraper or MCP replacement.
license: MIT
metadata:
  author: Pangolinfo
  version: "1.0.0"
---

# Pangolinfo VOC Insight

This skill teaches you when and in what order to call existing Pangolinfo MCP servers for voice-of-customer work. It is not a new language, not a local scraper SDK, and not a replacement for those MCP servers.

You need a Pangolinfo Permanent API Key from the [Console](https://tool.pangolinfo.com/) and a client that can call remote Streamable HTTP MCP servers. Setup details are in [references/mcp-setup.md](references/mcp-setup.md).

At runtime, treat `social_capabilities` and `tools/list` as the source of truth for the VOC tool catalog. Official source currently lists **37** tools (36 business tools plus `social_capabilities`). Older documents that say 26 tools are stale.

## Decision tree: choose the right surface

1. **How is a brand discussed in public social or review conversations?**
   Use **VOC Insight MCP** at `https://voc.pangolinfo.com/mcp` (suggested server name: `pangolinfo-voc`).
   Default platforms: TikTok, Instagram, YouTube, X, Facebook, Pinterest, Trustpilot. Threads and Reddit can be added when needed.
   Collection keywords must be English. Prefer official English brand names. Translate Chinese or other non-English topics into English keywords first.

2. **Why do buyers rate a product the way they do on a marketplace?**
   Use **reviewCollection** through Pangolinfo MCP at `https://mcp.pangolinfo.com/mcp` (suggested server name: `pangolinfo`), tool `collect_ecommerce_data`, or the reviewCollection REST API.
   Platforms: TikTok Shop, Walmart, Costco, Best Buy, Sam’s Club, Target, Naver Shopping.
   This is not a VOC Insight MCP capability. Connecting only `voc.pangolinfo.com` cannot pull Walmart or TikTok Shop reviews. See [references/review-collection.md](references/review-collection.md).

3. **Amazon reviews, product data, niches, or listing copy?**
   Amazon reviews are **not** a default social channel and must not be passed to `prepare_space` or `create_space`.
   - Amazon reviews: [Amazon Review API](https://www.pangolinfo.com/amazon-review-api/), Pangolinfo MCP `get_amazon_reviews`, or VOC Insight full onboarding via `setup_brand` with ASINs or Amazon product URLs (`monitorPlatforms: ["amazon_reviews"]` and `amazonProducts`). Without an ASIN or product URL, do not enable `amazon_reviews`.
   - Amazon discovery, niches, or listing optimization: [pangolinfo-skills](https://github.com/pangolinfo/pangolinfo-skills).

4. **China mainland social platforms (Xiaohongshu / 小红书, Weibo, and others) or LinkedIn?**
   Not supported. Say so clearly and stay within the supported platform list.

TikTok (social discussion) and TikTok Shop (ecommerce reviews) are different surfaces. Do not mix them up.

## Safety rails

These rules override convenience:

1. **Estimate, then confirm, then collect.** Use free planning tools first (`prepare_space`, `get_billing_rules`). Show industry, platforms, keywords, pages, `estimatedPoints`, and any estimated time. Do not call `create_space`, `refresh_brand`, or `setup_brand` until the user explicitly confirms.
2. **Reuse existing spaces.** Call `list_brands` → `get_brand` → `diagnose_brand` before creating anything new.
3. **Never duplicate create or refresh while a job is running.** If a `jobId` is in progress or `freshnessVerdict=refreshing`, poll `get_refresh_progress` / `wait_for_refresh`.
4. **Reading generated data is free.** After data is ready, prefer free read tools and `get_social_voc_report_kit` / `get_brand_summary`.
5. **Follow-up analysis is 600 points** per successful run in official access-guide pricing. Confirm with `get_billing_rules` and the user first. If the client or network path may time out on a long synchronous call, use `report_follow_up_analysis_async` and poll the same job. Do not start a second analysis job to retry.
6. **Persona tools are expensive.** Confirm live prices with `get_billing_rules` and get approval before `generate_persona_voc`, `ask_persona`, or `ask_all_personas`. Persona interviews are simulated analysis, not real customer testimony.
7. **Never auto-retry a call that may already have been accepted and billed.** This includes collection, refresh, setup, follow-up analysis, persona generation, and ecommerce calls with a billable `pointCost` or `UPSTREAM_INVALID_RESOURCE`. If retryability is unclear, stop and ask. See [references/billing-and-safety.md](references/billing-and-safety.md).
8. **Do not invent prices, tool names, platforms, or URLs.** If a limit is unclear, use `prepare_space`, `get_billing_rules`, or `social_capabilities`.
9. **Keep evidence attached.** Trends, complaints, and risks must link back to source posts or review records.

## Social VOC workflow

### First connection

Call the free introspection tools: `social_capabilities`, `get_context`, `get_billing_rules`. If tools are missing, treat it as a config or auth problem — do not improvise a scraper.

### New brand or topic (knowledge space)

1. `prepare_space` (free) — review the plan and `estimatedPoints`.
2. Ask the user to confirm industry, platforms, English keywords, page count, estimated points, and estimated time.
3. `create_space` (paid when collection is accepted) — returns `spaceId` and `jobId`.
4. `get_refresh_progress` / `wait_for_refresh` until `completed` or `partial`.
5. `diagnose_brand` — continue only when `dataReady=true` and `totalPosts>0`.
6. Read data with free tools.
7. Only if the user wants a deeper generated conclusion, confirm the 600-point follow-up analysis charge and then run it.

After you have a `jobId`, do not create another space for the same request.

### Existing brand or space

1. `list_brands` → `get_brand` → `diagnose_brand`.
2. If `dataReady=true` and `totalPosts>0`, read or analyze immediately.
3. If `freshnessVerdict=refreshing`, wait on the existing job.
4. If `freshnessVerdict=stale` or `never` and the user wants new data, confirm cost, then `refresh_brand`.
5. If `totalPosts=0` after a finished collection, this is not an MCP outage. Suggest a better official English brand name, English keywords, or platform choices, then estimate and confirm before collecting again.

### Report modules (free reads when data is ready)

| Module | Tool | Use it for |
| --- | --- | --- |
| AI Market Insight | `get_brand_summary` | Overall situation, opportunities, risks, competitive pressure, metrics, platform mix |
| User Voice | `get_brand_sentiment` | Praise, complaints, purchase concerns, repeated product issues |
| Platform Analysis | `get_voice_share` | Volume, sentiment, and theme differences by platform |
| Competitor Comparison | `compare_competitors` | Voice share, engagement, sentiment, platform advantages |
| Risk Alert | `get_risk_alerts` | Negative anomalies, spikes, platform-level risks |
| Evidence Center | `search_brand_posts` / `find_posts_about` | Source posts, links, timestamps, engagement |

Also useful: `get_brand_metrics`, and `get_social_voc_report_kit` when the live catalog includes it. Full tool list: [references/tool-map.md](references/tool-map.md). Prompt patterns: [references/prompt-recipes.md](references/prompt-recipes.md).

## Ecommerce review workflow

1. Confirm the user wants marketplace product reviews, not social listening.
2. Ensure Pangolinfo MCP (`https://mcp.pangolinfo.com/mcp`) is connected.
3. Prefer `collect_ecommerce_data` with `operation="product-detail"` first (0.8 points per product, including a product with zero reviews), then `operation="reviews"` (0.8 points per unique returned review).
4. Required: `platform` plus `productId` or `productUrl`. `country` is required for Walmart, Costco, and Best Buy.
5. Estimate cost, start with one page, and confirm before paging further. Follow `data.pagination.nextPage` until null. TikTok Shop returns five recommended reviews and does not paginate.
6. Do not pass REST-only filter, sort, language, or store fields into the MCP tool. Use the [reviewCollection REST API](https://docs.pangolinfo.com/en-api-reference/reviewCollection/overview) when those parameters are required.
7. Cluster complaints, rank unmet needs, keep original review text, and verify later in a new collection round.

## Keywords, language, and compliance

- Social collection keywords must be English. Keywords that contain CJK characters may be dropped or rejected. Example: use `noise cancelling earbuds`, not `无线耳机降噪`.
- The service is intended for compliant public social and review analysis for global brands in markets outside mainland China. Customers are responsible for legal and platform-rule compliance. Pangolinfo provides data access and analysis capabilities only.
- Do not claim ChatGPT is a supported official remote MCP client. The VOC landing page documents Claude Code, Cursor, Cline, Windsurf, Codex, Hermes, and OpenClaw. Any MCP-compatible client that supports remote Streamable HTTP may work; confirm in that client.

## Errors (short)

- 401 / AUTH: check the Permanent API Key and reconnect. Do not loop on the same bad key.
- `REFRESH_IN_PROGRESS`: wait; do not create or refresh again.
- `DATA_NOT_READY`: call `diagnose_brand` first.
- `totalPosts=0`: improve English keywords or platforms; it is not a server crash.
- Ecommerce `PRODUCT_NOT_FOUND` with `retryable=false`: do not retry; a confirmed invalid resource may already have cost 0.8 points. Trust `pointCost`, not HTTP status alone.

## Reference files

- [references/mcp-setup.md](references/mcp-setup.md) — client connection
- [references/tool-map.md](references/tool-map.md) — 37 VOC tools and call order
- [references/review-collection.md](references/review-collection.md) — ecommerce review layer
- [references/billing-and-safety.md](references/billing-and-safety.md) — confirmation, retries, errors
- [references/prompt-recipes.md](references/prompt-recipes.md) — official and common prompts
- [examples/](examples/) — MCP config snippets with placeholders, no real keys

Product page: [VOC Insight MCP](https://www.pangolinfo.com/voc-insight-mcp/).
