# Prompt recipes

Use these as user-facing starting points. They are not a substitute for the decision tree or safety rails in `SKILL.md`. Always confirm paid work first, reuse an existing space when possible, and keep source posts or reviews attached to conclusions.

The first six questions are the official preset workflows from the [VOC Insight MCP landing page](https://www.pangolinfo.com/voc-insight-mcp/).

## 1. Brand Health Snapshot

User: “What is the overall brand situation and what should the team watch next?”

Layer: VOC Insight MCP, after data is ready.

Path: `diagnose_brand` → `get_brand_summary` (and `get_social_voc_report_kit` if available) → pull evidence with `search_brand_posts` / `find_posts_about` for any claim the user may act on. Offer paid follow-up analysis only if they want a deeper generated report, and confirm the 600-point charge first.

## 2. Competitor Share Battle

User: “How do we compare with competitors in voice, engagement, and sentiment?”

Layer: VOC Insight MCP.

Path: `compare_competitors` → `get_voice_share` → evidence posts for the largest gaps. If the user also wants Amazon-side benchmarking, that is a different surface (Amazon Data MCP / existing Amazon skills), not default social collection.

## 3. Risk Alert Monitoring

User: “Show negative anomalies, sudden spikes, and platform-level risks from the last 7 days.”

Layer: VOC Insight MCP.

Path: `get_risk_alerts` with the requested window if the tool schema supports it → attach source posts, links, timestamps, and engagement. Do not refresh stale data until the user confirms cost.

## 4. Purchase Barrier Analysis

User: “What do consumers worry about before purchase, and what issues keep coming up?”

Layer: VOC Insight MCP (social purchase concerns) and, if they have a product ID or URL, the ecommerce review layer.

Path: `get_brand_sentiment` first. If marketplace reviews would explain rating drivers, estimate `collect_ecommerce_data` cost and confirm before collecting.

## 5. Evidence Deep-Dive

User: “Find me the top posts driving this week's negative sentiment, with links and engagement.”

Layer: VOC Insight MCP.

Path: `search_brand_posts` / `find_posts_about`. Return links and engagement. Do not paraphrase evidence without a source.

## 6. Platform Voice Share

User: “Which platforms carry the most brand discussion, and where is our reputation strongest?”

Layer: VOC Insight MCP.

Path: `get_voice_share` and `get_brand_metrics`. Explain volume versus sentiment so “most discussion” is not confused with “best reputation.”

## 7. New competitive VOC brief

User: “Analyze VOC for brand X versus competitors Y and Z.”

Layer: VOC Insight MCP knowledge space.

Path: `list_brands` first. If a fitting space exists and data is ready, read it. Otherwise `prepare_space` with official English brand names and English keywords, show `estimatedPoints`, wait for confirmation, then `create_space` and poll until `diagnose_brand` says the data is ready. Then use summary, competitor, sentiment, and evidence tools. Keywords must be English.

## 8. Marketplace review pain points

User: “Cluster Walmart / TikTok Shop reviews for this product ID and rank the top unmet needs.”

Layer: Pangolinfo MCP / reviewCollection, not VOC Insight MCP.

Path: confirm `https://mcp.pangolinfo.com/mcp` is connected → `collect_ecommerce_data` `operation="product-detail"` → estimate review-page cost at 0.8 points per returned review → confirm → collect `operation="reviews"`, starting with one page → cluster complaints, rank unmet needs, keep original text. TikTok Shop returns only five recommended reviews and does not paginate.

## 9. Multi-retailer product decision report

User: “Can you collect Target / Costco / Best Buy reviews and turn them into a product decision report?”

Layer: reviewCollection. Country is required for Costco and Best Buy. Use REST page-size defaults/maxima in [review-collection.md](review-collection.md), not landing-page shorthand.

Path: same as recipe 8, once per product and storefront. Compare themes across retailers. Confirm before collecting additional pages.

## 10. Amazon review insights

User: “I need Amazon review insights for ASIN B0…”

Do **not** use `prepare_space` / `create_space`. Route to Amazon Review API, Pangolinfo MCP `get_amazon_reviews`, or VOC Insight `setup_brand` with `monitorPlatforms: ["amazon_reviews"]` and `amazonProducts`. If the user actually wanted listing copy or niche research, point them to [pangolinfo-skills](https://github.com/pangolinfo/pangolinfo-skills).

## 11. Connect and first snapshot

User: “Connect VOC Insight MCP to Cursor / Claude Code and run a brand health snapshot.”

Path: follow [mcp-setup.md](mcp-setup.md), then the Brand Health Snapshot recipe. If no space exists, estimate and confirm collection first. A first insight is not free if a new collection is required.

## 12. Chinese-language requests

Users may ask: 「帮我做竞品舆情对比」, 「用户购买前在担心什么」, 「过去 7 天有没有负面突发」, 「把这条 Walmart 商品评论做成痛点优先级」, 「小红书能做吗」.

Translate social keywords into English before collection. For 小红书, 微博, and other China mainland social platforms, say the product does not support them and offer only the supported global platforms.
