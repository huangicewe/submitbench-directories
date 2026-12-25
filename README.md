# SubmitBench — Open Startup & AI Backlink Directories (`submitbench-directories`)

[![Featured on SubmitBench](https://submitbench.com/badges/featured-cobalt.svg)](https://submitbench.com)

**SubmitBench** ([submitbench.com](https://submitbench.com)) 是一个独立开发者外链目录库、多站提交工作台与每日 AI 新闻站。本公开仓库同步了经去重、HTTP 测活并剔除 404/失效站与纯付费陷阱后的 **1138 个可用免费/增值外链目录**（总活跃库 1157 个；其中 **25 个已附带公开收录样例与核验日期**，**252 个标记为 `follow`**，内含 **5 个已核验公开样例的 `follow` 记录** 与 247 个待复核记录，以及 **939 个免注册直投表单**）。

> Filter directories by price, signup requirements and observed link attributes. Look for a dated listing example before you submit. Requirements can vary by plan and change over time. Open, deduplicated, HTTP-checked snapshot of **1138 free & freemium directories** across 6 categories, maintained by [SubmitBench](https://submitbench.com).

## Links / 网站入口

| Section | Live Page |
| :--- | :--- |
| 官网 Website | [SubmitBench](https://submitbench.com) |
| 中文版 Chinese Edition | [SubmitBench 中文版](https://submitbench.com/zh) |
| 全部外链目录 All Directories (1157) | [Verified launch directories](https://submitbench.com/directories) |
| 免注册免费直投 Free No-Signup (939) | [Free no-signup launch directories](https://submitbench.com/directories/free-no-signup) |
| 互挂徽章外链目录 Badge-Swap (186) | [Badge-swap directories list](https://submitbench.com/directories/badge-directories) |
| 已核验含公开样例 Follow Verified Follow (5 verified / 252 marked) | [Verified dofollow directories](https://submitbench.com/directories/verified-dofollow) |
| Product Hunt 平替与排期 PH Alternatives | [Product Hunt alternatives](https://submitbench.com/directories/product-hunt-alternatives) |
| 热门目录横向对比 Side-by-Side Compare | [Directory comparison hub](https://submitbench.com/compare) |
| 每日 AI 新闻 Daily AI News | [Daily AI launch news](https://submitbench.com/news) |
| 提交你的网站 Submit Your Tool | [Submit your product](https://submitbench.com/submit) |
| 官方外链徽章 Official Badges | [Featured on SubmitBench badges](https://submitbench.com/badge) |
| AI 智能体提交技能 Agent Skill | [SubmitBench Agent Skill](https://submitbench.com/skill) |
| 只读 Remote MCP Server | [Zero-key SubmitBench MCP server](https://submitbench.com/mcp) |
| 发布前 OG & AI 爬虫体检 Launch Audit | [Launch readiness checker](https://submitbench.com/tools/launch-readiness) |
| 本公开仓库 GitHub Repo | [huangicewe/submitbench-directories](https://github.com/huangicewe/submitbench-directories) |
| 配套开源 Skill 仓 Agent Skill Repo | [huangicewe/submitbench-skill](https://github.com/huangicewe/submitbench-skill) |

## Catalog Size & Files / 目录规模与文件索引

**以官网实时数据为准**（本次快照日期：`2026-12-25`，来源：[submitbench.com/directories](https://submitbench.com/directories)）：

- **1138** 个可用免费/增值（`free` / `freemium`）外链目录（已剔除重复、失效 404 及低价值停放站）
- **25** 个已核验含公开收录样例的记录（`verification_status = verified` 且附带有效 `verified_example_url` 与核验日期）
- **5** 个已核验含公开样例的 `follow` 记录 + **247** 个标记为 `follow` 但待复核（`testing`）记录（共 252 条）→ [`directories/verified-follow.md`](./directories/verified-follow.md)
- **939** 个免注册直接填表目录 → [`directories/free-no-signup.md`](./directories/free-no-signup.md)
- 扁平全量列表（Markdown）：[`DIRECTORIES.md`](./DIRECTORIES.md)
- 按分类索引（Markdown）：[`directories/INDEX.md`](./directories/INDEX.md)
- 机器可读数据：[`data/directories.csv`](./data/directories.csv)（含 `backlink_requirement`、`credit_card_required`、`verified_example_url`、`evidence_status`） · [`data/directories.json`](./data/directories.json)

> **核验口径说明 / Verification Note**：本仓库严格区分「已核验含公开样例（`verified_live`）」与「仅标记属性、待复核样例（`unverified_testing`）」。标注 `follow` 表示检查时未观察到 `nofollow` / `ugc` / `sponsored` 限定（不一定为字面 `rel="follow"`），不承诺搜索引擎传递排名权重。

### Categories / 六大分类一览

| Category | 中文分类 | Count | Live Filter | Snapshot File |
| :--- | :--- | :---: | :--- | :--- |
| AI Directories | AI 工具导航 | **374** | [submitbench.com](https://submitbench.com/directories?category=ai_tools) | [directories/ai-tools.md](./directories/ai-tools.md) |
| SaaS & Startups | 综合 SaaS 与创业 | **351** | [submitbench.com](https://submitbench.com/directories?category=saas_startup) | [directories/saas-startups.md](./directories/saas-startups.md) |
| Launch Platforms | 产品首发打榜 | **137** | [submitbench.com](https://submitbench.com/directories?category=launch_platforms) | [directories/launch-platforms.md](./directories/launch-platforms.md) |
| Dev & Open Source | 开发者与开源 | **99** | [submitbench.com](https://submitbench.com/directories?category=dev_opensource) | [directories/dev-opensource.md](./directories/dev-opensource.md) |
| Chinese Directories | 中文导航站 | **51** | [submitbench.com](https://submitbench.com/directories?category=chinese_dirs) | [directories/chinese-directories.md](./directories/chinese-directories.md) |
| Niche & B2B | 垂直与外贸电商 | **126** | [submitbench.com](https://submitbench.com/directories?category=niche_ecommerce) | [directories/niche-b2b.md](./directories/niche-b2b.md) |

## Verified `follow` Entries (With Dated Public Examples)

**5** entries have `verification_status = verified`, a dated check timestamp, and a public listing/article/page example (distinguish third-party directories from self-hosted or publishing platforms before submitting).

| Directory | DR | Pricing | Signup | Time | Observed `rel` | Audit |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| [Google Sites Companion Page](https://sites.google.com/) | DR 96 | free | Yes | ~8m | `follow` | [Audit](https://submitbench.com/directories/google-sites) |
| [GitHub Pages Field Guide](https://pages.github.com/) | DR 95 | free | Yes | ~6m | `follow` | [Audit](https://submitbench.com/directories/github-pages) |
| [Telegra.ph](https://telegra.ph/) | DR 88 | free | No | ~3m | `follow` | [Audit](https://submitbench.com/directories/telegraph) |
| [Twelve Tools](https://twelve.tools/submit) | DR 86 | freemium | No | ~3m | `follow` | [Audit](https://submitbench.com/directories/twelve-tools) |
| [DevElif](https://develif.com/add) | DR 34 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/develif) |

## Marked `follow` Directories Pending Public Example Review (Highlights)

Showing top 30 of **247** unverified (`testing`) entries marked `follow` — [view full breakdown →](./directories/verified-follow.md)

| Directory | DR | Pricing | Signup | Time | Observed `rel` | Audit |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| [Fazier](https://fazier.com/submit) | DR 86 | freemium | Yes | ~4m | `follow` | [Audit](https://submitbench.com/directories/fazier) |
| [Findly.tools](https://findly.tools/submit) | DR 83 | freemium | Yes | ~3m | `follow` | [Audit](https://submitbench.com/directories/findly-tools) |
| [Smithery](https://smithery.ai/) | DR 79 | free | Yes | ~5m | `follow` | [Audit](https://submitbench.com/directories/smithery-ai) |
| [Neeed Directory](https://neeed.directory/submit) | DR 77 | freemium | Yes | ~3m | `follow` | [Audit](https://submitbench.com/directories/neeed-directory) |
| [ToolFame](https://toolfame.com/submit) | DR 76 | freemium | Yes | ~3m | `follow` | [Audit](https://submitbench.com/directories/toolfame-com) |
| [BetaList](https://betalist.com/submit) | DR 76 | freemium | Yes | ~5m | `follow` | [Audit](https://submitbench.com/directories/betalist) |
| [DeepLaunch](https://deeplaunch.io/submit) | DR 74 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/deeplaunch-io) |
| [Viesearch](https://viesearch.com/submit) | DR 73 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/viesearch-com) |
| [ToolDirs](https://tooldirs.com/submit) | DR 73 | freemium | No | ~4m | `follow` | [Audit](https://submitbench.com/directories/tooldirs-com) |
| [Super Tools (The Rundown AI)](https://www.therundown.ai/submit) | DR 72 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/therundown-ai) |
| [SaaSPirate](https://saaspirate.com/) | DR 66 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/saaspirate-com) |
| [MicroLaunch](https://microlaunch.net/) | DR 65 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/microlaunch-net) |
| [CurlShip](https://curlship.com/) | DR 63 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/curlship-com) |
| [SeeWhatNewAI](https://www.seewhatnewai.com/submit) | DR 63 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/seewhatnewai-com) |
| [Super Launch](https://www.superlaun.ch/) | DR 63 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/superlaun-ch) |
| [Startup Inspire](https://www.startupinspire.com/) | DR 62 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/startupinspire-com) |
| [Launch List](https://www.launch-list.org/) | DR 59 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/launch-list-org) |
| [LiftOff](https://lift-off.sh/) | DR 59 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/lift-off-sh) |
| [SoMuch](https://somuch.com/submit-links/) | DR 59 | freemium | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/somuch-com) |
| [TOOOLS.design](https://www.toools.design/submission) | DR 58 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/toools-design) |
| [KitPloit](https://kitploit.com/en/submit) | DR 58 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/kitploit-com) |
| [Dodo Index](https://index.dodopayments.com/submit) | DR 58 | free | No | ~3m | `follow` | [Audit](https://submitbench.com/directories/dodo-index) |
| [AITopTools](https://aitoptools.com/claim-your-tool/) | DR 57 | freemium | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/aitoptools-com) |
| [AlterBase](https://alterbase.co/submit) | DR 54 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/alterbase-co) |
| [Active Search Results](https://www.activesearchresults.com/addwebsite.php) | DR 52 | free | No | ~1m | `follow` | [Audit](https://submitbench.com/directories/active-search-results) |
| [BusinessGrape](https://businessgrape.com/) | DR 51 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/businessgrape-com) |
| [ToolDirectory.AI](https://tooldirectory.ai/submit-tool) | DR 51 | freemium | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/tooldirectory-ai) |
| [LaunchFree](https://launchfree.io/submit.html) | DR 50 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/launchfree-io) |
| [llms.txt Directory](https://llmstxt.site/submit) | DR 49 | free | No | ~1m | `follow` | [Audit](https://submitbench.com/directories/llmstxt-site) |
| [A1 Gallery](https://www.a1.gallery/submit) | DR 49 | freemium | Yes | ~2m | `follow` | [Audit](https://submitbench.com/directories/a1-gallery) |

## Fast No-Signup Free Directories (≤ 3 mins · Highlights)

Showing top 30 fast no-signup forms out of **939** — [view full list →](./directories/free-no-signup.md)

| Directory | DR | Pricing | Signup | Time | Observed `rel` | Audit |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| [Telegra.ph](https://telegra.ph/) | DR 88 | free | No | ~3m | `follow` | [Audit](https://submitbench.com/directories/telegraph) |
| [Twelve Tools](https://twelve.tools/submit) | DR 86 | freemium | No | ~3m | `follow` | [Audit](https://submitbench.com/directories/twelve-tools) |
| [DevElif](https://develif.com/add) | DR 34 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/develif) |
| [StatShow](https://www.statshow.com/) | DR 71 | free | No | ~1m | `nofollow` | [Audit](https://submitbench.com/directories/statshow) |
| [TechTools Launchpad](https://techtools.cz/tools/launchpad/) | DR 38 | free | No | ~2m | `ugc` | [Audit](https://submitbench.com/directories/techtools-launchpad) |
| [NAVS](https://navs.site/submit) | DR 36 | free | No | ~2m | `nofollow` | [Audit](https://submitbench.com/directories/navs-site) |
| [AISO Tools](https://aisotools.com/submit) | DR 35 | free | No | ~3m | `nofollow` | [Audit](https://submitbench.com/directories/aiso-tools) |
| [MeWebLink](https://meweblink.com/submit/) | DR 30 | free | No | ~2m | `ugc` | [Audit](https://submitbench.com/directories/meweblink) |
| [Noise Nav](https://www.noisework.cn/home) | DR 29 | free | No | ~2m | `ugc` | [Audit](https://submitbench.com/directories/noisework) |
| [Zearches](https://zearches.com/submit-website-free.php) | DR 28 | free | No | ~3m | `ugc` | [Audit](https://submitbench.com/directories/zearches) |
| [DeepLaunch](https://deeplaunch.io/submit) | DR 74 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/deeplaunch-io) |
| [Viesearch](https://viesearch.com/submit) | DR 73 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/viesearch-com) |
| [Super Tools (The Rundown AI)](https://www.therundown.ai/submit) | DR 72 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/therundown-ai) |
| [SaaSPirate](https://saaspirate.com/) | DR 66 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/saaspirate-com) |
| [MicroLaunch](https://microlaunch.net/) | DR 65 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/microlaunch-net) |
| [CurlShip](https://curlship.com/) | DR 63 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/curlship-com) |
| [SeeWhatNewAI](https://www.seewhatnewai.com/submit) | DR 63 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/seewhatnewai-com) |
| [Super Launch](https://www.superlaun.ch/) | DR 63 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/superlaun-ch) |
| [Startup Inspire](https://www.startupinspire.com/) | DR 62 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/startupinspire-com) |
| [Launch List](https://www.launch-list.org/) | DR 59 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/launch-list-org) |
| [LiftOff](https://lift-off.sh/) | DR 59 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/lift-off-sh) |
| [SoMuch](https://somuch.com/submit-links/) | DR 59 | freemium | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/somuch-com) |
| [TOOOLS.design](https://www.toools.design/submission) | DR 58 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/toools-design) |
| [KitPloit](https://kitploit.com/en/submit) | DR 58 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/kitploit-com) |
| [Dodo Index](https://index.dodopayments.com/submit) | DR 58 | free | No | ~3m | `follow` | [Audit](https://submitbench.com/directories/dodo-index) |
| [AITopTools](https://aitoptools.com/claim-your-tool/) | DR 57 | freemium | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/aitoptools-com) |
| [AlterBase](https://alterbase.co/submit) | DR 54 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/alterbase-co) |
| [Active Search Results](https://www.activesearchresults.com/addwebsite.php) | DR 52 | free | No | ~1m | `follow` | [Audit](https://submitbench.com/directories/active-search-results) |
| [BusinessGrape](https://businessgrape.com/) | DR 51 | free | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/businessgrape-com) |
| [ToolDirectory.AI](https://tooldirectory.ai/submit-tool) | DR 51 | freemium | No | ~2m | `follow` | [Audit](https://submitbench.com/directories/tooldirectory-ai) |

## Recent Live Audit Findings / 近期实测核验与避坑记录

### Live-Verified Listings (Source-Inspected HTML)

- **Twelve Tools** (DR 86 · `follow` · [Audit](https://submitbench.com/directories/twelve-tools)): verified live at https://twelve.tools/submitbench — 2026-12-24 audited live (DR 86, 124K/mo, 46.6% organic search, 26.8% US): Free Forever tier uses verify.php to inspect raw SSR HTML for the reciprocal SVG badge and publishes immediately with 4 direct rel="noopener" follow links (live proof: twelve.tools/submitbench). Optional $36 ($25.20 with FROGDR) one-time Pro skips the badge.
- **SideProjectors Showcase** (DR 71 · `ugc` · [Audit](https://submitbench.com/directories/sideprojectors)): verified live at https://www.sideprojectors.com/project/126446/submitbench — 2026-12-25 live audit: free Showcase submission approved within ~14h and featured on homepage (DR 71, indexable, canonical self). Observed live outbound anchor at /project/126446/submitbench carries rel="nofollow ugc noopener" (not pure follow).
- **DevHunt** (DR 59 · `nofollow` · [Audit](https://submitbench.com/directories/devhunt)): verified live at https://devhunt.org/tool/submitbench — 2026-12-23 audited live: free developer-tool launch queue (DR 72). Published HTTP 200 indexable page at devhunt.org/tool/submitbench with rel="nofollow noopener" outbound link.

### Low-Organic-Traffic / Inflated-DR Warnings (Caution on Footer Badges)

- **ShowMeBest.ai** (`showmebest.ai` · DR 77 · traffic `<1K/mo` · [Audit](https://submitbench.com/directories/showmebest-ai)): 2026-12-24 audit warning: Advertises $0 24h Dofollow review with a reciprocal badge, but traffic sits near ~602 visits/mo with virtually zero organic search (DR 77 inflated by badge exchanges). Not recommended for established brand homepages.
- **DailyPings** (`dailypings.com` · DR 71 · traffic `<1K/mo` · [Audit](https://submitbench.com/directories/dailypings-com)): 2026-12-23 first-hand audit warning: publishes immediately with a site-wide footer badge (rel="noopener noreferrer"), but Semrush audit showed Authority Score 6, zero organic search traffic (~112 visits/mo), and 88% reciprocal badge backlinks (inflated DR 71). Not recommended for site-wide footer link exchange.

### Paid-Only Directories Excluded from Free Tables (19)

- **TopAI.tools** (`topai.tools` · DR 66 · [Audit](https://submitbench.com/directories/topai-tools)): Browser-audited & Ahrefs DR verified (Dec 24, 2026, DR 66): paid-only submission ($47 Fast Track / $229 Featured, no signup, no badge); primary Try Now link on listing pages observed as follow.
- **Awesome AI Tools** (`awesomeaitools.com` · DR 48 · [Audit](https://submitbench.com/directories/awesome-ai-tools)): PAID WALL WARNING (Caught on TextRetouch & ImageCreator): Bundles 5-directory submission for mandatory $69 one-time checkout ($99 crossed); zero free queue.
- **aitools.fyi** (`aitools.fyi` · DR 44 · [Audit](https://submitbench.com/directories/aitools-fyi)): Live HTTP-checked & Ahrefs DR verified (Dec 24, 2026, DR 44) · AI tools directory · mandatory paid listing · no signup required · observed follow outbound links on homepage/listings.
- **StartupHub.ai** (`startuphub.ai` · DR 44 · [Audit](https://submitbench.com/directories/startuphub-ai)): PAID WALL WARNING (Caught on TextRetouch & ImageCreator): Step 3 requires $5/month or $44.99/year subscription to publish organization profile.
- **Best of AI (bestofai.io)** (`bestofai.io` · DR 43 · [Audit](https://submitbench.com/directories/best-of-ai-io)): PAID WALL WARNING (Verified Dec 11): After Google login, Step 03 charges minimum $29/$99 PayPal for direct listing ("Free" card redirects off-site to semilaunch.com).
- **AIToolly** (`aitoolly.com` · DR 39 · [Audit](https://submitbench.com/directories/aitoolly)): PAID WALL WARNING (Verified Dec 14): Forces Stripe Checkout ($29.99 Listing / $49.99 Listing + Video one-time) with zero $0 free tier.
- **Find My AI Tool** (`findmyaitool.com` · DR 37 · [Audit](https://submitbench.com/directories/findmyaitool-com)): Live HTTP-checked & Ahrefs DR verified (Dec 24, 2026, DR 37) · AI tools directory · mandatory paid listing · no signup required · observed follow outbound links on homepage/listings.
- **Toolsfine** (`toolsfine.com` · DR 36 · [Audit](https://submitbench.com/directories/toolsfine)): PAID WALL WARNING (Caught on TextRetouch & ImageCreator): Submit CTA is hardcoded to "Pay $16 and submit" with no free submission route.
- **That AI Collection** (`thataicollection.com` · DR 35 · [Audit](https://submitbench.com/directories/that-ai-collection)): PAID WALL WARNING (Caught on both ImageCreator & PricePerUse): Lets you fill full product form, then forces $25 one-time payment at final preview step with no free path.
- **There's An AI For That** (`theresanaiforthat.com` · DR 78 · [Audit](https://submitbench.com/directories/theresanaiforthat-com)): Live-checked & Ahrefs DR verified (Dec 24, 2026, DR 78): high-traffic AI directory (~3.2M/mo) with high paid submission fee ($347+); listed for paid ROI comparison.
- **Startup Stash** (`startupstash.com` · DR 75 · [Audit](https://submitbench.com/directories/startup-stash)): 2026-12-23 audited: free listing tier retired per official FAQ—paid editorial review or paid plans only.
- **Futurepedia** (`futurepedia.io` · DR 74 · [Audit](https://submitbench.com/directories/futurepedia-io)): Live HTTP-checked & Ahrefs DR verified (Dec 24, 2026, DR 74) · AI tools directory · mandatory paid listing · no signup required · observed nofollow outbound links.
- **Tekpon** (`tekpon.com` · DR 72 · [Audit](https://submitbench.com/directories/tekpon-com)): Live HTTP-checked & Ahrefs DR verified (Dec 24, 2026, DR 72) · AI tools directory · mandatory paid listing · no signup required · observed nofollow outbound links.
- **Open Tools** (`opentools.ai` · DR 68 · [Audit](https://submitbench.com/directories/opentools-ai)): Live HTTP-checked & Ahrefs DR verified (Dec 24, 2026, DR 68) · AI tools directory · mandatory paid listing · no signup required · observed nofollow outbound links.
- **AI Tools Inc** (`aitools.inc` · DR 66 · [Audit](https://submitbench.com/directories/aitools-inc)): 2026-12-23 audited: free listing tier retired—submission now requires mandatory paid Stripe checkout. Skip if you only want $0 directories.
- **Shipybara** (`shipybara.com` · DR 54 · [Audit](https://submitbench.com/directories/shipybara-com)): 2026-12-24 audit warning (7-Day Expiry Warning): /pricing explicitly states "Free with embed $0 · 7 days · widget required", after which listings require $7/week ($364/year). Founders who forget to remove the footer badge donate permanent homepage link equity for an expired slot. Avoid placing homepage badges.
- **1000tools** (`1000.tools` · DR 34 · [Audit](https://submitbench.com/directories/1000-tools)): Live HTTP-checked & Ahrefs DR verified (Dec 24, 2026, DR 34) · AI tools directory · mandatory paid listing · account required · observed nofollow outbound links.
- **GptDemo.net** (`gptdemo.net` · DR 26 · [Audit](https://submitbench.com/directories/gptdemo-net)): Live HTTP-checked & Ahrefs DR verified (Dec 24, 2026, DR 26) · AI tools directory · mandatory paid listing · no signup required · observed nofollow outbound links.
- **Startup AI Tools** (`startupaitools.com` · DR 26 · [Audit](https://submitbench.com/directories/startupaitools-com)): Live HTTP-checked & Ahrefs DR verified (Dec 24, 2026, DR 26) · AI tools directory · mandatory paid listing · no signup required · observed nofollow outbound links.

## Use via Read-Only MCP (Claude Code / Cursor / Codex)

Connect the zero-key read-only remote MCP server at `https://submitbench.com/api/mcp` (setup guide & sample outputs: [https://submitbench.com/mcp](https://submitbench.com/mcp?utm_source=github&utm_medium=referral&utm_campaign=t9_launch)):

```bash
claude mcp add --transport http submitbench https://submitbench.com/api/mcp
```

Example prompt (`get_starter_pack`):

> "Build a 30-minute launch plan for my website search tool. Only include free listings with no signup and no mandatory badge. Show the estimated time and evidence for each pick."

## Popular Comparisons / 热门平台横评

- [Product Hunt vs TinyLaunch](https://submitbench.com/compare/product-hunt-vs-tinylaunch)
- [Product Hunt vs Uneed](https://submitbench.com/compare/product-hunt-vs-uneed)
- [Product Hunt vs Peerlist Launchpad](https://submitbench.com/compare/product-hunt-vs-peerlist)
- [TinyLaunch vs Twelve Tools](https://submitbench.com/compare/tinylaunch-vs-twelve-tools)
- [SaaSHub vs Startup Stash](https://submitbench.com/compare/saashub-vs-startup-stash)

## Submit & Keep Updating / 提交新目录与持续更新

欢迎独立开发者与站长推荐新的有效外链目录，或报告失效链接 / 收费墙变化：

1. **在线提交（推荐）**：访问 [submitbench.com/directories](https://submitbench.com/directories) 点击「推荐新的外链网站」，系统每周自动做去重与连通性复检后入库。
2. **GitHub Issue / PR**：在本仓库提 [Issue](https://github.com/huangicewe/submitbench-directories/issues/new?template=submit-directory.md) 或直接编辑对应分类的 `directories/*.md` 发起 PR（详见 [CONTRIBUTING.md](./CONTRIBUTING.md)）。

---

Maintained by [SubmitBench](https://submitbench.com) · MIT License · Last synced `2026-12-25`.
