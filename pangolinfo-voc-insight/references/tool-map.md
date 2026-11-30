# VOC Insight MCP tool map

Official source (`pangolinfo/pangolinfo-voc-mcp`) and the product landing page describe **37 MCP tools**: 36 business tools plus the introspection tool `social_capabilities`. Older README and access-guide text that says 26 tools is stale — do not repeat that number.

**Runtime source of truth:** call `social_capabilities` and inspect `tools/list`. If a tool in this file is missing or a new tool appears, follow the live catalog and schemas. Billing types below combine official access-guide notes and source comments. If they conflict with `get_billing_rules` or a tool’s live description, trust the server.

`get_usage` has been removed so wholesale upstream usage is not exposed. Direct the user to the [Pangolinfo](https://www.pangolinfo.com/) Console to check their own balance.

## Context and rules (free)

| Tool | When to call |
| --- | --- |
| `social_capabilities` | First connection, or whenever you need the live catalog, flows, and cautions |
| `get_context` | Account, `billingMode`, brand list, supported platforms |
| `get_billing_rules` | Before quoting prices or starting a paid action |
| `suggest_next_actions` | When the next step is unclear from current brand/space state |
| `explain_error` | After a tool error; include the tool name and returned error |

## Knowledge space

| Tool | Cost | When to call |
| --- | --- | --- |
| `prepare_space` | Free | Draft a collection plan and `estimatedPoints`. Always call this (or show an equivalent estimate) before creating a space. |
| `create_space` | Collection pricing; billed when collection is accepted | Only after the user confirms industry, platforms, keywords, pages, and estimated points. Returns `spaceId` and `jobId`. |

Default path for “how is this brand or topic discussed?” is the knowledge-space flow, not a full brand-onboarding flow.

## Brand management

| Tool | Cost | When to call |
| --- | --- | --- |
| `list_brands` | Free | Reuse an existing brand or space before creating a new one |
| `get_brand` | Free | Inspect configuration and data status for a known brand |
| `prepare_brand_onboarding` | Free | Plan a full brand setup, including advanced cases such as Amazon Reviews |
| `setup_brand` | Collection pricing | Full brand onboarding. Required for Amazon Reviews in VOC Insight (`monitorPlatforms: ["amazon_reviews"]` plus `amazonProducts` with ASIN or Amazon URL). Confirm cost first. |
| `update_brand` | Free | Change keywords, platforms, or competitors. Does not start collection by itself. |

Amazon Reviews must not be passed to `prepare_space` or `create_space`. See the skill decision tree.

## Collection

| Tool | Cost | When to call |
| --- | --- | --- |
| `diagnose_brand` | Free | Gate before reads or paid analysis. Proceed when `dataReady=true` and `totalPosts>0`. |
| `refresh_brand` | Collection pricing | New collection on an existing brand only after the user confirms cost, and only when the current job is not running |
| `get_refresh_progress` | Free | Poll a known `jobId` |
| `wait_for_refresh` | Free | Short wait for completion; returns current status on timeout |

Do not call `create_space` or `refresh_brand` again while a refresh is in progress (`freshnessVerdict=refreshing` or `REFRESH_IN_PROGRESS`).

## Data reading (free after data is ready)

| Tool | When to call |
| --- | --- |
| `get_brand_metrics` | Core metrics, platform mix, growth opportunities |
| `search_brand_posts` | Filter posts by platform, sentiment, sort, or time |
| `find_posts_about` | Semantic search over posts |
| `get_brand_sentiment` | Sentiment mix and positive / negative drivers (User Voice) |
| `get_voice_share` | Share of voice versus competitors (Platform Analysis) |
| `compare_competitors` | Multi-dimensional competitor comparison |
| `get_risk_alerts` | Negative anomalies, spikes, platform-level risks |
| `get_brand_summary` | Fast brand snapshot (AI Market Insight) |
| `get_social_voc_report_kit` | Free social VOC report kit; prefer this when the live catalog includes it |

## Report / analysis

| Tool | Cost | When to call |
| --- | --- | --- |
| `report_follow_up_analysis` | 600 points per successful run (confirm with `get_billing_rules`) | Synchronous deep follow-up after collection. Confirm with the user first. |
| `report_follow_up_analysis_async` | Start is free; 600 points when the job reaches `done` (same caveats) | Prefer this if the client or gateway may time out on a long synchronous call. |
| `get_analysis_progress` | Progress is free; do not treat a status poll as a new charge | Poll one analysis `jobId`. Repeat polls of the same job should not double-charge. |
| `wait_for_analysis` | Free wait | Short wait for async analysis |

Never start a second analysis job just because a poll timed out.

## Persona

Persona interviews are simulated analysis, not real customer testimony.

| Tool | Cost | When to call |
| --- | --- | --- |
| `get_persona_voc` | Free | Read an existing persona overview |
| `get_persona_section` | Free | Read a persona module or page on demand |
| `generate_persona_voc` | Paid and expensive — confirm with `get_billing_rules` | Generate or regenerate personas only after explicit user approval |
| `get_persona_generation_progress` | Free | Poll persona generation |
| `list_persona_questions` | Free | Starting questions for each persona |
| `ask_persona` | Paid per request — confirm first | Ask one persona, or analyst mode |
| `ask_all_personas` | Paid per request, not multiplied by persona count in previously documented rules — still confirm first | Ask every persona the same question |
| `get_persona_interview_summary` | Free | Summarize first-person interview output |

Previously published tool docs (those help-center URLs were not stable at draft time) described `generate_persona_voc` as 99 credits (59,400 points) per generation and `ask_persona` / `ask_all_personas` as 1 credit (600 points) per request. Treat those figures as provisional until `get_billing_rules` confirms them.

## Suggested call order

New topic or brand:

`social_capabilities` → `get_context` → `get_billing_rules` → `list_brands` (reuse if possible) → `prepare_space` → user confirms estimate → `create_space` → `get_refresh_progress` / `wait_for_refresh` → `diagnose_brand` → free reads → paid analysis only if requested and confirmed.

Existing brand:

`list_brands` → `get_brand` → `diagnose_brand` → read if ready → confirm and `refresh_brand` only when data is stale or never collected and the user wants a new snapshot.

## Ecommerce tools (different server)

`collect_ecommerce_data` lives on `https://mcp.pangolinfo.com/mcp`, not on VOC Insight MCP. See [review-collection.md](review-collection.md).
