# 01. GEO (生成式引擎优化) 核心论文、原理与引用策略

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-seo-geo-growth/#cat=geo-theory-papers) · [📥 待补充留空区](../BACKLOG.md)

> 系统梳理 2023–2026 年 GEO（生成式引擎优化）奠基学术论文、AI 搜索引用排序实证机制（Google AI Overviews / ChatGPT Search / Perplexity）、官方爬虫索引规范、实体权威度锚定与结构化引证开源工具链。

**本专题统计**：收录 **19** 条精选资源 ｜ GitHub 累计 **4,534** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

### 演进脉络与核心范式对比

生成式引擎优化（GEO）已从 2023 年奠基期（Princeton/Georgia Tech `arXiv:2311.09735` 提出黑盒文案改写与 GEO-bench，验证数据与专家引语可带来最高约 40% 可见度增益）演进至 2025–2026 年的**全链路多阶段随机管线**阶段（抓取→查询改写与召回→多文档竞争重排→引证生成）。最新大规模实证（如 `arXiv:2610.15033` 与 `arXiv:2605.25517`）纠正了早期迷思：引擎内部查询改写与实时检索解释了约 32% 的引证方差，而单页 FAQ/Schema 微调仅占约 2.8%；在候选页同场竞争时，主题相关性、上下文位置、透明定价与明确时间戳才是稳定胜出因子。选型对比上，**学术评测与策略复现**首选 `GEO-optim/GEO`、`cxcscmu/AutoGEO` 与 `psbagga17/E-GEO`；**跨平台分发决策**需紧盯行业差异——Ahrefs 与 Semrush 实证显示 Google AI Overviews、ChatGPT Search 与 Perplexity 的 Top 50 引用域名重合度仅约 14%，且大模型普遍存在强“第三方赢得媒体（Earned Media）偏好”及预训练实体记忆偏移（`arXiv:2509.08919`）。

### 实战打法：四层结构化引证体系

1. **检索基建优先**：Google 官方明确无专属 AI 标签，核心在于正常索引与避免误用 `nosnippet`；需在 `robots.txt` 放行 `Googlebot`、`OAI-SearchBot` 与 `PerplexityBot` 确保进入实时召回池。
2. **实体权威度锚定**：以 JSON-LD 部署 `Organization`、`Person` 与 `Product` Schema，利用 `sameAs` 关联 Wikidata、Wikipedia 与权威行业名录，辅以根目录 `/llms.txt` 降低 AI 代理读取噪音。
3. **高密度可验证内容**：采用“结论前置+一手统计数据+明确价格/更新日期+可溯源引语”结构，杜绝关键词堆砌。
4. **外延赢得媒体共识**：同步布局行业权威媒体、评测站点与高质量社区，破解官网自述信任度不足的瓶颈。

### 合规与商业变现要点

合规层面须严守红线，绝不可采用 `arXiv:2404.07981` 所揭示的隐式提示词注入（STS）或页面不可见的伪造 Schema，避免触犯搜索反作弊惩罚。变现层面需直面两大现实：一是约 62% 的 AI 引用属于“仅挂来源链接、正文未提品牌”的幽灵引证，需将考核从纯链接引用升级为**显性品牌提及率 + 权威推荐位**；二是 AI 引证点击率仍低于传统 Top-3 蓝链，建议采取“传统 SEO 守高意图转化 + GEO 抢前置心智与对比选型”的双轨策略，并利用 `GPTBot` 与 `OAI-SearchBot` 的分离治理机制，在保护原创训练版权的同时最大化搜索引流收益。

## ⚡ 实操落地路线

1. 爬虫与索引基建审计：核查 robots.txt、WAF 与响应头，放行 Googlebot、OAI-SearchBot 与 PerplexityBot，清理误配的 nosnippet/data-nosnippet，并按版权策略独立管控 GPTBot 与 Google-Extended。
2. 实体权威度与知识图谱锚定：在官网核心页部署与可见正文严格一致的 JSON-LD（Organization、Person、Product、Article），通过 sameAs 链接 Wikidata、Wikipedia、LinkedIn 与 Crunchbase 消除实体歧义。
3. AI 友好文档入口建设：遵循 llmstxt.org 规范，借助 AnswerDotAI/llms-txt 或 firecrawl/llmstxt-generator 在域名根目录自动生成并持续更新 /llms.txt 与 /llms-full.txt。
4. RAG 竞争友好型内容改写：基于 GEO-bench 与 Competitive GEO 实证结论，按“结论前置 + 可核查一手数据 + 专家引语 + 透明定价与最新时间戳”重构核心页面，严禁关键词堆砌与对抗提示词注入。
5. 第三方赢得媒体与实体共识布局：针对生成式引擎的 Earned Media 偏好，在权威媒体、行业评测报告、开发者文档与高质量问答社区持续沉淀一致的品牌事实与对比数据。
6. 跨引擎引证监测与双轨复盘：定期在 Google AI Overviews、ChatGPT Search 与 Perplexity 抽测核心商业与品牌词，同步跟踪来源引用率、显性品牌提及率（排除幽灵引证）与传统 Top-10 自然流量转化。

## 🗺️ 领域生态图谱

```mermaid
flowchart TD
  A["用户自然语言提问 (Intent)"] --> B["查询改写与子查询扇出 (Query Fan-out)"]
  B --> C["实时爬虫与 RAG 检索召回 (约占32%引证方差)"]
  C --> D{"多文档竞争重排 (Reranking)"}
  E["爬虫治理 (Googlebot / OAI-SearchBot / PerplexityBot)"] --> C
  F["实体锚定 (Schema.org sameAs + /llms.txt)"] --> D
  G["高密度可证证据 (数据 + 引语 + 价格/时间戳)"] --> D
  H["第三方赢得媒体与预训练实体共识 (Earned Media)"] --> I["大模型合成回答与显性引证 (Citation & Mention)"]
  D --> I
```

## 📚 精选索引表（共 19 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**The /llms.txt Specification (llmstxt.org & AnswerDotAI/llms-txt)**](https://llmstxt.org/) ([GitHub](https://github.com/AnswerDotAI/llms-txt)) | 实体权威度、结构化引证规范与开源生态 | `Guide` | 必看核心 | ⭐ 2.76k<br><sub>2026-12-21</sub> | 面向大语言模型与 AI 智能体的轻量级站点索引标准，已成为开发者文档、SaaS 产品与技术知识库提升 AI 可读性的事实配套协议。<br><sub>💡 提出在域名根目录部署 Markdown 索引文件 /llms.txt 与全文语料 /llms-full.txt，去除冗余 HTML 噪音以提升 AI 代理与编码助手的读取准确度。</sub> | `遵循 llmstxt.org 规范编写 H1 标题、一句话简介与核心文档分组链接，并可配合 AnswerDotAI/llms-txt 提供…` |
| 2 | [**GEO: Generative Engine Optimization (arXiv:2311.09735)**](https://arxiv.org/abs/2311.09735) ([GitHub](https://github.com/GEO-optim/GEO)) | 奠基论文与核心评测基准 | `Paper/Benchmark` | 必看核心 | ⭐ 363<br><sub>2025-10-30</sub> | GEO 领域开山奠基论文（入选 KDD 2024），正式定义面向生成式搜索引擎的黑盒内容优化框架，并构建覆盖多领域查询的 GEO-bench 评测集与位置调整词数等核心可见度指标。<br><sub>💡 首次提出 GEO 范式与 GEO-bench；实证添加权威引证、统计数据与专家引语最高可提升约 40% 可见度，而关键词堆砌产生负向效果。</sub> | `阅读 arXiv 论文原文，并结合官方 GitHub 仓库 GEO-optim/GEO 复现九大文本优化算子在不同垂类查询中的可见度对比实…` |
| 3 | [**AutoGEO: What Generative Search Engines Like and How to Optimize Web Content Cooperatively (arXiv:2510.11438)**](https://arxiv.org/abs/2510.11438) ([GitHub](https://github.com/cxcscmu/AutoGEO)) | AI搜索引用排序与2025–2026前沿论文 | `Paper/Benchmark` | 必看核心 | ⭐ 245<br><sub>2026-12-25</sub> | CMU 与 Vody 联合推出的自动化协同 GEO 研究，用大模型自动提炼生成式搜索引擎偏好规则，并通过强化学习训练低成本内容优化器，避免损害回答质量。<br><sub>💡 提出自动挖掘引擎偏好规则的协同优化范式，构建即插即用 AutoGEO_API 与强化学习轻量版 AutoGEO_Mini，兼顾被引率与生成引擎实用性（GEU）。</sub> | `阅读论文理解偏好规则抽取与 GEU 协同约束，避免暴力改写导致事实失真或检索退化，再结合开源仓库落地自动化改写。` |
| 4 | [**Evaluating Verifiability in Generative Search Engines (arXiv:2304.09848)**](https://arxiv.org/abs/2304.09848) | 奠基论文与核心评测基准 | `Paper/Benchmark` | 必看核心 | —<br><sub>2023 (EMNLP)</sub> | 针对 Perplexity、Bing Chat、NeevaAI 与 YouChat 等生成式搜索引擎的系统性可验证性审计论文，揭示早期生成式回答普遍存在引证遗漏与虚构支撑问题。<br><sub>💡 提出 Citation Recall 与 Citation Precision 双维度审计指标，证明生成式引擎流利度高但引证支撑不足，奠定 AI 归因评测方法论。</sub> | `用于建立团队内部的 AI 回答引证准确度审计标准，设计人工或自动核查清单来评估品牌事实是否被搜索引擎准确归因。` |
| 5 | [**Generative Engine Optimization: How to Dominate AI Search (arXiv:2509.08919)**](https://arxiv.org/abs/2509.08919) | AI搜索引用排序与2025–2026前沿论文 | `Paper/Benchmark` | 必看核心 | —<br><sub>2025</sub> | 2025 年跨引擎实证研究，深入剖析主流 AI 搜索平台的信源采集结构、品牌体量马太效应与第三方赢得媒体偏差，提出面向商业竞争的 GEO 战略框架。<br><sub>💡 量化揭示跨 AI 搜索引擎对第三方权威“赢得媒体”（Earned Media）的系统性偏好远高于品牌官网自述，重塑品牌公关与内容分发策略。</sub> | `据此调整 GEO 预算配比，将单纯堆砌官网博客转向第三方权威评测、行业白皮书、媒体报道与多平台共识建设。` |
| 6 | [**Google Search Central: AI Features and Your Website**](https://developers.google.com/search/docs/appearance/ai-features) | 主流引擎爬虫索引与引用官方指南 | `Guide` | 必看核心 | —<br><sub>2025–2026 / 官方持续更新</sub> | Google 官方发布的 AI Overviews 与 AI Mode 网站接入指南，清晰阐释生成式搜索功能如何复用核心索引系统及站长可使用的控制机制。<br><sub>💡 官方明确无须特殊 AI 标签或专属 Schema，核心取决于正常索引、文本片段展示权限（避免误用 nosnippet/data-nosnippet）与高质量清晰内容。</sub> | `作为排查 Google AI Overviews 与 AI Mode 未被引用问题的第一权威依据，逐项核对站点抓取权限、索引状态与片段指令。` |
| 7 | [**OpenAI Crawlers & Bots Overview (OAI-SearchBot / GPTBot / ChatGPT-User)**](https://platform.openai.com/docs/bots) | 主流引擎爬虫索引与引用官方指南 | `Guide` | 必看核心 | —<br><sub>2025–2026 / 官方持续更新</sub> | OpenAI 官方爬虫与访问控制规范文档，详细定义不同 User-Agent 的用途、IP 清单验证方式与 ChatGPT Search 网页索引规则。<br><sub>💡 明确区分训练爬虫 GPTBot、ChatGPT Search 搜索引证爬虫 OAI-SearchBot 与用户实时抓取器 ChatGPT-User，支持精细化 robots.txt 治理与…</sub> | `在 robots.txt 中明确放行 OAI-SearchBot 与 ChatGPT-User 以获取 ChatGPT Search 实时…` |
| 8 | [**Optimizing Visibility in Generative Engines: A Critical Survey 2023–2026 (arXiv:2607.14035)**](https://arxiv.org/abs/2607.14035) | AI搜索引用排序与2025–2026前沿论文 | `Paper/Benchmark` | 必看核心 | —<br><sub>2026</sub> | 系统梳理 2023 至 2026 年 GEO 领域文献的批判性综述，深入反思多阶段随机管线中的归因误差、品牌体量偏差与评测不可复现问题。<br><sub>💡 将 GEO 形式化为“抓取—检索—重排—引证生成”随机多阶段管线，警示脱离底层检索召回的单纯文案改写可能反而损害召回表现。</sub> | `作为科研与架构设计的全景参考手册，用来校验企业 GEO 方案是否遗漏了抓取、召回与归因评测中的关键环节。` |
| 9 | [**Schema.org 实体语义词汇规范 (Organization / sameAs / Article)**](https://schema.org/) | 实体权威度、结构化引证规范与开源生态 | `Guide` | 必看核心 | —<br><sub>行业通用标准</sub> | 互联网通用的机器可读结构化词汇标准，是构建品牌实体权威度（Entity Authority）与跨站知识图谱对齐的底层语义协议。<br><sub>💡 通过 Organization、Person、Product 与 Article 的 sameAs 属性将官网锚定至 Wikidata、Wikipedia、LinkedIn 等权威图谱，大…</sub> | `在官网首页、关于页及作者页定义完整实体图谱（含 @id 互链与 sameAs 外部认证链接），建立跨平台可核验的品牌身份锚点。` |
| 10 | [**What Drives AI Citations? Content, Retrieval and Model Knowledge in GEO (arXiv:2610.15033)**](https://arxiv.org/abs/2610.15033) | AI搜索引用排序与2025–2026前沿论文 | `Paper/Benchmark` | 必看核心 | —<br><sub>2026</sub> | 多伦多大学 2026 年 10 月重磅实证论文，通过数十万商业查询回答精准拆解内容属性、检索召回与模型先验知识三者对 AI 引证的真实贡献度。<br><sub>💡 量化揭示引擎内部查询改写与实时检索解释约 32% 引证方差，而单页 FAQ/Schema 微调仅占约 2.8%，且模型预训练实体记忆具有极强先验影响。</sub> | `用于制定顶层战略：先解决传统检索召回覆盖与全网实体品牌记忆，再将单页 GEO 结构改写作锦上添花的提效手段。` |
| 11 | [**What Gets Cited: Competitive GEO in AI Answer Engines (arXiv:2605.25517)**](https://arxiv.org/abs/2605.25517) | AI搜索引用排序与2025–2026前沿论文 | `Paper/Benchmark` | 必看核心 | —<br><sub>2026</sub> | 2026 年 5 月发布的大规模受控竞争 RAG 引证实验，首次系统拆解多份候选网页同场竞争有限引证槽位时的决定性排序因素。<br><sub>💡 跨 6 个主流 LLM 完成 252,000 次受控竞争 RAG 实验，证实主题相关性与上下文位置为主导，透明定价与最新时间戳提供稳定次级增益，纯样式微调收益微弱。</sub> | `直接指导商业着陆页与对比评测页改版：确保核心结论、明码标价与明确更新日期位于高信息密度段落，提升同场竞争胜率。` |
| 12 | [**amplifying-ai/awesome-generative-engine-optimization**](https://github.com/amplifying-ai/awesome-generative-engine-optimization) | 实体权威度、结构化引证规范与开源生态 | `Awesome List` | 强烈推荐 | ⭐ 558<br><sub>2026-04-14</sub> | 高活跃度社区维护的 GEO 与 AEO 资源精选列表，全面聚合学术文献、行业监测平台、开源工具与实战手册。<br><sub>💡 系统归类最新 GEO/AEO 论文、跨引擎实证报告、AI 可见度监测工具与工程实践指南，适合作为团队持续追踪雷达。</sub> | `Star 并定期追踪仓库更新，按论文、工具与实操指南维度检索最新 GEO 生态动态。` |
| 13 | [**E-GEO: A Testbed for Generative Engine Optimization in E-Commerce (arXiv:2511.20867)**](https://arxiv.org/abs/2511.20867) ([GitHub](https://github.com/psbagga17/E-GEO)) | AI搜索引用排序与2025–2026前沿论文 | `Paper/Benchmark` | 强烈推荐 | ⭐ 56<br><sub>2026-11-06</sub> | MIT 与哥伦比亚大学联合构建的电商对话式搜索 GEO 评测基准，聚焦购物 AI Agent 场景下的商品发现、检索重排与推荐位优化机制。<br><sub>💡 涵盖 13,700+ 多句真实商品咨询与 Amazon 商品页数据，揭示结构化商品属性、痛点匹配与元提示改写对对话式购物助手推荐位的影响。</sub> | `跨境电商与零售品牌可下载配套仓库 psbagga17/E-GEO 与数据集，借鉴其评测方法优化商品详情页参数、对比维度与场景化描述。` |
| 14 | [**Google Search Central: Introduction to Structured Data**](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data) | 实体权威度、结构化引证规范与开源生态 | `Guide` | 强烈推荐 | —<br><sub>官方持续更新</sub> | Google 官方结构化数据实施指南，系统说明如何通过 JSON-LD 标记帮助爬虫理解组织、作者、文章与商品等核心实体关系。<br><sub>💡 详解 JSON-LD 实施原则与合规红线：结构化数据必须与页面可见正文完全一致，严禁为欺骗爬虫添加隐藏标记。</sub> | `按规范在页面头部嵌入 JSON-LD 并通过官方富媒体测试工具校验，为搜索引擎与 AI 解析器提供无歧义的实体与页面语义。` |
| 15 | [**Manipulating Large Language Models to Increase Product Visibility (arXiv:2404.07981)**](https://arxiv.org/abs/2404.07981) | 奠基论文与核心评测基准 | `Paper/Benchmark` | 强烈推荐 | —<br><sub>2024</sub> | 哈佛大学关于大模型商品推荐与 AI 搜索可见度操纵的代表性论文，系统分析对抗性文本序列如何影响大模型排序决策及由此引发的商业竞争与安全隐患。<br><sub>💡 揭示通过向商品页嵌入 Strategic Text Sequence（STS）即可显著操纵 LLM 推荐排名的安全漏洞，划定白帽 GEO 与对抗黑帽的合规边界。</sub> | `作为安全与合规必读文献，帮助内容与增长团队识别提示词注入风险，同时为平台侧设计反操纵检测提供理论依据。` |
| 16 | [**Perplexity Developer Docs (PerplexityBot / Perplexity-User)**](https://docs.perplexity.ai/) | 主流引擎爬虫索引与引用官方指南 | `Guide` | 强烈推荐 | —<br><sub>2025–2026 / 官方持续更新</sub> | Perplexity 官方开发者与索引文档门户，说明其实时检索爬虫机制、引用溯源逻辑及站点接入与抓取管理规范。<br><sub>💡 区分用于实时搜索建库与引证的 PerplexityBot 与用户触发动态抓取的 Perplexity-User，声明搜索索引独立于基础模型训练。</sub> | `查阅 Perplexity 官方文档核对 User-Agent 与 WAF/CDN 白名单配置，防止误封 PerplexityBot 导致…` |
| 17 | [**What Drives Citations in Production Large Language Models? (arXiv:2609.35077)**](https://arxiv.org/abs/2609.35077) | AI搜索引用排序与2025–2026前沿论文 | `Paper/Benchmark` | 前沿追踪 | —<br><sub>2026</sub> | 2026 年 9 月发布的超大规模生产级 AI 引证观察性多方法研究，对商业大模型搜索的真实引用归因进行了严谨的因果与统计纠偏。<br><sub>💡 基于生产环境多商业引擎 200 万条真实引证数据，证实提示词—内容语义对齐为首要预测指标，并揭露传统 AEO 清单中的辛普森悖论等统计误区。</sub> | `在建立公司 GEO 监控指标体系时引入分层对照分析，避免被行业粗糙的“相关即因果”经验清单误导投放决策。` |
| 18 | [**firecrawl/llmstxt-generator (站点 llms.txt 自动化构建工具)**](https://github.com/firecrawl/llmstxt-generator) | 实体权威度、结构化引证规范与开源生态 | `Tool` | 进阶扩展 | ⭐ 538<br><sub>2025-06-17</sub> | 基于 Firecrawl 爬取能力的开源工具，一键将网站页面清洗为干净的 Markdown 摘要与全文集合，助力快速落地 AI 友好型文档入口。<br><sub>💡 自动化抓取整站并生成符合规范的 llms.txt 与 llms-full.txt，大幅降低大型文档站与内容平台的维护成本。</sub> | `部署 https://github.com/firecrawl/llmstxt-generator 并接入 CI/CD 定时任务，在文档发…` |
| 19 | [**OffcierCia/Generative-Engine-Optimization**](https://github.com/OffcierCia/Generative-Engine-Optimization) | 实体权威度、结构化引证规范与开源生态 | `Awesome List` | 进阶扩展 | ⭐ 18<br><sub>2026-09-01</sub> | 开源 GEO 综合知识库，面向增长与内容团队整理生成式搜索优化策略、核心论文索引及执行范式清单。<br><sub>💡 梳理从传统 SEO 向生成式引擎引证迁移的知识体系，包含实操核查清单、论文脉络与结构化内容模板。</sub> | `直接查阅仓库 README 与专题目录，将其检查清单融入团队发布前的内容 GEO 审核流程。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 多模态 GEO（Multimodal GEO）与视觉-语言重排机制：跟踪图文与 YouTube/短视频内容在 Google AI Mode 及多模态搜索引擎中的引证权重演化
- [ ] 代理式电商（Agentic Commerce）与 AI 购物助手排序协议：追踪 E-GEO 后续基准以及实时价格、库存与评测接口对对话式购物推荐的影响
- [ ] 对抗性 GEO 与防操纵博弈：持续监控基于 Strategic Text Sequence（STS）及间接提示词注入的防御机制与平台反作弊更新
- [ ] AI 爬虫授权与按次计费协议：跟踪出版商在训练授权、实时检索引用分成及机器可读许可协议上的标准化进展
- [ ] 查询扇出（Query Fan-out）与 RAG 召回归因：研究商业引擎如何拆解复杂提问并选择底层索引，突破单页改写的检索瓶颈
- [ ] 参数记忆与实时检索冲突仲裁：跟踪大模型预训练实体先验（Brand Prior）与实时网页证据发生分歧时的权重分配规律
- [ ] 可验证引证与内容溯源标准：追踪高 Citation Precision/Recall 生成架构及 C2PA 等来源真实性凭证在 AI 引用中的接入进展

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
