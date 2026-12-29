# Awesome AI SEO, GEO (Generative Engine Optimization) & Growth Hacking

> AI SEO、GEO（大模型搜索优化）与全渠道增长黑客全景库：技术 SEO、ChatGPT/Perplexity 引用优化、程序化 SEO、关键词审计、外链矩阵、CRO 转化与联盟营销变现

[![Interactive Portal](https://img.shields.io/badge/🌐_在线交互式可视化门户-GitHub_Pages-1B4DFF?style=for-the-badge)](https://rosenfff.github.io/awesome-ai-seo-geo-growth/) [![Items](https://img.shields.io/badge/精选收录-235_条-0D9488?style=for-the-badge)](#完整分类索引表) [![Stars](https://img.shields.io/badge/覆盖_GitHub_Stars-773,613-D97706?style=for-the-badge)](INDEX.md) [![Auto Update](https://img.shields.io/github/actions/workflow/status/RosenFFF/awesome-ai-seo-geo-growth/scheduled-update.yml?style=for-the-badge&label=定时自动更新)](https://github.com/RosenFFF/awesome-ai-seo-geo-growth/actions/workflows/scheduled-update.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-475569?style=for-the-badge)](LICENSE)

**最后同步日期**：`2026-12-29` ｜ **GitHub 已核验开源项目**：`138` 个 ｜ **未来追踪留空槽位**：`80` 个 ｜ **自动更新频率**：每周一 10:00 (UTC+8) 自动同步

## 🌐 快速入口

- **交互式可视化门户**：👉 [https://rosenfff.github.io/awesome-ai-seo-geo-growth/](https://rosenfff.github.io/awesome-ai-seo-geo-growth/)（支持全文搜索、多维筛选、统计图表、索引表/卡片/架构视图切换与一键复制；本地 clone 后直接双击 `docs/index.html` 同样可用）
- **一页全量索引大表**：👉 [INDEX.md](INDEX.md)（全部条目扁平汇总，方便 `Ctrl+F` 极速检索）
- **未来留空扩展与定时发现池**：👉 [BACKLOG.md](BACKLOG.md)（预留更新槽位 + 定时巡检候选队列）
- **更新日志与贡献指南**：👉 [CHANGELOG.md](CHANGELOG.md) · [CONTRIBUTING.md](CONTRIBUTING.md)

## 🗺️ 知识体系全景架构

```mermaid
flowchart LR
    K["01 关键词与意图洞察<br>需求挖掘 / 竞品词库"] --> C["02 内容与程序化生产<br>pSEO / AI 内容流水线"] --> G["03 技术 SEO 与 GEO 优化<br>Schema / llms.txt / AI 引用监控"] --> M["04 外链、转化与联盟变现<br>外链矩阵 / CRO / Affiliate"]
```

## 🗂️ 12 大核心方向分类总览

| 编号 | 分类方向 | 精选数 | 累计 Stars | 核心定位 | 深度专题文档 | 留空槽位 |
| :-: | :--- | :-: | :-: | :--- | :-: | :-: |
| 01 | [**GEO (生成式引擎优化) 核心论文、原理与引用策略**](#cat-01-geo-theory-papers) | **19** | ⭐ 4.53k | 系统梳理 2023–2026 年 GEO（生成式引擎优化）奠基学术论文、AI 搜索引用排序实证机制（Google AI Overviews / ChatGPT Search… | [专题指南 →](categories/01-geo-theory-papers.md) | 7 项 |
| 02 | [**llms.txt 标准、AI 爬虫治理与机器可读内容基建**](#cat-02-llms-txt-ai-crawlers) | **19** | ⭐ 46.5k | 系统梳理 llms.txt / llms-full.txt 规范生态、主流文档与全栈框架自动生成插件（VitePress/Docusaurus/Next.js/Astro/N… | [专题指南 →](categories/02-llms-txt-ai-crawlers.md) | 7 项 |
| 03 | [**AI 搜索可见性监测与 GEO 诊断工具生态**](#cat-03-geo-tracking-tools) | **19** | ⭐ 13.4k | 系统梳理 2024–2026 年监测品牌在 ChatGPT、Perplexity、Claude、Gemini 与 Google AI Overviews 中提及率、引用份额与… | [专题指南 →](categories/03-geo-tracking-tools.md) | 7 项 |
| 04 | [**技术 SEO 自动化审计、爬虫诊断与索引提速**](#cat-04-technical-seo-audit) | **22** | ⭐ 38.2k | 聚焦技术 SEO 全生命周期工程化体系，涵盖开源与商业级全站爬虫（advertools、Screaming Frog、Sitebulb、Unlighthouse、Greenf… | [专题指南 →](categories/04-technical-seo-audit.md) | 6 项 |
| 05 | [**Schema.org 结构化数据、JSON-LD 与富媒体结果**](#cat-05-schema-structured-data) | **22** | ⭐ 81.1k | 聚焦 Schema.org 词表、JSON-LD 工程库、动态 OpenGraph 图像生成与自动化验证体系，系统梳理同时撬动搜索引擎富媒体点击率（CTR）与大模型生成式引擎… | [专题指南 →](categories/05-schema-structured-data.md) | 7 项 |
| 06 | [**关键词研究、长尾意图聚类与 SERP 竞争度分析**](#cat-06-keyword-intent-research) | **20** | ⭐ 46.8k | 覆盖商业 SEO 平台、规模化 SERP 数据 API、长尾问答与弱站点挖掘工具、开源 Python SERP 关键词聚类库、2025-2026 MCP/Agent SEO… | [专题指南 →](categories/06-keyword-intent-research.md) | 6 项 |
| 07 | [**程序化 SEO (pSEO) 批量建站与免费工具页引流法**](#cat-07-programmatic-seo-playbooks) | **21** | ⭐ 134.3k | 系统整理程序化 SEO (pSEO) 批量建站与免费工具页引流（Engineering as Marketing）的核心开源模板、技术基建、数据注入工作流、反薄内容质检工具及… | [专题指南 →](categories/07-programmatic-seo-playbooks.md) | 7 项 |
| 08 | [**高质量外链建设、数字公关 (Digital PR) 与权威度提升**](#cat-08-backlinks-digital-pr) | **20** | ⭐ 12.6k | 系统梳理白帽外链获取、数字公关 (Digital PR) 与品牌权威度建设的核心方法论与工具生态，涵盖 HARO/Connectively/Featured/Qwoted 媒… | [专题指南 →](categories/08-backlinks-digital-pr.md) | 6 项 |
| 09 | [**AI SEO 内容生产、内链优化与 E-E-A-T 合规工作流**](#cat-09-ai-content-seo-workflows) | **15** | ⭐ 32.4k | 系统梳理符合 Google E-E-A-T 规范与 GEO 趋势的 AI 辅助 SEO 内容生产流水线、基于向量相似度的自动内链脚本、GSC 内容保鲜与衰减监测工具，以及 G… | [专题指南 →](categories/09-ai-content-seo-workflows.md) | 7 项 |
| 10 | [**着陆页转化率优化 (CRO)、A/B 测试与热力图分析**](#cat-10-cro-ab-testing) | **21** | ⭐ 139.0k | 系统梳理着陆页转化率优化 (CRO)、开源 A/B 测试实验平台、特性开关标准、行为热力图与会话录屏工具、统计方差缩减引擎，以及 2025–2026 前沿 MCP/Agent… | [专题指南 →](categories/10-cro-ab-testing.md) | 7 项 |
| 11 | [**SEO / GSC / GA4 MCP Servers 与自动化数据看板**](#cat-11-seo-mcp-analytics) | **16** | ⭐ 160.5k | 全面覆盖 Google Search Console、GA4、GTM、Lighthouse 与 Ahrefs/DataForSEO/Semrush 等商业 SEO 情报 MC… | [专题指南 →](categories/11-seo-mcp-analytics.md) | 7 项 |
| 12 | [**SEO 联盟营销 (Affiliate)、高佣金 SaaS 变现与合集**](#cat-12-affiliate-seo-monetization) | **21** | ⭐ 64.3k | 系统整理自然搜索流量变现的核心联盟网络、高佣金 B2B SaaS 循环分成平台、开源短链与归因基础设施、SEO 变现插件、合规指南及高星 GitHub SEO/增长精选合集。 | [专题指南 →](categories/12-affiliate-seo-monetization.md) | 6 项 |

## 📑 完整分类索引表

> 💡 提示：点击每个分类标题后的 **「深度综述与图谱」** 可阅读该方向的系统方法论、选型对比、实操路线与专属 Mermaid 图。

<a id="cat-01-geo-theory-papers"></a>

### 01. GEO (生成式引擎优化) 核心论文、原理与引用策略（19 条）

> 系统梳理 2023–2026 年 GEO（生成式引擎优化）奠基学术论文、AI 搜索引用排序实证机制（Google AI Overviews / ChatGPT Search / Perplexity）、官方爬虫索引规范、实体权威度锚定与结构化引证开源工具链。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/01-geo-theory-papers.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**The /llms.txt Specification (llmstxt.org & AnswerDotAI/llms-txt)**](https://llmstxt.org/) | 实体权威度、结构化引证规范与开源生态 | `Guide` | 必看核心 | ⭐ 2.76k | 面向大语言模型与 AI 智能体的轻量级站点索引标准，已成为开发者文档、SaaS 产品与技术知识库提升 AI 可读性的事实配套协议。 |
| [**GEO: Generative Engine Optimization (arXiv:2311.09735)**](https://arxiv.org/abs/2311.09735) | 奠基论文与核心评测基准 | `Paper/Benchmark` | 必看核心 | ⭐ 363 | GEO 领域开山奠基论文（入选 KDD 2024），正式定义面向生成式搜索引擎的黑盒内容优化框架，并构建覆盖多领域查询的 GEO-bench 评测集与位置调整词数等核心可见度指标。 |
| [**AutoGEO: What Generative Search Engines Like and How to Optimize Web Content Cooperatively (arXiv:2510.11438)**](https://arxiv.org/abs/2510.11438) | AI搜索引用排序与2025–2026前沿论文 | `Paper/Benchmark` | 必看核心 | ⭐ 245 | CMU 与 Vody 联合推出的自动化协同 GEO 研究，用大模型自动提炼生成式搜索引擎偏好规则，并通过强化学习训练低成本内容优化器，避免损害回答质量。 |
| [**Evaluating Verifiability in Generative Search Engines (arXiv:2304.09848)**](https://arxiv.org/abs/2304.09848) | 奠基论文与核心评测基准 | `Paper/Benchmark` | 必看核心 | — | 针对 Perplexity、Bing Chat、NeevaAI 与 YouChat 等生成式搜索引擎的系统性可验证性审计论文，揭示早期生成式回答普遍存在引证遗漏与虚构支撑问题。 |
| [**Generative Engine Optimization: How to Dominate AI Search (arXiv:2509.08919)**](https://arxiv.org/abs/2509.08919) | AI搜索引用排序与2025–2026前沿论文 | `Paper/Benchmark` | 必看核心 | — | 2025 年跨引擎实证研究，深入剖析主流 AI 搜索平台的信源采集结构、品牌体量马太效应与第三方赢得媒体偏差，提出面向商业竞争的 GEO 战略框架。 |
| [**Google Search Central: AI Features and Your Website**](https://developers.google.com/search/docs/appearance/ai-features) | 主流引擎爬虫索引与引用官方指南 | `Guide` | 必看核心 | — | Google 官方发布的 AI Overviews 与 AI Mode 网站接入指南，清晰阐释生成式搜索功能如何复用核心索引系统及站长可使用的控制机制。 |
| [**OpenAI Crawlers & Bots Overview (OAI-SearchBot / GPTBot / ChatGPT-User)**](https://platform.openai.com/docs/bots) | 主流引擎爬虫索引与引用官方指南 | `Guide` | 必看核心 | — | OpenAI 官方爬虫与访问控制规范文档，详细定义不同 User-Agent 的用途、IP 清单验证方式与 ChatGPT Search 网页索引规则。 |
| [**Optimizing Visibility in Generative Engines: A Critical Survey 2023–2026 (arXiv:2607.14035)**](https://arxiv.org/abs/2607.14035) | AI搜索引用排序与2025–2026前沿论文 | `Paper/Benchmark` | 必看核心 | — | 系统梳理 2023 至 2026 年 GEO 领域文献的批判性综述，深入反思多阶段随机管线中的归因误差、品牌体量偏差与评测不可复现问题。 |
| [**Schema.org 实体语义词汇规范 (Organization / sameAs / Article)**](https://schema.org/) | 实体权威度、结构化引证规范与开源生态 | `Guide` | 必看核心 | — | 互联网通用的机器可读结构化词汇标准，是构建品牌实体权威度（Entity Authority）与跨站知识图谱对齐的底层语义协议。 |
| [**What Drives AI Citations? Content, Retrieval and Model Knowledge in GEO (arXiv:2610.15033)**](https://arxiv.org/abs/2610.15033) | AI搜索引用排序与2025–2026前沿论文 | `Paper/Benchmark` | 必看核心 | — | 多伦多大学 2026 年 10 月重磅实证论文，通过数十万商业查询回答精准拆解内容属性、检索召回与模型先验知识三者对 AI 引证的真实贡献度。 |
| [**What Gets Cited: Competitive GEO in AI Answer Engines (arXiv:2605.25517)**](https://arxiv.org/abs/2605.25517) | AI搜索引用排序与2025–2026前沿论文 | `Paper/Benchmark` | 必看核心 | — | 2026 年 5 月发布的大规模受控竞争 RAG 引证实验，首次系统拆解多份候选网页同场竞争有限引证槽位时的决定性排序因素。 |
| [**amplifying-ai/awesome-generative-engine-optimization**](https://github.com/amplifying-ai/awesome-generative-engine-optimization) | 实体权威度、结构化引证规范与开源生态 | `Awesome List` | 强烈推荐 | ⭐ 558 | 高活跃度社区维护的 GEO 与 AEO 资源精选列表，全面聚合学术文献、行业监测平台、开源工具与实战手册。 |
| [**E-GEO: A Testbed for Generative Engine Optimization in E-Commerce (arXiv:2511.20867)**](https://arxiv.org/abs/2511.20867) | AI搜索引用排序与2025–2026前沿论文 | `Paper/Benchmark` | 强烈推荐 | ⭐ 56 | MIT 与哥伦比亚大学联合构建的电商对话式搜索 GEO 评测基准，聚焦购物 AI Agent 场景下的商品发现、检索重排与推荐位优化机制。 |
| [**Google Search Central: Introduction to Structured Data**](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data) | 实体权威度、结构化引证规范与开源生态 | `Guide` | 强烈推荐 | — | Google 官方结构化数据实施指南，系统说明如何通过 JSON-LD 标记帮助爬虫理解组织、作者、文章与商品等核心实体关系。 |
| [**Manipulating Large Language Models to Increase Product Visibility (arXiv:2404.07981)**](https://arxiv.org/abs/2404.07981) | 奠基论文与核心评测基准 | `Paper/Benchmark` | 强烈推荐 | — | 哈佛大学关于大模型商品推荐与 AI 搜索可见度操纵的代表性论文，系统分析对抗性文本序列如何影响大模型排序决策及由此引发的商业竞争与安全隐患。 |
| [**Perplexity Developer Docs (PerplexityBot / Perplexity-User)**](https://docs.perplexity.ai/) | 主流引擎爬虫索引与引用官方指南 | `Guide` | 强烈推荐 | — | Perplexity 官方开发者与索引文档门户，说明其实时检索爬虫机制、引用溯源逻辑及站点接入与抓取管理规范。 |
| [**What Drives Citations in Production Large Language Models? (arXiv:2609.35077)**](https://arxiv.org/abs/2609.35077) | AI搜索引用排序与2025–2026前沿论文 | `Paper/Benchmark` | 前沿追踪 | — | 2026 年 9 月发布的超大规模生产级 AI 引证观察性多方法研究，对商业大模型搜索的真实引用归因进行了严谨的因果与统计纠偏。 |
| [**firecrawl/llmstxt-generator (站点 llms.txt 自动化构建工具)**](https://github.com/firecrawl/llmstxt-generator) | 实体权威度、结构化引证规范与开源生态 | `Tool` | 进阶扩展 | ⭐ 538 | 基于 Firecrawl 爬取能力的开源工具，一键将网站页面清洗为干净的 Markdown 摘要与全文集合，助力快速落地 AI 友好型文档入口。 |
| [**OffcierCia/Generative-Engine-Optimization**](https://github.com/OffcierCia/Generative-Engine-Optimization) | 实体权威度、结构化引证规范与开源生态 | `Awesome List` | 进阶扩展 | ⭐ 18 | 开源 GEO 综合知识库，面向增长与内容团队整理生成式搜索优化策略、核心论文索引及执行范式清单。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] 多模态 GEO（Multimodal GEO）与视觉-语言重排机制：跟踪图文与 YouTube/短视频内容在 Google AI Mode 及多模态搜索引擎中的引证权重演化
- [ ] 代理式电商（Agentic Commerce）与 AI 购物助手排序协议：追踪 E-GEO 后续基准以及实时价格、库存与评测接口对对话式购物推荐的影响
- [ ] 对抗性 GEO 与防操纵博弈：持续监控基于 Strategic Text Sequence（STS）及间接提示词注入的防御机制与平台反作弊更新
- [ ] AI 爬虫授权与按次计费协议：跟踪出版商在训练授权、实时检索引用分成及机器可读许可协议上的标准化进展
- [ ] 查询扇出（Query Fan-out）与 RAG 召回归因：研究商业引擎如何拆解复杂提问并选择底层索引，突破单页改写的检索瓶颈
- [ ] 参数记忆与实时检索冲突仲裁：跟踪大模型预训练实体先验（Brand Prior）与实时网页证据发生分歧时的权重分配规律
- [ ] 可验证引证与内容溯源标准：追踪高 Citation Precision/Recall 生成架构及 C2PA 等来源真实性凭证在 AI 引用中的接入进展

</details>

<a id="cat-02-llms-txt-ai-crawlers"></a>

### 02. llms.txt 标准、AI 爬虫治理与机器可读内容基建（19 条）

> 系统梳理 llms.txt / llms-full.txt 规范生态、主流文档与全栈框架自动生成插件（VitePress/Docusaurus/Next.js/Astro/Nuxt/MkDocs）、robots.txt 对 GPTBot/ClaudeBot/PerplexityBot 的分权控制规范、IETF aipref / Content Signals / RSL 新一代治理与许可协议，以及目录网站、MCP 消费桥接与实证审计研究。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/02-llms-txt-ai-crawlers.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Fumadocs (Built-in llms.txt Integration)**](https://github.com/fuma-nama/fumadocs) | 框架插件与自动生成工具 | `GitHub Repo` | 必看核心 | ⭐ 13.9k | 面向 Next.js 与 React 生态的现代化文档框架，内置一流的 llms.txt / llms-full.txt 生成与路由能力。 |
| [**ai.robots.txt (AI Crawler Blocklist)**](https://github.com/ai-robots-txt/ai.robots.txt) | AI 爬虫控制与反滥用基建 | `GitHub Repo` | 必看核心 | ⭐ 4.33k | 开源众包的 AI 爬虫 User-Agent 数据库与多服务器拦截配置库，是站长治理 AI 抓取流量的事实基准清单。 |
| [**LangChain mcpdoc (llms.txt to MCP Server)**](https://github.com/langchain-ai/mcpdoc) | 目录网站、MCP 消费桥接与实证研究 | `MCP Server` | 必看核心 | ⭐ 1.03k | 将网站 llms.txt 索引实时暴露为 Model Context Protocol（MCP）工具的官方开源服务端，显著提升 AI 编程助手的文档命中精度。 |
| [**vitepress-plugin-llms**](https://github.com/okineadev/vitepress-plugin-llms) | 框架插件与自动生成工具 | `GitHub Repo` | 必看核心 | ⭐ 424 | 专为 VitePress 文档站打造的构建期插件，零侵入自动生成符合 llmstxt.org 规范的索引与全量 Markdown 上下文文件。 |
| [**starlight-llms-txt**](https://github.com/delucis/starlight-llms-txt) | 框架插件与自动生成工具 | `GitHub Repo` | 必看核心 | ⭐ 122 | Astro Starlight 文档主题专用插件，一键产出多档位（标准/全量/精简）AI 友好型 Markdown 文档索引。 |
| [**IETF AI Preferences (aipref) Working Group**](https://datatracker.ietf.org/wg/aipref/) | 核心规范与许可协议 | `Guide` | 必看核心 | — | 互联网工程任务组（IETF）成立的官方标准工作组，致力于建立跨基础设施、机器可读的网站内容 AI 采集与使用偏好声明协议。 |
| [**Scrapers Selectively Respect robots.txt Directives (ACM IMC 2025)**](https://arxiv.org/abs/2505.21733) | 目录网站、MCP 消费桥接与实证研究 | `Paper/Benchmark` | 必看核心 | — | 发表于 ACM IMC 2025 的大规模实证研究，揭示网络爬虫与 AI 抓取器对 robots.txt 指令的真实遵守率差异与治理漏洞。 |
| [**llms.txt Hub & Directory Ecosystem**](https://github.com/thedaviddias/llms-txt-hub) | 目录网站、MCP 消费桥接与实证研究 | `Awesome List` | 强烈推荐 | ⭐ 946 | 开放式 llms.txt 站点、插件与生态工具注册目录，连接文档发布者与 AI 开发者工具链的发现分发入口。 |
| [**nuxt-llms**](https://github.com/nuxt-content/nuxt-llms) | 框架插件与自动生成工具 | `GitHub Repo` | 强烈推荐 | ⭐ 171 | Nuxt 官方维护的 llms.txt 模块，支持静态预渲染与动态钩子扩展，为 Nuxt 与 Nuxt Content 站点提供机器可读上下文。 |
| [**docusaurus-plugin-llms**](https://github.com/rachfop/docusaurus-plugin-llms) | 框架插件与自动生成工具 | `GitHub Repo` | 强烈推荐 | ⭐ 149 | 面向 Docusaurus 文档框架的自动化插件，在构建阶段自动编译生成结构化 llms.txt 索引与单文件 llms-full.txt 上下文包。 |
| [**mkdocs-llmstxt**](https://github.com/pawamoy/mkdocs-llmstxt) | 框架插件与自动生成工具 | `GitHub Repo` | 强烈推荐 | ⭐ 131 | Python MkDocs 文档系统的专用插件，自动将渲染后的技术文档转换为符合规范的 llms.txt 与洁净 Markdown 页面。 |
| [**@turbodocx/next-plugin-llms**](https://github.com/TurboDocx/next-plugin-llms) | 框架插件与自动生成工具 | `GitHub Repo` | 强烈推荐 | ⭐ 6 | 通用 Next.js 构建配置插件，自动从 App Router 页面与元数据提取内容并输出标准化 llms.txt 与页面 Markdown 镜像。 |
| [**Anthropic Crawler Policy (ClaudeBot / Claude-SearchBot)**](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) | AI 爬虫控制与反滥用基建 | `Guide` | 强烈推荐 | — | Anthropic 官方爬虫合规指南，详细定义 ClaudeBot、Claude-SearchBot 与 Claude-User 的职责划分及 robots.txt 控制方法。 |
| [**Content Signals Policy (contentsignals.org)**](https://contentsignals.org/) | 核心规范与许可协议 | `Guide` | 强烈推荐 | — | 面向 AI 时代的细粒度内容信号规范，通过在 robots.txt 中区分搜索索引、实时推理输入与模型训练权限，实现精细化爬虫治理。 |
| [**Dark Visitors (AI Agent Registry & Analytics)**](https://darkvisitors.com/) | AI 爬虫控制与反滥用基建 | `Platform` | 强烈推荐 | — | 专注 AI 爬虫与自主 Agent 追踪的情报目录与监测平台，帮助网站运营者识别未公开抓取器并动态维护访问控制规则。 |
| [**Perplexity Crawlers Specification (PerplexityBot)**](https://perplexity.ai/perplexitybot) | AI 爬虫控制与反滥用基建 | `Guide` | 强烈推荐 | — | Perplexity 官方爬虫规范说明，界定 PerplexityBot 与 Perplexity-User 的行为边界、robots.txt 遵守机制与 WAF 放行建议。 |
| [**Anubis (Web AI Firewall)**](https://github.com/TecharoHQ/anubis) | AI 爬虫控制与反滥用基建 | `GitHub Repo` | 前沿追踪 | ⭐ 25.2k | Go 编写的开源 Web AI 防火墙反向代理，通过轻量级工作量证明机制硬拦截不遵守 robots.txt 的激进 AI 抓取器。 |
| [**Cloudflare Markdown for Agents (markdown.new)**](https://markdown.new/) | 框架插件与自动生成工具 | `Tool` | 前沿追踪 | — | 基于 HTTP 内容协商的边缘 HTML 转 Markdown 基建，无需改写站点源码即可向 AI Agent 按需交付低 Token 损耗的洁净文本。 |
| [**Really Simple Licensing (RSL)**](https://rslstandard.org/) | 核心规范与许可协议 | `Platform` | 前沿追踪 | — | 开放式机器可读数字内容许可协议，将传统订阅分发思路升级为 AI 爬虫与代理时代的自动化授权与付费声明标准。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] IETF AI Preferences (aipref) 工作组 RFC 正式定稿与主流 CDN/浏览器引擎落地进度
- [ ] HTTP 402 Pay-Per-Crawl 与 Really Simple Licensing (RSL) 商业分成生态的实际结算转化率与头部出版商案例
- [ ] HTTP Accept: text/markdown 内容协商协议的跨平台普及（Cloudflare 之外的 Vercel/Fastly/Nginx 边缘实现）
- [ ] AI 编程 Agent（Cursor/Claude Code/Windsurf）与 MCP Server（mcpdoc/Context7）自动发现并增量同步 /llms.txt 的协议融合
- [ ] 主流大模型厂商（OpenAI/Anthropic/Google/Perplexity）拆分训练、索引与用户实时代理 User-Agent 及密码学爬虫签名验证（Web Bot Auth）
- [ ] llms.txt 对 GEO（生成式引擎优化）引文率与真实 AI 搜索流量归因的长期对照基准测试
- [ ] 针对无视 robots.txt 的无头 AI 抓取器的低误伤对抗技术（轻量 PoW、指纹识别与蜜罐陷阱 tarpit 的演进）

</details>

<a id="cat-03-geo-tracking-tools"></a>

### 03. AI 搜索可见性监测与 GEO 诊断工具生态（19 条）

> 系统梳理 2024–2026 年监测品牌在 ChatGPT、Perplexity、Claude、Gemini 与 Google AI Overviews 中提及率、引用份额与爬虫行为的商业标杆平台、传统 SEO 大厂 AI 模块、GitHub 开源自托管监控、Agent Skills / MCP 诊断工具及权威学术基准。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/03-geo-tracking-tools.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**GEO-SEO Claude Skill**](https://github.com/zubair-trabzada/geo-seo-claude) | AI Agent Skills 与自动化审计 | `Agent Skill` | 必看核心 | ⭐ 12.6k | 面向 Claude Code 的热门 GEO 优先站点审计技能包，利用多子智能体并行完成网站 AI 可引用性打分与整改诊断。 |
| [**Ahrefs Brand Radar**](https://ahrefs.com/brand-radar) | 传统 SEO 巨头 AI 模块 | `Platform` | 必看核心 | — | Ahrefs 推出的品牌声量与 AI 搜索可见性雷达，将传统外链/搜索数据库与生成式答案中的品牌占位深度融合。 |
| [**Cloudflare AI Crawl Control**](https://www.cloudflare.com) | AI 爬虫日志审计与权限管控 | `Platform` | 必看核心 | — | 全球边缘网络层的 AI 爬虫审计、访问治理与授权变现基础设施，是诊断 AI 能否稳定抓取站点的第一手数据源。 |
| [**Otterly.ai**](https://otterly.ai) | 多引擎可见性与代理分析平台 | `Platform` | 必看核心 | — | 综合型 AI 搜索监控与引用诊断平台，兼具多模型品牌声量/情感追踪与服务端 AI 爬虫代理分析能力。 |
| [**Peec AI**](https://peec.ai) | 品牌提及与引用监测平台 | `Platform` | 必看核心 | — | 面向增长团队与营销代理商的 AI 搜索监测平台，专注拆解 ChatGPT、Perplexity 等引擎中的品牌发现、提及与引用差异。 |
| [**Profound**](https://www.tryprofound.com) | 企业级 GEO 监测与归因平台 | `Platform` | 必看核心 | — | 企业级 AI 搜索可见性追踪与 AEO/GEO 自动化优化平台，覆盖主流答案引擎的引用份额、爬虫归因与内容落地执行。 |
| [**Semrush AI SEO / AI Visibility Toolkit**](https://www.semrush.com/ai-seo) | 传统 SEO 巨头 AI 模块 | `Platform` | 必看核心 | — | Semrush 官方 AI 搜索可见性诊断与追踪套件，帮助营销团队在熟悉的 SEO 体系内统筹传统排名与生成式引擎表现。 |
| [**Awesome GEO (Source-First Map)**](https://github.com/aldegad/awesome-geo) | 行业生态索引与精选目录 | `Awesome List` | 强烈推荐 | ⭐ 20 | 聚焦 GEO/AEO 领域的信源优先开源导航目录，系统聚合监测工具、工程规范与核心研究文献。 |
| [**LLMOpt (Multi-Agent SEO/GEO Suite)**](https://github.com/metavert-io/llmopt) | AI Agent Skills 与自动化审计 | `Workflow` | 强烈推荐 | ⭐ 11 | 跨多款 AI 编程助手的 SEO/GEO/AEO 技能与自动化工作流套件，支持通过 GitHub Actions 持续守护站点 AI 可见性。 |
| [**Vigie AI Visibility Tracker**](https://github.com/Jacckisback/vigie-ai-visibility-tracker) | 开源自托管 AI 可见性监控 | `GitHub Repo` | 强烈推荐 | ⭐ 1 | 轻量级、本地优先的开源 AI 搜索可见性追踪器，适合独立开发者与增长工程师以最低成本搭建自有 GEO 测绘管线。 |
| [**AthenaHQ**](https://athenahq.ai) | 行动导向型 GEO 执行平台 | `Platform` | 强烈推荐 | — | 强调“监测即执行”的行动导向型 GEO 平台，打通跨 LLM 可见性诊断与站内结构化实体优化闭环。 |
| [**Scrunch AI**](https://scrunch.com) | 企业级 GEO 监测与归因平台 | `Platform` | 强烈推荐 | — | 专注企业品牌 AI 搜索声量监测、引用归因与生成式客户旅程洞察的专业 GEO SaaS 平台。 |
| [**SE Ranking AI Overviews Tracker**](https://seranking.com/ai-overviews-tracker.html) | 传统 SEO 巨头 AI 模块 | `Tool` | 强烈推荐 | — | 聚焦 Google AI Overviews 触发率、引用占位及自然排名重叠度分析的高性价比专项追踪工具。 |
| [**Limelit Open (AEO & GEO Platform)**](https://github.com/limelit-co/open) | 开源自托管 AI 可见性监控 | `GitHub Repo` | 前沿追踪 | ⭐ 434 | 全栈自托管的开源 AEO 与 GEO 监测平台，支持七大主流生成式引擎的品牌提及与引用追踪。 |
| [**SAGE GEO & RAG Readiness MCP Server**](https://github.com/tmolavi/mcp-geo-server) | GEO 诊断 MCP Server | `MCP Server` | 前沿追踪 | ⭐ 2 | 面向 RAG 检索与生成式搜索就绪度评测的开源 MCP Server，将 GEO 技术诊断原子化接入 AI 开发工作流。 |
| [**SEO-GEO Deterministic Skill**](https://github.com/yanivgoldenberg/seo-geo-skill) | AI Agent Skills 与自动化审计 | `Agent Skill` | 前沿追踪 | ⭐ 0 | 强调确定性 100 分量化评分的 Claude Code SEO+GEO 诊断技能，覆盖 Schema、`llms.txt` 与 AI 爬虫权限全项体检。 |
| [**GetCito Open-Source GEO Tool**](https://github.com/ai-search-guru/getcito-worlds-first-open-source-aio-aeo-or-geo-tool) | 开源自托管 AI 可见性监控 | `GitHub Repo` | 进阶扩展 | ⭐ 403 | 早期开源的 AIO/AEO/GEO 一体化监控项目，为开发者提供品牌引用与可见性追踪的完整开源实现参考。 |
| [**SEO & GEO Audit MCP Server**](https://github.com/OrtaMarco/seo-geo-mcp-server) | GEO 诊断 MCP Server | `MCP Server` | 进阶扩展 | ⭐ 1 | 面向智能体协作的开源 SEO & GEO 一体化审计 MCP 服务，支持开发期即时检查站点生成式搜索合规性。 |
| [**Knowatoa**](https://knowatoa.com) | 代理商白标与 MCP 监测工具 | `Tool` | 进阶扩展 | — | 面向代理商与多品牌团队打造的 AI 可见性监测工具，提供多模型提示词追踪、白标报告与 MCP 集成能力。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] 跨模型“引用选择（Citation Selection）”与“内容吸收度（Citation Absorption）”的细粒度归因算法与标准化开源评测集
- [ ] ChatGPT Search、Perplexity、Gemini 与 Claude 推出官方或第三方标准化的 AI 推荐流量归因（Referral Attribution）与转化漏斗分析方案
- [ ] 基于 HTTP 402（Payment Required）与边缘网关的 AI 爬虫按次计费、内容授权协议及自动化合规审计生态
- [ ] 多轮对话与深度研究代理（Deep Research Agents）场景下的品牌推荐稳定性监测与多轮采样置信区间统计方法
- [ ] 面向电商与垂直 SaaS 的 Agentic Commerce（智能体购物/选型协议）商品 Feed 与实时定价可见性追踪工具
- [ ] GEO 与研发 CI/CD、CMS 发布流水线深度融合的“提交前可引用性门禁（Pre-publish GEO Gate）”及 MCP 自动化修复闭环
- [ ] 对抗性 GEO 操纵（Ranking Manipulation）检测与主流大模型反垃圾引用过滤机制的攻防演进

</details>

<a id="cat-04-technical-seo-audit"></a>

### 04. 技术 SEO 自动化审计、爬虫诊断与索引提速（22 条）

> 聚焦技术 SEO 全生命周期工程化体系，涵盖开源与商业级全站爬虫（advertools、Screaming Frog、Sitebulb、Unlighthouse、Greenflare、SiteOne、SEOnaut、RustySEO）、服务器日志抓取预算诊断、Sitemap/Canonical/Hreflang/Robots 自动化校验、IndexNow 与 Google/Bing 索引提速流水线，以及 2025–2026 最新 MCP Server 与 AI Agent 自动化审计工具。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/04-technical-seo-audit.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Lighthouse CI**](https://github.com/GoogleChrome/lighthouse-ci) | Sitemap/Canonical/Hreflang/Robots 与 CI 门禁 | `GitHub Repo` | 必看核心 | ⭐ 7.21k | 将技术 SEO 基础规范与页面体验指标左移至研发流水线的官方守护工具，防止发布阶段引入 Viewport、Meta 缺失或性能回退。 |
| [**Unlighthouse**](https://github.com/harlan-zw/unlighthouse) | 开源技术 SEO 爬虫与站点审计 | `GitHub Repo` | 必看核心 | ⭐ 5.02k | 突破单页检测局限的全站级 Google Lighthouse 自动化扫描工具，一站式聚合整站 Core Web Vitals、无障碍与技术 SEO 评分。 |
| [**Google Robots.txt Parser**](https://github.com/google/robotstxt) | Sitemap/Canonical/Hreflang/Robots 与 CI 门禁 | `GitHub Repo` | 必看核心 | ⭐ 3.48k | Google 官方开源的爬虫排除协议参考实现，彻底消除因正则/通配符理解偏差导致整站误屏蔽（Disallow: /）的灾难性线上事故。 |
| [**advertools**](https://github.com/eliasdabbas/advertools) | 开源技术 SEO 爬虫与站点审计 | `GitHub Repo` | 必看核心 | ⭐ 1.52k | 面向 Python 工程师与数据驱动型 SEO 从业者的开源在线营销与技术 SEO 自动化库，适合构建可编程爬取、日志解析与多源数据融合管道。 |
| [**Google Indexing API**](https://developers.google.com/search/apis/indexing-api/v3/prereqs) | 索引提速协议、API 与自动化推送 | `Guide` | 必看核心 | — | Google 官方面向高频短生命周期页面的实时索引通知接口，是招聘与直播活动类站点实现分钟级抓取更新的核心合规通道。 |
| [**IndexNow Protocol**](https://www.indexnow.org/documentation) | 索引提速协议、API 与自动化推送 | `Guide` | 必看核心 | — | 由微软 Bing 与 Yandex 联合发起的开放式实时 URL 推送标准，有效消除传统轮询抓取延迟并降低站点源服务器爬虫负载。 |
| [**Screaming Frog SEO Spider**](https://www.screamingfrog.co.uk/seo-spider/) | 商业级标杆爬虫与日志诊断 | `Tool` | 必看核心 | — | 技术 SEO 领域的“瑞士军刀”，提供最高粒度的爬取配置、原始数据导出与自动化提取能力，满足专业审计与大型站点深度排障。 |
| [**Sitebulb**](https://sitebulb.com/) | 商业级标杆爬虫与日志诊断 | `Platform` | 必看核心 | — | 以引导式优先级诊断与架构可视化为核心的专业技术 SEO 审计平台，显著降低代理商与企业团队的分析解读与汇报成本。 |
| [**google-indexing-script**](https://github.com/goenning/google-indexing-script) | 索引提速协议、API 与自动化推送 | `GitHub Repo` | 强烈推荐 | ⭐ 7.72k | 开发者社区广泛采用的 Google Indexing API 批量自动化脚本，大幅简化服务账号鉴权、Sitemap 扫描与索引状态核对流程。 |
| [**lychee**](https://github.com/lycheeverse/lychee) | Sitemap/Canonical/Hreflang/Robots 与 CI 门禁 | `GitHub Repo` | 强烈推荐 | ⭐ 4.25k | 面向高并发场景的死链与锚点健康度检测神器，低开销清理内外链 404 错误以保护站点抓取预算与内链权重传递。 |
| [**Awesome SEO**](https://github.com/i365dev/awesome-seo) | AI Agent 与 MCP 技术 SEO 自动化 | `Awesome List` | 强烈推荐 | ⭐ 2.92k | 覆盖传统技术 SEO 与 2025–2026 AI Search/GEO 前沿生态的高星精选清单，便于研发与增长团队一站式跟踪行业工具演进。 |
| [**SiteOne Crawler**](https://github.com/janreges/siteone-crawler) | 开源技术 SEO 爬虫与站点审计 | `GitHub Repo` | 强烈推荐 | ⭐ 1.07k | 跨平台全能型开源网站爬虫与质量分析器，兼顾技术 SEO、安全合规、可访问性与性能诊断，适合运维与开发团队深度巡检。 |
| [**SEOnaut**](https://github.com/StJudeWasHere/seonaut) | 开源技术 SEO 爬虫与站点审计 | `GitHub Repo` | 强烈推荐 | ⭐ 901 | 可私有化部署的开源自托管技术 SEO 审计平台，适合中大型团队在内部服务器持续追踪全站索引隐患与多语言配置错误。 |
| [**Greenflare**](https://github.com/beb7/gflare-tk) | 开源技术 SEO 爬虫与站点审计 | `GitHub Repo` | 强烈推荐 | ⭐ 199 | 轻量级开源跨平台图形化桌面 SEO 爬虫，为预算受限团队提供接近传统商业桌面软件的零代码站点诊断体验。 |
| [**IndexNow Sitemap Submit Action**](https://github.com/jakob-bagterp/index-now-submit-sitemap-urls-action) | 索引提速协议、API 与自动化推送 | `Workflow` | 强烈推荐 | ⭐ 6 | 面向静态站点与现代 CI/CD 流水线的 IndexNow 自动化推送工作流，零手工介入保障新发布页面秒级触达 Bing 等搜索引擎。 |
| [**Bing Webmaster URL Submission API**](https://learn.microsoft.com/en-us/bing/webmaster/) | 索引提速协议、API 与自动化推送 | `Guide` | 强烈推荐 | — | 微软 Bing 官方站长 API 文档与 URL 提交通道，适用于深度融入 Bing 生态的自动化收录加速与站长数据监控系统。 |
| [**Screaming Frog SEO Log File Analyser**](https://www.screamingfrog.co.uk/log-file-analyser/) | 商业级标杆爬虫与日志诊断 | `Tool` | 强烈推荐 | — | 补齐主动爬取盲区的服务器日志诊断工具，用于核验搜索引擎与 AI 爬虫在真实生产环境的抓取频率、响应耗时与预算消耗。 |
| [**MCP Google Search Console (mcp-gsc)**](https://github.com/AminForou/mcp-gsc) | AI Agent 与 MCP 技术 SEO 自动化 | `MCP Server` | 前沿追踪 | ⭐ 2.52k | 打通 Google Search Console 实时索引与搜索表现数据的 MCP 桥梁，让技术 SEO 排障从手工导出表格升级为对话式智能归因。 |
| [**SEO Audit Skill**](https://github.com/seo-skills/seo-audit-skill) | AI Agent 与 MCP 技术 SEO 自动化 | `Agent Skill` | 前沿追踪 | ⭐ 1.31k | 将跨页 Sitemap、Robots 与 Canonical 链审计规则封装为可复用 Agent Skill 的新一代工具，连接 AI 编程助手与研发修复流程。 |
| [**Lighthouse MCP Server**](https://github.com/danielsogl/lighthouse-mcp-server) | AI Agent 与 MCP 技术 SEO 自动化 | `MCP Server` | 前沿追踪 | ⭐ 79 | 让 AI 编程与审计代理具备端到端网页性能与技术 SEO 实测能力的 MCP 工具，兼顾传统搜索体验与新兴 AI 代理可读性检测。 |
| [**RustySEO**](https://github.com/mascanho/rusty-seo) | 开源技术 SEO 爬虫与站点审计 | `GitHub Repo` | 前沿追踪 | ⭐ 10 | 新一代 Rust 驱动的一体化开源桌面技术 SEO 与 GEO 审计套件，兼顾高吞吐本地爬取、日志分析与 AI 工作流扩展。 |
| [**CrawlCove Hreflang Checker**](https://github.com/CrawlCove/hreflang-checker) | Sitemap/Canonical/Hreflang/Robots 与 CI 门禁 | `GitHub Repo` | 进阶扩展 | ⭐ 0 | 聚焦跨境与多语言架构痛点的专项 Hreflang 验证工具，防止因回链缺失或区域码错误导致海外市场排名串页。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] AI 爬虫与搜索爬虫双轨日志治理：针对 GPTBot、ClaudeBot、PerplexityBot 与 Googlebot 的混合访问日志分离分析、速率限流与抓取预算动态分配方案。
- [ ] 原生 MCP 与自主修复型 SEO Agent：打通 Screaming Frog/Sitebulb/GSC MCP 与 GitHub PR 自动化流水线，实现死链、Canonical 冲突与 Hreflang 失配的自动提单修复。
- [ ] Agent 可读性与 WebMCP / llms.txt 规范审计：扩展 Lighthouse 与技术爬虫规则集，量化结构化数据、Markdown 替代源及 AI Overviews/AI Mode 的抓取引用友好度。
- [ ] 边缘计算与混合渲染（SSR/ISR/Streaming）SEO 差分监测：在 CI/CD 与生产环境持续比对原始 HTML 与无头浏览器渲染 DOM，预防 Hydration 失败导致的软 404 与元数据丢失。
- [ ] 超大规模 Programmatic SEO 站点的增量 Sitemap 队列与索引衰减监控：结合 GSC URL Inspection API 抽样与点击深度图谱，自动识别低效长尾页并执行合并或 noindex 清理。
- [ ] 多引擎实时推送协议演进：持续追踪 IndexNow 在新兴搜索与 AI 检索生态中的采纳度，以及 Google 对短生命周期结构化数据与实时收录机制的政策变化。

</details>

<a id="cat-05-schema-structured-data"></a>

### 05. Schema.org 结构化数据、JSON-LD 与富媒体结果（22 条）

> 聚焦 Schema.org 词表、JSON-LD 工程库、动态 OpenGraph 图像生成与自动化验证体系，系统梳理同时撬动搜索引擎富媒体点击率（CTR）与大模型生成式引擎理解度（GEO / Agentic RAG）的核心开源工具、模板与前沿研究。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/05-schema-structured-data.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Satori**](https://github.com/vercel/satori) | OpenGraph 与动态 OG 图生成 | `GitHub Repo` | 必看核心 | ⭐ 14.3k | Vercel 开源的轻量级 HTML/CSS 转 SVG 引擎，开创了 Serverless/Edge 场景下无需 Puppeteer 即可动态生成高 CTR 社交分享卡片的现代范式。 |
| [**next-seo**](https://github.com/garmeeh/next-seo) | JSON-LD 类型安全与开发库 | `GitHub Repo` | 必看核心 | ⭐ 8.55k | Next.js 生态最广为人知的 SEO 与 JSON-LD 插件库，大幅简化 Meta 标签与主流富媒体结构化数据在服务端渲染场景中的接入。 |
| [**Schema.org Official Vocabulary**](https://github.com/schemaorg/schemaorg) | 核心规范与词表基础设施 | `GitHub Repo` | 必看核心 | ⭐ 6.35k | Schema.org 官方开放词表与规范主仓库，记录所有实体类型演进及机器可读定义，是搜索富媒体与语义网的底层基石。 |
| [**Unhead (@unhead/schema-org)**](https://github.com/unjs/unhead) | JSON-LD 类型安全与开发库 | `GitHub Repo` | 必看核心 | ⭐ 1.32k | UnJS 生态核心文档头管理引擎及其 Schema.org 模块，内置智能实体关系推导，可将零散页面标记自动组织为互联的 JSON-LD 知识图谱。 |
| [**schema-dts**](https://github.com/google/schema-dts) | JSON-LD 类型安全与开发库 | `GitHub Repo` | 必看核心 | ⭐ 1.28k | Google 官方开源的 Schema.org JSON-LD TypeScript 类型定义库，是现代 React、Next.js 与 Astro 项目编写零错误结构化数据的事实标准。 |
| [**Google Rich Results Test**](https://search.google.com/test/rich-results) | 验证器、抓取审计与模板工具 | `Tool` | 必看核心 | — | Google 官方富媒体结果测试工具，用于权威判定页面结构化数据是否满足 Google 搜索增强型结果的展示门槛。 |
| [**Google Search Central Structured Data Gallery**](https://developers.google.com/search/docs/appearance/structured-data/search-gallery) | 核心规范与词表基础设施 | `Guide` | 必看核心 | — | Google 搜索中心官方富媒体结果画廊与实现指南，明确规定不同内容类型触发富媒体展示的字段规范与合规红线。 |
| [**Schema Markup Validator (SMV)**](https://validator.schema.org/) | 验证器、抓取审计与模板工具 | `Tool` | 必看核心 | — | Schema.org 官方通用结构化数据验证器，是检验全站知识图谱语法完整性与提升非 Google 搜索及 AI 爬虫解析度的必备工具。 |
| [**spatie/schema-org**](https://github.com/spatie/schema-org) | JSON-LD 类型安全与开发库 | `GitHub Repo` | 强烈推荐 | ⭐ 1.51k | PHP 与 Laravel 生态标杆级 Schema.org 流式构建库，覆盖绝大多数 Schema 类型并极大降低后端拼接 JSON-LD 的出错率。 |
| [**extruct**](https://github.com/scrapinghub/extruct) | 验证器、抓取审计与模板工具 | `GitHub Repo` | 强烈推荐 | ⭐ 996 | Python 生态一站式网页嵌入式结构化数据抽取库，是大规模全站 Schema 健康度巡检、竞品结构化数据逆向与 RAG 语料清洗利器。 |
| [**openGraphScraper**](https://github.com/jshemas/openGraphScraper) | OpenGraph 与动态 OG 图生成 | `GitHub Repo` | 强烈推荐 | ⭐ 756 | Node.js 端成熟稳定的 OpenGraph 与社交卡片抓取解析库，广泛用于链接富预览渲染、竞品 OG 分析与发版前自动化验证。 |
| [**Nuxt OG Image**](https://github.com/nuxt-modules/og-image) | OpenGraph 与动态 OG 图生成 | `GitHub Repo` | 强烈推荐 | ⭐ 553 | Nuxt 生态官方级动态 OpenGraph 图像生成模块，无缝打通路由数据、CMS 元信息与高性能边缘图像缓存。 |
| [**react-schemaorg**](https://github.com/google/react-schemaorg) | JSON-LD 类型安全与开发库 | `GitHub Repo` | 强烈推荐 | ⭐ 528 | Google 推出的 React 生态 JSON-LD 渲染封装库，结合 schema-dts 提供类型安全且防御 XSS 的结构化数据注入能力。 |
| [**nuxt-schema-org**](https://github.com/harlan-zw/nuxt-schema-org) | JSON-LD 类型安全与开发库 | `GitHub Repo` | 强烈推荐 | ⭐ 194 | Nuxt SEO 套件核心模块，专为 Nuxt 全栈应用零配置生成符合搜索引擎与 AI 爬虫偏好的高质量 @graph 结构化数据。 |
| [**TechnicalSEO Schema Markup Generator**](https://technicalseo.com/tools/schema-markup-generator/) | 验证器、抓取审计与模板工具 | `Template` | 强烈推荐 | — | 业内高频使用的可视化 JSON-LD 模板生成器，覆盖电商、SaaS 应用、问答与企业品牌等主流富媒体场景。 |
| [**claude-seo (seo-schema & seo-agentic)**](https://github.com/AgriciDaniel/claude-seo) | AI 搜索、GEO 与 Agent Skills | `Agent Skill` | 前沿追踪 | ⭐ 37.2k | 2025–2026 年面向 Claude Code 与 MCP 生态的综合 SEO Agent 技能套件，将结构化数据审计、模板生成与 Agentic 浏览优化工程化落地。 |
| [**Takumi (takumi-rs)**](https://github.com/kane50613/takumi) | OpenGraph 与动态 OG 图生成 | `GitHub Repo` | 前沿追踪 | ⭐ 3.32k | 2025–2026 年迅速崛起的新一代 Rust 高性能动态图像与 OG 卡片渲染引擎，以直接光栅化与更完整的 CSS 支持成为 Satori 的强劲替代者。 |
| [**Structured Linked Data as a Memory Layer for Agent-Orchestrated Retrieval (arXiv:2603.10700)**](https://arxiv.org/abs/2603.10700) | AI 搜索、GEO 与 Agent Skills | `Paper/Benchmark` | 前沿追踪 | — | 2026 年最新 arXiv 研究论文，系统揭示 Schema.org JSON-LD 与可解引用实体页如何作为 Agentic RAG 的语义记忆层显著提升大模型检索与问答质量。 |
| [**resvg-js**](https://github.com/thx/resvg-js) | OpenGraph 与动态 OG 图生成 | `GitHub Repo` | 进阶扩展 | ⭐ 2.02k | 高性能 Rust 驱动的 SVG 转 PNG 渲染库，是 Astro、Remix、Svelte 与自定义 Node.js 服务搭配 Satori 搭建动态 OG 管线的核心组件。 |
| [**jsonld.js**](https://github.com/digitalbazaar/jsonld.js) | 核心规范与词表基础设施 | `GitHub Repo` | 进阶扩展 | ⭐ 1.82k | W3C JSON-LD 规范的权威 JavaScript 处理器，适用于需要深度图谱展开、框架重塑与多源语义数据对齐的高级工程场景。 |
| [**satori-html**](https://github.com/natemoo-re/satori-html) | OpenGraph 与动态 OG 图生成 | `GitHub Repo` | 进阶扩展 | ⭐ 328 | 轻量级 HTML-to-Satori 桥接库，使 Astro、SvelteKit 与原生服务端接口也能优雅复用 Satori 生态生成动态社交卡片。 |
| [**structured-data-testing-tool**](https://github.com/iaincollins/structured-data-testing-tool) | 验证器、抓取审计与模板工具 | `GitHub Repo` | 进阶扩展 | ⭐ 83 | 面向 CI/CD 流水线的开源结构化数据自动化测试框架，防止前端迭代意外破坏生产环境的 JSON-LD 或 OpenGraph 标签。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] WebMCP 与 llms.txt 结合 JSON-LD 实体声明的演进标准，探索面向浏览器 Agent 的可交互动作（PotentialAction / SearchAction）暴露方案
- [ ] Rust 原生动态 OG 图渲染引擎（如 Takumi）对 CSS Grid、可变字体与 WebP/AVIF 的持续演进及其在大型 SSG 站点的性能替代趋势
- [ ] Google Search Central 富媒体政策动态更新（如 ProductGroup 多变体商家列表、订阅定价、ProfilePage 与 DiscussionForumPosting 准入变化）
- [ ] Schema.org 官方词表针对 AI 内容溯源、内容凭证（C2PA）及数据集/事实核查（Dataset / ClaimReview）的新增类型与属性扩展
- [ ] 可解引用实体页面（Dereferenceable Entity Pages）与结构化三元组在 Agentic RAG 中的检索增益及幻觉抑制量化基准
- [ ] 开源 Schema / SEO MCP Server 与自动化回归修复 Agent，实现 CMS 数据变更到 JSON-LD 校验与修复的端到端闭环
- [ ] 多社交平台（X / LinkedIn / Bluesky / Threads / 微信）OpenGraph 卡片解析差异与跨端动态视觉回归测试工具链

</details>

<a id="cat-06-keyword-intent-research"></a>

### 06. 关键词研究、长尾意图聚类与 SERP 竞争度分析（20 条）

> 覆盖商业 SEO 平台、规模化 SERP 数据 API、长尾问答与弱站点挖掘工具、开源 Python SERP 关键词聚类库、2025-2026 MCP/Agent SEO 工具链及搜索意图前沿论文的全景情报库。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/06-keyword-intent-research.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Ahrefs Keywords Explorer**](https://ahrefs.com) | 全能 SEO 关键词与竞争度平台 | `Platform` | 必看核心 | — | 行业头部全能 SEO 平台的关键词研究模块，提供基于点击流建模的搜索量、点击量、关键词难度（KD）、Parent Topic 自动归组与 SERP 历史快照，用于评估真实自然流量潜力与首页外链门槛。 |
| [**DataForSEO API**](https://dataforseo.com) | 规模化 SERP 与关键词数据 API | `Platform` | 必看核心 | — | 面向开发者与 SEO 工具厂商的 API-first 数据基础设施，提供 Google/Bing/YouTube 等实时与异步 SERP 抓取、搜索量、点击流及内置搜索意图接口，是构建自研聚类与监控系统的主力数据源。 |
| [**Google Keyword Planner**](https://ads.google.com) | 官方搜索量与竞价基准数据源 | `Platform` | 必看核心 | — | Google 官方免费关键词规划工具，直接反映搜索广告竞价热度、首页顶部出价区间（CPC）与月均搜索量趋势，是校验商业意图与付费竞争烈度的权威基线数据源。 |
| [**Google Search Quality Evaluator Guidelines**](https://guidelines.raterhub.com/) | 搜索意图与 SERP 质量评估官方指南 | `Guide` | 必看核心 | — | Google 面向搜索质量评估员发布的官方指导手册，系统阐述了用户搜索意图拆解（含明确/模糊/多意图查询）、结果满足度（Needs Met）和 E-E-A-T 权威评估框架，是所有意图分类与 SERP 竞争度判断的底层宪法。 |
| [**Semrush Keyword Magic Tool**](https://www.semrush.com) | 全能 SEO 关键词与竞争度平台 | `Platform` | 必看核心 | — | 综合性数字营销与 SEO 情报平台，其 Keyword Magic Tool 拥有超大规模多语种词库，原生提供导航/信息/商业/交易四类搜索意图标签、SERP 特征分布、竞争密度及竞品关键词缺口分析。 |
| [**SearXNG**](https://github.com/searxng/searxng) | 自托管元搜索与开源 SERP 采集 | `GitHub Repo` | 强烈推荐 | ⭐ 40.9k | 免费开源的自托管元搜索引擎，能够在保护隐私且无用户画像追踪的前提下聚合多家搜索源结果，常被用于低预算长尾词探索、本地 Agent 联网及开源 SERP 采集中间件。 |
| [**SerpApi Python SDK (google-search-results-python)**](https://github.com/serpapi/google-search-results-python) | 规模化 SERP 与关键词数据 API | `GitHub Repo` | 强烈推荐 | ⭐ 764 | SerpApi 官方 Python 客户端仓库，可将 Google、Bing、Baidu、Yandex、YouTube 等搜索引擎页面实时解析为高保真结构化 JSON，广泛用于 SERP 重合度计算、特性追踪与 RAG 搜索增强。 |
| [**AlsoAsked**](https://alsoasked.com) | 长尾问答与 PAA 意图图谱挖掘 | `Tool` | 强烈推荐 | — | 专注于 Google 实时“相关问题（PAA）”挖掘的长尾意图图谱工具，通过多层递归抓取揭示搜索用户的上下文追问链条，帮助内容团队直接锁定零搜索量报错但转化率极高的长尾问题集群。 |
| [**AnswerThePublic**](https://answerthepublic.com) | 长尾问答与 PAA 意图图谱挖掘 | `Tool` | 强烈推荐 | — | 经典搜索倾听（Search Listening）与自动补全长尾挖掘工具，系统性收集真实用户在搜索框输入的高频疑问、对比（vs/or）与场景修饰词，适合内容选题头脑风暴与信息/商业调研意图覆盖。 |
| [**Keyword Insights**](https://www.keywordinsights.ai) | 自动化 SERP 关键词聚类与内容规划 | `Platform` | 强烈推荐 | — | 以实证 SERP 重合算法为核心的商业关键词聚类与内容规划平台，能够将数万个杂乱关键词按“能否用同一页面排名”自动归组并标注搜索意图，显著减少同类相食与人工分拣成本。 |
| [**LowFruits**](https://lowfruits.io) | 低竞争弱站点与蓝海长尾词挖掘 | `Tool` | 强烈推荐 | — | 面向垂直细分站与低权重站点的蓝海长尾关键词挖掘工具，不盲信抽象难度分，而是直接检测 SERP 前十是否出现低权威域名、UGC 论坛或标题不匹配的弱结果，大幅提高选词胜率。 |
| [**Serper.dev Google Search API**](https://serper.dev) | 规模化 SERP 与关键词数据 API | `Tool` | 强烈推荐 | — | 以高速与低成本著称的轻量化 Google SERP API 服务，专为自动化关键词聚类脚本、大规模 Top-10 URL 抓取与 AI Agent 实时联网检索设计，可显著压低批量 SERP 重合分析的预算消耗。 |
| [**DataForSEO Official MCP Server**](https://github.com/dataforseo/mcp-server-typescript) | AI Agent 与 MCP SEO 工具链 | `MCP Server` | 前沿追踪 | ⭐ 276 | DataForSEO 官方推出的 Model Context Protocol 服务端，使 Claude、Cursor 等 AI 智能体能够直接通过自然语言编排实时 SERP 查询、搜索量获取、意图识别与竞品关键词拆解工作流。 |
| [**trendspy**](https://github.com/sdil87/trendspy) | Google Trends 趋势监测与飙升词挖掘 | `GitHub Repo` | 前沿追踪 | ⭐ 126 | 活跃维护的 Python Google Trends 数据访问库，作为 pytrends 停止维护后的轻量化开源替代方案，帮助 SEO 与增长分析师低成本捕捉季节性需求波峰、区域热度差异及新兴爆发长尾词。 |
| [**Ahrefs Official MCP Server**](https://github.com/ahrefs/ahrefs-mcp-server) | AI Agent 与 MCP SEO 工具链 | `MCP Server` | 前沿追踪 | ⭐ 99 | Ahrefs 官方开源的 MCP 集成项目，将权威的关键词难度、流量预估与竞争对手自然排名数据库直接暴露为 AI 智能体可调用的标准工具集，实现人机协同深度选词。 |
| [**LUMI: Unsupervised Intent Clustering with Multiple Pseudo-Labels**](https://arxiv.org/abs/2510.14640) | 搜索意图发现与聚类前沿研究 | `Paper/Benchmark` | 前沿追踪 | — | 2025 年底发表于 arXiv 的搜索意图聚类前沿论文，突破传统单一标签嵌入与固定簇数限制，利用轻量级开源大语言模型为短搜索查询生成共享多伪标签以放大语义关联，为低成本高精度意图聚类提供算法蓝本。 |
| [**pytrends（已归档参考库）**](https://github.com/GeneralMills/pytrends) | Google Trends 趋势监测与飙升词挖掘 | `GitHub Repo` | 进阶扩展 | ⭐ 3.73k | 曾广泛用于批量拉取 Google Trends 时间序列热度、地域分布与飙升相关查询（Rising Queries）的开源 Python 库；目前已被官方归档不再维护，生产管道需评估替代方案以防接口失效。 |
| [**PolyFuzz**](https://github.com/MaartenGr/PolyFuzz) | Python SEO 分析与开源关键词聚类 | `GitHub Repo` | 进阶扩展 | ⭐ 805 | 高质量 Python 模糊字符串匹配与文本分组库，在 SEO 数据管道中常用于对多源导出的海量长尾关键词进行高效去重、词干归并、低成本语义预聚类及旧词到新 URL 的自动映射。 |
| [**SEO-Clustering-Tool**](https://github.com/FassihFayyaz/SEO-Clustering-Tool) | Python SEO 分析与开源关键词聚类 | `GitHub Repo` | 进阶扩展 | ⭐ 9 | 开源 Python + Streamlit SERP 关键词聚类应用，通过计算各关键词自然排名 URL 的交集重合度执行精准意图分组，并内置本地缓存机制避免重复抓取同一词条而浪费 API 费用。 |
| [**Hybrid Keyword Clustering (johnoconnor0/keyword-clustering)**](https://github.com/johnoconnor0/keyword-clustering) | Python SEO 分析与开源关键词聚类 | `GitHub Repo` | 进阶扩展 | ⭐ 7 | 模块化 Python 关键词聚类与架构映射工具，突破单一聚类范式限制，既支持离线语义嵌入快速分组，也支持融合实证 SERP 重合度并将词簇自动回填至网站既有页面以发现关键词同类相食。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] Google AI Overviews、AI Mode 与 Perplexity 等生成式回答界面对传统点击率（CTR）及零点击搜索占比的实时量化 API
- [ ] 基于真实 SERP 特征（AI 摘要、Reddit/论坛块、短视频与商品卡）动态加权的下一代关键词难度（KD 2.0）开源评分模型
- [ ] 多语言与非英语小语种低资源市场下的跨语言搜索意图对齐与本地化 SERP 重合度基准数据集
- [ ] 支持成本限额、SQLite 响应缓存与多数据源自动降级（DataForSEO/Serper/SearXNG）的统一 SEO MCP 网关
- [ ] 结合 Google Search Console 真实展示点击数据与实时 SERP 波动的自动化站内关键词同类相食（Cannibalization）预警系统
- [ ] 面向 GEO（Generative Engine Optimization）的“自然语言对话提示词（Prompt Volume）”估算与意图聚类工具链

</details>

<a id="cat-07-programmatic-seo-playbooks"></a>

### 07. 程序化 SEO (pSEO) 批量建站与免费工具页引流法（21 条）

> 系统整理程序化 SEO (pSEO) 批量建站与免费工具页引流（Engineering as Marketing）的核心开源模板、技术基建、数据注入工作流、反薄内容质检工具及 Zapier/Wise/Nomad List 标杆案例拆解。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/07-programmatic-seo-playbooks.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**MarketingSkills — Programmatic SEO Agent Skill**](https://github.com/coreyhaines31/marketingskills) | 反薄内容质检、Agent Skills 与技术 SEO 基建 | `Agent Skill` | 必看核心 | ⭐ 69.1k | 面向 AI 编程智能体的开源增长技能库，其中 `programmatic-seo` 技能系统化沉淀了 12 类实战剧本（本地页、对比页、集成页、目录、词典、工具页等），并强制约束数据源可防御性与单页独立价值。 |
| [**IT-Tools (高星开源免费在线工具箱)**](https://github.com/CorentinTh/it-tools) | 目录对比站与免费工具页矩阵开源标杆 | `GitHub Repo` | 必看核心 | ⭐ 41.6k | 广受欢迎的开源在线开发者工具箱，以极佳的 UI 与模块化设计封装了编解码、加密、网络、格式转换等数十款隐私优先小工具，是实践 Engineering as Marketing 与单页工具长尾引流的经典架构样本。 |
| [**OpenAlternative (开源替代品对比目录站标杆)**](https://github.com/piotrkulpinski/open-source-alternatives) | 目录对比站与免费工具页矩阵开源标杆 | `GitHub Repo` | 必看核心 | ⭐ 7.00k | 知名开源软件替代品目录与对比站 OpenAlternative 的官方开源仓库，是“对比页 + 目录站”程序化 SEO 引流与赞助/联盟变现的实战标杆，通过注入实时仓库指标构建差异化替代方案矩阵。 |
| [**Minted Directory Astro**](https://github.com/masterkram/minted-directory-astro) | Astro / Next.js pSEO 建站架构与开源模板 | `Template` | 必看核心 | ⭐ 166 | 基于 Astro 与 Tailwind CSS 打造的开源目录站与程序化 SEO 模板，支持直接从 Markdown、CSV、JSON、Notion 及 Google Sheets 批量拉取结构化数据并自动生成高性能静态目录与详情页。 |
| [**santifer-irepair (Astro 15,500+ 页 pSEO 实战源码)**](https://github.com/santifer/santifer-irepair) | Astro / Next.js pSEO 建站架构与开源模板 | `GitHub Repo` | 必看核心 | ⭐ 46 | 基于 Astro、Airtable ERP 与 Node.js 自动化图片管线构建的真实商业级程序化 SEO 站点开源代码，成功批量生成超过 15,500 个独立设备维修落地页，完整演示层级路由、结构化数据注入与自动化 WebP 资产生成。 |
| [**pseolint (防 SpamBrain 的 pSEO 合规审计工具)**](https://github.com/ouranos-labs/pseolint) | 反薄内容质检、Agent Skills 与技术 SEO 基建 | `Tool` | 必看核心 | ⭐ 9 | 专为程序化 SEO 设计的开源合规与质量审计工具，区别于传统单页 SEO 检查器，它直接分析全站页面关系与模板簇（Template Clusters）的差异度，帮助团队在上线前规避 Google 规模化内容滥用降权。 |
| [**Ahrefs 程序化 SEO 权威实战指南**](https://ahrefs.com/blog/programmatic-seo/) | 经典案例拆解（Zapier/Wise/NomadList）与官方合规指南 | `Guide` | 必看核心 | — | Ahrefs 官方出品的程序化 SEO 系统指南，结合 Zapier 等标杆剖析长尾关键词模式挖掘、规模化页面设计原则、AI 辅助数据整理，以及传统 pSEO 与产品驱动型 SEO（Product-led SEO）的战略差异。 |
| [**Google Search Central — 垃圾政策与规模化内容滥用规范**](https://developers.google.com/search/docs/essentials/spam-policies) | 经典案例拆解（Zapier/Wise/NomadList）与官方合规指南 | `Guide` | 必看核心 | — | Google 搜索中心官方垃圾政策核心文档，正式确立“规模化内容滥用（Scaled Content Abuse）”规则：无论采用人工、脚本还是 AI，只要大规模生成缺乏独特价值、旨在操纵排名的薄内容页面，均面临降权或人工处罚。 |
| [**Practical Programmatic — Wise 经典 pSEO 案例拆解**](https://practicalprogrammatic.com/case-studies/wise) | 经典案例拆解（Zapier/Wise/NomadList）与官方合规指南 | `Guide` | 必看核心 | — | 由行业权威 Ian Nuttall 与 Joshua Hardwick 打造的实战派 pSEO 案例与方法论平台，其 Wise 深度拆解详述了 Wise 如何借力银行代码、SWIFT/BIC 与货币汇率数据构建数万高转化免费金融工具页。 |
| [**Omni-Tools (全能自托管免费在线工具集)**](https://github.com/iib0011/omni-tools) | 目录对比站与免费工具页矩阵开源标杆 | `GitHub Repo` | 强烈推荐 | ⭐ 11.0k | 面向大众与日常办公的开源自托管在线工具集合，涵盖图片、PDF、视频、文本与列表等高频微工具，完整示范了如何将零散实用需求转化为高留存、易获自然外链的免费工具页流量矩阵。 |
| [**next-sitemap (Next.js 万级 pSEO 分片索引引擎)**](https://github.com/iamvishnusankar/next-sitemap) | 反薄内容质检、Agent Skills 与技术 SEO 基建 | `GitHub Repo` | 强烈推荐 | ⭐ 3.75k | Next.js 大规模程序化建站必备的开源 Sitemap 基础设施，能够在动态生成数万至数十万页面时自动切分多级 Sitemap Index 并生成 `robots.txt`，有效缓解爬虫预算浪费与“已抓取-尚未编入索引”难题。 |
| [**astro-seo (Astro 批量元数据注入组件)**](https://github.com/jonasmerlin/astro-seo) | 反薄内容质检、Agent Skills 与技术 SEO 基建 | `GitHub Repo` | 强烈推荐 | ⭐ 1.43k | Astro 生态最常用的开源 SEO 元数据管理组件，专为静态批量生成的程序化落地页设计，可基于结构化数据字段高效注入唯一标题、Canonical 规范链接与社交分享卡片，保持零额外 JS 开销。 |
| [**pseo-next (Next.js 程序化 SEO 启动模板)**](https://github.com/agamm/pseo-next) | Astro / Next.js pSEO 建站架构与开源模板 | `Template` | 强烈推荐 | ⭐ 64 | 专为程序化 SEO 场景设计的 Next.js（App Router）+ Tailwind CSS + Prisma 全栈开源样板，内置主站、博客与批量变体落地页布局，并集成自动化 SEO 元数据、JSON-LD 结构化数据、Open Graph… |
| [**Next.js Directory Boilerplate**](https://github.com/huntsyea/nextjs-directory-boilerplate) | 目录对比站与免费工具页矩阵开源标杆 | `Template` | 强烈推荐 | ⭐ 14 | 基于 Next.js 15 App Router、TypeScript、MDX、Tailwind CSS 与 shadcn/ui 构建的生产级目录站脚手架，开箱即用支持分类筛选、SEO 优化与高可扩展的内容聚合架构。 |
| [**awesome-programmatic-seo (程序化 SEO 精选开源大全)**](https://github.com/guptadeepak/awesome-programmatic-seo) | 经典案例拆解（Zapier/Wise/NomadList）与官方合规指南 | `Awesome List` | 强烈推荐 | ⭐ 9 | 社区驱动的程序化 SEO 综合开源导航清单，系统汇总头部案例研究（Zapier、Tripadvisor 等）、关键词组合模板、开放数据源、自动化建站工具与 Next.js/无代码技术教程。 |
| [**AirOps (Agentic 数据富化与 pSEO 编排工作流)**](https://www.airops.com/) | 真实数据同步与 Agentic 富化工作流平台 | `Workflow` | 强烈推荐 | — | 新一代 Agentic SEO 工作流编排平台，超越简单静态模板和裸 LLM 批量生成，允许团队在发布前串联外部真实 API 数据注入、事实校验、Schema 结构化输出与自动内链推荐。 |
| [**Whalesync (无代码 pSEO 双向数据同步引擎)**](https://www.whalesync.com/) | 真实数据同步与 Agentic 富化工作流平台 | `Platform` | 强烈推荐 | — | 无代码/低代码程序化 SEO 栈的核心集成层，支持在 Airtable、Postgres 等关系型数据库与 Webflow、WordPress、Notion 之间建立实时双向数据同步，广泛用于高频刷新型目录站与产品矩阵页。 |
| [**Contentbit (程序化内容与内链图谱工具包)**](https://github.com/agonist/contentbit) | Astro / Next.js pSEO 建站架构与开源模板 | `GitHub Repo` | 前沿追踪 | ⭐ 17 | 框架无关的开源程序化内容编排工具，提供 Astro 与 React 适配器，支持在站点构建前系统化管理内容大纲、结构化实体及内部链接图谱，并附带针对多语言程序化 SEO 优化的参考模板 `astro-speedrun-seo`。 |
| [**pseo-ai-kit (Next.js 15 AI 驱动 pSEO 工具包)**](https://github.com/swarmclawai/pseo-ai-kit) | Astro / Next.js pSEO 建站架构与开源模板 | `GitHub Repo` | 前沿追踪 | ⭐ 10 | 面向 AI 驱动应用与编码智能体的 Next.js 15 + Vercel 程序化 SEO 开源工具包，整合自动化 Sitemap 生成、LLM 内容富化管线、JSON-LD/FAQ Schema 校验以及全站内链图谱验证器。 |
| [**Next-Tools (120+ 在线工具与计算器开源合集)**](https://github.com/willjayyyy/next-tools) | 目录对比站与免费工具页矩阵开源标杆 | `GitHub Repo` | 进阶扩展 | ⭐ 29 | 基于 Vue 3、shadcn-vue、TypeScript 与 Vite 构建的开源在线工具集合，内置 120 余款网络计算器、IP 工具、正则测试与颜色工具，适合作为大批量工具页与在线计算器建站的轻量参考底座。 |
| [**SEOmatic (一站式程序化 SEO 建站平台)**](https://seomatic.ai/) | 真实数据同步与 Agentic 富化工作流平台 | `Platform` | 进阶扩展 | — | 专注于程序化 SEO 的 SaaS 建站与批量发布平台，支持将结构化数据集、电子表格或外部 API 转化为差异化落地页，同时沉淀了大量应对 Google Scaled Content Abuse 的实战策略文档。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] GEO/AEO 双轨程序化分发：同一数据源同步生成面向人类浏览器的静态 HTML 与面向大模型爬虫的 Markdown / llms.txt 镜像（如 dualmark 范式），争夺 AI Overviews 与对话式搜索引用权重。
- [ ] 纯前端 WebAssembly / WebGPU 免费工具矩阵：零服务器算力成本的浏览器端视频剪辑、PDF 处理、OCR 与本地 AI 小工具页批量建站，规避高并发后端成本并沉淀天然外链。
- [ ] 面向 Coding Agent 的 pSEO 端到端 MCP 工作流：将关键词矩阵挖掘（GSC/Ahrefs）、数据清洗、组件生成、pseolint 簇级审计与 Sitemap 推送全链路 MCP 化。
- [ ] 对抗 SpamBrain 的语义簇相似度监测：从单页 SEO 评分转向全站向量级模板相似度检测、自动化薄页降权预警与动态 noindex 熔断机制。
- [ ] 嵌入式免费工具 Widget 反向外链飞轮：为每个 pSEO 免费计算器与转换器自动生成可嵌入 iframe/Web Component 代码，通过行业站点嵌入持续换取高权重指向主站的自然外链。
- [ ] 动态实时数据流与 UGC 众包混合注入：结合公开政府/行业 API、定时爬虫指标与用户实时评分反馈，构建类似 Nomad List 的动态新鲜度护城河，防止静态数据过期导致的排名滑坡。
- [ ] 多语言本地化程序化扩张（i18n pSEO）：结合本地货币、计量单位、法规税率等真实区域数据差异，而非简单机翻，低成本复制高转化非英语长尾市场。

</details>

<a id="cat-08-backlinks-digital-pr"></a>

### 08. 高质量外链建设、数字公关 (Digital PR) 与权威度提升（20 条）

> 系统梳理白帽外链获取、数字公关 (Digital PR) 与品牌权威度建设的核心方法论与工具生态，涵盖 HARO/Connectively/Featured/Qwoted 媒体撮合、主动外联 CRM、原创数据报告诱饵法、免费微工具赚外链 (Engineering as Marketing)、开源坏链检测爬虫、高权重目录站提交清单以及 2025–2026 最新 AI 外链 MCP 基础设施。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/08-backlinks-digital-pr.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**PlacesToPostYourStartup**](https://github.com/mmccaff/PlacesToPostYourStartup) | 高权重目录站与启动清单 | `Awesome List` | 必看核心 | ⭐ 8.64k | GitHub 经典开源创业产品发布与高权重目录提交总表（配套线上目录站点），是新域名突破冷启动期并积累基础品牌引用的标杆清单。 |
| [**Ahrefs Link Building for SEO Guide**](https://ahrefs.com/blog/link-building/) | 白帽外链方法论与合规规范 | `Guide` | 必看核心 | — | Ahrefs 官方维护的系统化白帽外链建设权威指南，覆盖外链资产策划、数字公关外联、坏链替换与外链价值评估全流程。 |
| [**Google Search Essentials: Link Spam Policies**](https://developers.google.com/search/docs/essentials/spam-policies#link-spam) | 白帽外链方法论与合规规范 | `Guide` | 必看核心 | — | Google 官方搜索基础文档中的反链接垃圾政策规范，是所有白帽外链建设与数字公关团队不可逾越的底层合规准绳。 |
| [**HARO (Help a Reporter Out)**](https://www.helpareporter.com/) | 媒体公关与记者撮合 | `Platform` | 必看核心 | — | 最具行业影响力的免费记者—专家撮合邮件服务，连接全球主流媒体记者与垂直行业专家，通过提供独家见解换取高权重权威媒体引述与编辑外链。 |
| [**Hunter.io**](https://hunter.io/) | 外联自动化与媒体数据库 | `Tool` | 必看核心 | — | 行业标准的专业邮箱发现、验证与轻量级冷邮件基础设施，广泛作为手工数字公关与坏链替换外联流程的核心触达前置组件。 |
| [**Qwoted**](https://www.qwoted.com/) | 媒体公关与记者撮合 | `Platform` | 必看核心 | — | 高质量实名审核的媒体人—专家对接网络，以金融、商业、科技与消费领域深度报道见长，是获取 Tier-1 媒体引用与高 DR 外链的核心阵地。 |
| [**Linkinator**](https://github.com/JustinBeckwith/linkinator) | 坏链替换与死链监测 | `GitHub Repo` | 强烈推荐 | ⭐ 1.30k | 基于 TypeScript/Node.js 的全功能开源网站与文档死链爬虫，适合前端与增长工程师自动化挖掘行业资源页失效外链并集成至 SEO 审计流水线。 |
| [**Awesome-Startup-Launch**](https://github.com/avinash201199/Awesome-Startup-Launch) | 高权重目录站与启动清单 | `Awesome List` | 强烈推荐 | ⭐ 20 | 面向 SaaS、AI 与开发者工具的 240+ 产品发布与目录站提交开源汇总，兼顾早期用户获取、产品反馈与初期外链基础建设。 |
| [**BuzzStream**](https://www.buzzstream.com/) | 外联自动化与媒体数据库 | `Platform` | 强烈推荐 | — | 高性价比的数字公关与外链建设外联 CRM，专为企业内部增长团队及精品 PR 代理设计，兼顾协作防撞车与关系资产长期沉淀。 |
| [**BuzzStream State of Digital PR Report**](https://www.buzzstream.com/blog/state-of-digital-pr-report/) | 数据研究报告与行业基准 | `Paper/Benchmark` | 强烈推荐 | — | BuzzStream 发布的权威数字公关年度基准研究报告，提供记者审稿偏好、外联响应率及数据驱动型 PR 活动成效的一手实证数据。 |
| [**Connectively**](https://www.connectively.us/) | 媒体公关与记者撮合 | `Platform` | 强烈推荐 | — | 由 Featured 运营的现代化 Web 端记者需求与专家问答平台，承接原专家问答基础设施并与 HARO 形成“邮件摘要 + 网页工作台”双轨协同。 |
| [**HubSpot Website Grader**](https://website.grader.com/) | 免费工具诱饵 (Engineering as Marketing) | `Tool` | 强烈推荐 | — | HubSpot 打造的标志性免费网站综合诊断工具，既是实用的站点基础体检入口，更是以免费软件微工具长期赚取自然外链的行业典范。 |
| [**MentionMatch (原 Help a B2B Writer)**](https://mentionmatch.com/) | 媒体公关与记者撮合 | `Platform` | 强烈推荐 | — | 由原 Help a B2B Writer 演进而来的垂直 B2B 内容专家撮合平台，专门连接专业内容写手与行业从业者，适合 SaaS 团队高效积累行业相关外链。 |
| [**Pitchbox**](https://pitchbox.com/) | 外联自动化与媒体数据库 | `Platform` | 强烈推荐 | — | 面向中大型 SEO 与 Digital PR 代理机构的企业级外联自动化平台，适合多客户、规模化推进数据报告推广与白帽外链建设。 |
| [**awesome-indie-backlinks**](https://github.com/JayFang1993/awesome-indie-backlinks) | 高权重目录站与启动清单 | `Awesome List` | 前沿追踪 | ⭐ 0 | 专为独立开发者整理的白帽目录外链与提交策略开源清单，汇总站点 DR 权重与提交规则，助力新项目快速建立基础域名权威度。 |
| [**Featured**](https://featured.com/) | 媒体公关与记者撮合 | `Platform` | 前沿追踪 | — | HARO 与 Connectively 背后的母平台，现演进为面向品牌主与专家的 AI 辅助数字公关副驾驶，支持多渠道权威曝光与外链机会匹配。 |
| [**Muffet**](https://github.com/raviqqe/muffet) | 坏链替换与死链监测 | `GitHub Repo` | 进阶扩展 | ⭐ 2.62k | Go 语言编写的高并发开源网站死链爬虫，专注于快速巡检线上域名与文档站点的失效出站及站内链接。 |
| [**Muck Rack**](https://muckrack.com/) | 外联自动化与媒体数据库 | `Platform` | 进阶扩展 | — | 企业级公关媒体情报与记者关系平台，适合具备公关预算的成长型科技公司与品牌方开展高规格数据研究新闻发布及品牌声量监测。 |
| [**Respona**](https://respona.com/) | 外联自动化与媒体数据库 | `Tool` | 进阶扩展 | — | 融合搜索引擎挖掘、联系人邮箱提取与 AI 语境个性化写作的一体化内容外链外联工具，显著降低中小团队启动白帽外联的执行门槛。 |
| [**SourceBottle**](https://www.sourcebottle.com/) | 媒体公关与记者撮合 | `Platform` | 进阶扩展 | — | 面向全球英语市场的老牌免费媒体线索与记者需求撮合平台，涵盖博客、播客、行业期刊及大众新闻媒体的专家访谈与案例征集。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] GEO 与数字公关融合：品牌无链接提及 (Unlinked Brand Mentions) 及实体共现对 ChatGPT / Perplexity / Google AI Overviews 引用率的长期量化追踪
- [ ] AI Agent 自主化 Digital PR 工作流：结合远程 MCP (Ahrefs / DataForSEO) 自动发现记者热点、校验外链缺口并生成反 AI 腔专家回复草稿
- [ ] 记者反 AI 垃圾 Pitch 审核机制演进：HARO、Connectively 与 Qwoted 的身份核验、原创观点检测及信誉评分体系更新
- [ ] 开源微工具与交互式计算器矩阵（Engineering as Marketing）在独立开发者与 AI SaaS 领域的冷启动外链回报率基准
- [ ] 多语种与非英语市场（德/法/日/西语及中文出海）的高权重垂直媒体撮合平台与本地化目录清单沉淀
- [ ] Google 核心算法与反链接垃圾更新对赞助内容、寄生虫 SEO (Site Reputation Abuse) 及目录站外链权重的动态影响

</details>

<a id="cat-09-ai-content-seo-workflows"></a>

### 09. AI SEO 内容生产、内链优化与 E-E-A-T 合规工作流（15 条）

> 系统梳理符合 Google E-E-A-T 规范与 GEO 趋势的 AI 辅助 SEO 内容生产流水线、基于向量相似度的自动内链脚本、GSC 内容保鲜与衰减监测工具，以及 GitHub 开源 SEO Agent Skills 与 MCP 服务生态。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/09-ai-content-seo-workflows.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Stanford STORM**](https://github.com/stanford-oval/storm) | AI 内容生产与多 Agent 写作工作流 | `GitHub Repo` | 必看核心 | ⭐ 32.1k | 斯坦福 OVAL 实验室开源的 LLM 知识策展与深度长文生成系统，通过多角色提问检索构建严谨大纲并生成附带可溯源引用的长篇研究报告。 |
| [**Google Search Central: Creating Helpful, Reliable, People-First Content**](https://developers.google.com/search/docs/fundamentals/creating-helpful-content) | E-E-A-T 合规与 GEO 基准 | `Guide` | 必看核心 | — | Google 搜索中心官方核心指南，系统界定以人为本内容、E-E-A-T（经验、专业性、权威性、可信度）评估框架及生成式 AI 辅助内容与规模化内容滥用的合规边界。 |
| [**SE Ranking SEO Skills**](https://github.com/seranking/seo-skills) | 开源 SEO Agent Skills 与提示词 | `Agent Skill` | 强烈推荐 | ⭐ 239 | SE Ranking 官方发布的开源 Claude Agent Skills 集合，将实时 API 数据接入 AI 助手，自动化完成内容简报、关键词聚类、外链缺口分析与 AI 搜索可见度诊断。 |
| [**Awesome SEO MCP**](https://github.com/RankSpotAI/awesome-seo-mcp) | SEO 数据接入与 MCP 服务 | `Awesome List` | 强烈推荐 | ⭐ 12 | 人工精选并持续更新的 SEO 领域 MCP Server 导航清单，全面覆盖搜索控制台、关键词调研、整站抓取与 AI 搜索引用监测等生态项目。 |
| [**SEO GSC & GA4 Analyst**](https://github.com/owensky-dev/seo-gsc-ga4-analyst) | 文章更新保鲜与内容衰减监测 | `Workflow` | 强烈推荐 | ⭐ 5 | 基于 Python 的本地化 GSC 与 GA4 数据分析框架，专为识别长期内容衰减趋势、可视化历史流量热力图及排期文章保鲜更新而设计。 |
| [**ContextBridge Semantic Internal Link Tool**](https://github.com/itsbariscan/ContextBridge-Semantic-Internal-Link-Tool) | 自动内链建设与语义图谱 | `GitHub Repo` | 强烈推荐 | ⭐ 4 | 基于向量嵌入与余弦相似度的 Python 语义内链优化脚本，支持自动页面归类、内链缺口识别与上下文锚文本批量生成。 |
| [**SEO-Interlinking-Tool**](https://github.com/Deepak-J0shi/SEO-Interlinking-Tool) | 自动内链建设与语义图谱 | `GitHub Repo` | 强烈推荐 | ⭐ 3 | 开源本地化自动内链建设工具，通过 Sitemap/BFS 抓取整站内容并采用 TF-IDF + SBERT 混合相似度模型生成精准的内链目标页与锚文本建议。 |
| [**n8n Marketing & SEO Templates**](https://github.com/D3CK3R/n8n-marketing-templates) | AI 内容生产与多 Agent 写作工作流 | `Template` | 强烈推荐 | ⭐ 2 | 专为 n8n 打造的开源营销与 SEO 自动化模板库，涵盖内容语义优化、SEO 数据监测与跨系统自动化分发编排蓝图。 |
| [**LLM-Powered Multi-Agent Blog Generator**](https://github.com/chanupadeshan/LLM-Powered-Multi-Agent-Blog-Generator) | AI 内容生产与多 Agent 写作工作流 | `Workflow` | 强烈推荐 | ⭐ 1 | 基于 CrewAI 构建的 7 角色协同 SEO 内容生产流水线，模拟专业内容团队的调研、撰稿、质检与 SEO 优化分工流程。 |
| [**Link Whisper**](https://linkwhisper.com) | 自动内链建设与语义图谱 | `Tool` | 强烈推荐 | — | 面向 WordPress 与 Shopify 生态的商业标杆 AI 辅助内链工具，专注解决存量内容站内链维护繁琐、孤岛页沉没与锚文本分布失衡痛点。 |
| [**Surfer SEO**](https://surferseo.com) | 商业标杆内容优化与主题权威平台 | `Platform` | 强烈推荐 | — | 头部一站式 AI SEO 内容优化与可见度追踪 SaaS 平台，覆盖关键词聚类、实时语义评分、内容更新审计及传统搜索与 AI 搜索双轨监控。 |
| [**Google SEO MCP for Claude Code**](https://github.com/mario-hernandez/google-seo-mcp-claude-code) | 文章更新保鲜与内容衰减监测 | `MCP Server` | 前沿追踪 | ⭐ 15 | 集成 GSC 与 GA4 的 Python SEO 诊断 MCP 工具集，赋能 AI 编程助手开展滚动窗口内容衰减追踪与可溯源的流量异动审计。 |
| [**Serpvive**](https://github.com/levimbraga/serpvive) | 文章更新保鲜与内容衰减监测 | `GitHub Repo` | 前沿追踪 | ⭐ 0 | 面向博客与出版站点的开源内容衰减监控与诊断系统，融合 GSC 历史表现评分与实时 SERP 大模型对比，精准定位文章流量下滑根因。 |
| [**Multi-Agent SEO Blog Generator**](https://github.com/raghul-tech/Multi-Agent-SEO-Blog-Generator) | AI 内容生产与多 Agent 写作工作流 | `Workflow` | 进阶扩展 | ⭐ 22 | 面向中小型内容团队的开源多 Agent SEO 博客自动生成框架，覆盖趋势话题挖掘、长文结构组织与多格式发布物导出。 |
| [**MarketMuse**](https://www.marketmuse.com) | 商业标杆内容优化与主题权威平台 | `Platform` | 进阶扩展 | — | 企业级主题权威（Topical Authority）建模与内容策略平台，擅长大中型站点的整站内容资产审计、主题缺口预测与集群更新优先级规划。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] AI Overviews 与 ChatGPT/Perplexity 引述归因协议（GEO 实时点击与引用归因标准化）
- [ ] WebMCP 与 llms.txt 成为站点面向 AI Agent 检索与结构化投喂的新兴技术规范
- [ ] 基于端到端实体图谱（Entity Graph）与信息增益（Information Gain）评分的自动化审稿 Agent
- [ ] 多模态 E-E-A-T 信号自动校验（原创图表、实拍 EXIF 溯源、视频章节与 C2PA 内容凭证）
- [ ] CMS 原生 GitOps 化内容保鲜闭环（GSC 衰减告警自动触发 PR 级差异修订与人工审批合并）
- [ ] 检索增强型内链图谱（结合 PageRank 权重传导模拟与向量聚类自动重构站点 Silo 架构）
- [ ] 反规模化滥用（Anti-Scaled-Content-Abuse）的合规审计基准与开源自动化检测器

</details>

<a id="cat-10-cro-ab-testing"></a>

### 10. 着陆页转化率优化 (CRO)、A/B 测试与热力图分析（21 条）

> 系统梳理着陆页转化率优化 (CRO)、开源 A/B 测试实验平台、特性开关标准、行为热力图与会话录屏工具、统计方差缩减引擎，以及 2025–2026 前沿 MCP/Agent 自动化转化诊断生态与着陆页审计清单，助力团队建立高置信度的 SEO×CRO 增长闭环。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/10-cro-ab-testing.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**PostHog (Experiments & Product OS)**](https://github.com/PostHog/posthog) | 开源实验与特性开关平台 | `GitHub Repo` | 必看核心 | ⭐ 41.8k | 开发者首选的一体化开源产品分析与实验平台，将着陆页流量归因、行为录屏与多变量 A/B 测试统一在同一数据模型下，极大降低工具割裂成本。 |
| [**GrowthBook**](https://github.com/growthbook/growthbook) | 开源实验与特性开关平台 | `GitHub Repo` | 必看核心 | ⭐ 8.76k | 领先的开源特性开关与数仓原生 A/B 测试平台，直接基于企业自有数据仓库计算实验指标，避免数据重复上报并具备工业级统计严谨性。 |
| [**Microsoft Clarity**](https://github.com/microsoft/clarity) | 热力图、会话录屏与漏斗分析 | `Tool` | 必看核心 | ⭐ 2.83k | 微软出品的零成本用户行为分析与热力图录屏标杆工具，可快速定位着陆页首屏流失、表单阻塞与误导性交互元素，是 CRO 诊断的首选标配。 |
| [**Statsig**](https://www.statsig.com/) | 开源实验与特性开关平台 | `Platform` | 必看核心 | ⭐ 19 | 现代高性能特性门控、A/B 实验与产品分析平台，客户端与服务端 SDK 全面开源，适合需要大厂级自动化实验读数与指标护栏的增长团队。 |
| [**Evan's Awesome A/B Tools**](https://www.evanmiller.org/ab-testing/) | 统计引擎、样本量与实验科学 | `Tool` | 必看核心 | — | 每个增长与产品团队立项前必用的统计计算器合集，帮助准确评估流量是否足以支撑 A/B 测试，从源头杜绝样本不足与提前停测导致的假阳性误判。 |
| [**Julian Shapiro Landing Page CRO 实战指南与审计清单**](https://www.julian.com/guide/growth/landing-pages) | 着陆页 CRO 审计清单与实证模式 | `Guide` | 必看核心 | — | 硅谷增长实践者公认最具实操性的着陆页转化率优化手册，将高转化着陆页的结构设计与文案打磨拆解为可直接照表审计的标准化清单。 |
| [**Trustworthy Online Controlled Experiments (Experiment Guide)**](https://experimentguide.com/) | 统计引擎、样本量与实验科学 | `Guide` | 必看核心 | — | 来自微软、Google 与 Airbnb 实验体系奠基人的权威实战指南，帮助团队避开 A/B 测试中的工程埋点、统计推断与组织认知陷阱。 |
| [**rrweb**](https://github.com/rrweb-io/rrweb) | 热力图、会话录屏与漏斗分析 | `GitHub Repo` | 强烈推荐 | ⭐ 20.6k | 几乎所有现代开源及商业会话录屏工具的底层核心引擎，适合需要深度定制隐私掩码、极简包体积或自建着陆页行为回放基础设施的研发团队。 |
| [**Unleash**](https://github.com/Unleash/unleash) | 开源实验与特性开关平台 | `GitHub Repo` | 强烈推荐 | ⭐ 14.4k | 专为工程与合规团队设计的企业级开源特性管理平台，常作为高可用、零延迟的流量分桶基础设施与外部数仓或分析系统配合执行着陆页实验。 |
| [**OpenReplay**](https://github.com/openreplay/openreplay) | 热力图、会话录屏与漏斗分析 | `GitHub Repo` | 强烈推荐 | ⭐ 13.3k | 面向数据主权与严格合规场景的开源会话录屏及产品分析套件，将着陆页转化流失排查与前端故障调试合二为一，替代昂贵的商用云端录屏方案。 |
| [**Flagsmith**](https://github.com/Flagsmith/flagsmith) | 开源实验与特性开关平台 | `GitHub Repo` | 强烈推荐 | ⭐ 10.6k | 轻量、开发者友好的开源特性开关与远程配置平台，无需重型数仓依赖即可快速实现着陆页多版本文案与配置动态下发及分群实验。 |
| [**OpenFeature Specification**](https://github.com/open-feature/spec) | 边缘分流与特性开关标准 | `GitHub Repo` | 强烈推荐 | ⭐ 1.32k | 云原生计算基金会 (CNCF) 孵化的厂商中立特性开关标准，通过统一评估 API 与可观测性钩子彻底解除实验分流层的供应商锁定。 |
| [**Spotify Confidence**](https://github.com/spotify/confidence) | 统计引擎、样本量与实验科学 | `GitHub Repo` | 强烈推荐 | ⭐ 318 | 经过超大规模线上实验验证的开源 Python 统计分析库，适合数据科学团队构建自定义数仓实验报表、批量校验多重比较与加速实验收敛。 |
| [**Baymard Institute 转化与表单 UX 基准研究**](https://baymard.com/) | 着陆页 CRO 审计清单与实证模式 | `Paper/Benchmark` | 强烈推荐 | — | 全球最具公信力的电商与 Web 转化 UX 实证研究基准库，为着陆页表单字段设计、信任感建设、价格透明化与移动端转化体验提供可量化的审计依据。 |
| [**GoodUI 实证转化率优化模式库**](https://goodui.org/) | 着陆页 CRO 审计清单与实证模式 | `Template` | 强烈推荐 | — | 以实证 A/B 测试数据驱动的界面优化模式与假设模板库，帮助团队跳过盲目猜想，直接复用经跨行业验证的高概率转化设计模式。 |
| [**Vercel Flags SDK**](https://github.com/vercel/flags) | 边缘分流与特性开关标准 | `GitHub Repo` | 前沿追踪 | ⭐ 634 | 面向现代全栈 Web 框架的边缘与服务端特性开关工具包，解决 SEO 着陆页执行 A/B 测试时的核心痛点——布局偏移、首屏延迟与反闪烁开销。 |
| [**Microsoft Clarity MCP Server**](https://github.com/microsoft/clarity-mcp-server) | AI Agent 与 MCP 自动化 CRO | `MCP Server` | 前沿追踪 | ⭐ 164 | 连接真实用户热力图/录屏摩擦信号与大语言模型的官方 MCP 桥梁，让工程师与增长经理在 IDE 内直接依据真实用户痛点定位高优 CRO 优化项。 |
| [**GrowthBook MCP Server**](https://github.com/growthbook/growthbook-mcp) | AI Agent 与 MCP 自动化 CRO | `MCP Server` | 前沿追踪 | ⭐ 26 | 打通 AI 编程助手与 GrowthBook 实验平台的官方 Model Context Protocol 服务，实现从着陆页代码改动、创建实验分流到复盘实验统计结果的一体化开发体验。 |
| [**Matomo**](https://github.com/matomo-org/matomo) | 热力图、会话录屏与漏斗分析 | `GitHub Repo` | 进阶扩展 | ⭐ 22.1k | 兼顾 GDPR 隐私合规与全链路转化诊断的开源 Google Analytics 替代方案，在欧洲出海站点及强合规独立站的表单与着陆页优化中应用广泛。 |
| [**FeatBit**](https://github.com/featbit/featbit) | 开源实验与特性开关平台 | `GitHub Repo` | 进阶扩展 | ⭐ 2.01k | 高扩展开源特性管理与实验平台，内置实时受众定向与贝叶斯实验评估看板，适合希望一站式私有化部署开关与 A/B 测试的团队。 |
| [**From Augmentation to Decomposition: A New Look at CUPED**](https://arxiv.org/abs/2312.02935) | 统计引擎、样本量与实验科学 | `Paper/Benchmark` | 进阶扩展 | — | 深入解析经典 CUPED 方差缩减技术现代演进的学术论文，对于低流量着陆页希望在不牺牲统计功效的前提下将实验周期缩短 30%–50% 具有极高指导价值。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] AI Agent 自主 CRO 闭环：基于 MCP Server 自动读取 Clarity 摩擦热图、提出改版假设、生成前端 PR 并通过 GrowthBook/PostHog 发起受控实验
- [ ] Edge 无闪烁个性化与多臂老虎机 (Contextual Bandits)：在 CDN 边缘节点基于来源渠道与意图实时分流，兼顾极速 LCP 与转化率最大化
- [ ] AI 搜索与 GEO 落地流量专用 CRO 范式：针对来自 ChatGPT、Perplexity 等高意图问答引擎的访客重构首屏信息匹配与即刻转化路径
- [ ] 多模态视觉大模型 (VLM) 预测试热力图：在上线前利用注意力预测与合成用户代理对着陆页原型进行首屏扫描与异议压测
- [ ] 无 Cookie 隐私时代下的服务端归因与因果推断：结合 CUPED、双重差分与合成控制法应对第三方 Cookie 消亡及跨设备归因断裂
- [ ] 跨框架 OpenFeature 统一治理生态：将实验分流、灰度发布与可观测性 Telemetry 彻底抽象，降低多团队多语言技术栈的迁移成本
- [ ] 实验健康度自动化守护：将样本比例失衡 (SRM) 告警、护栏指标熔断与过期 Feature Flag 自动清理纳入 CI/CD 流水线

</details>

<a id="cat-11-seo-mcp-analytics"></a>

### 11. SEO / GSC / GA4 MCP Servers 与自动化数据看板（16 条）

> 全面覆盖 Google Search Console、GA4、GTM、Lighthouse 与 Ahrefs/DataForSEO/Semrush 等商业 SEO 情报 MCP Servers，以及 Matomo、Plausible、Umami、Rybbit、PostHog 开源流量分析平台与 BigQuery、Metabase、Looker Studio 自动化 SEO 数据看板栈，助力构建 AI 原生与数据主权并重的增长分析体系。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/11-seo-mcp-analytics.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Metabase (Open-Source BI & Native MCP)**](https://github.com/metabase/metabase) | BI & SEO Dashboards | `Platform` | 必看核心 | ⭐ 51.2k | 全球领先的开源自助式 BI 数据看板平台，适合将无采样 GSC、GA4 与业务数据库融合构建团队级 SEO ROI 监控大盘，并原生拥抱 MCP 对话式分析。 |
| [**Plausible Analytics**](https://github.com/plausible/analytics) | Open-Source Web Analytics | `Platform` | 必看核心 | ⭐ 30.3k | 极简、轻量、无需 Cookie 弹窗的开源隐私友好流量分析平台，非常适合对页面加载速度（LCP）和 GDPR 合规敏感的内容站、独立站与 SaaS 官网。 |
| [**MCP Toolbox for Databases (Google BigQuery MCP)**](https://github.com/googleapis/mcp-toolbox) | BigQuery & Data Warehouse MCP | `MCP Server` | 必看核心 | ⭐ 17.4k | Google 官方开源的企业级数据库与数仓 MCP 服务端，是用自然语言安全、高效查询 BigQuery 中百万级无采样 GSC Bulk Export 与 GA4 明细数据的最佳基座。 |
| [**Google Analytics Official MCP Server**](https://github.com/googleanalytics/google-analytics-mcp) | GA4 & Tagging MCP | `MCP Server` | 必看核心 | ⭐ 4.07k | Google Analytics 官方开源维护的 GA4 MCP 服务器，支持 AI 助手用自然语言拉取标准与实时报表、核查账户/媒体资源配置及受控执行写操作。 |
| [**Ahrefs Official MCP Server**](https://docs.ahrefs.com/docs/mcp/reference/introduction) | Commercial SEO API MCP | `MCP Server` | 必看核心 | — | Ahrefs 官方远程托管的 Model Context Protocol 服务文档与接入规范，让 AI 助手安全查询站点权威度、外链档案、竞品流量与关键词机会。 |
| [**Google Looker Studio (GSC & GA4 Native Dashboard)**](https://lookerstudio.google.com/) | BI & SEO Dashboards | `Platform` | 必看核心 | — | Google 官方免费可视化报表平台，凭借与 GSC、GA4 及 BigQuery 的零成本原生连接器，仍是 SEO 代理机构与增长团队交付客户月报/周报的事实标准。 |
| [**Umami Analytics**](https://github.com/umami-software/umami) | Open-Source Web Analytics | `Platform` | 强烈推荐 | ⭐ 41.1k | 快速、现代且易于二次开发的开源无 Cookie 网站分析工具，拥有极佳的暗色/亮色看板体验与低运维门槛，是开发者社区最受欢迎的自托管 GA4 替代品之一。 |
| [**SerpBear (Open-Source Rank Tracker)**](https://github.com/towfiqi/serpbear) | Self-Hosted SEO Monitoring | `Tool` | 强烈推荐 | ⭐ 2.24k | 广受独立开发者与中小团队欢迎的自托管开源搜索引擎排名监控工具，用于替代昂贵的商业 Rank Tracker SaaS 并补充 GSC 平均排名的日级精确位次视角。 |
| [**mcp-server-gsc (Node.js/TypeScript GSC MCP)**](https://github.com/ahonn/mcp-server-gsc) | Google Search Console MCP | `MCP Server` | 强烈推荐 | ⭐ 298 | 轻量级 TypeScript/Node.js Google Search Console MCP 实现，开箱即用，适合前端与全栈增长团队在 Claude Code、Cursor 等环境中快速对话查询关键词点击与展示。 |
| [**Stape Google Tag Manager MCP Server**](https://github.com/stape-io/google-tag-manager-mcp-server) | GA4 & Tagging MCP | `MCP Server` | 强烈推荐 | ⭐ 260 | 服务端追踪服务商 Stape 推出的官方 Google Tag Manager MCP 服务器，帮助增长与分析团队通过 AI 自动巡检和配置转化埋点，打通 SEO 流量到转化归因闭环。 |
| [**Bigquery-GA4-Queries (SEO & Looker Studio SQL Templates)**](https://github.com/aliasoblomov/Bigquery-GA4-Queries) | BigQuery & Looker Studio Templates | `Template` | 强烈推荐 | ⭐ 147 | 面向 Google BigQuery 的开源 GA4 与 Search Console 可复用 SQL 模板集合，帮助 SEO 与数据分析师低成本构建高性能 Looker Studio / Metabase 底层数据模型。 |
| [**Semrush Official MCP & Agent Skills**](https://github.com/semrush/skills) | Commercial SEO API MCP | `Agent Skill` | 强烈推荐 | ⭐ 21 | Semrush 官方开源的 AI Agent 技能剧本库，专门搭配 Semrush 官方 OAuth MCP 服务端点使用，将域名概览、竞品差距与搜索趋势分析流程化。 |
| [**Rybbit Analytics**](https://github.com/rybbit-io/rybbit) | Open-Source Web Analytics | `Platform` | 前沿追踪 | ⭐ 13.5k | 2025–2026 年增长迅猛的新锐开源流量与产品分析平台，在保持无 Cookie 轻量化体验的同时补齐了会话回放、漏斗与 AI MCP 原生读写交互能力。 |
| [**Suganthans BigQuery MCP Server (GSC Bulk Export)**](https://github.com/Suganthan-Mohanadasan/Suganthans-BigQuery-MCP-Server) | BigQuery & Data Warehouse MCP | `MCP Server` | 前沿追踪 | ⭐ 45 | 由资深技术 SEO 专家开源的垂直领域 BigQuery MCP 服务器，专门针对 Google Search Console 批量导出表优化，让 AI 快速挖掘海量长尾词趋势与流量异动根因。 |
| [**google-seo-mcp (All-in-One Google SEO Suite)**](https://github.com/skiddgoddamn/google-seo-mcp) | All-in-One SEO MCP | `MCP Server` | 前沿追踪 | ⭐ 0 | 将 Google 全家桶 SEO 与分析工具聚合为一体的复合型 MCP 服务器，显著降低同时配置多个零散 MCP 服务与重复鉴权的运维复杂度。 |
| [**gsc-mcp (GSC & Indexing API MCP)**](https://github.com/mikusnuz/gsc-mcp) | Google Search Console MCP | `MCP Server` | 进阶扩展 | ⭐ 8 | 面向 Node.js 生态的全功能 GSC MCP 服务器，除常规查询分析外还集成 Google Indexing API，适合需要兼顾收录状态诊断与高频页面更新提交的技术 SEO 场景。 |

<details><summary>📥 本分类预留更新槽位（7 项待追踪，点击展开）</summary>

- [ ] GEO / AI Overviews 与 AI Mode 专属可见度追踪：跟进 GSC API 及第三方 MCP 对 AI 引用流量、零点击展现的原生指标拆解
- [ ] MCP 服务端点 OAuth 2.1 与细粒度 RBAC 鉴权标准化：追踪主流 SEO SaaS 从本地 stdio 密钥全面转向远程托管 Streamable HTTP + OAuth 的演进
- [ ] Agentic Browsing 与 llms.txt 自动化技术审计：关注 Lighthouse MCP 及爬虫工具对 AI 代理抓取友好度与无障碍树结构的量化评分标准
- [ ] MCP 工具调用可观测性与成本治理：利用 PostHog MCP Analytics 等方案监控 AI 调取 DataForSEO/BigQuery 产生的 API 费用与 Token 延迟
- [ ] 语义层（Semantic Layer）驱动的 NL2SQL SEO 指标口径统一：结合 dbt、Metabase MCP 与 Google MCP Toolbox 避免大模型口径幻觉
- [ ] 无 Cookie 首方服务端归因（Server-Side Tagging + GTM MCP）：追踪浏览器隐私沙盒升级后，结合 Stape 与开源分析工具提升转化归因准确率的实践
- [ ] 多模态自动化 SEO 周报与闭环执行工作流：探索 n8n + MCP 自动发现内容衰退、自动起草优化 PR 并在看板回写实验 ROI 的端到端范式

</details>

<a id="cat-12-affiliate-seo-monetization"></a>

### 12. SEO 联盟营销 (Affiliate)、高佣金 SaaS 变现与合集（21 条）

> 系统整理自然搜索流量变现的核心联盟网络、高佣金 B2B SaaS 循环分成平台、开源短链与归因基础设施、SEO 变现插件、合规指南及高星 GitHub SEO/增长精选合集。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/12-affiliate-seo-monetization.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Dub.co (含 Dub Partners)**](https://github.com/dubinc/dub.link) | 开源短链管理与全链路归因工具 | `GitHub Repo` | 必看核心 | ⭐ 25.4k | 现代开源链接归因与伙伴营销基础设施，既能作为内容站的品牌短链和转化分析中枢，也可通过 Dub Partners 为 SaaS 搭建完整的联盟返佣系统。 |
| [**Amazon Associates**](https://affiliate-program.amazon.com) | 综合电商与全球联盟网络 | `Platform` | 必看核心 | — | 全球规模最大的电商联盟计划，转化率高、选品几乎无上限，虽单品费率较低且 Cookie 窗口仅 24 小时，但仍是消费品评测 SEO 站的重要基础收入来源。 |
| [**FTC Endorsements, Influencers, and Reviews Hub**](https://www.ftc.gov/business-guidance/advertising-marketing/endorsements-influencers-reviews) | 内容站变现插件与合规权威指南 | `Guide` | 必看核心 | — | 美国联邦贸易委员会发布的商业背书、评测与联盟营销法定披露权威指引，是欧美及全球出海内容站合规运营的法律基线。 |
| [**Google Search Central: Qualify Outbound Links**](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links) | 内容站变现插件与合规权威指南 | `Guide` | 必看核心 | — | Google 搜索中心关于外链定性的核心合规文档，是所有联盟 SEO 站点防范算法降权、平衡商业变现与自然排名的必读技术规范。 |
| [**Impact.com**](https://impact.com) | 高佣金 SaaS 联盟平台与市场 | `Platform` | 必看核心 | — | 企业级合作伙伴关系管理与全球联盟营销网络，提供灵活的合同条款、实时多维追踪报表及丰富的 SaaS、金融科技与消费品牌广告主资源。 |
| [**PartnerStack**](https://partnerstack.com) | 高佣金 SaaS 联盟平台与市场 | `Platform` | 必看核心 | — | 全球领先的 B2B SaaS 合作伙伴与联盟生态平台，汇聚大量高客单价与高续费率软件品牌，支持统一面板管理多品牌链接、归因报表与自动结算。 |
| [**Rewardful**](https://rewardful.com) | 高佣金 SaaS 联盟平台与市场 | `Platform` | 必看核心 | — | 专为订阅制 SaaS 打造的轻量级联盟与推荐归因平台，深度集成 Stripe 和 Paddle，支持首单及长期循环佣金自动核算。 |
| [**Kutt**](https://github.com/thedevs-network/kutt) | 开源短链管理与全链路归因工具 | `GitHub Repo` | 强烈推荐 | ⭐ 11.3k | 轻量现代的开源自托管短链平台，兼顾简洁管理界面、自定义域名绑定、REST API 与基础点击分析，部署门槛低。 |
| [**Shlink**](https://github.com/getshlink/shlink) | 开源短链管理与全链路归因工具 | `GitHub Repo` | 强烈推荐 | ⭐ 5.50k | 基于 PHP（Mezzio/Symfony）与 Docker 的高性能自托管短链与点击追踪服务，适合需要多域名隔离、API 批量生成和零第三方依赖的 SEO 站群团队。 |
| [**serpapi/awesome-seo-tools**](https://github.com/serpapi/awesome-seo-tools) | GitHub SEO 与增长合集索引 | `Awesome List` | 强烈推荐 | ⭐ 1.18k | 面向 SEO 从业者与增长工程师的开源及商业工具目录，覆盖 SERP 追踪、关键词挖掘、站点审计与内容优化全流程。 |
| [**bekatom/awesome-growth-hacking**](https://github.com/bekatom/awesome-growth-hacking) | GitHub SEO 与增长合集索引 | `Awesome List` | 强烈推荐 | ⭐ 554 | 广受社区认可的增长黑客知识与工具精选合集，帮助联盟站长突破单一流量思维，补齐转化漏斗、留存与裂变变现能力。 |
| [**Awin (含原 ShareASale)**](https://www.awin.com) | 综合电商与全球联盟网络 | `Platform` | 强烈推荐 | — | 全球头部综合联盟营销网络，在整合原 ShareASale 商户与账户体系后进一步扩大了中小品牌、电商零售及技术服务广告主覆盖面。 |
| [**FirstPromoter**](https://firstpromoter.com) | 高佣金 SaaS 联盟平台与市场 | `Platform` | 强烈推荐 | — | 面向 SaaS 与数字订阅业务的全栈联盟及客户推荐管理平台，适配 Stripe、Chargebee、Paddle 等主流支付栈，支持阶梯奖励与优惠码归因。 |
| [**Lasso**](https://getlasso.co) | 内容站变现插件与合规权威指南 | `Tool` | 强烈推荐 | — | 专为内容型联盟网站打造的 WordPress 商业化与转化率优化工作台，将链接管理、高转化商品展示框、链接健康监控与收入归因融为一体。 |
| [**Sink**](https://github.com/miantiao-me/Sink) | 开源短链管理与全链路归因工具 | `GitHub Repo` | 前沿追踪 | ⭐ 7.36k | 基于 Cloudflare 全栈无服务器架构的超高速开源短链与分析系统，极适合独立站长以极低成本构建全球边缘加速的联盟跳转与实时监测体系。 |
| [**RefRef**](https://github.com/amicalhq/refref) | 开源联盟引擎与 Agent 基础设施 | `GitHub Repo` | 前沿追踪 | ⭐ 561 | 开源自托管的推荐与联盟营销平台引擎，帮助技术团队完全掌控归因逻辑、佣金结算规则与用户增长飞轮数据，避免高额第三方抽成。 |
| [**OpenAffiliate**](https://github.com/Affitor/open-affiliate) | 开源联盟引擎与 Agent 基础设施 | `MCP Server` | 前沿追踪 | ⭐ 141 | 专为开发者与 AI Agent 打造的开源联盟计划注册表，通过开放数据结构、公开评分体系与 MCP 协议解决高佣金联盟项目发现与条款比对难题。 |
| [**Tolt**](https://tolt.com) | 高佣金 SaaS 联盟平台与市场 | `Platform` | 前沿追踪 | — | 专为初创 SaaS 与 AI 产品设计的轻量化联盟营销平台，主打极速上线、清晰归因仪表盘与高佣金循环分成管理。 |
| [**YOURLS**](https://github.com/YOURLS/YOURLS) | 开源短链管理与全链路归因工具 | `GitHub Repo` | 进阶扩展 | ⭐ 12.3k | 高度可扩展的经典开源私有短链系统，凭借极低资源占用与成熟插件机制，仍是传统内容站管理品牌短链与历史跳转资产的可靠选择。 |
| [**Pretty Links**](https://prettylinks.com) | 内容站变现插件与合规权威指南 | `Tool` | 进阶扩展 | — | 经典的 WordPress 联盟链接缩短、伪装与重定向管理插件，便于内容站点将冗长联盟 URL 转为可信的品牌内链并集中维护替换。 |
| [**Reditus**](https://getreditus.com) | 高佣金 SaaS 联盟平台与市场 | `Platform` | 进阶扩展 | — | 垂直于 B2B SaaS 领域的联盟管理平台与发现市场，主打经常性收入（MRR）分成追踪、自动化对账与优质 B2B 软件目录。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] GEO 与 AI 搜索推荐流量（ChatGPT Search、Perplexity、Google AI Overviews）的联盟归因与点击转化基准研究
- [ ] Cookie 退场背景下的服务端归因（S2S Postback）与第一方域短链追踪标准化方案
- [ ] AI Agent 原生分销协议与 MCP 联盟注册表（如 OpenAffiliate 及代理自动比价佣金结算）演进
- [ ] Google 反垃圾政策（Site Reputation Abuse 与 Thin Affiliation）对内容站评测排名与商业外链审计的持续影响
- [ ] 高佣金 SaaS 混合激励模式（首单 CPA + 长期 MRR 循环分成 + 升级扩容分成）对 SEO 内容站 LTV 的放大效应
- [ ] “免费微工具 / 程序化着陆页 + 高佣金 SaaS 联盟”双引擎架构替代传统纯文字评测站的转化率演进

</details>

## 🗓️ 未来更新留空区与定时自动更新机制

### 1. 预留重点扩充槽位（Reserved Slots）

| 槽位编号 | 所属分类 | 预留主题 | 状态 | 备注 |
| :--- | :--- | :--- | :-: | :--- |
| `GEO-01` | `geo-tracking-tools` | 中文大模型（DeepSeek / 豆包 / Kimi / 元宝）GEO 引用率监测工具 | 🟡 待补充 | 预留国内 AI 搜索引用排名追踪方案 |
| `GEO-02` | `programmatic-seo-playbooks` | Google 核心算法更新后零降权高质量 pSEO 实测模板 | 🟡 待补充 | 持续追踪带真实交互小工具的高权重页面范式 |
| `GEO-03` | `affiliate-seo-monetization` | 高佣金循环分成 AI SaaS 联盟项目精选目录 | 🟡 待补充 | 整理 30%+ 持续分成的优质海外与国内 SaaS 联盟 |

当前待审核自动发现候选数：**0** 条（详见 [BACKLOG.md](BACKLOG.md) 与 `data/pending_inbox.json`）。

### 2. GitHub Actions 定时自动更新流水线

本仓库内置完整的自动化巡检与文档重渲染管线，无需人工手动维护数据：

1. **定时触发**：`.github/workflows/scheduled-update.yml` 每周一 `02:00 UTC`（北京时间 `10:00`）自动运行，也可在 GitHub Actions 页面一键点击 **Run workflow** 手动触发。
2. **元数据保鲜**：`scripts/scheduled_update.py` 通过 GitHub GraphQL API 批量刷新 `data/catalog.json` 中全部开源仓库的最新 Stars、Forks、最近推送日期与归档状态。
3. **增量趋势发现**：按 `data/watch_queries.json` 中的关键词检索新晋高星项目，自动去重后写入 `data/pending_inbox.json` 留空候选池，绝不破坏已精选主表结构。
4. **文档与可视化同步**：自动调用 `scripts/render_docs.py` 重新渲染 `README.md`、`INDEX.md`、`BACKLOG.md`、`categories/*.md` 与 `docs/` 数据，并触发 GitHub Pages 自动部署。

```bash
# 本地一键重渲染全部 Markdown 文档与可视化门户数据
python scripts/render_docs.py
```

## 📄 License

本项目采用 [MIT License](LICENSE) 开源，欢迎 Star、Fork 或通过 [Issue 表单](.github/ISSUE_TEMPLATE/submit-resource.yml) 提交优质新资源。
