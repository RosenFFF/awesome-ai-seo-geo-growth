# 05. Schema.org 结构化数据、JSON-LD 与富媒体结果

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-seo-geo-growth/#cat=schema-structured-data) · [📥 待补充留空区](../BACKLOG.md)

> 聚焦 Schema.org 词表、JSON-LD 工程库、动态 OpenGraph 图像生成与自动化验证体系，系统梳理同时撬动搜索引擎富媒体点击率（CTR）与大模型生成式引擎理解度（GEO / Agentic RAG）的核心开源工具、模板与前沿研究。

**本专题统计**：收录 **22** 条精选资源 ｜ GitHub 累计 **81,136** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

### 核心定位与范式演进
Schema.org 与 JSON-LD 已从早期的“富媒体星级卡片”工具，演进为传统搜索 CTR 提升与 2025–2026 生成式引擎优化（GEO）的双重基础设施。最新研究（arXiv:2603.10700）证实，具备 `@id` 实体关联的 JSON-LD 可充当 Agentic RAG 的语义记忆层，显著降低 DOM 解析噪声并提升 AI Overviews 与大模型引用的准确率。

### 主流技术栈选型对比
- **JSON-LD 工程化**：React/Next.js 首选 `google/schema-dts` 搭配服务端组件或 `garmeeh/next-seo` 实现零运行时开销的编译期校验；Vue/Nuxt 及多框架团队推荐 `unjs/unhead` 与 `harlan-zw/nuxt-schema-org`，可自动拼接多节点 `@graph` 图谱；PHP/Laravel 生态优选 `spatie/schema-org`。
- **动态 OG 图渲染**：边缘计算常规方案为 `vercel/satori` + `resvg-js`（无头浏览器替代品）；对构建速度与 CSS Grid 布局有高要求的站点，2025–2026 年推荐采用 Rust 直出光栅化引擎 `kane50613/takumi`（较 Satori 提速 2–10 倍），Nuxt 生态可直接通过 `nuxt-modules/og-image` 一键切换。
- **验证与自动化巡检**：人工发版用 Google Rich Results Test（核查展示资格）叠加 Schema Markup Validator（核查全量语法）；工程侧用 `structured-data-testing-tool` 卡口 CI，配合 Python `extruct` 批量审计竞品与全站健康度。

### 实战打法与合规变现要点
1. **图谱化建模**：避免堆砌孤立片段，通过 `@graph` 与 `@id` 串联 `Organization`、`Person`、`WebSite`、`Product`/`SoftwareApplication`，并以 `sameAs` 绑定权威知识库强化 E-E-A-T。
2. **严守红线与高转化变现**：Google 已对普通站点大幅限缩 `FAQPage` 富媒体展现（保留结构仍利于 AI 抽取）；商业站应重点深耕 `Product`/`ProductGroup` 价格库存变体与 `SoftwareApplication` 评分，确保标记与页面可见内容 100% 一致，杜绝虚假评价触发手动惩罚；同时用动态 OG 图实时渲染折扣、星级与核心卖点，放大自然搜索与社媒分发的点击转化。

## ⚡ 实操落地路线

1. 盘点业务核心实体与高转化页面（首页、电商/SaaS 详情页、内容文档），对照 Google Search Gallery 梳理 Organization、WebSite、Product/ProductGroup、SoftwareApplication 与 Article 的必填及推荐属性。
2. 构建全站统一的 @graph 实体关系图谱，为品牌、作者与核心商品分配稳定 @id 锚点，并通过 sameAs 关联 Wikidata、GitHub 或官方社媒以强化 E-E-A-T 实体消歧。
3. 在工程侧落地类型安全的 JSON-LD 渲染层（React/Next.js 采用 schema-dts 或 next-seo，Vue/Nuxt 采用 @unhead/schema-org），并在服务端输出时对 < 字符做安全转义以防范 XSS。
4. 搭建动态 OG 卡片生成管线（Satori + resvg-js 或 Rust 引擎 Takumi），将实时标题、折扣价格、星级评分与品牌视觉合成为 1200x630 分享图并配置 Edge 缓存。
5. 建立上线前与 CI/CD 双轨验证体系：通过 Google Rich Results Test 检查富媒体准入资格，用 Schema Markup Validator 检查全量词表语法，并接入 structured-data-testing-tool 或 extruct 阻断回归。
6. 上线后持续追踪 Google Search Console 增强型结果报告与 AI 引擎引用表现，结合 claude-seo（seo-schema）等 Agent 技能定期巡检字段漂移并适配最新 Schema.org 政策更新。

## 🗺️ 领域生态图谱

```mermaid
flowchart TD
    A["Schema.org 词表与实体建模"] --> B["JSON-LD 类型安全生成 (schema-dts / unhead / next-seo)"]
    A --> C["动态 OG 卡片渲染 (Satori / Takumi / nuxt-og-image)"]
    B --> D["XSS 安全序列化注入 application/ld+json"]
    C --> E["Edge 缓存生成 og:image 社交预览图"]
    D --> F["双轨自动化校验 (Rich Results Test + SMV + CI)"]
    E --> F
    F --> G["搜索引擎富媒体展示 (提升 SERP CTR)"]
    F --> H["AI 爬虫与 Agentic RAG 解析 (提升 GEO 引用率)"]
```

## 📚 精选索引表（共 22 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Satori**](https://github.com/vercel/satori) | OpenGraph 与动态 OG 图生成 | `GitHub Repo` | 必看核心 | ⭐ 14.3k<br><sub>2026-12-18</sub> | Vercel 开源的轻量级 HTML/CSS 转 SVG 引擎，开创了 Serverless/Edge 场景下无需 Puppeteer 即可动态生成高 CTR 社交分享卡片的现代范式。<br><sub>💡 基于 Yoga 布局引擎将 HTML/CSS（JSX）直接转为 SVG，彻底摒弃重型无头浏览器，支撑 @vercel/og 在边缘节点毫秒级出图。</sub> | `npm install satori（或在 Next.js 中使用 ImageResponse / @vercel/og）；传入 JSX…` |
| 2 | [**next-seo**](https://github.com/garmeeh/next-seo) | JSON-LD 类型安全与开发库 | `GitHub Repo` | 必看核心 | ⭐ 8.55k<br><sub>2026-07-29</sub> | Next.js 生态最广为人知的 SEO 与 JSON-LD 插件库，大幅简化 Meta 标签与主流富媒体结构化数据在服务端渲染场景中的接入。<br><sub>💡 提供 ArticleJsonLd、ProductJsonLd、SoftwareAppJsonLd 与 JsonLdScript 等开箱组件及智能实体处理器，降低手写 @type 样板成本。</sub> | `npm install next-seo；在 Next.js 页面或布局中直接导入对应 JSON-LD 组件传入结构化业务字段。` |
| 3 | [**Schema.org Official Vocabulary**](https://github.com/schemaorg/schemaorg) | 核心规范与词表基础设施 | `GitHub Repo` | 必看核心 | ⭐ 6.35k<br><sub>2026-12-23</sub> | Schema.org 官方开放词表与规范主仓库，记录所有实体类型演进及机器可读定义，是搜索富媒体与语义网的底层基石。<br><sub>💡 全球结构化数据词表的唯一权威源码仓库，包含全部类型层级、属性定义、JSON-LD context 文件及社区提案讨论。</sub> | `直接查阅 data/releases 目录获取各版本 JSON-LD 词表定义，用于自建校验器、类型生成器或 LLM 提示词约束。` |
| 4 | [**Unhead (@unhead/schema-org)**](https://github.com/unjs/unhead) | JSON-LD 类型安全与开发库 | `GitHub Repo` | 必看核心 | ⭐ 1.32k<br><sub>2026-12-29</sub> | UnJS 生态核心文档头管理引擎及其 Schema.org 模块，内置智能实体关系推导，可将零散页面标记自动组织为互联的 JSON-LD 知识图谱。<br><sub>💡 框架无关（支持 Vue/Nuxt/React/Svelte/Solid），通过 @unhead/schema-org 的 defineWebSite/defineArticle/defin…</sub> | `npm install unhead @unhead/schema-org；使用 useSchemaOrg([defineWebSite(…` |
| 5 | [**schema-dts**](https://github.com/google/schema-dts) | JSON-LD 类型安全与开发库 | `GitHub Repo` | 必看核心 | ⭐ 1.28k<br><sub>2026-11-01</sub> | Google 官方开源的 Schema.org JSON-LD TypeScript 类型定义库，是现代 React、Next.js 与 Astro 项目编写零错误结构化数据的事实标准。<br><sub>💡 零运行时开销（纯 TypeScript 类型定义），覆盖完整 Schema.org 词表，原生支持 @graph 图谱与 @id 节点引用校验。</sub> | `npm install -D schema-dts；配合 WithContext<Product> 或 Graph 类型在编译期严格校验…` |
| 6 | [**Google Rich Results Test**](https://search.google.com/test/rich-results) | 验证器、抓取审计与模板工具 | `Tool` | 必看核心 | —<br><sub>Active</sub> | Google 官方富媒体结果测试工具，用于权威判定页面结构化数据是否满足 Google 搜索增强型结果的展示门槛。<br><sub>💡 真实模拟移动端/桌面端 Googlebot 渲染，精准报告富媒体结果展示资格、必填字段缺失与非致命警告，支持代码片段离线直测。</sub> | `访问官网输入线上 URL 或直接粘贴 HTML/JSON-LD 代码片段，上线前后重点验证 Product、SoftwareApplica…` |
| 7 | [**Google Search Central Structured Data Gallery**](https://developers.google.com/search/docs/appearance/structured-data/search-gallery) | 核心规范与词表基础设施 | `Guide` | 必看核心 | —<br><sub>Active (2026 Update…</sub> | Google 搜索中心官方富媒体结果画廊与实现指南，明确规定不同内容类型触发富媒体展示的字段规范与合规红线。<br><sub>💡 逐项列出 Product/ProductGroup、SoftwareApplication、Article、FAQPage 等富媒体必填/推荐属性、政策变动与官方 JSON-LD 代码模板。</sub> | `上线新页面类型前直接查阅对应条目，核对必填属性、可见性合规要求与最新废弃/限缩公告。` |
| 8 | [**Schema Markup Validator (SMV)**](https://validator.schema.org/) | 验证器、抓取审计与模板工具 | `Tool` | 必看核心 | —<br><sub>Active</sub> | Schema.org 官方通用结构化数据验证器，是检验全站知识图谱语法完整性与提升非 Google 搜索及 AI 爬虫解析度的必备工具。<br><sub>💡 不局限于 Google 富媒体子集，支持检验完整 Schema.org 词表下的 JSON-LD、Microdata 与 RDFa 语法及实体嵌套关系。</sub> | `访问官网输入页面 URL 或 JSON-LD 源码，与 Google Rich Results Test 配合完成“全量语义 + 搜索准入…` |
| 9 | [**spatie/schema-org**](https://github.com/spatie/schema-org) | JSON-LD 类型安全与开发库 | `GitHub Repo` | 强烈推荐 | ⭐ 1.51k<br><sub>2026-12-18</sub> | PHP 与 Laravel 生态标杆级 Schema.org 流式构建库，覆盖绝大多数 Schema 类型并极大降低后端拼接 JSON-LD 的出错率。<br><sub>💡 优雅的面向对象 Fluent Builder 链式 API，自动同步 Schema.org 最新词表，原生输出干净的 JSON-LD script 脚本。</sub> | `composer require spatie/schema-org；通过 Schema::product()->name(...)->t…` |
| 10 | [**extruct**](https://github.com/scrapinghub/extruct) | 验证器、抓取审计与模板工具 | `GitHub Repo` | 强烈推荐 | ⭐ 996<br><sub>2026-10-15</sub> | Python 生态一站式网页嵌入式结构化数据抽取库，是大规模全站 Schema 健康度巡检、竞品结构化数据逆向与 RAG 语料清洗利器。<br><sub>💡 一次解析即可同步提取页面内全部 JSON-LD、Microdata、RDFa、OpenGraph、Dublin Core 与 Microformats，天然契合 Scrapy 与数据管道。</sub> | `pip install extruct；调用 extruct.extract(html, base_url=url, syntaxes=[…` |
| 11 | [**openGraphScraper**](https://github.com/jshemas/openGraphScraper) | OpenGraph 与动态 OG 图生成 | `GitHub Repo` | 强烈推荐 | ⭐ 756<br><sub>2026-12-29</sub> | Node.js 端成熟稳定的 OpenGraph 与社交卡片抓取解析库，广泛用于链接富预览渲染、竞品 OG 分析与发版前自动化验证。<br><sub>💡 支持同步提取 OpenGraph、Twitter Card、Dublin Core 与嵌入的 JSON-LD 信息，自带重定向、编码与错误容错处理。</sub> | `npm install open-graph-scraper；调用 ogs({ url }) 获取结构化元数据，用于卡片预览与自动化巡检脚…` |
| 12 | [**Nuxt OG Image**](https://github.com/nuxt-modules/og-image) | OpenGraph 与动态 OG 图生成 | `GitHub Repo` | 强烈推荐 | ⭐ 553<br><sub>2026-12-29</sub> | Nuxt 生态官方级动态 OpenGraph 图像生成模块，无缝打通路由数据、CMS 元信息与高性能边缘图像缓存。<br><sub>💡 直接用 Vue + Tailwind 组件编写动态 OG 卡片，提供 Nuxt DevTools 实时调试界面，同时兼容 Satori 与 Takumi 双渲染后端及 Edge 预渲染。</sub> | `npx nuxi module add nuxt-og-image；在 components/OgImage/ 创建 .vue 或 .ta…` |
| 13 | [**react-schemaorg**](https://github.com/google/react-schemaorg) | JSON-LD 类型安全与开发库 | `GitHub Repo` | 强烈推荐 | ⭐ 528<br><sub>2026-11-28</sub> | Google 推出的 React 生态 JSON-LD 渲染封装库，结合 schema-dts 提供类型安全且防御 XSS 的结构化数据注入能力。<br><sub>💡 基于 schema-dts 封装 <JsonLd> 组件与 helmetJsonLdProp()，内置 XSS 安全转义防止脚本闭合注入。</sub> | `npm install react-schemaorg schema-dts；在 React 组件中通过 <JsonLd<Article>…` |
| 14 | [**nuxt-schema-org**](https://github.com/harlan-zw/nuxt-schema-org) | JSON-LD 类型安全与开发库 | `GitHub Repo` | 强烈推荐 | ⭐ 194<br><sub>2026-12-29</sub> | Nuxt SEO 套件核心模块，专为 Nuxt 全栈应用零配置生成符合搜索引擎与 AI 爬虫偏好的高质量 @graph 结构化数据。<br><sub>💡 内置 30+ 节点定义器，融合 Google 与 Yoast 图谱最佳实践，原生支持 SSR、Tree-Shaking 与多语言站点配置。</sub> | `npx nuxi module add nuxt-schema-org；在 nuxt.config.ts 中配置站点身份后于页面调用 us…` |
| 15 | [**TechnicalSEO Schema Markup Generator**](https://technicalseo.com/tools/schema-markup-generator/) | 验证器、抓取审计与模板工具 | `Template` | 强烈推荐 | —<br><sub>Active</sub> | 业内高频使用的可视化 JSON-LD 模板生成器，覆盖电商、SaaS 应用、问答与企业品牌等主流富媒体场景。<br><sub>💡 表单式一键生成 FAQPage、Product、SoftwareApplication、Article、Organization、LocalBusiness 等高频 JSON-LD 模板，…</sub> | `在线选择对应 Schema 类型填入业务字段即可复制合规 JSON-LD 骨架，作为手写或抽象前端组件的快速起点。` |
| 16 | [**claude-seo (seo-schema & seo-agentic)**](https://github.com/AgriciDaniel/claude-seo) | AI 搜索、GEO 与 Agent Skills | `Agent Skill` | 前沿追踪 | ⭐ 37.2k<br><sub>2026-12-28</sub> | 2025–2026 年面向 Claude Code 与 MCP 生态的综合 SEO Agent 技能套件，将结构化数据审计、模板生成与 Agentic 浏览优化工程化落地。<br><sub>💡 内置 seo-schema（自动审计并生成符合最新 Google 规范的 JSON-LD）与 seo-agentic（融合 WebMCP、实体图谱与 Agent 友好指标）等模块化技能。</sub> | `克隆仓库并按文档将技能目录接入 Claude Code / MCP 环境，通过指令直接对代码库或线上 URL 执行 Schema 诊断与生…` |
| 17 | [**Takumi (takumi-rs)**](https://github.com/kane50613/takumi) | OpenGraph 与动态 OG 图生成 | `GitHub Repo` | 前沿追踪 | ⭐ 3.32k<br><sub>2026-12-29</sub> | 2025–2026 年迅速崛起的新一代 Rust 高性能动态图像与 OG 卡片渲染引擎，以直接光栅化与更完整的 CSS 支持成为 Satori 的强劲替代者。<br><sub>💡 跳过中间 SVG 步骤直接光栅化输出 PNG/JPEG/WebP，性能较 Satori 提升 2–10 倍，原生支持 CSS Grid、渐变、可变字体与 WebAssembly，已被 nu…</sub> | `Node.js 环境安装 @takumi-rs/core，Edge/Cloudflare Workers 安装 @takumi-rs/wa…` |
| 18 | [**Structured Linked Data as a Memory Layer for Agent-Orchestrated Retrieval (arXiv:2603.10700)**](https://arxiv.org/abs/2603.10700) | AI 搜索、GEO 与 Agent Skills | `Paper/Benchmark` | 前沿追踪 | —<br><sub>2026-03 (arXiv Prep…</sub> | 2026 年最新 arXiv 研究论文，系统揭示 Schema.org JSON-LD 与可解引用实体页如何作为 Agentic RAG 的语义记忆层显著提升大模型检索与问答质量。<br><sub>💡 实证对比纯文本、基础 JSON-LD 与可解引用实体页面在标准及 Agentic RAG 中的检索效果，证明三元组与 @id 面包屑互联可大幅提升多跳推理与引用准确率。</sub> | `阅读论文实验架构，指导内容站点构建具唯一 @id 的实体落地页、层级面包屑与显式关系属性以优化 AI 检索可见度。` |
| 19 | [**resvg-js**](https://github.com/thx/resvg-js) | OpenGraph 与动态 OG 图生成 | `GitHub Repo` | 进阶扩展 | ⭐ 2.02k<br><sub>2026-06-30</sub> | 高性能 Rust 驱动的 SVG 转 PNG 渲染库，是 Astro、Remix、Svelte 与自定义 Node.js 服务搭配 Satori 搭建动态 OG 管线的核心组件。<br><sub>💡 基于 Rust resvg 与 napi-rs 构建的极速 SVG 光栅化工具包，内存占用低且跨平台支持 Node.js 与 WebAssembly。</sub> | `npm install @resvg/resvg-js；将 Satori 输出的 SVG 字符串传入 new Resvg(svg).ren…` |
| 20 | [**jsonld.js**](https://github.com/digitalbazaar/jsonld.js) | 核心规范与词表基础设施 | `GitHub Repo` | 进阶扩展 | ⭐ 1.82k<br><sub>2026-03-04</sub> | W3C JSON-LD 规范的权威 JavaScript 处理器，适用于需要深度图谱展开、框架重塑与多源语义数据对齐的高级工程场景。<br><sub>💡 完整实现 W3C JSON-LD 1.1 规范，提供 expand、compact、flatten、frame 与 RDF 规范化算法，适配 Node.js 与浏览器。</sub> | `npm install jsonld；调用 jsonld.compact(doc, context) 或 jsonld.frame() 转…` |
| 21 | [**satori-html**](https://github.com/natemoo-re/satori-html) | OpenGraph 与动态 OG 图生成 | `GitHub Repo` | 进阶扩展 | ⭐ 328<br><sub>2025-04-04</sub> | 轻量级 HTML-to-Satori 桥接库，使 Astro、SvelteKit 与原生服务端接口也能优雅复用 Satori 生态生成动态社交卡片。<br><sub>💡 将普通 HTML 模板字符串直接转换为 Satori 兼容的 VDOM 结构，解除对 React JSX 编译环境的硬依赖。</sub> | `npm install satori-html；使用 html`<div style="...">...</div>` 生成节点树并喂给…` |
| 22 | [**structured-data-testing-tool**](https://github.com/iaincollins/structured-data-testing-tool) | 验证器、抓取审计与模板工具 | `GitHub Repo` | 进阶扩展 | ⭐ 83<br><sub>2023-07-31</sub> | 面向 CI/CD 流水线的开源结构化数据自动化测试框架，防止前端迭代意外破坏生产环境的 JSON-LD 或 OpenGraph 标签。<br><sub>💡 提供命令行工具与 Jest/Mocha 断言 API，内置 Google、Twitter、Facebook 预设规则集，可直接接入 GitHub Actions 拦截发版回归。</sub> | `npm install -D structured-data-testing-tool；在 CI 中运行 sdtt --url <url>…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] WebMCP 与 llms.txt 结合 JSON-LD 实体声明的演进标准，探索面向浏览器 Agent 的可交互动作（PotentialAction / SearchAction）暴露方案
- [ ] Rust 原生动态 OG 图渲染引擎（如 Takumi）对 CSS Grid、可变字体与 WebP/AVIF 的持续演进及其在大型 SSG 站点的性能替代趋势
- [ ] Google Search Central 富媒体政策动态更新（如 ProductGroup 多变体商家列表、订阅定价、ProfilePage 与 DiscussionForumPosting 准入变化）
- [ ] Schema.org 官方词表针对 AI 内容溯源、内容凭证（C2PA）及数据集/事实核查（Dataset / ClaimReview）的新增类型与属性扩展
- [ ] 可解引用实体页面（Dereferenceable Entity Pages）与结构化三元组在 Agentic RAG 中的检索增益及幻觉抑制量化基准
- [ ] 开源 Schema / SEO MCP Server 与自动化回归修复 Agent，实现 CMS 数据变更到 JSON-LD 校验与修复的端到端闭环
- [ ] 多社交平台（X / LinkedIn / Bluesky / Threads / 微信）OpenGraph 卡片解析差异与跨端动态视觉回归测试工具链

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
