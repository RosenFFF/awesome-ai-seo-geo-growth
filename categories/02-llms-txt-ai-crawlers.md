# 02. llms.txt 标准、AI 爬虫治理与机器可读内容基建

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-seo-geo-growth/#cat=llms-txt-ai-crawlers) · [📥 待补充留空区](../BACKLOG.md)

> 系统梳理 llms.txt / llms-full.txt 规范生态、主流文档与全栈框架自动生成插件（VitePress/Docusaurus/Next.js/Astro/Nuxt/MkDocs）、robots.txt 对 GPTBot/ClaudeBot/PerplexityBot 的分权控制规范、IETF aipref / Content Signals / RSL 新一代治理与许可协议，以及目录网站、MCP 消费桥接与实证审计研究。

**本专题统计**：收录 **19** 条精选资源 ｜ GitHub 累计 **46,456** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

### 1. 演进格局与现实校准
2025–2026 年，网站面向 AI 的机器可读基建已分化为“内容供给层”与“访问治理层”两条主线。实证调研（Ahrefs、SE Ranking 及学术审计）表明，顶级域名中 `llms.txt` 的整体采用率约 9%–13%，高度集中于开发者工具、SaaS 与技术文档，而主流通用大模型预训练爬虫并不会默认优先抓取 `/llms.txt`。其真正的工程杠杆在于 **AI 编程 IDE、文档检索 Agent 与 MCP 桥接（如 `mcpdoc`）**——通过提供去噪 Markdown 索引，可显著降低上下文幻觉与 Token 消耗。

### 2. 机器可读基建选型对比
- **静态文档与现代框架（首选构建期插件）**：VitePress 用 `vitepress-plugin-llms`，Astro Starlight 用 `starlight-llms-txt`（支持标准/全量/精简三档），Docusaurus 用 `docusaurus-plugin-llms` 或 `@signalwire/docusaurus-plugin-llms-txt`，Next.js 文档首选原生内置 `llms.txt` 的 `Fumadocs`、通用站选 `@turbodocx/next-plugin-llms`，Nuxt 与 Python 分别选 `nuxt-llms` 与 `mkdocs-llmstxt`。
- **存量站点与重 JS 站（爬虫或边缘方案）**：无法改造源码时，可用 `firecrawl/llmstxt-generator` 离线抓取生成；已接入 Cloudflare 的站点可直接开启 **Markdown for Agents**，在边缘响应 `Accept: text/markdown` 协商请求，实时削减 80%–99% Token 体积。

### 3. AI 爬虫分层治理实战打法
切忌在 `robots.txt` 中简单全站封禁或全放行，建议采取**“训练与搜索解耦、软声明与硬防御结合”**架构：
1. **分权放行**：参考 OpenAI、Anthropic、Perplexity 官方文档，对训练爬虫（`GPTBot`、`ClaudeBot`）视版权策略阻断，对实时搜索与引用爬虫（`OAI-SearchBot`、`Claude-SearchBot`、`PerplexityBot`）保留放行以承接 AI 搜索引流，并以 `ai.robots.txt` 和 `Dark Visitors` 持续同步未知爬虫清单。
2. **应对失信爬虫**：ACM IMC 2025（`arXiv:2505.21733`）与 2026 蜜罐审计证实大量爬虫仅选择性遵守 `robots.txt`。高负载开源站与内容库需配合官方 IP 核验、WAF 限流或在反向代理层部署 `Anubis` 等轻量 PoW 防火墙。

### 4. 合规演进与变现要点
治理标准正从二元 `robots.txt` 迈向细粒度协议：**IETF `aipref`** 推动跨平台词表标准化，**Content Signals** 将 `search`/`ai-input`/`ai-train` 落地至生产，而 **RSL（Really Simple Licensing）** 与 Cloudflare **Pay-Per-Crawl（HTTP 402）** 构建了按次抓取计费闭环。变现呈现明显分化：稀缺垂直数据库、原创媒体与高密度技术社区具备议价与收费能力，而同质化营销内容更应优先开放检索与 `llms.txt` 索引，换取品牌引文曝光与开发者转化。

## ⚡ 实操落地路线

1. 步骤 1：梳理站点内容分层，区分需公开吸引开发者与 AI 引用的核心文档/产品页，以及需保护的独家数据或高算力消耗动态路由。
2. 步骤 2：按技术栈接入自动生成能力——文档与现代框架接入 vitepress-plugin-llms / starlight-llms-txt / docusaurus-plugin-llms / Fumadocs / mkdocs-llmstxt，存量站借助 Firecrawl 生成并在 CDN 边缘开启 Accept: text/markdown 协商。
3. 步骤 3：校验 /llms.txt、/llms-full.txt 与单页 .md 质量，使用 LangChain mcpdoc 本地挂载实测编程 Agent 读取效果，并提交收录至 llmstxthub.com 与 directory.llmstxt.cloud。
4. 步骤 4：基于 ai.robots.txt 与 OpenAI/Anthropic/Perplexity 官方文档编写分权 robots.txt 及 Content Signals 策略（例如拒绝 ai-train 但放行 search 与 ai-input），并在 WAF 中配置官方爬虫 IP 白名单。
5. 步骤 5：建立爬虫流量观测与硬防御闭环，通过日志分析与 Dark Visitors 识别无视协议的异常抓取器，对高成本路径部署速率限制或 Anubis PoW 反向代理，高价值独家内容进一步评估接入 RSL 许可与 HTTP 402 Pay-Per-Crawl。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    A["站点文档与业务数据源"] --> B["构建期生成 (/llms.txt 与 .md)"]
    A --> C["边缘内容协商 (Accept: text/markdown)"]
    B --> D["目录与 MCP 消费 (llmstxthub / mcpdoc)"]
    C --> E["AI 检索与引文引擎 (OAI-SearchBot / PerplexityBot)"]
    F["入站 AI 爬虫流量"] --> G{"robots.txt 与 Content Signals"}
    G -->|"允许 search / ai-input"| C
    G -->|"禁止 ai-train (GPTBot / ClaudeBot)"| H["WAF 与 Anubis PoW 硬防御"]
    G -->|"商业授权许可 (RSL)"| I["HTTP 402 Pay-Per-Crawl 计费"]
```

## 📚 精选索引表（共 19 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Fumadocs (Built-in llms.txt Integration)**](https://github.com/fuma-nama/fumadocs) | 框架插件与自动生成工具 | `GitHub Repo` | 必看核心 | ⭐ 13.9k<br><sub>2026-12-28</sub> | 面向 Next.js 与 React 生态的现代化文档框架，内置一流的 llms.txt / llms-full.txt 生成与路由能力。<br><sub>💡 现代 React/Next.js 文档框架标杆，原生内置 llms.txt 特性模块，通过 fumadocs-core/source 的 llms 辅助 API 与路由处理器自动提供 /l…</sub> | `在 Fumadocs 项目中运行 npx @fumadocs/cli feature llms，并在 lib/source.ts 中配置页…` |
| 2 | [**ai.robots.txt (AI Crawler Blocklist)**](https://github.com/ai-robots-txt/ai.robots.txt) | AI 爬虫控制与反滥用基建 | `GitHub Repo` | 必看核心 | ⭐ 4.33k<br><sub>2026-12-28</sub> | 开源众包的 AI 爬虫 User-Agent 数据库与多服务器拦截配置库，是站长治理 AI 抓取流量的事实基准清单。<br><sub>💡 社区维护最全面、更新最及时的 AI 爬虫与训练抓取器黑名单规则库，不仅提供标准化 robots.txt 片段，还同步生成 Nginx、Caddy、Apache .htaccess、HAPr…</sub> | `定期拉取仓库中的 robots.txt 或 robots.json，结合自动化脚本剔除需放行的搜索型机器人后部署至站点根目录或反向代理。` |
| 3 | [**LangChain mcpdoc (llms.txt to MCP Server)**](https://github.com/langchain-ai/mcpdoc) | 目录网站、MCP 消费桥接与实证研究 | `MCP Server` | 必看核心 | ⭐ 1.03k<br><sub>2026-08-20</sub> | 将网站 llms.txt 索引实时暴露为 Model Context Protocol（MCP）工具的官方开源服务端，显著提升 AI 编程助手的文档命中精度。<br><sub>💡 打通 llms.txt 落地消费“最后一公里”的代表性开源项目：将任意远程或本地 llms.txt 封装为标准 MCP 工具服务端，让 Cursor、Windsurf、Claude Des…</sub> | `运行 uvx --from mcpdoc mcpdoc --urls "LangGraph:https://langchain-ai.gi…` |
| 4 | [**vitepress-plugin-llms**](https://github.com/okineadev/vitepress-plugin-llms) | 框架插件与自动生成工具 | `GitHub Repo` | 必看核心 | ⭐ 424<br><sub>2026-12-28</sub> | 专为 VitePress 文档站打造的构建期插件，零侵入自动生成符合 llmstxt.org 规范的索引与全量 Markdown 上下文文件。<br><sub>💡 VitePress 生态采用率领先的构建插件，自动扫描文档目录并在打包时产出 /llms.txt 导航索引、聚合版 /llms-full.txt 以及每个路由对应的纯 Markdown 文…</sub> | `npm i -D vitepress-plugin-llms，在 .vitepress/config.ts 的 vite.plugins…` |
| 5 | [**starlight-llms-txt**](https://github.com/delucis/starlight-llms-txt) | 框架插件与自动生成工具 | `GitHub Repo` | 必看核心 | ⭐ 122<br><sub>2026-12-21</sub> | Astro Starlight 文档主题专用插件，一键产出多档位（标准/全量/精简）AI 友好型 Markdown 文档索引。<br><sub>💡 由 Astro Starlight 核心维护者开发，基于站点内容集合自动输出 /llms.txt、完整版 /llms-full.txt 以及面向小上下文窗口裁剪的 /llms-small.…</sub> | `npm i starlight-llms-txt，在 astro.config.mjs 的 starlight({ plugins: [s…` |
| 6 | [**IETF AI Preferences (aipref) Working Group**](https://datatracker.ietf.org/wg/aipref/) | 核心规范与许可协议 | `Guide` | 必看核心 | —<br><sub>2025–2026 / 标准制定中</sub> | 互联网工程任务组（IETF）成立的官方标准工作组，致力于建立跨基础设施、机器可读的网站内容 AI 采集与使用偏好声明协议。<br><sub>💡 主导制定互联网标准轨道草案 draft-ietf-aipref-vocab（标准化 AI 使用偏好词表）与 draft-ietf-aipref-attach（通过 HTTP Header…</sub> | `跟踪 WG 草案更新并在网关响应头或 robots.txt 设计中对齐其词表语义（训练、检索、生成式引用）。` |
| 7 | [**Scrapers Selectively Respect robots.txt Directives (ACM IMC 2025)**](https://arxiv.org/abs/2505.21733) | 目录网站、MCP 消费桥接与实证研究 | `Paper/Benchmark` | 必看核心 | —<br><sub>2025 / ACM IMC 顶会论文</sub> | 发表于 ACM IMC 2025 的大规模实证研究，揭示网络爬虫与 AI 抓取器对 robots.txt 指令的真实遵守率差异与治理漏洞。<br><sub>💡 通过大规模机构日志与对照实验证实，不同类别爬虫对 robots.txt 仅“选择性遵守”，证明纯志愿声明不足以保障数据主权；可结合 ACM WWW 2026 论文（arXiv:2510.1…</sub> | `作为制定网站 WAF 拦截策略、分层爬虫授权与合规审计机制的实证决策依据。` |
| 8 | [**llms.txt Hub & Directory Ecosystem**](https://github.com/thedaviddias/llms-txt-hub) | 目录网站、MCP 消费桥接与实证研究 | `Awesome List` | 强烈推荐 | ⭐ 946<br><sub>2026-12-29</sub> | 开放式 llms.txt 站点、插件与生态工具注册目录，连接文档发布者与 AI 开发者工具链的发现分发入口。<br><sub>💡 开源生态中规模领先的 llms.txt 导航与工具汇总库（驱动 llmstxthub.com），配套 llmstxt-cli 可将站点文档直接拉取到本地 .agents/skills；同生…</sub> | `向仓库提 PR 收录自有站点的 /llms.txt 以提升 AI 开发者生态可见性，或通过 llmstxt-cli 快速消费目录中的文档源。` |
| 9 | [**nuxt-llms**](https://github.com/nuxt-content/nuxt-llms) | 框架插件与自动生成工具 | `GitHub Repo` | 强烈推荐 | ⭐ 171<br><sub>2026-12-21</sub> | Nuxt 官方维护的 llms.txt 模块，支持静态预渲染与动态钩子扩展，为 Nuxt 与 Nuxt Content 站点提供机器可读上下文。<br><sub>💡 Nuxt 生态官方模块，通过 Nitro 预渲染与运行时 Hook 机制灵活汇总 Nuxt Content 集合或外部 Headless CMS 数据，暴露规范化的 /llms.txt 与…</sub> | `npx nuxi module add nuxt-llms，在 nuxt.config.ts 的 llms 字段中定义 domain、ti…` |
| 10 | [**docusaurus-plugin-llms**](https://github.com/rachfop/docusaurus-plugin-llms) | 框架插件与自动生成工具 | `GitHub Repo` | 强烈推荐 | ⭐ 149<br><sub>2026-12-17</sub> | 面向 Docusaurus 文档框架的自动化插件，在构建阶段自动编译生成结构化 llms.txt 索引与单文件 llms-full.txt 上下文包。<br><sub>💡 在 Docusaurus 生产构建钩子中扫描文档集合，自动生成规范的 /llms.txt 与全量 /llms-full.txt；同类企业级备选还包括 signalwire/docusaur…</sub> | `npm i docusaurus-plugin-llms，在 docusaurus.config.js 的 plugins 数组中添加配置…` |
| 11 | [**mkdocs-llmstxt**](https://github.com/pawamoy/mkdocs-llmstxt) | 框架插件与自动生成工具 | `GitHub Repo` | 强烈推荐 | ⭐ 131<br><sub>2026-12-21</sub> | Python MkDocs 文档系统的专用插件，自动将渲染后的技术文档转换为符合规范的 llms.txt 与洁净 Markdown 页面。<br><sub>💡 Python 技术文档生态标杆插件，能妥善处理 MkDocs 动态宏与插件渲染产物，还原高质量纯 Markdown 并按导航层级输出 /llms.txt；搭配 demodrive-ai/l…</sub> | `pip install mkdocs-llmstxt，在 mkdocs.yml 的 plugins 列表中启用 llmstxt 并配置 s…` |
| 12 | [**@turbodocx/next-plugin-llms**](https://github.com/TurboDocx/next-plugin-llms) | 框架插件与自动生成工具 | `GitHub Repo` | 强烈推荐 | ⭐ 6<br><sub>2026-12-25</sub> | 通用 Next.js 构建配置插件，自动从 App Router 页面与元数据提取内容并输出标准化 llms.txt 与页面 Markdown 镜像。<br><sub>💡 面向非文档框架的通用 Next.js App Router 插件，构建时扫描 app 目录并提取 layout/page 元数据生成 llms.txt、llms-full.txt 与 .h…</sub> | `安装 @turbodocx/next-plugin-llms，在 next.config.ts 中使用 withLLMsTxt(nextC…` |
| 13 | [**Anthropic Crawler Policy (ClaudeBot / Claude-SearchBot)**](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) | AI 爬虫控制与反滥用基建 | `Guide` | 强烈推荐 | —<br><sub>持续更新 / 官方规范</sub> | Anthropic 官方爬虫合规指南，详细定义 ClaudeBot、Claude-SearchBot 与 Claude-User 的职责划分及 robots.txt 控制方法。<br><sub>💡 官方说明三大爬虫角色边界：ClaudeBot 负责模型训练采集，Claude-SearchBot 负责搜索索引质量提升，Claude-User 代表用户主动发起的页面读取，支持站长在 ro…</sub> | `在 robots.txt 中针对 ClaudeBot 设置 Disallow: / 以退出训练抓取，同时可独立评估是否允许 Claude-…` |
| 14 | [**Content Signals Policy (contentsignals.org)**](https://contentsignals.org/) | 核心规范与许可协议 | `Guide` | 强烈推荐 | —<br><sub>2025–2026 / 生产落地</sub> | 面向 AI 时代的细粒度内容信号规范，通过在 robots.txt 中区分搜索索引、实时推理输入与模型训练权限，实现精细化爬虫治理。<br><sub>💡 借鉴 IETF aipref 词表扩展传统 robots.txt，提供 search、ai-input（RAG 与实时问答接地）、ai-train（模型训练）三组独立布尔指令，让站长摆脱一…</sub> | `在 robots.txt 中添加 Content-Signal: search=yes, ai-input=yes, ai-train=n…` |
| 15 | [**Dark Visitors (AI Agent Registry & Analytics)**](https://darkvisitors.com/) | AI 爬虫控制与反滥用基建 | `Platform` | 强烈推荐 | —<br><sub>2024–2026 / 持续运营</sub> | 专注 AI 爬虫与自主 Agent 追踪的情报目录与监测平台，帮助网站运营者识别未公开抓取器并动态维护访问控制规则。<br><sub>💡 将全网已知 AI 代理按意图分类（AI Data Scrapers、AI Search Crawlers、AI Assistants、Undocumented Scrapers），支持按分…</sub> | `在平台检索目标 AI 爬虫画像并按类别生成 robots.txt，或通过其 API/中间件在站点实时统计 AI 爬虫访问分布。` |
| 16 | [**Perplexity Crawlers Specification (PerplexityBot)**](https://perplexity.ai/perplexitybot) | AI 爬虫控制与反滥用基建 | `Guide` | 强烈推荐 | —<br><sub>持续更新 / 官方规范</sub> | Perplexity 官方爬虫规范说明，界定 PerplexityBot 与 Perplexity-User 的行为边界、robots.txt 遵守机制与 WAF 放行建议。<br><sub>💡 明确区分 PerplexityBot（遵循 robots.txt 的搜索与引文索引爬虫，官方声明不用于基础模型预训练）与 Perplexity-User（用户即时指令触发抓取），并公开官方…</sub> | `在 robots.txt 中配置 User-agent: PerplexityBot，并在 Cloudflare 等 WAF 中核验官方…` |
| 17 | [**Anubis (Web AI Firewall)**](https://github.com/TecharoHQ/anubis) | AI 爬虫控制与反滥用基建 | `GitHub Repo` | 前沿追踪 | ⭐ 25.2k<br><sub>2026-12-28</sub> | Go 编写的开源 Web AI 防火墙反向代理，通过轻量级工作量证明机制硬拦截不遵守 robots.txt 的激进 AI 抓取器。<br><sub>💡 针对无视 robots.txt 并发起高频分布式抓取的恶意 AI 爬虫，在反向代理层向疑似无头客户端下发轻量 SHA-256 工作量证明（PoW）挑战，被大量开源代码托管与知识库站点用于抵…</sub> | `以 Docker 或 Go 二进制部署在 Nginx/Caddy 与源站之间，结合自定义策略对高消耗路由启用 PoW 防护并对白名单搜索爬…` |
| 18 | [**Cloudflare Markdown for Agents (markdown.new)**](https://markdown.new/) | 框架插件与自动生成工具 | `Tool` | 前沿追踪 | —<br><sub>2026 / 边缘原生基建</sub> | 基于 HTTP 内容协商的边缘 HTML 转 Markdown 基建，无需改写站点源码即可向 AI Agent 按需交付低 Token 损耗的洁净文本。<br><sub>💡 2026 年 2 月推出的边缘原生机器可读基建：当 AI Agent 发送 Accept: text/markdown 请求头时，Cloudflare 边缘节点实时剥离 HTML 模板并返…</sub> | `在 Cloudflare 控制台启用 Markdown for Agents，或通过 curl -H "Accept: text/mark…` |
| 19 | [**Really Simple Licensing (RSL)**](https://rslstandard.org/) | 核心规范与许可协议 | `Platform` | 前沿追踪 | —<br><sub>2025–2026 / 开放标准</sub> | 开放式机器可读数字内容许可协议，将传统订阅分发思路升级为 AI 爬虫与代理时代的自动化授权与付费声明标准。<br><sub>💡 由 RSS 联合创始人 Eckart Walther 等发起的开放 XML 许可协议，通过 license.xml 并在 robots.txt、HTTP 头或 HTML 中关联，机器可读地…</sub> | `在站点发布标准 RSL license.xml 文件并通过 robots.txt 的 License 指令或 HTTP Link 头指向该…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] IETF AI Preferences (aipref) 工作组 RFC 正式定稿与主流 CDN/浏览器引擎落地进度
- [ ] HTTP 402 Pay-Per-Crawl 与 Really Simple Licensing (RSL) 商业分成生态的实际结算转化率与头部出版商案例
- [ ] HTTP Accept: text/markdown 内容协商协议的跨平台普及（Cloudflare 之外的 Vercel/Fastly/Nginx 边缘实现）
- [ ] AI 编程 Agent（Cursor/Claude Code/Windsurf）与 MCP Server（mcpdoc/Context7）自动发现并增量同步 /llms.txt 的协议融合
- [ ] 主流大模型厂商（OpenAI/Anthropic/Google/Perplexity）拆分训练、索引与用户实时代理 User-Agent 及密码学爬虫签名验证（Web Bot Auth）
- [ ] llms.txt 对 GEO（生成式引擎优化）引文率与真实 AI 搜索流量归因的长期对照基准测试
- [ ] 针对无视 robots.txt 的无头 AI 抓取器的低误伤对抗技术（轻量 PoW、指纹识别与蜜罐陷阱 tarpit 的演进）

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
