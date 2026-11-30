# Sample prompts

Replace brand names, competitor names, product IDs, and ASINs with the user’s real values. Ask before starting paid collection, refresh, follow-up analysis, or persona generation.

These include the six official preset questions from the [VOC Insight MCP landing page](https://www.pangolinfo.com/voc-insight-mcp/), plus common follow-on requests.

## Official preset workflows (VOC Insight MCP)

Use these after VOC Insight MCP is connected and a brand space is ready, or after the user confirms a new collection plan.

### Brand Health Snapshot

> What is the overall brand situation and what should the team watch next?

Typical tools: `get_brand_summary()`, then evidence posts if a claim needs support.

### Competitor Share Battle

> How do we compare with competitors in voice, engagement, and sentiment?

Typical tools: `compare_competitors()`, `get_voice_share()`.

### Risk Alert Monitoring

> Show negative anomalies, sudden spikes, and platform-level risks from the last 7 days.

Typical tools: `get_risk_alerts()`, then `search_brand_posts` / `find_posts_about` for evidence.

### Purchase Barrier Analysis

> What do consumers worry about before purchase, and what issues keep coming up?

Typical tools: `get_brand_sentiment()`.

### Evidence Deep-Dive

> Find me the top posts driving this week's negative sentiment, with links and engagement.

Typical tools: `search_brand_posts` / `find_posts_about`. Keep source links in the answer.

### Platform Voice Share

> Which platforms carry the most brand discussion, and where is our reputation strongest?

Typical tools: `get_voice_share()`, `get_brand_metrics`.

## Other social VOC prompts

> Analyze VOC for brand X versus competitors Y and Z.

> What are customers praising and complaining about before they buy?

> Show negative spikes and platform-level risks in the last 7 days, with source posts.

> Which platforms carry the most discussion, and where is our reputation strongest?

> Connect VOC Insight MCP to Cursor / Claude Code and run a brand health snapshot.

> Is there a skill for voice-of-customer analysis I can install?

## Ecommerce review prompts (Pangolinfo MCP / reviewCollection)

These require `https://mcp.pangolinfo.com/mcp` and `collect_ecommerce_data`, not VOC Insight MCP alone.

> Cluster Walmart / TikTok Shop reviews for this product ID and rank the top unmet needs.

> Can you collect Target / Costco / Best Buy reviews and turn them into a product decision report?

Start with one page, show the 0.8 points-per-review estimate, and confirm before paging further.

## Amazon review prompts (not default social VOC)

> I need Amazon review insights for ASIN B0…

Do not send this through `prepare_space` / `create_space`. Route to Amazon Review API, Pangolinfo MCP `get_amazon_reviews`, or VOC Insight `setup_brand` with ASINs or Amazon product URLs. See the skill decision tree.

## Chinese prompts

> 帮我做竞品舆情对比

> 用户购买前在担心什么

> 过去 7 天有没有负面突发

> 把这条 Walmart 商品评论做成痛点优先级

> 小红书能做吗

For 小红书 / 微博 and other China mainland social platforms, answer clearly that VOC Insight MCP does not support them. Stay inside the supported platform list and offer those alternatives only.
