[English](README.md) | 简体中文

# Pangolinfo VOC Insight Skill

[![M8ven Score](https://m8ven.ai/badge/mcp/pangolinfo-voc-insight-2vkjx2?v=c83ab0c8c04adc519f41dd1059cb81df)](https://m8ven.ai/mcp/pangolinfo-voc-insight-2vkjx2?s=readme)

![VOC Insight 覆盖的社交聆听与电商评论平台](assets/readme-banner-zh.png)

**什么是 Pangolinfo VOC Insight？它是一种语言、一个工具，还是一个 API？**

它是一份 [Agent Skill](https://agentskills.io/specification)——一份工作流指南，用来告诉 AI 智能体*何时*、*按什么顺序*调用现有的 Pangolinfo 服务。它不是一种新的编程语言，不是本地爬虫，也不能替代 MCP 服务器。

这些服务是两层互补能力，共用一把 Pangolinfo API Key，但端点不同：

1. **[VOC Insight MCP](https://www.pangolinfo.com/voc-insight-mcp/)**，地址 `https://voc.pangolinfo.com/mcp`——社交聆听与公开评论讨论（消费者之声 Voice of Customer、情感、声量份额、竞品提及、风险预警、来源帖子）。
2. **[reviewCollection](https://docs.pangolinfo.com/en-api-reference/reviewCollection/overview)**，通过 Pangolinfo MCP `https://mcp.pangolinfo.com/mcp`（`collect_ecommerce_data`）或 REST API——来自七个电商平台的商品评论与评分汇总。

本仓库是 [`pangolinfo/voc-insight`](https://github.com/pangolinfo/voc-insight)。skill 文件夹和 frontmatter 中的名称仍是 `pangolinfo-voc-insight`。

中文产品页：[VOC Insight MCP（中文）](https://www.pangolinfo.com/zh/voc-insight-mcp-zh/)。

## 你可以向智能体提出的问题

其中包括 [VOC Insight MCP 落地页](https://www.pangolinfo.com/voc-insight-mcp/)上的六个官方预设问题。在任何新的采集、刷新、后续分析或 persona 运行之前，请让智能体先估算费用并等待你确认。如果品牌空间已经存在，应先复用已有数据。

### 官方预设工作流（VOC Insight MCP）

**「品牌整体态势如何，团队下一步该关注什么？」**
品牌健康快照。数据就绪后，这一步是免费读取（`get_brand_summary`）。如果需要新的采集，则是付费的——先确认估算。

**「我们在声量、互动、情感上和竞品相比如何？」**
竞品声量战。同一行业的空间就绪后，免费读取（`compare_competitors`、`get_voice_share`）。

**「过去 7 天有哪些负面异常、声量突增与平台级风险？」**
风险预警监控。免费读取（`get_risk_alerts`），并附上来源帖子。只有在必须刷新数据时才确认费用。

**「消费者购买前担心什么，哪些问题反复出现？」**
购买障碍分析。社交侧免费读取（`get_brand_sentiment`）。只有在你另外提供了商品 ID 或 URL，并确认了评论采集估算之后，才加入电商评论。

**「找出本周推动负面情感的高热帖子，附链接与互动数据。」**
证据深挖。免费读取（`search_brand_posts` / `find_posts_about`）。回答应包含来源链接。

**「哪些平台承载了最多品牌讨论，我们在哪里口碑最强？」**
平台声量分布。免费读取（`get_voice_share`、`get_brand_metrics`）。

### 其他常见问题

**「分析品牌 X 相对竞品 Y 和 Z 的 VOC。」**
VOC Insight MCP 知识空间。如果已有合适的空间就复用；否则先查看 `prepare_space` 的估算 points，确认后再 `create_space`。关键词必须是英文。

**「把这个商品 ID 的 Walmart / TikTok Shop 评论聚类，并排出最突出的未满足需求。」**
电商评论层（`https://mcp.pangolinfo.com/mcp` 上的 `collect_ecommerce_data`），不是只靠 VOC Insight MCP。先采集一页，翻更多页之前先确认。

**「能采集 Target / Costco / Best Buy 的评论，并做成产品决策报告吗？」**
同一电商评论层。Costco 和 Best Buy 必须提供国家。页大小限制见 skill 参考文档。

**「我需要 ASIN B0… 的 Amazon 评论洞察。」**
Amazon 评论不是默认的社交渠道。不要把它交给 `prepare_space` / `create_space`。请使用 [Amazon Review API](https://www.pangolinfo.com/amazon-review-api/)、Pangolinfo MCP 的 `get_amazon_reviews`，或在 VOC Insight 的 `setup_brand` 中提供 ASIN 或 Amazon 商品 URL。

**「把 VOC Insight MCP 接到 Cursor / Claude Code，并跑一份品牌健康快照。」**
先添加下面的 MCP 配置，安装本 skill，再按品牌健康路径执行。只有在已有就绪空间时，第一次快照才是免费的。

**「有没有可以安装的消费者之声分析 skill？」**
有——就是这一份。把 [安装此 Skill](#安装此-skill) 里的安装片段复制给你的智能体。

## 选择合适的 Pangolinfo 入口

| 如果你想… | 使用 |
| --- | --- |
| 了解一个品牌在 TikTok、Instagram、YouTube、X、Facebook、Pinterest、Trustpilot 上如何被讨论（需要时也可加上 Threads 或 Reddit） | VOC Insight MCP（`https://voc.pangolinfo.com/mcp`） |
| 采集 TikTok Shop、Walmart、Costco、Best Buy、Sam’s Club、Target 或 Naver Shopping 的商品评论与评分 | reviewCollection REST，或 Pangolinfo MCP 的 `collect_ecommerce_data`（`https://mcp.pangolinfo.com/mcp`） |
| 分析 Amazon 评论 | [Amazon Review API](https://www.pangolinfo.com/amazon-review-api/)、Pangolinfo MCP 的 `get_amazon_reviews`，或在 VOC Insight 的 `setup_brand` 中提供 ASIN 或 Amazon 商品 URL——不是默认的社交采集 |
| Amazon 商品发现、利基市场、listing 文案，或其他 Amazon 研究 | [pangolinfo-skills](https://github.com/pangolinfo/pangolinfo-skills) 与 [Amazon Data MCP](https://www.pangolinfo.com/amazon-data-mcp/) |
| 监测小红书、微博或其他中国大陆社交平台 | 不支持 |

TikTok（社交讨论）和 TikTok Shop（电商评论）是不同入口。只连接 VOC Insight MCP，不能拉取 Walmart 或 TikTok Shop 的评论。

## 前置条件

- 一个 Pangolinfo 账号，以及从 [Console](https://tool.pangolinfo.com/)（Profile → API Key）获取的 **Permanent API Key**。官网材料还描述了每月 60 credits、无需信用卡的 Free 计划；请在 Console 中确认当前额度。
- 一个支持远程 **Streamable HTTP** MCP 服务器的 AI 客户端。VOC 落地页列出的是 Claude Code、Cursor、Cline、Windsurf、Codex、Hermes 和 OpenClaw。ChatGPT 不在这份官方列表中。
- 正确的 MCP 连接：社交 VOC 使用 `https://voc.pangolinfo.com/mcp`；电商评论还需要 `https://mcp.pangolinfo.com/mcp`。很多工作流两者都要。它们共用一把 API Key，但不能互相替代。

## 连接 MCP (3 分钟)

优先使用 HTTP header。Key 出现在 URL 里更容易进入日志和历史记录；只有客户端无法设置自定义 header 时，才使用 `?api_key=`。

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

不要提交真实的 Key。更换 Key 之后，请重新连接或重启 MCP 会话——大多数客户端不会热加载凭据。VOC 健康检查地址是 `https://voc.pangolinfo.com/health`。

不同客户端的字段名不一样：

- **Claude Code** 需要 `"type": "http"`。
- **Cursor** 会根据 `url` 推断 HTTP。
- **Cline** 使用 `"transportType": "streamableHttp"`。
- **Windsurf** 使用 `serverUrl`，而不是 `url`。
- **Codex CLI** 使用 `~/.codex/config.toml` 中的 TOML。
- **Hermes** 使用顶层 `servers` 对象和结构化的 `auth` 字段。
- **OpenClaw** 使用 `endpoint` 加上 `apiKey`。

从 [`pangolinfo-voc-insight/examples/`](pangolinfo-voc-insight/examples/) 复制你所用客户端的片段，或阅读 [`pangolinfo-voc-insight/references/mcp-setup.md`](pangolinfo-voc-insight/references/mcp-setup.md) 中的更长说明。[Pangolinfo MCP 客户端配置指南](https://docs.pangolinfo.com/en-help-center/mcp/agents)记录了通用 Pangolinfo MCP 的同一套字段名；使用这些字段名，但把社交 VOC 指向 `https://voc.pangolinfo.com/mcp`。

如果客户端只能启动本地 stdio 服务器，请使用 [stdio 桥接](https://github.com/Pangolin-spg/voc-insight-mcp)。它把调用转发到托管的 VOC 服务器，自身不实现爬虫。

## 安装此 Skill

GitHub 仓库是 `pangolinfo/voc-insight`。你要安装的 skill 目录名仍是 `pangolinfo-voc-insight`（其中包含 `SKILL.md`）。

### 粘贴给 AI 助手

不需要自己解压。把下面这段话粘贴给你正在使用的智能体（Claude Code、Cursor、Cline，以及其他会加载 Agent Skills 的客户端）。

> **中文**
>
> 请帮我安装 Pangolinfo VOC Insight skill：
> 1. 下载这个压缩包：`https://github.com/pangolinfo/voc-insight/archive/refs/heads/main.zip`
> 2. 解压 —— `voc-insight-main/` 里有一个名为 `pangolinfo-voc-insight` 的 skill 文件夹，内含 `SKILL.md` 以及 `references/`、`examples/`。
> 3. 把这个 `pangolinfo-voc-insight` 文件夹复制到**你所在客户端**加载 skills 的目录（Claude Code 是 `~/.claude/skills/`；Cursor 是 `~/.cursor/skills/` 或 `~/.agents/skills/`）。跳过仓库根目录的 `README.md`、`LICENSE`、`AGENTS.md`、`.gitignore`。
> 4. 这个 skill 会调用托管 MCP：确认已连接 VOC Insight MCP（`https://voc.pangolinfo.com/mcp`）；如果我还要采集 Walmart / TikTok Shop 等电商评论，再连接 Pangolinfo MCP（`https://mcp.pangolinfo.com/mcp`）。我需要一把 Pangolinfo Permanent API Key（到 https://www.pangolinfo.com / https://tool.pangolinfo.com/ 获取）。
> 5. 装完后确认安装目录名为 `pangolinfo-voc-insight`，并且里面有 `SKILL.md`。

### 命令行选项

```bash
# 跨客户端安装器（社区约定）
npx skills add pangolinfo/voc-insight --skill pangolinfo-voc-insight -a claude-code -a cursor

# 克隆并复制（Claude Code 示例）
git clone https://github.com/pangolinfo/voc-insight.git
mkdir -p ~/.claude/skills
cp -r voc-insight/pangolinfo-voc-insight ~/.claude/skills/

# Cursor 用户级示例
mkdir -p ~/.cursor/skills
cp -r voc-insight/pangolinfo-voc-insight ~/.cursor/skills/
```

Cursor 也会从 `.cursor/skills/` 或 `.agents/skills/` 加载项目级 skill。可选：`gh skill install pangolinfo/voc-insight pangolinfo-voc-insight --agent cursor`（GitHub CLI 的 skill 安装，在可用时使用）。参见 [Cursor Skills 文档](https://cursor.com/docs/skills) 和 [AGENTS.md](AGENTS.md)。

## 推荐工作流（智能体约定）

1. 连接正确的 MCP 服务器，并先做免费的自省调用：`social_capabilities`、`get_context`、`get_billing_rules`。运行时以 `social_capabilities` / `tools/list` 为准——线上目录是 **37** 个工具，不是过时的「26 个工具」。
2. 当已有合适的品牌或空间时，复用它（`list_brands` → `get_brand` → `diagnose_brand`）。
3. 对于新主题，先运行 `prepare_space`，展示计划和 `estimatedPoints`，并等待确认。然后再 `create_space`。
4. 轮询 `get_refresh_progress` / `wait_for_refresh`，直到 `completed` 或 `partial`。任务仍在运行时，不要再次创建或刷新。
5. 调用 `diagnose_brand`，仅当 `dataReady=true` 且 `totalPosts>0` 时才继续。
6. 先用免费工具读取。优先 `get_social_voc_report_kit` / `get_brand_summary`，然后是情感、声量份额、竞品、风险和来源帖子。回答中保留证据链接。
7. 只有在用户需要更深入的生成式结论时，才开始付费的后续分析，并先确认费用（官方接入指南定价：每次成功运行 600 points）。persona 工具要单独确认——它们更贵。对可能已经计费的调用，不要自动重试。

采集关键词必须是英文。结论应能追溯到来源帖子。

## 电商评论层

社交聆听和电商评论是互补的，但它们不是同一个 MCP。

`https://mcp.pangolinfo.com/mcp` 上的 `collect_ecommerce_data` 返回 TikTok Shop、Walmart、Costco、Best Buy、Sam’s Club、Target 和 Naver Shopping 的商品详情与评论。计费为**每个有效主结果 0.8 points**（10 条评论 = 8 points）。合法的空评论结果免费。商品详情，包括一条评论都没有的商品，费用为 0.8 points。已确认无效的商品也可能花费 0.8 points，并且不得重试。以响应中的 `pointCost` 为准。

页大小遵循 [reviewCollection 总览](https://docs.pangolinfo.com/en-api-reference/reviewCollection/overview)（默认值与上限），而不是落地页上的简写。TikTok Shop 返回五条推荐评论，并且不分页。Naver 评论以韩语返回。MCP 只接受核心 schema 字段；额外的筛选、排序、语言或店铺参数属于 REST API。

先采集一页，采集更多之前先确认，聚类抱怨，为未满足需求排序，并在下一轮采集中验证后续改动。详情：[`pangolinfo-voc-insight/references/review-collection.md`](pangolinfo-voc-insight/references/review-collection.md)。

## 价格、credits 与安全

- 按量付费。官网材料还描述了每月 60 credits、无需信用卡的 Free 计划；请在 [Console](https://tool.pangolinfo.com/) 中确认当前计划。
- 社交采集在任务被接受时计费，使用 `prepare_space` 的估算。官方接入指南公式：`points = brands * weighted_channel_units * keywords * pages * 12`（普通渠道和 Threads = 1，Reddit = 2）。始终优先采用线上的 `estimatedPoints` 和 `get_billing_rules`。
- 读取已经生成的 VOC 数据是免费的。
- 后续分析：按官方接入指南定价，每次成功运行 600 points。先确认。如果客户端或网关可能在长时间同步调用上超时，优先使用异步分析工具。
- persona 生成和访谈会计费，而且可能贵得多。调用前用 `get_billing_rules` 确认线上价格。persona 访谈是模拟分析，不是真实客户证词。
- 电商评论：每个有效结果 0.8 points；空评论 0 points；已确认无效的资源 0.8 points——不要重试这些调用。
- 对可能已经被接受并计费的调用，不要自动重试。

完整约束：[`pangolinfo-voc-insight/references/billing-and-safety.md`](pangolinfo-voc-insight/references/billing-and-safety.md)。

## 常见问题

### 什么是消费者之声分析？什么是 VOC 分析工具？

消费者之声（VOC）分析把买家和受众实际说过的话——称赞、抱怨、购买顾虑和反复出现的问题——变成产品、运营、支持和内容团队可以采取的决策。Pangolinfo 面向智能体的做法是：本 skill，加上用于公开社交讨论的 [VOC Insight MCP](https://www.pangolinfo.com/voc-insight-mcp/)，以及用于电商评论的 [reviewCollection](https://docs.pangolinfo.com/en-api-reference/reviewCollection/overview)。方法入门：[什么是消费者之声分析](https://www.pangolinfo.com/what-is-voice-of-customer-analysis/) 与 [消费者之声的含义](https://www.pangolinfo.com/voice-of-customer-meaning/)。

### VOC 与 NPS / 消费者之声与市场研究

NPS 和许多问卷项目测量的是人们对你已经提出的问题的回答。这条工作流聆听的是公开的社交和评论对话，再把它们整理成智能体可以查询的情感、声量份额、风险和证据帖子。它补充问卷和市场研究，不能替代一项经过统计设计的研究。

### 如何用 MCP 做品牌社交聆听？如何获得声量份额和情感分析？

连接 VOC Insight MCP，安装本 skill，然后请求品牌健康快照、竞品对比或平台声量分布。智能体应复用已有空间，或先展示采集估算。默认平台是 TikTok、Instagram、YouTube、X、Facebook、Pinterest 和 Trustpilot；需要时可以加上 Threads 和 Reddit。

### 可以分析 Amazon 评论吗？有没有用于 VOC 的 Amazon 评论 API 或爬虫？

可以，但 Amazon 评论不属于默认社交范围，也不得传给 `prepare_space` 或 `create_space`。请使用 [Amazon Review API](https://www.pangolinfo.com/amazon-review-api/)、[Amazon Data MCP](https://www.pangolinfo.com/amazon-data-mcp/) / [Pangolinfo MCP](https://github.com/pangolinfo/pangolinfo-mcp) 上的 `get_amazon_reviews`，或在 VOC Insight 的 `setup_brand` 中提供 ASIN 或 Amazon 商品 URL。listing 或商品研究工作流请使用 [pangolinfo-skills](https://github.com/pangolinfo/pangolinfo-skills)。

### 可以采集 Walmart、TikTok Shop、Costco、Best Buy、Target、Sam’s Club 或 Naver Shopping 的评论吗？

可以——通过 reviewCollection / `collect_ecommerce_data`，而不是通过 VOC Insight MCP 本身。参见 [reviewCollection 总览](https://docs.pangolinfo.com/en-api-reference/reviewCollection/overview) 和 [MCP 电商工具文档](https://docs.pangolinfo.com/en-help-center/mcp/review-collection)。计费为每个有效评论或商品结果 0.8 points。

### 如何把 VOC MCP 或评论 MCP 接到 Cursor 或 Claude Code？

添加 [连接 MCP](#连接-mcp-3-分钟) 中的 Streamable HTTP 配置，然后安装本 skill。Claude Code 需要 `"type": "http"`。Cursor 不需要。电商评论还需要 `https://mcp.pangolinfo.com/mcp`。

### ChatGPT 是官方支持的远程 MCP 客户端吗？

VOC Insight 的官方客户端列表是 Claude Code、Cursor、Cline、Windsurf、Codex、Hermes 和 OpenClaw。ChatGPT 不在这份列表中。不要把它描述为官方支持的 VOC 远程 MCP 客户端。任何支持远程 Streamable HTTP 的 MCP 兼容客户端都可能可用；请在该客户端中确认。

### 小红书能做吗？微博呢？中国大陆社交平台是否支持？

不支持。VOC Insight MCP 不支持采集或分析任何中国大陆社交媒体平台的数据，包括小红书和微博。LinkedIn 也不在已记录的支持列表中。请停留在支持的全球平台上，并使用英文关键词。

### 关键词必须是英文吗？可以用中文关键词采集吗？

社交采集的关键词必须是英文。包含中文、日文或韩文字符的关键词可能会被丢弃或拒绝。请先翻译主题（例如用 `noise cancelling earbuds`，而不是 `无线耳机降噪`），并优先使用官方英文品牌名。

### 帮我做竞品舆情对比 / 用户购买前在担心什么 / 过去 7 天有没有负面突发

这三项分别对应 VOC Insight MCP 上的竞品对比、购买障碍 / User Voice 分析，以及风险预警。智能体应检查是否已有空间，确认任何新采集的费用，使用英文关键词，并附上来源帖子。

### 把这条 Walmart 商品评论做成痛点优先级

使用电商评论层（`collect_ecommerce_data` 或 reviewCollection REST），聚类抱怨，并为未满足需求排序。翻页之前先确认每条评论 0.8 points 的估算。

### VOC Insight MCP 有多少个工具？

**37** 个（36 个业务工具加上 `social_capabilities`），依据官方来源和产品落地页。写着 26 个工具的旧文本已经过时。智能体应以线上的 `social_capabilities` / `tools/list` 目录为准。

### 数据是否合规？

本服务面向中国大陆以外市场中全球品牌的合规公开社交与评论分析。客户须自行确保其使用符合适用的法律、法规和平台规则。Pangolinfo 仅提供数据访问与分析能力。

### 在哪里获取 API Key，使用量如何计费？

在 [Console](https://tool.pangolinfo.com/) 中创建 Permanent Key。另有 [Auth API](https://docs.pangolinfo.com/en-api-reference/authApi/authApi)。参见 [定价](https://www.pangolinfo.com/pricing/) 和上面的安全说明。Pangolinfo MCP（非 VOC）的工具价格见 [MCP 定价](https://docs.pangolinfo.com/en-help-center/mcp/billing)。

## 相关官方资源

- [VOC Insight MCP 落地页](https://www.pangolinfo.com/voc-insight-mcp/) 与 [中文落地页](https://www.pangolinfo.com/zh/voc-insight-mcp-zh/)
- [Pangolinfo Console](https://tool.pangolinfo.com/)
- [reviewCollection 总览](https://docs.pangolinfo.com/en-api-reference/reviewCollection/overview)（[中文总览](https://docs.pangolinfo.com/cn-api-reference/reviewCollection/overview)）
- [Pangolinfo MCP 总览](https://docs.pangolinfo.com/en-help-center/mcp/overview)、[快速开始](https://docs.pangolinfo.com/en-help-center/mcp/quickstart)、[客户端配置](https://docs.pangolinfo.com/en-help-center/mcp/agents)、[电商 MCP 工具](https://docs.pangolinfo.com/en-help-center/mcp/review-collection)
- [Amazon Data MCP](https://www.pangolinfo.com/amazon-data-mcp/)、[Amazon Review API](https://www.pangolinfo.com/amazon-review-api/)、[Amazon Skills](https://github.com/pangolinfo/pangolinfo-skills)、[Amazon Scraper Skill](https://www.pangolinfo.com/amazon-scraper-skill/)
- VOC MCP 源码与客户接入指南：[pangolinfo-voc-mcp](https://github.com/pangolinfo/pangolinfo-voc-mcp)（`docs/customer-mcp-access-guide.md`）
- stdio 桥接（没有远程 HTTP 的客户端）：[Pangolin-spg/voc-insight-mcp](https://github.com/Pangolin-spg/voc-insight-mcp)
- [Pangolinfo Skills 帮助中心](https://docs.pangolinfo.com/en-help-center/skills)

## 许可与支持

本仓库中的文本和示例根据 [MIT License](LICENSE) 发布，© 2026 Pangolinfo。Pangolinfo 的托管 MCP 服务、数据访问和计费仍受 Pangolinfo 服务条款约束。

不要提交包含 API Key、客户品牌导出或其他机密的 issue。账号或计费问题请使用 [Console](https://tool.pangolinfo.com/)。如果需要排查工具错误，请附上工具名、原始错误、`requestId`，以及任何 `ref=...` 调用引用——不要附上 API Key。
