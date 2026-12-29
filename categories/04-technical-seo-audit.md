# 04. 技术 SEO 自动化审计、爬虫诊断与索引提速

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-seo-geo-growth/#cat=technical-seo-audit) · [📥 待补充留空区](../BACKLOG.md)

> 聚焦技术 SEO 全生命周期工程化体系，涵盖开源与商业级全站爬虫（advertools、Screaming Frog、Sitebulb、Unlighthouse、Greenflare、SiteOne、SEOnaut、RustySEO）、服务器日志抓取预算诊断、Sitemap/Canonical/Hreflang/Robots 自动化校验、IndexNow 与 Google/Bing 索引提速流水线，以及 2025–2026 最新 MCP Server 与 AI Agent 自动化审计工具。

**本专题统计**：收录 **22** 条精选资源 ｜ GitHub 累计 **38,220** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、核心工具选型对比

技术 SEO 工具栈在 2025–2026 年已全面走向「工程化左移 + AI/MCP 协同」的双轨架构：
- **商业标杆深度审计**：**Screaming Frog SEO Spider** 仍是高颗粒度自定义提取（XPath/CSS/Regex）与 CLI 自动化的行业“瑞士军刀”，并率先接入原生 MCP 与 OpenAI/Gemini/Ollama 语义嵌入聚类；**Sitebulb** 则以优先级“Hints”、Response vs. Rendered HTML 差异比对、站点拓扑可视化与 Desktop/Cloud 混合协作见长，更利于代理商和跨部门交付。
- **开源可编程与自托管爬虫**：数据工程团队首选基于 Scrapy 的 **advertools**，直接把爬取、Sitemap 与服务器日志拉入 Pandas 管道；需要图形化或内部平台可按栈选用 **Greenflare**（低内存跨平台桌面）、**SiteOne Crawler**（兼顾安全与 CDP 渲染）、**SEOnaut**（Go + MySQL 自托管仪表盘）或 **RustySEO**（Rust 高并发爬取+日志+GEO）。
- **性能与规范化 CI 门禁**：**Unlighthouse** 与 **Lighthouse CI** 负责全站级与 PR 级 Core Web Vitals/SEO 断言；**lychee** 极速扫除死链，**google/robotstxt** 复现 Googlebot 真实解析逻辑，**CrawlCove Hreflang Checker** 专攻多语言双向回链。

### 二、实战工程闭环打法

高成熟度站点应摒弃一次性“大扫除”，建立五段式持续流水线：**发版前**通过 `google/robotstxt`、`lychee` 与 `Lighthouse CI` 阻断误屏蔽、404 与元标签回归；**周期巡检**以 Screaming Frog/Sitebulb/SEOnaut 核验 Sitemap、Canonical 链、Hreflang 闭环及 JS 渲染差异；**日志印证**使用 Log File Analyser 或 advertools 做反向 DNS 验真，揪出消耗抓取预算的无限参数页与未抓取孤儿页；**发布即推送**借助 GitHub Actions 自动触发 IndexNow；**日常排障**将 `mcp-gsc` 与 `lighthouse-mcp-server` 接入 AI 助手，按需追查收录波动与 AI Overviews 表现。

### 三、合规边界与商业变现要点

索引提速必须严守搜索引擎红线：**IndexNow** 面向任意合法增删改 URL，提交一次即可在 Bing、Yandex、Naver 等引擎间共享；而 **Google Indexing API** 官方明确限定仅适用于 `JobPosting` 与 `BroadcastEvent` 短生命周期结构化页面，普通内容站或电商站滥用接口极易触发配额吊销甚至信任降权，Google 侧提速应回归动态增量 XML Sitemap、精准 `lastmod`、高权重内链与零抓取浪费。在变现层面，大型电商、出海独立站与 Programmatic SEO 矩阵可将这套自动化审计与日志治理能力直接转化为索引率与自然流量 ROI 增量，代理商与开发者亦可将其封装为 CI 防回退托管服务或按月订阅的 AI 技术 SEO 监控工作流。

## ⚡ 实操落地路线

1. 阶段一（上线前 CI 门禁）：在 GitHub Actions 中集成 google/robotstxt、lychee 与 Lighthouse CI，阻断 robots.txt 误屏蔽、内部 404 死链、缺失 Meta/Canonical 以及 Core Web Vitals 评分退化。
2. 阶段二（全站抓取与渲染对比）：定期运行 Screaming Frog SEO Spider、Sitebulb、Unlighthouse 或自托管 SEOnaut，开启无头浏览器渲染模式，比对原始 HTML 与渲染后 DOM 中的标题、内链与结构化数据差异。
3. 阶段三（Sitemap / Canonical / Hreflang 交叉校验）：利用 advertools、SEO Audit Skill 与 CrawlCove Hreflang Checker 核对 XML Sitemap 是否仅包含 200 状态码自引用规范页，并修复重定向链、孤儿页及多语言双向回链缺失。
4. 阶段四（服务器日志与抓取预算治理）：将生产环境 Nginx/CDN 访问日志导入 Screaming Frog Log File Analyser、advertools 或 RustySEO，执行反向 DNS 校验区分真假搜索与 AI 爬虫，收敛无效参数 URL 与 5xx 异常以释放抓取预算。
5. 阶段五（分级合规索引提速）：在部署流水线挂载 IndexNow Sitemap Submit Action，实现新增/更新页面秒级推送至 Bing/Yandex/Naver；仅对合规的 JobPosting/BroadcastEvent 页面启用 Google Indexing API，常规页面通过增量 Sitemap 与精准 lastmod 引导 Googlebot。
6. 阶段六（MCP 驱动的持续排障）：在 AI 工作台配置 mcp-gsc 与 lighthouse-mcp-server（及 Screaming Frog/Sitebulb 原生 MCP），持续监测 GSC 索引覆盖异常、Core Web Vitals 波动与 AI Overviews 可见度，自动生成开发修复工单。

## 🗺️ 领域生态图谱

```mermaid
flowchart TD
    A["CI/CD 发布前门禁 (Lighthouse CI / lychee / google/robotstxt)"] --> B["全站爬虫与渲染审计 (Screaming Frog / Sitebulb / Unlighthouse)"]
    B --> C["规范化与国际化校验 (SEOnaut / Hreflang Checker / SEO Audit Skill)"]
    C --> D["服务器日志与抓取预算诊断 (Log File Analyser / advertools / RustySEO)"]
    D --> E["合规索引提速推送 (IndexNow Action / Bing & Google Indexing API)"]
    E --> F["AI Agent 与 MCP 持续巡检 (mcp-gsc / lighthouse-mcp-server)"]
    F -.->|"发现收录异常或 4xx/5xx 波动"| B
```

## 📚 精选索引表（共 22 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Lighthouse CI**](https://github.com/GoogleChrome/lighthouse-ci) | Sitemap/Canonical/Hreflang/Robots 与 CI 门禁 | `GitHub Repo` | 必看核心 | ⭐ 7.21k<br><sub>2026-12-22</sub> | 将技术 SEO 基础规范与页面体验指标左移至研发流水线的官方守护工具，防止发布阶段引入 Viewport、Meta 缺失或性能回退。<br><sub>💡 Google Chrome 官方 CI/CD 自动化审计套件，支持在每个 Pull Request 中批量执行 Lighthouse SEO、Core Web Vitals 与无障碍断言，…</sub> | `npm install -g @lhci/cli；配置 lighthouserc.json 的 assertions 规则后运行 lhci…` |
| 2 | [**Unlighthouse**](https://github.com/harlan-zw/unlighthouse) | 开源技术 SEO 爬虫与站点审计 | `GitHub Repo` | 必看核心 | ⭐ 5.02k<br><sub>2026-12-27</sub> | 突破单页检测局限的全站级 Google Lighthouse 自动化扫描工具，一站式聚合整站 Core Web Vitals、无障碍与技术 SEO 评分。<br><sub>💡 通过 Sitemap、路由或自动爬取发现全站 URL，并基于 Puppeteer 并发执行 Google Lighthouse 审计；配备实时 Vite 面板，2025–2026 版本已支…</sub> | `npx unlighthouse --site https://example.com；CI 场景可使用 unlighthouse-ci…` |
| 3 | [**Google Robots.txt Parser**](https://github.com/google/robotstxt) | Sitemap/Canonical/Hreflang/Robots 与 CI 门禁 | `GitHub Repo` | 必看核心 | ⭐ 3.48k<br><sub>2026-04-01</sub> | Google 官方开源的爬虫排除协议参考实现，彻底消除因正则/通配符理解偏差导致整站误屏蔽（Disallow: /）的灾难性线上事故。<br><sub>💡 Google 官方开源的 C++ `robots.txt` 解析与匹配库，基于 Googlebot 生产环境真实逻辑改造，可在上线前精准复现 Googlebot 对任意路径的 Allow/…</sub> | `通过 Bazel 或 CMake 编译静态库与测试二进制，传入 robots.txt、User-Agent 与目标 URL 列表集成至 C…` |
| 4 | [**advertools**](https://github.com/eliasdabbas/advertools) | 开源技术 SEO 爬虫与站点审计 | `GitHub Repo` | 必看核心 | ⭐ 1.52k<br><sub>2026-06-30</sub> | 面向 Python 工程师与数据驱动型 SEO 从业者的开源在线营销与技术 SEO 自动化库，适合构建可编程爬取、日志解析与多源数据融合管道。<br><sub>💡 基于 Scrapy 引擎实现高定制化全站抓取，原生支持 robots.txt 与 XML Sitemap 批量解析、服务器日志分析及 Pandas DataFrame 管道无缝衔接。</sub> | `pip install advertools；在 Python/Jupyter 中调用 adv.crawl('https://exampl…` |
| 5 | [**Google Indexing API**](https://developers.google.com/search/apis/indexing-api/v3/prereqs) | 索引提速协议、API 与自动化推送 | `Guide` | 必看核心 | —<br><sub>Official API v3 / 严…</sub> | Google 官方面向高频短生命周期页面的实时索引通知接口，是招聘与直播活动类站点实现分钟级抓取更新的核心合规通道。<br><sub>💡 Google 官方 REST API v3，支持 `URL_UPDATED`/`URL_DELETED` 实时通知与 `getMetadata` 状态查询；基于 GCP Service A…</sub> | `在 GCP 启用 Indexing API 并创建 Service Account，将其邮箱设为 GSC 站点 Owner 后调用 htt…` |
| 6 | [**IndexNow Protocol**](https://www.indexnow.org/documentation) | 索引提速协议、API 与自动化推送 | `Guide` | 必看核心 | —<br><sub>行业开放标准 / Active</sub> | 由微软 Bing 与 Yandex 联合发起的开放式实时 URL 推送标准，有效消除传统轮询抓取延迟并降低站点源服务器爬虫负载。<br><sub>💡 跨搜索引擎开放实时通知协议（支持 Bing、Yandex、Naver、Seznam 等），仅需在根目录托管 `<key>.txt` 即可通过单次 POST 批量推送高达 10,000 条新…</sub> | `生成 8–128 位密钥并部署至 https://yoursite.com/<key>.txt，随后向 https://api.index…` |
| 7 | [**Screaming Frog SEO Spider**](https://www.screamingfrog.co.uk/seo-spider/) | 商业级标杆爬虫与日志诊断 | `Tool` | 必看核心 | —<br><sub>Active / 2025-2026…</sub> | 技术 SEO 领域的“瑞士军刀”，提供最高粒度的爬取配置、原始数据导出与自动化提取能力，满足专业审计与大型站点深度排障。<br><sub>💡 行业公认的技术 SEO 标杆桌面爬虫，支持 Chromium JS 渲染、XPath/CSS/Regex 自定义提取与 GSC/GA4/PSI 联动；2025–2026 新增原生 MCP…</sub> | `免费版支持单次最多 500 URL 爬取；付费年订阅解锁无限爬取、命令行无头调度（CLI）及原生 MCP 对接 AI 助手。` |
| 8 | [**Sitebulb**](https://sitebulb.com/) | 商业级标杆爬虫与日志诊断 | `Platform` | 必看核心 | —<br><sub>Active / 2025-2026…</sub> | 以引导式优先级诊断与架构可视化为核心的专业技术 SEO 审计平台，显著降低代理商与企业团队的分析解读与汇报成本。<br><sub>💡 自动将原始抓取数据转化为带优先级的“Hints”可执行建议，提供业界领先的站点拓扑与内链可视化图谱、Response vs. Rendered HTML 差异比对，并已上线桌面+Siteb…</sub> | `提供 14 天免费试用，支持本地桌面版（Lite/Pro）与云端团队协作版（Sitebulb Cloud），可直接生成客户交付级报告。` |
| 9 | [**google-indexing-script**](https://github.com/goenning/google-indexing-script) | 索引提速协议、API 与自动化推送 | `GitHub Repo` | 强烈推荐 | ⭐ 7.72k<br><sub>2024-10-10</sub> | 开发者社区广泛采用的 Google Indexing API 批量自动化脚本，大幅简化服务账号鉴权、Sitemap 扫描与索引状态核对流程。<br><sub>💡 高人气开源 Node.js CLI 工具，可自动读取站点 Sitemap、比对 GSC 索引覆盖状态并批量发起 Google Indexing API 推送，配套还有 GitHub Act…</sub> | `npm i -g google-indexing-script；配置 service_account.json 后执行 gis yourd…` |
| 10 | [**lychee**](https://github.com/lycheeverse/lychee) | Sitemap/Canonical/Hreflang/Robots 与 CI 门禁 | `GitHub Repo` | 强烈推荐 | ⭐ 4.25k<br><sub>2026-12-28</sub> | 面向高并发场景的死链与锚点健康度检测神器，低开销清理内外链 404 错误以保护站点抓取预算与内链权重传递。<br><sub>💡 Rust 编写的极速异步流式链接检查器，同时提供 CLI、库与 `lycheeverse/lychee-action`，可高并发扫描线上页面、构建 HTML 产物与 Markdown 文档…</sub> | `brew install lychee 或 cargo install lychee；执行 lychee https://example.…` |
| 11 | [**Awesome SEO**](https://github.com/i365dev/awesome-seo) | AI Agent 与 MCP 技术 SEO 自动化 | `Awesome List` | 强烈推荐 | ⭐ 2.92k<br><sub>2026-12-12</sub> | 覆盖传统技术 SEO 与 2025–2026 AI Search/GEO 前沿生态的高星精选清单，便于研发与增长团队一站式跟踪行业工具演进。<br><sub>💡 获得 2,900+ Stars 的高活跃开源导航库，系统整理了技术 SEO 工具、GEO（生成式引擎优化）、AI Search 代理可发现性、站点分析与流量变现生态资源。</sub> | `直接浏览 GitHub 仓库目录按类别检索技术 SEO、GEO、监控分析与开源工具链更新，适合作为团队持续选型基线。` |
| 12 | [**SiteOne Crawler**](https://github.com/janreges/siteone-crawler) | 开源技术 SEO 爬虫与站点审计 | `GitHub Repo` | 强烈推荐 | ⭐ 1.07k<br><sub>2026-09-27</sub> | 跨平台全能型开源网站爬虫与质量分析器，兼顾技术 SEO、安全合规、可访问性与性能诊断，适合运维与开发团队深度巡检。<br><sub>💡 同时提供 CLI 与桌面 GUI，集技术 SEO、死链/重定向映射、SSL/TLS、安全响应头与 DNS 审计于一体，支持基于 CDP 的 SPA/JS 渲染与离线 HTML 报告导出。</sub> | `下载预编译二进制或使用 Docker 运行 crawler --url=https://example.com/ --output-htm…` |
| 13 | [**SEOnaut**](https://github.com/StJudeWasHere/seonaut) | 开源技术 SEO 爬虫与站点审计 | `GitHub Repo` | 强烈推荐 | ⭐ 901<br><sub>2026-10-08</sub> | 可私有化部署的开源自托管技术 SEO 审计平台，适合中大型团队在内部服务器持续追踪全站索引隐患与多语言配置错误。<br><sub>💡 采用 Go 后端与 MySQL 存储并提供可视化 Web 面板，专注检测 Canonical 缺失/冲突、国际化 Hreflang 异常、Robots 屏蔽与重定向链/环，并按严重度分级输…</sub> | `通过仓库自带 Docker Compose 一键启动 Go 服务与 MySQL 数据库，在浏览器配置项目并调度全站审计。` |
| 14 | [**Greenflare**](https://github.com/beb7/gflare-tk) | 开源技术 SEO 爬虫与站点审计 | `GitHub Repo` | 强烈推荐 | ⭐ 199<br><sub>2026-11-19</sub> | 轻量级开源跨平台图形化桌面 SEO 爬虫，为预算受限团队提供接近传统商业桌面软件的零代码站点诊断体验。<br><sub>💡 跨平台（Windows/macOS/Linux）免费开源桌面 GUI 爬虫，针对低内存与轻量硬件优化，无需写代码即可完成大站点状态码、标题、Meta Robots、Canonical 与内…</sub> | `从 GitHub Releases 下载对应系统桌面安装包，或通过 Python 环境克隆仓库运行 Tkinter 图形界面输入目标域名开…` |
| 15 | [**IndexNow Sitemap Submit Action**](https://github.com/jakob-bagterp/index-now-submit-sitemap-urls-action) | 索引提速协议、API 与自动化推送 | `Workflow` | 强烈推荐 | ⭐ 6<br><sub>2026-12-06</sub> | 面向静态站点与现代 CI/CD 流水线的 IndexNow 自动化推送工作流，零手工介入保障新发布页面秒级触达 Bing 等搜索引擎。<br><sub>💡 开箱即用的 GitHub Action，支持在代码发布或定时计划触发时自动解析 XML Sitemap，并将变更 URL 一键推送到 IndexNow 端点，实现部署即通知。</sub> | `在 .github/workflows/ 中引入 uses: jakob-bagterp/index-now-submit-sitemap…` |
| 16 | [**Bing Webmaster URL Submission API**](https://learn.microsoft.com/en-us/bing/webmaster/) | 索引提速协议、API 与自动化推送 | `Guide` | 强烈推荐 | —<br><sub>Official Docs / Act…</sub> | 微软 Bing 官方站长 API 文档与 URL 提交通道，适用于深度融入 Bing 生态的自动化收录加速与站长数据监控系统。<br><sub>💡 支持通过 API Key 以编程方式向 Bingbot 实时提交新增、修改或删除 URL（典型配额可达每日 10,000 条/域），同时覆盖抓取诊断、流量与外链数据拉取能力。</sub> | `在 Bing Webmaster Tools 生成专属 API Key，按 Microsoft Learn 文档构造 REST/JSON…` |
| 17 | [**Screaming Frog SEO Log File Analyser**](https://www.screamingfrog.co.uk/log-file-analyser/) | 商业级标杆爬虫与日志诊断 | `Tool` | 强烈推荐 | —<br><sub>Active / 跨平台桌面</sub> | 补齐主动爬取盲区的服务器日志诊断工具，用于核验搜索引擎与 AI 爬虫在真实生产环境的抓取频率、响应耗时与预算消耗。<br><sub>💡 专业解析 Nginx/Apache 等服务器访问日志，通过反向 DNS 校验真假 Googlebot/Bingbot 与 AI 爬虫，精准定位抓取预算浪费、爬虫侧 4xx/5xx、服务器重…</sub> | `跨平台桌面安装后直接拖入压缩或原始服务器日志，并导入全站 URL 列表进行抓取覆盖率交叉比对。` |
| 18 | [**MCP Google Search Console (mcp-gsc)**](https://github.com/AminForou/mcp-gsc) | AI Agent 与 MCP 技术 SEO 自动化 | `MCP Server` | 前沿追踪 | ⭐ 2.52k<br><sub>2026-12-09</sub> | 打通 Google Search Console 实时索引与搜索表现数据的 MCP 桥梁，让技术 SEO 排障从手工导出表格升级为对话式智能归因。<br><sub>💡 高人气开源 Google Search Console MCP Server，允许 AI 助手通过自然语言执行 URL 索引状态检查、流量暴跌归因与多维过滤，并新增对 Google AI…</sub> | `配置 Google Cloud OAuth/服务账号凭据后，在 Claude Desktop 或 Cursor 的 mcpServers…` |
| 19 | [**SEO Audit Skill**](https://github.com/seo-skills/seo-audit-skill) | AI Agent 与 MCP 技术 SEO 自动化 | `Agent Skill` | 前沿追踪 | ⭐ 1.31k<br><sub>2026-12-25</sub> | 将跨页 Sitemap、Robots 与 Canonical 链审计规则封装为可复用 Agent Skill 的新一代工具，连接 AI 编程助手与研发修复流程。<br><sub>💡 面向 AI 编码代理与 CI/CD 的跨页技术 SEO 审计技能与命令行套件，支持将 Sitemap URL 与实时 HTTP 状态码、Robots 指令及 Canonical 链进行交叉…</sub> | `按仓库说明安装为 Claude Code / Agent Skill 或直接运行内置 CLI 审计规则集，支持读取站点抓取结果生成结构化修…` |
| 20 | [**Lighthouse MCP Server**](https://github.com/danielsogl/lighthouse-mcp-server) | AI Agent 与 MCP 技术 SEO 自动化 | `MCP Server` | 前沿追踪 | ⭐ 79<br><sub>2026-12-22</sub> | 让 AI 编程与审计代理具备端到端网页性能与技术 SEO 实测能力的 MCP 工具，兼顾传统搜索体验与新兴 AI 代理可读性检测。<br><sub>💡 将 Google Lighthouse 完整能力封装为标准 MCP Server，支持 AI Agent 按移动端/桌面端仿真核验 Core Web Vitals（LCP/INP/CLS）…</sub> | `在 MCP 客户端配置中通过 npx @danielsogl/lighthouse-mcp@latest 零部署接入，随时指令 Agent…` |
| 21 | [**RustySEO**](https://github.com/mascanho/rusty-seo) | 开源技术 SEO 爬虫与站点审计 | `GitHub Repo` | 前沿追踪 | ⭐ 10<br><sub>2024-06-22</sub> | 新一代 Rust 驱动的一体化开源桌面技术 SEO 与 GEO 审计套件，兼顾高吞吐本地爬取、日志分析与 AI 工作流扩展。<br><sub>💡 Rust 构建的高并发开源桌面 SEO/GEO 工具箱，集成浅层/深层站点爬取、服务器日志爬虫预算分析、点击深度与内链权重诊断、GSC/GA4/Bing 接口及 MCP 集成。</sub> | `从 GitHub Releases 安装桌面客户端或使用 Cargo 构建，绑定 GSC/GA4/Bing 凭据后执行站点抓取与日志分析。` |
| 22 | [**CrawlCove Hreflang Checker**](https://github.com/CrawlCove/hreflang-checker) | Sitemap/Canonical/Hreflang/Robots 与 CI 门禁 | `GitHub Repo` | 进阶扩展 | ⭐ 0<br><sub>2026-12-28</sub> | 聚焦跨境与多语言架构痛点的专项 Hreflang 验证工具，防止因回链缺失或区域码错误导致海外市场排名串页。<br><sub>💡 专为国际化多区域站点打造的 Hreflang 自动化校验 CLI，兼容 HTML `<link rel="alternate" hreflang>`、HTTP Link 响应头与 XML…</sub> | `从 GitHub 克隆或安装 CLI，针对单页 URL 或多语言 XML Sitemap 运行命令行批量校验并定位单向断链。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] AI 爬虫与搜索爬虫双轨日志治理：针对 GPTBot、ClaudeBot、PerplexityBot 与 Googlebot 的混合访问日志分离分析、速率限流与抓取预算动态分配方案。
- [ ] 原生 MCP 与自主修复型 SEO Agent：打通 Screaming Frog/Sitebulb/GSC MCP 与 GitHub PR 自动化流水线，实现死链、Canonical 冲突与 Hreflang 失配的自动提单修复。
- [ ] Agent 可读性与 WebMCP / llms.txt 规范审计：扩展 Lighthouse 与技术爬虫规则集，量化结构化数据、Markdown 替代源及 AI Overviews/AI Mode 的抓取引用友好度。
- [ ] 边缘计算与混合渲染（SSR/ISR/Streaming）SEO 差分监测：在 CI/CD 与生产环境持续比对原始 HTML 与无头浏览器渲染 DOM，预防 Hydration 失败导致的软 404 与元数据丢失。
- [ ] 超大规模 Programmatic SEO 站点的增量 Sitemap 队列与索引衰减监控：结合 GSC URL Inspection API 抽样与点击深度图谱，自动识别低效长尾页并执行合并或 noindex 清理。
- [ ] 多引擎实时推送协议演进：持续追踪 IndexNow 在新兴搜索与 AI 检索生态中的采纳度，以及 Google 对短生命周期结构化数据与实时收录机制的政策变化。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
