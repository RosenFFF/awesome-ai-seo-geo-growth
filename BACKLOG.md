# 📥 未来更新留空区与定时发现池 — Awesome AI SEO, GEO (Generative Engine Optimization) & Growth Hacking

[← 返回 README](README.md) · [📋 全量索引表](INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-seo-geo-growth/)

> 最后同步时间：`2026-12-29`。本文件用于集中管理后续新增条目、各方向追踪清单以及每周 GitHub Actions 自动发现的新项目候选。

## 1. 顶层预留主题槽位（Reserved Slots）

| 槽位 ID | 目标分类 | 预留扩展方向 | 当前状态 | 说明 |
| :--- | :--- | :--- | :-: | :--- |
| `GEO-01` | `geo-tracking-tools` | 中文大模型（DeepSeek / 豆包 / Kimi / 元宝）GEO 引用率监测工具 | 🟡 待补充 | 预留国内 AI 搜索引用排名追踪方案 |
| `GEO-02` | `programmatic-seo-playbooks` | Google 核心算法更新后零降权高质量 pSEO 实测模板 | 🟡 待补充 | 持续追踪带真实交互小工具的高权重页面范式 |
| `GEO-03` | `affiliate-seo-monetization` | 高佣金循环分成 AI SaaS 联盟项目精选目录 | 🟡 待补充 | 整理 30%+ 持续分成的优质海外与国内 SaaS 联盟 |

## 2. 定时巡检自动发现候选池（Auto-Discovered Inbox）

> 🟢 当前候选池为空。每周一定时工作流（或手动运行 `scheduled-update.yml`）会自动将新发现的高星项目填充到此处与 `data/pending_inbox.json`。

## 3. 手动快速录入模板（复制到 `data/catalog.json` 对应分类后运行 `python scripts/render_docs.py`）

```json
{
  "id": "custom-01",
  "name": "待补充项目或文章名称",
  "url": "https://github.com/owner/repo",
  "github_repo": "owner/repo",
  "category_id": "geo-theory-papers",
  "category_title": "GEO (生成式引擎优化) 核心论文、原理与引用策略",
  "subcategory": "子分类名",
  "resource_type": "GitHub Repo",
  "summary": "一句话清晰说明核心价值与适用场景",
  "highlights": "关键亮点或实测指标",
  "tags": [
    "Tag1",
    "Tag2"
  ],
  "author_or_org": "作者或机构",
  "year_or_status": "2026",
  "install_or_usage": "可选安装命令或入口",
  "recommended_level": "强烈推荐"
}
```

## 4. 12 大分类细分追踪清单（Watchlist）

### 01. GEO (生成式引擎优化) 核心论文、原理与引用策略

- [ ] 多模态 GEO（Multimodal GEO）与视觉-语言重排机制：跟踪图文与 YouTube/短视频内容在 Google AI Mode 及多模态搜索引擎中的引证权重演化
- [ ] 代理式电商（Agentic Commerce）与 AI 购物助手排序协议：追踪 E-GEO 后续基准以及实时价格、库存与评测接口对对话式购物推荐的影响
- [ ] 对抗性 GEO 与防操纵博弈：持续监控基于 Strategic Text Sequence（STS）及间接提示词注入的防御机制与平台反作弊更新
- [ ] AI 爬虫授权与按次计费协议：跟踪出版商在训练授权、实时检索引用分成及机器可读许可协议上的标准化进展
- [ ] 查询扇出（Query Fan-out）与 RAG 召回归因：研究商业引擎如何拆解复杂提问并选择底层索引，突破单页改写的检索瓶颈
- [ ] 参数记忆与实时检索冲突仲裁：跟踪大模型预训练实体先验（Brand Prior）与实时网页证据发生分歧时的权重分配规律
- [ ] 可验证引证与内容溯源标准：追踪高 Citation Precision/Recall 生成架构及 C2PA 等来源真实性凭证在 AI 引用中的接入进展

### 02. llms.txt 标准、AI 爬虫治理与机器可读内容基建

- [ ] IETF AI Preferences (aipref) 工作组 RFC 正式定稿与主流 CDN/浏览器引擎落地进度
- [ ] HTTP 402 Pay-Per-Crawl 与 Really Simple Licensing (RSL) 商业分成生态的实际结算转化率与头部出版商案例
- [ ] HTTP Accept: text/markdown 内容协商协议的跨平台普及（Cloudflare 之外的 Vercel/Fastly/Nginx 边缘实现）
- [ ] AI 编程 Agent（Cursor/Claude Code/Windsurf）与 MCP Server（mcpdoc/Context7）自动发现并增量同步 /llms.txt 的协议融合
- [ ] 主流大模型厂商（OpenAI/Anthropic/Google/Perplexity）拆分训练、索引与用户实时代理 User-Agent 及密码学爬虫签名验证（Web Bot Auth）
- [ ] llms.txt 对 GEO（生成式引擎优化）引文率与真实 AI 搜索流量归因的长期对照基准测试
- [ ] 针对无视 robots.txt 的无头 AI 抓取器的低误伤对抗技术（轻量 PoW、指纹识别与蜜罐陷阱 tarpit 的演进）

### 03. AI 搜索可见性监测与 GEO 诊断工具生态

- [ ] 跨模型“引用选择（Citation Selection）”与“内容吸收度（Citation Absorption）”的细粒度归因算法与标准化开源评测集
- [ ] ChatGPT Search、Perplexity、Gemini 与 Claude 推出官方或第三方标准化的 AI 推荐流量归因（Referral Attribution）与转化漏斗分析方案
- [ ] 基于 HTTP 402（Payment Required）与边缘网关的 AI 爬虫按次计费、内容授权协议及自动化合规审计生态
- [ ] 多轮对话与深度研究代理（Deep Research Agents）场景下的品牌推荐稳定性监测与多轮采样置信区间统计方法
- [ ] 面向电商与垂直 SaaS 的 Agentic Commerce（智能体购物/选型协议）商品 Feed 与实时定价可见性追踪工具
- [ ] GEO 与研发 CI/CD、CMS 发布流水线深度融合的“提交前可引用性门禁（Pre-publish GEO Gate）”及 MCP 自动化修复闭环
- [ ] 对抗性 GEO 操纵（Ranking Manipulation）检测与主流大模型反垃圾引用过滤机制的攻防演进

### 04. 技术 SEO 自动化审计、爬虫诊断与索引提速

- [ ] AI 爬虫与搜索爬虫双轨日志治理：针对 GPTBot、ClaudeBot、PerplexityBot 与 Googlebot 的混合访问日志分离分析、速率限流与抓取预算动态分配方案。
- [ ] 原生 MCP 与自主修复型 SEO Agent：打通 Screaming Frog/Sitebulb/GSC MCP 与 GitHub PR 自动化流水线，实现死链、Canonical 冲突与 Hreflang 失配的自动提单修复。
- [ ] Agent 可读性与 WebMCP / llms.txt 规范审计：扩展 Lighthouse 与技术爬虫规则集，量化结构化数据、Markdown 替代源及 AI Overviews/AI Mode 的抓取引用友好度。
- [ ] 边缘计算与混合渲染（SSR/ISR/Streaming）SEO 差分监测：在 CI/CD 与生产环境持续比对原始 HTML 与无头浏览器渲染 DOM，预防 Hydration 失败导致的软 404 与元数据丢失。
- [ ] 超大规模 Programmatic SEO 站点的增量 Sitemap 队列与索引衰减监控：结合 GSC URL Inspection API 抽样与点击深度图谱，自动识别低效长尾页并执行合并或 noindex 清理。
- [ ] 多引擎实时推送协议演进：持续追踪 IndexNow 在新兴搜索与 AI 检索生态中的采纳度，以及 Google 对短生命周期结构化数据与实时收录机制的政策变化。

### 05. Schema.org 结构化数据、JSON-LD 与富媒体结果

- [ ] WebMCP 与 llms.txt 结合 JSON-LD 实体声明的演进标准，探索面向浏览器 Agent 的可交互动作（PotentialAction / SearchAction）暴露方案
- [ ] Rust 原生动态 OG 图渲染引擎（如 Takumi）对 CSS Grid、可变字体与 WebP/AVIF 的持续演进及其在大型 SSG 站点的性能替代趋势
- [ ] Google Search Central 富媒体政策动态更新（如 ProductGroup 多变体商家列表、订阅定价、ProfilePage 与 DiscussionForumPosting 准入变化）
- [ ] Schema.org 官方词表针对 AI 内容溯源、内容凭证（C2PA）及数据集/事实核查（Dataset / ClaimReview）的新增类型与属性扩展
- [ ] 可解引用实体页面（Dereferenceable Entity Pages）与结构化三元组在 Agentic RAG 中的检索增益及幻觉抑制量化基准
- [ ] 开源 Schema / SEO MCP Server 与自动化回归修复 Agent，实现 CMS 数据变更到 JSON-LD 校验与修复的端到端闭环
- [ ] 多社交平台（X / LinkedIn / Bluesky / Threads / 微信）OpenGraph 卡片解析差异与跨端动态视觉回归测试工具链

### 06. 关键词研究、长尾意图聚类与 SERP 竞争度分析

- [ ] Google AI Overviews、AI Mode 与 Perplexity 等生成式回答界面对传统点击率（CTR）及零点击搜索占比的实时量化 API
- [ ] 基于真实 SERP 特征（AI 摘要、Reddit/论坛块、短视频与商品卡）动态加权的下一代关键词难度（KD 2.0）开源评分模型
- [ ] 多语言与非英语小语种低资源市场下的跨语言搜索意图对齐与本地化 SERP 重合度基准数据集
- [ ] 支持成本限额、SQLite 响应缓存与多数据源自动降级（DataForSEO/Serper/SearXNG）的统一 SEO MCP 网关
- [ ] 结合 Google Search Console 真实展示点击数据与实时 SERP 波动的自动化站内关键词同类相食（Cannibalization）预警系统
- [ ] 面向 GEO（Generative Engine Optimization）的“自然语言对话提示词（Prompt Volume）”估算与意图聚类工具链

### 07. 程序化 SEO (pSEO) 批量建站与免费工具页引流法

- [ ] GEO/AEO 双轨程序化分发：同一数据源同步生成面向人类浏览器的静态 HTML 与面向大模型爬虫的 Markdown / llms.txt 镜像（如 dualmark 范式），争夺 AI Overviews 与对话式搜索引用权重。
- [ ] 纯前端 WebAssembly / WebGPU 免费工具矩阵：零服务器算力成本的浏览器端视频剪辑、PDF 处理、OCR 与本地 AI 小工具页批量建站，规避高并发后端成本并沉淀天然外链。
- [ ] 面向 Coding Agent 的 pSEO 端到端 MCP 工作流：将关键词矩阵挖掘（GSC/Ahrefs）、数据清洗、组件生成、pseolint 簇级审计与 Sitemap 推送全链路 MCP 化。
- [ ] 对抗 SpamBrain 的语义簇相似度监测：从单页 SEO 评分转向全站向量级模板相似度检测、自动化薄页降权预警与动态 noindex 熔断机制。
- [ ] 嵌入式免费工具 Widget 反向外链飞轮：为每个 pSEO 免费计算器与转换器自动生成可嵌入 iframe/Web Component 代码，通过行业站点嵌入持续换取高权重指向主站的自然外链。
- [ ] 动态实时数据流与 UGC 众包混合注入：结合公开政府/行业 API、定时爬虫指标与用户实时评分反馈，构建类似 Nomad List 的动态新鲜度护城河，防止静态数据过期导致的排名滑坡。
- [ ] 多语言本地化程序化扩张（i18n pSEO）：结合本地货币、计量单位、法规税率等真实区域数据差异，而非简单机翻，低成本复制高转化非英语长尾市场。

### 08. 高质量外链建设、数字公关 (Digital PR) 与权威度提升

- [ ] GEO 与数字公关融合：品牌无链接提及 (Unlinked Brand Mentions) 及实体共现对 ChatGPT / Perplexity / Google AI Overviews 引用率的长期量化追踪
- [ ] AI Agent 自主化 Digital PR 工作流：结合远程 MCP (Ahrefs / DataForSEO) 自动发现记者热点、校验外链缺口并生成反 AI 腔专家回复草稿
- [ ] 记者反 AI 垃圾 Pitch 审核机制演进：HARO、Connectively 与 Qwoted 的身份核验、原创观点检测及信誉评分体系更新
- [ ] 开源微工具与交互式计算器矩阵（Engineering as Marketing）在独立开发者与 AI SaaS 领域的冷启动外链回报率基准
- [ ] 多语种与非英语市场（德/法/日/西语及中文出海）的高权重垂直媒体撮合平台与本地化目录清单沉淀
- [ ] Google 核心算法与反链接垃圾更新对赞助内容、寄生虫 SEO (Site Reputation Abuse) 及目录站外链权重的动态影响

### 09. AI SEO 内容生产、内链优化与 E-E-A-T 合规工作流

- [ ] AI Overviews 与 ChatGPT/Perplexity 引述归因协议（GEO 实时点击与引用归因标准化）
- [ ] WebMCP 与 llms.txt 成为站点面向 AI Agent 检索与结构化投喂的新兴技术规范
- [ ] 基于端到端实体图谱（Entity Graph）与信息增益（Information Gain）评分的自动化审稿 Agent
- [ ] 多模态 E-E-A-T 信号自动校验（原创图表、实拍 EXIF 溯源、视频章节与 C2PA 内容凭证）
- [ ] CMS 原生 GitOps 化内容保鲜闭环（GSC 衰减告警自动触发 PR 级差异修订与人工审批合并）
- [ ] 检索增强型内链图谱（结合 PageRank 权重传导模拟与向量聚类自动重构站点 Silo 架构）
- [ ] 反规模化滥用（Anti-Scaled-Content-Abuse）的合规审计基准与开源自动化检测器

### 10. 着陆页转化率优化 (CRO)、A/B 测试与热力图分析

- [ ] AI Agent 自主 CRO 闭环：基于 MCP Server 自动读取 Clarity 摩擦热图、提出改版假设、生成前端 PR 并通过 GrowthBook/PostHog 发起受控实验
- [ ] Edge 无闪烁个性化与多臂老虎机 (Contextual Bandits)：在 CDN 边缘节点基于来源渠道与意图实时分流，兼顾极速 LCP 与转化率最大化
- [ ] AI 搜索与 GEO 落地流量专用 CRO 范式：针对来自 ChatGPT、Perplexity 等高意图问答引擎的访客重构首屏信息匹配与即刻转化路径
- [ ] 多模态视觉大模型 (VLM) 预测试热力图：在上线前利用注意力预测与合成用户代理对着陆页原型进行首屏扫描与异议压测
- [ ] 无 Cookie 隐私时代下的服务端归因与因果推断：结合 CUPED、双重差分与合成控制法应对第三方 Cookie 消亡及跨设备归因断裂
- [ ] 跨框架 OpenFeature 统一治理生态：将实验分流、灰度发布与可观测性 Telemetry 彻底抽象，降低多团队多语言技术栈的迁移成本
- [ ] 实验健康度自动化守护：将样本比例失衡 (SRM) 告警、护栏指标熔断与过期 Feature Flag 自动清理纳入 CI/CD 流水线

### 11. SEO / GSC / GA4 MCP Servers 与自动化数据看板

- [ ] GEO / AI Overviews 与 AI Mode 专属可见度追踪：跟进 GSC API 及第三方 MCP 对 AI 引用流量、零点击展现的原生指标拆解
- [ ] MCP 服务端点 OAuth 2.1 与细粒度 RBAC 鉴权标准化：追踪主流 SEO SaaS 从本地 stdio 密钥全面转向远程托管 Streamable HTTP + OAuth 的演进
- [ ] Agentic Browsing 与 llms.txt 自动化技术审计：关注 Lighthouse MCP 及爬虫工具对 AI 代理抓取友好度与无障碍树结构的量化评分标准
- [ ] MCP 工具调用可观测性与成本治理：利用 PostHog MCP Analytics 等方案监控 AI 调取 DataForSEO/BigQuery 产生的 API 费用与 Token 延迟
- [ ] 语义层（Semantic Layer）驱动的 NL2SQL SEO 指标口径统一：结合 dbt、Metabase MCP 与 Google MCP Toolbox 避免大模型口径幻觉
- [ ] 无 Cookie 首方服务端归因（Server-Side Tagging + GTM MCP）：追踪浏览器隐私沙盒升级后，结合 Stape 与开源分析工具提升转化归因准确率的实践
- [ ] 多模态自动化 SEO 周报与闭环执行工作流：探索 n8n + MCP 自动发现内容衰退、自动起草优化 PR 并在看板回写实验 ROI 的端到端范式

### 12. SEO 联盟营销 (Affiliate)、高佣金 SaaS 变现与合集

- [ ] GEO 与 AI 搜索推荐流量（ChatGPT Search、Perplexity、Google AI Overviews）的联盟归因与点击转化基准研究
- [ ] Cookie 退场背景下的服务端归因（S2S Postback）与第一方域短链追踪标准化方案
- [ ] AI Agent 原生分销协议与 MCP 联盟注册表（如 OpenAffiliate 及代理自动比价佣金结算）演进
- [ ] Google 反垃圾政策（Site Reputation Abuse 与 Thin Affiliation）对内容站评测排名与商业外链审计的持续影响
- [ ] 高佣金 SaaS 混合激励模式（首单 CPA + 长期 MRR 循环分成 + 升级扩容分成）对 SEO 内容站 LTV 的放大效应
- [ ] “免费微工具 / 程序化着陆页 + 高佣金 SaaS 联盟”双引擎架构替代传统纯文字评测站的转化率演进
