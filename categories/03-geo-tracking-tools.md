# 03. AI 搜索可见性监测与 GEO 诊断工具生态

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-seo-geo-growth/#cat=geo-tracking-tools) · [📥 待补充留空区](../BACKLOG.md)

> 系统梳理 2024–2026 年监测品牌在 ChatGPT、Perplexity、Claude、Gemini 与 Google AI Overviews 中提及率、引用份额与爬虫行为的商业标杆平台、传统 SEO 大厂 AI 模块、GitHub 开源自托管监控、Agent Skills / MCP 诊断工具及权威学术基准。

**本专题统计**：收录 **19** 条精选资源 ｜ GitHub 累计 **13,440** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

随着用户检索入口加速向 ChatGPT、Perplexity、Claude、Gemini 及 Google AI Overviews 迁移，品牌增长正从传统的“十条蓝色链接点击竞争”演进为“生成式引擎优化（GEO）”中的提及率（Mention Rate）与引用份额（Citation Share）博弈。2025–2026 年，AI 搜索可见性监测与诊断生态已分化为四个互补层级：

### 1. 工具选型与四层生态对比
- **原生企业级 GEO 平台**：以 **Profound**、**Peec AI**、**Otterly.ai**、**AthenaHQ** 与 **Scrunch AI** 为代表。它们强调真实前端采样、区分“浅层品牌提及”与“真实链接引用”、追踪品牌情感及提供处方级修复流（如 AthenaHQ Action Center 与 Profound AI Marketer），适合预算充足的中大型品牌与专业代理商。
- **传统 SEO 巨头 AI 模块**：**Ahrefs Brand Radar**、**Semrush AI Visibility Toolkit** 与 **SE Ranking AI Overviews Tracker** 依托成熟的搜索数据库与词库资产，核心优势在于量化“传统自然排名与 AI 引用源的重叠与替代效应”，适合存量 SEO 团队低门槛过渡。
- **开源自托管与 Agent/MCP 工具链**：**Vigie**、**Limelit Open** 与 **GetCito** 支持自带 API Key（BYOK）低成本测绘，避免昂贵 SaaS 锁定；**geo-seo-claude**、**LLMOpt** 与 **GEO MCP Server** 则把可引用性打分、JSON-LD 校验和 `/llms.txt` 检查嵌入研发 IDE 与 GitHub Actions。
- **底层爬虫治理与学术标尺**：**Cloudflare AI Crawl Control** 提供边缘网络层的一手 AI 爬虫日志；**GEO-bench（arXiv:2311.09735）** 与 **2026 批判性综述（arXiv:2607.14035）** 则提供了甄别伪科学指标的实证方法论。

### 2. 实战诊断与增长打法
单一提示词的单次提问极具随机性，实战必须构建覆盖品牌词、竞品对比词与垂直场景词的**多轮采样提示词矩阵**，并将平台监测结果与边缘爬虫日志交叉验证。站内优先补齐语义清晰的 HTML、Schema.org JSON-LD 与 `/llms.txt` 导读索引；站外则要顺应大模型偏爱权威第三方语料（Earned Media）的机制，重点运营垂直榜单、行业评测与可验证的原始统计报告，以同时提升“引用选择率”与“内容吸收度”。

### 3. 合规边界与数据变现要点
针对生成引擎的随机波动与反垃圾过滤升级，团队应严禁关键词堆砌与隐藏提示词注入等高风险黑帽操作。对于媒体出版商与高价值知识社区，则可通过 Cloudflare AI Crawl Control 区分“搜索检索型爬虫”与“模型训练型爬虫”，利用白名单与 HTTP 402 机制在“放行检索换取品牌曝光”与“限制训练抓取实现数据授权变现”之间建立可持续的商业治理策略。

## ⚡ 实操落地路线

1. 第一步：建立分层提示词基准库。围绕品牌认知、竞品对比与高转化场景痛点梳理 50–200 条代表性查询，并采用多轮重复采样以消除生成式引擎的随机波动。
2. 第二步：打通边缘侧 AI 爬虫可见性基线。通过 Cloudflare AI Crawl Control 或 Otterly.ai AI Agent Analytics 核查 OpenAI、Anthropic、Perplexity 等爬虫是否被 `robots.txt`、WAF 或客户端 JS 渲染意外阻断。
3. 第三步：选型部署多引擎提及与引用监测。预算充足团队组合 Ahrefs Brand Radar / Semrush 与 Profound / Peec AI；技术团队可用 Vigie 或 Limelit Open 配合 BYOK 搭建自托管测绘面板，重点拆解“提及率 vs 引用份额”及被引用第三方域名分布。
4. 第四步：将站点 GEO 技术体检嵌入研发流程。在 Claude Code、Cursor 或 GitHub Actions 中接入 `geo-seo-claude`、`llmopt` 或 GEO MCP Server，对核心落地页批量审计 Schema.org JSON-LD、实体一致性、表格/统计证据密度与 `/llms.txt` 导读索引。
5. 第五步：执行“站内可引用性重构 + 站外高权重信源布局”双轮驱动。依据引用缺口分析，在站内补充一手数据、清晰定义块与对比表，在站外重点覆盖目标引擎高频引用的第三方权威评测、榜单与社区讨论。
6. 第六步：建立周/月度对照复盘与防作弊审计机制。结合 SE Ranking 重叠率指标与 2026 批判性综述的方法论，持续监测引用留存、AI 推荐转化流量与品牌情感偏移，避免因短期随机波动或黑帽改写引发降权风险。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
  A["意图提示词矩阵 (品牌 / 品类 / 痛点)"] --> B["多引擎并发探测 (ChatGPT / Perplexity / Claude / Gemini)"]
  B --> C["商业监测平台 (Profound / Peec AI / Otterly.ai / Ahrefs)"]
  B --> D["开源自托管与代理 (Vigie / Limelit / geo-seo-claude / MCP)"]
  E["边缘爬虫审计 (Cloudflare AI Crawl Control)"] --> F["归因诊断中枢 (提及率 / 引用份额 / 情感 / 爬虫覆盖)"]
  C --> F
  D --> F
  F --> G["站内基建优化 (llms.txt / Schema JSON-LD / 语义数据)"]
  F --> H["站外权威背书 (第三方评测 / 行业榜单 / 高信源媒体)"]
  G --> A
  H --> A
```

## 📚 精选索引表（共 19 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**GEO-SEO Claude Skill**](https://github.com/zubair-trabzada/geo-seo-claude) | AI Agent Skills 与自动化审计 | `Agent Skill` | 必看核心 | ⭐ 12.6k<br><sub>2026-12-28</sub> | 面向 Claude Code 的热门 GEO 优先站点审计技能包，利用多子智能体并行完成网站 AI 可引用性打分与整改诊断。<br><sub>💡 通过 `/geo audit <url>` 指令爬取多页面并调度并发子智能体，系统评估网页可引用性、结构化 Schema、内容格式与各 AI 引擎规则，输出 0–100 分 GEO 综合诊…</sub> | `克隆仓库 `https://github.com/zubair-trabzada/geo-seo-claude` 并按说明安装至 Clau…` |
| 2 | [**Ahrefs Brand Radar**](https://ahrefs.com/brand-radar) | 传统 SEO 巨头 AI 模块 | `Platform` | 必看核心 | —<br><sub>2025–2026 / 商业活跃</sub> | Ahrefs 推出的品牌声量与 AI 搜索可见性雷达，将传统外链/搜索数据库与生成式答案中的品牌占位深度融合。<br><sub>💡 依托 Ahrefs 庞大的全网网页索引与关键词生态，提供跨 AI 搜索答案与互联网语料的品牌提及对比、竞品份额基准及主题缺口定位，避免从零手写提示词的冷启动盲区。</sub> | `登录 Ahrefs 账号进入 Brand Radar 模块，输入目标品牌与竞品名称即可即时检索全网及 AI 搜索中的品牌可见度与提及趋势。` |
| 3 | [**Cloudflare AI Crawl Control**](https://www.cloudflare.com) | AI 爬虫日志审计与权限管控 | `Platform` | 必看核心 | —<br><sub>2025–2026 / 正式上线</sub> | 全球边缘网络层的 AI 爬虫审计、访问治理与授权变现基础设施，是诊断 AI 能否稳定抓取站点的第一手数据源。<br><sub>💡 前身为 AI Audit，在 CDN 边缘侧精确统计 OpenAI、Anthropic、Perplexity、ByteDance 等 AI 爬虫抓取频次与目标路径，支持一键放行/拦截及基于…</sub> | `将站点域名托管至 Cloudflare 后，在控制台开启 AI Crawl Control 即可查看实时 AI 爬虫审计报表并配置按 Bo…` |
| 4 | [**Otterly.ai**](https://otterly.ai) | 多引擎可见性与代理分析平台 | `Platform` | 必看核心 | —<br><sub>2024–2026 / 商业活跃</sub> | 综合型 AI 搜索监控与引用诊断平台，兼具多模型品牌声量/情感追踪与服务端 AI 爬虫代理分析能力。<br><sub>💡 支持 ChatGPT、Gemini、Claude、Copilot 与 Google AI Overviews 的品牌情感、声量份额（SOV）及引用 URL 追踪；独有 AI Agent A…</sub> | `登录官网创建监测工作区并导入搜索提示词，可选在 CDN 或服务端接入 AI Agent Analytics 模块以关联爬虫流量。` |
| 5 | [**Peec AI**](https://peec.ai) | 品牌提及与引用监测平台 | `Platform` | 必看核心 | —<br><sub>2025–2026 / 商业活跃</sub> | 面向增长团队与营销代理商的 AI 搜索监测平台，专注拆解 ChatGPT、Perplexity 等引擎中的品牌发现、提及与引用差异。<br><sub>💡 清晰区分“浅层品牌提及（Brand Mention）”与“真实网页检索引用（Citation）”，内置 Peec Agent 辅助团队快速生成可视化报表与针对性优化建议，兼顾易用性与多客户…</sub> | `注册云端账号，输入品牌域名、竞品列表与监控提示词集，即可按周期追踪跨模型可见性并启用 Peec Agent。` |
| 6 | [**Profound**](https://www.tryprofound.com) | 企业级 GEO 监测与归因平台 | `Platform` | 必看核心 | —<br><sub>2024–2026 / 商业活跃</sub> | 企业级 AI 搜索可见性追踪与 AEO/GEO 自动化优化平台，覆盖主流答案引擎的引用份额、爬虫归因与内容落地执行。<br><sub>💡 基于真实前端交互数据跨多国监测 ChatGPT、Perplexity、Claude、Gemini 与 Google AI Overviews/AI Mode；结合 AI 爬虫日志分析与 A…</sub> | `访问官网申请企业演示或订阅云端 SaaS，接入站点爬虫日志与 CMS 后配置目标国家及核心提示词库。` |
| 7 | [**Semrush AI SEO / AI Visibility Toolkit**](https://www.semrush.com/ai-seo) | 传统 SEO 巨头 AI 模块 | `Platform` | 必看核心 | —<br><sub>2025–2026 / 商业活跃</sub> | Semrush 官方 AI 搜索可见性诊断与追踪套件，帮助营销团队在熟悉的 SEO 体系内统筹传统排名与生成式引擎表现。<br><sub>💡 提供免费 AI Visibility Checker 与完整 AI Visibility Toolkit，监测品牌在对话式 AI 引擎中的出现频次、情绪表现、高频提示词与站内可抓取性问题，…</sub> | `访问 Semrush AI SEO 页面先用免费检测器快速摸底，进阶监控可订阅 AI Visibility Toolkit 并绑定项目域名。` |
| 8 | [**Awesome GEO (Source-First Map)**](https://github.com/aldegad/awesome-geo) | 行业生态索引与精选目录 | `Awesome List` | 强烈推荐 | ⭐ 20<br><sub>2026-06-12</sub> | 聚焦 GEO/AEO 领域的信源优先开源导航目录，系统聚合监测工具、工程规范与核心研究文献。<br><sub>💡 以“信源优先（Source-first）”理念策展 GEO 与 AEO 领域的论文、开源监测脚本、技术标准与工具地图，帮助研究者与增长负责人一站式跟进高速演进的行业生态。</sub> | `在线浏览仓库 README 按分类查阅精选工具、论文与规范链接，并通过 Watch / PR 持续追踪更新。` |
| 9 | [**LLMOpt (Multi-Agent SEO/GEO Suite)**](https://github.com/metavert-io/llmopt) | AI Agent Skills 与自动化审计 | `Workflow` | 强烈推荐 | ⭐ 11<br><sub>2026-11-18</sub> | 跨多款 AI 编程助手的 SEO/GEO/AEO 技能与自动化工作流套件，支持通过 GitHub Actions 持续守护站点 AI 可见性。<br><sub>💡 跨主流编码智能体（兼容 Claude Code、Cursor、Codex 与 Gemini CLI），集成数十个 Python 站点分析执行脚本与原生 GitHub Actions 流水线…</sub> | `克隆 `https://github.com/metavert-io/llmopt`，按文档安装 Python 依赖并在编码智能体或 Gi…` |
| 10 | [**Vigie AI Visibility Tracker**](https://github.com/Jacckisback/vigie-ai-visibility-tracker) | 开源自托管 AI 可见性监控 | `GitHub Repo` | 强烈推荐 | ⭐ 1<br><sub>2026-10-12</sub> | 轻量级、本地优先的开源 AI 搜索可见性追踪器，适合独立开发者与增长工程师以最低成本搭建自有 GEO 测绘管线。<br><sub>💡 本地优先（Local-first）架构且支持 BYOK（自带 API Key），无需昂贵月度订阅即可并发查询 ChatGPT、Claude、Gemini 与 Perplexity，自动提取…</sub> | `克隆仓库 `git clone https://github.com/Jacckisback/vigie-ai-visibility-tr…` |
| 11 | [**AthenaHQ**](https://athenahq.ai) | 行动导向型 GEO 执行平台 | `Platform` | 强烈推荐 | —<br><sub>2025–2026 / 已宣布被 Bl…</sub> | 强调“监测即执行”的行动导向型 GEO 平台，打通跨 LLM 可见性诊断与站内结构化实体优化闭环。<br><sub>💡 内置 Action Center 将多模型可见性缺口直接转化为处方级执行动作（自动化 Schema 标注、实体关系补全与内容改写）；已宣布加入 Bloomreach，加速向电商与企业 AI…</sub> | `通过官网订阅企业或成长版 SaaS，配置核心品类提示词后使用 Action Center 逐项落地页面与结构化数据优化。` |
| 12 | [**Scrunch AI**](https://scrunch.com) | 企业级 GEO 监测与归因平台 | `Platform` | 强烈推荐 | —<br><sub>2025–2026 / 商业活跃</sub> | 专注企业品牌 AI 搜索声量监测、引用归因与生成式客户旅程洞察的专业 GEO SaaS 平台。<br><sub>💡 围绕企业级多模型品牌曝光监测、引用源拆解与竞品对标设计，帮助市场与内容团队识别高权重第三方引用渠道及品牌信息偏差。</sub> | `通过官网申请试用或订阅方案，导入品牌画像、竞品清单及关键买家问题集启动持续监控。` |
| 13 | [**SE Ranking AI Overviews Tracker**](https://seranking.com/ai-overviews-tracker.html) | 传统 SEO 巨头 AI 模块 | `Tool` | 强烈推荐 | —<br><sub>2025–2026 / 商业活跃</sub> | 聚焦 Google AI Overviews 触发率、引用占位及自然排名重叠度分析的高性价比专项追踪工具。<br><sub>💡 精准监测关键词是否触发 Google AI Overviews 及自身 URL 引用位置变化，并量化“传统自然排名前 20 与 AI Overview 引用源重叠率（Organic-AI…</sub> | `在 SE Ranking 项目中开启 AI Overviews Tracker，上传目标核心词库即可按日追踪 AIO 触发率与引用竞品。` |
| 14 | [**Limelit Open (AEO & GEO Platform)**](https://github.com/limelit-co/open) | 开源自托管 AI 可见性监控 | `GitHub Repo` | 前沿追踪 | ⭐ 434<br><sub>2026-11-30</sub> | 全栈自托管的开源 AEO 与 GEO 监测平台，支持七大主流生成式引擎的品牌提及与引用追踪。<br><sub>💡 采用 TypeScript 与 Go 现代工程栈构建，支持自托管监测 ChatGPT、Claude、Perplexity、Gemini、Copilot、Grok 与 Google AI O…</sub> | `克隆 `https://github.com/limelit-co/open`，按项目文档配置数据库与各引擎接口密钥后通过容器或本地服务启…` |
| 15 | [**SAGE GEO & RAG Readiness MCP Server**](https://github.com/tmolavi/mcp-geo-server) | GEO 诊断 MCP Server | `MCP Server` | 前沿追踪 | ⭐ 2<br><sub>2026-12-11</sub> | 面向 RAG 检索与生成式搜索就绪度评测的开源 MCP Server，将 GEO 技术诊断原子化接入 AI 开发工作流。<br><sub>💡 实现 SAGE GEO 与 RAG 就绪度诊断协议，让开发者无需切出 IDE 即可在 Cursor、Claude Desktop 等宿主中直接调用工具评估网页语义分块与大模型检索适配度。</sub> | `克隆 `https://github.com/tmolavi/mcp-geo-server`，按 README 构建并把 MCP Serv…` |
| 16 | [**SEO-GEO Deterministic Skill**](https://github.com/yanivgoldenberg/seo-geo-skill) | AI Agent Skills 与自动化审计 | `Agent Skill` | 前沿追踪 | ⭐ 0<br><sub>2026-11-24</sub> | 强调确定性 100 分量化评分的 Claude Code SEO+GEO 诊断技能，覆盖 Schema、`llms.txt` 与 AI 爬虫权限全项体检。<br><sub>💡 内置可复现的 100 分 SEO+GEO 评测基准，自动化审查技术 SEO、Schema.org JSON-LD、`/llms.txt` 合规性、面向 AI 爬虫的 `robots.txt…</sub> | `拉取 `https://github.com/yanivgoldenberg/seo-geo-skill` 并将其技能定义与 Python…` |
| 17 | [**GetCito Open-Source GEO Tool**](https://github.com/ai-search-guru/getcito-worlds-first-open-source-aio-aeo-or-geo-tool) | 开源自托管 AI 可见性监控 | `GitHub Repo` | 进阶扩展 | ⭐ 403<br><sub>2026-11-05</sub> | 早期开源的 AIO/AEO/GEO 一体化监控项目，为开发者提供品牌引用与可见性追踪的完整开源实现参考。<br><sub>💡 社区早期代表性的开源 AIO/AEO/GEO 追踪项目，涵盖可见性评分、回答引用分析与品牌提及监控，已衍生出多个社区分支，适合作为学习或搭建定制化 GEO 监控脚本的脚手架。</sub> | `克隆仓库 `https://github.com/ai-search-guru/getcito-worlds-first-open-sou…` |
| 18 | [**SEO & GEO Audit MCP Server**](https://github.com/OrtaMarco/seo-geo-mcp-server) | GEO 诊断 MCP Server | `MCP Server` | 进阶扩展 | ⭐ 1<br><sub>2026-12-28</sub> | 面向智能体协作的开源 SEO & GEO 一体化审计 MCP 服务，支持开发期即时检查站点生成式搜索合规性。<br><sub>💡 封装传统 SEO 与现代 GEO 双向审计能力为标准 MCP 工具接口，便于 AI 智能体在重构页面代码与文案时实时验证元数据、实体标记与可引用结构。</sub> | `克隆 `https://github.com/OrtaMarco/seo-geo-mcp-server`，安装依赖后在支持 MCP 协议的…` |
| 19 | [**Knowatoa**](https://knowatoa.com) | 代理商白标与 MCP 监测工具 | `Tool` | 进阶扩展 | —<br><sub>2025–2026 / 商业活跃</sub> | 面向代理商与多品牌团队打造的 AI 可见性监测工具，提供多模型提示词追踪、白标报告与 MCP 集成能力。<br><sub>💡 支持自定义买家真实提示词追踪 ChatGPT、Claude、Gemini、Perplexity、Meta AI 与 Google AI Overviews；亮点在于提供代理商白标交付、开放…</sub> | `注册官网创建客户监测项目，支持直接配置白标面板，或通过其 API / MCP 将可见性数据接入内部 Agent 工作流。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 跨模型“引用选择（Citation Selection）”与“内容吸收度（Citation Absorption）”的细粒度归因算法与标准化开源评测集
- [ ] ChatGPT Search、Perplexity、Gemini 与 Claude 推出官方或第三方标准化的 AI 推荐流量归因（Referral Attribution）与转化漏斗分析方案
- [ ] 基于 HTTP 402（Payment Required）与边缘网关的 AI 爬虫按次计费、内容授权协议及自动化合规审计生态
- [ ] 多轮对话与深度研究代理（Deep Research Agents）场景下的品牌推荐稳定性监测与多轮采样置信区间统计方法
- [ ] 面向电商与垂直 SaaS 的 Agentic Commerce（智能体购物/选型协议）商品 Feed 与实时定价可见性追踪工具
- [ ] GEO 与研发 CI/CD、CMS 发布流水线深度融合的“提交前可引用性门禁（Pre-publish GEO Gate）”及 MCP 自动化修复闭环
- [ ] 对抗性 GEO 操纵（Ranking Manipulation）检测与主流大模型反垃圾引用过滤机制的攻防演进

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
