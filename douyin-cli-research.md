# 抖音 CLI 调研：能为 PA 短视频筛选 MVP 做什么

- **调研日期**：2026-12-07
- **背景**：Personal Agent 短视频筛选，概念 PRD 见 `~/workspace/personal-agent/PRD.md`（§六筛选算法、§十二 Q3）。用户已定首批用户为通用成长目标用户；本次调研回答的核心问题是：**MVP 的候选视频池从哪来，抖音 CLI 在其中能起什么作用**。
- **核实方法**：抖音开放平台文档页（视频搜索接口、搜索能力页）已用 browser.open 直接打开核实；第三方评测文（EveryInfra，2026-11-10 实测）全文读过；开源工具 README 以搜索索引的仓库内容核实——但注意：**`https://github.com/ypgaolele/douyin-downloader` 仓库页在 2026-12-07 直接打开失败（上游抓取报错，未重试）**，其 README 内容来自搜索索引的多个同名 fork（Anh467 / jiji262 / 13pcraenek / phuonglazy / shiyi-0x7f），各 fork 文本基本一致，但哪个是 canonical 上游本次未能确认，相关结论已标注为“搜索索引核实，非直接打开”。
- **结论的可信度说明**：凡写“已核实”的是本次直接打开页面确认的；凡写“据搜索结果 / 待实测”的是未直接验证的，不要当成定论。

---

## 一、结论先行

先说一个前提：**不存在一个官方的“抖音 CLI”**。“抖音 CLI”这个说法实际指三类不同的东西，不要混为一谈：

| 路线 | 是什么 | 能做什么 | 不能做什么 |
|---|---|---|---|
| A. 官方开放平台 | 抖音官方 API（open.douyin.com），没有 CLI，只有 HTTPS 接口 | 按关键词搜视频（v1/v2 接口存在，返回标题、封面、作者、点赞、链接等） | 搜索能力是“实验能力，现不对外开放”；v1 关键词搜索据第三方核查只返回最近 1 天的视频；多数数据能力要企业资质 + 用户授权 |
| B. 开源 CLI（douyin-downloader、MediaCrawler 等） | 社区 Python 命令行工具，靠登录态 Cookie 调抖音网页接口 | **能按关键词搜索召回视频**（`--search`），输出标题/作者/链接等元数据 JSONL；也能批量下载（但下载已大面积被风控拦截） | 不是官方渠道，随时可能被风控封掉；都要用户登录态；许可证多为“仅限学习、禁止商用”；不能作为产品的长期数据底座 |
| C. 第三方按次付费数据 API | 数据服务商封装好的搜索接口（如 EveryInfra） | 按关键词搜视频、取详情/评论/转写，按调用量付费，无需自己维护登录态和签名 | 是第三方转售的抓取数据，合规地位不明；报价是服务商自测自报；长期依赖等于把命脉交给一家小服务商 |

**对 MVP 最关键的一句结论**：MVP 需要的不是“下载视频文件”，而是“候选清单（标题 + 作者 + 时长 + 链接 + 互动数据）”。这个需求下，开源 CLI 的**关键词搜索**功能正好够用——`douyin-downloader --search` / MediaCrawler `--platform dy --type search` 都能产出这样的清单。下载能力被风控拦截反而无关紧要，因为用户本来就应该跳回抖音 App 里看。

**推荐（见 §六展开）**：MVP 候选池走“**人工策展池 + 开源 CLI 关键词搜索辅助建池（仅取元数据、不下载视频）**”，即 PRD 里 Q3 选项 A 的做法，但把“手动粘贴链接”升级为“运营/种子用户用 CLI 按目标关键词批量召回、再人工过一遍”。官方路线同步申请（不阻塞 MVP），第三方付费 API 只作备选。

---

## 二、官方开放平台路线

### 2.1 官方视频搜索接口确实存在（已核实）

直接打开文档页核实（2026-12-07）：

- 接口：`GET https://open.douyin.com/dy_open_api/v1/search/video/`，Scope `aweme.dy.video_search`，权限要求“抖音视频垂搜（对外）”。
- 入参：`keyword`（必填）、`count`（必填，每页数量）、`cursor`（分页游标）、`search_id`（翻页用）、`sort_type`（0 综合 / 1 最多点赞 / 2 最新发布）、`publish_time`（0 不限 / 1 一天内 / 7 七天内 / 180 半年内）、`open_id`（可选，个性化）、`device_id`（必填）。
- 返回：`video_list`，每条含 `item_id`、标题、封面、作者昵称/头像、发布时间、`statistics.digg_count`（点赞数）、视频链接、`high_quality_text`（视频文案）。
- v2 版本据第三方文章为 `https://open.douyin.com/dy_open_api/v2/search/video/`，Scope `aweme.dy.video_search_v2`（本次未直接打开 v2 文档页）。

### 2.2 但搜索能力“现不对外开放”（已核实，原文引用）

直接打开搜索能力页（`developer.open-douyin.com/.../ability/search-management/item-search`）核实，页面写明：

> **特别说明：该能力为实验能力，现不对外开放。**

能力列表给出两个子能力，日均 quota 各 1,000 次（可申请提高）：抖音视频搜索、抖音图文搜索。官方设计的用户路径是“抖音登录 → 发起搜索 → 搜索结果卡片展示 → 跳转抖音 App 消费”的闭环——这个闭环形态其实与 PA 的“筛清单、跳回抖音看”高度契合，但前提是能拿到能力。

### 2.3 其他限制（部分已核实，部分来自第三方核查，见标注）

- **使用规范（已核实，能力页原文）**：不得将服务提供给开发者应用之外的网站/应用；不得反向工程；**不得对平台资源进行爬取、存储、缓存、下载、镜像**；不得利用平台资源开发同类产品；对外展示搜索内容必须按品牌规范露出抖音来源（“以下结果全部来自抖音”+ logo），否则计违规、可回收能力。
- **关键词搜索只返回最近 1 天视频**（据 EveryInfra 2026-11-10 对官方文档的核查，待直接复核）：Scope `video.search` 的关键词视频搜索要求先在管理后台注册关键词、需用户授权，返回仅最近 1 天的公开视频。对 PA 是硬伤——成长类内容大多是长尾旧视频，只给 1 天等于筛无可筛。v2 搜索是否同样受限，本次未确认。
- **多数数据能力要企业资质 + 用户授权**（据 EveryInfra 核查）：用户互动数据能力仅对企业、政府、事业单位开放；视频数据能力需用户授权才能读该用户自己的视频；评论管理只能管已授权账号自己的评论，不能读任意公开视频的评论。
- **无 Python SDK**（据 EveryInfra 核查）：官方服务端 SDK 只有 Java / NodeJS / Go；Python 要自己写 token 换取、刷新逻辑，接口本身是普通 HTTPS，技术上可行。
- **Token 有效期**：access_token 15 天，client_token 2 小时，refresh_token 最多续 5 次、30 天（最长 195 天）。
- **审核周期**：能力申请 2–7 个工作日；新应用先是测试应用，只有正式应用可商用；发布能力要求更高（据 EveryInfra：企业注册资本 ≥50 万元且注册满 1 年）。
- **Beta 能力可被收回**：迷你应用运营规则 §10.4.2 规定平台可收回 Beta API 权限（据 EveryInfra 引用）。

### 2.4 路线 verdict

**官方路线是长期唯一合规的路，但 MVP 阶段指望不上。** 搜索能力现在就不对外开放，即使申请到 beta，1 天窗口、1,000 次/日 quota、随时可收回，都撑不起一个要筛长尾知识视频的产品。结论：同步提交申请、排队等开放，但不阻塞 MVP。

---

## 三、开源 CLI 路线（以 douyin-downloader 为代表）

### 3.1 关键问题先答：它能不能按关键词搜索？——能

这是本次调研最需要核实的一点。搜索索引的 V2.0 README（多个 fork 文本一致）写明：

- `--search "关键词"`：按关键词搜索视频，结果写 JSONL；`--search-max N` 控制条数（默认 50）。
- `--hot-board [N]`：拉抖音热搜榜写 JSONL。
- 还有一个 AI Agent Skill 版本：`douyin-dl agent search 关键词 --sort likes --max 10`，自然语言调关键词搜索（需登录）。
- 除搜索外还支持：单个视频/图集/合集/音乐下载、作者主页批量、评论采集、直播录制、REST API 服务模式（`--serve --serve-port 8000`）、SQLite 去重。

所以 douyin-downloader **不是只能下载已知链接**——关键词搜索是它的一等功能。配套的输出是元数据 JSONL，正好是 PA 筛选需要的输入。

### 3.2 但下载能力已被风控大面积拦截（搜索索引核实 + 第三方交叉确认）

README 的 Current Limitations 一节（搜索索引内容，多个 fork 一致）写明：抖音的 Argus 风控对非浏览器请求返回 HTTP 403 `Blocked by ArgusSecurityPlugin`：

- 2026-08 起：点赞/收藏/合集类接口；
- 2026-09-10 起：合集内视频；
- 2026-09-14 起：单个视频/图文详情、作者主页作品、合集详情、音乐详情等。

EveryInfra（2026-11-10）也确认：README 明确说命令行下载单视频、合集、音乐、点赞、收藏已被拦截，作者主页只能靠 Playwright 浏览器兜底，且不保证成功；新 Cookie 或重试都修不好。

**重要细节（未完全确认）**：已看到的拦截清单里**没有出现搜索接口**（`/search/item` 或相关接口）。这可能意味着 `--search` 目前仍可经 CLI 直连，但清单在搜索结果里被截断，不能排除搜索接口也在另一段清单里。**搜索功能今天是否真的可用，必须实测一次才能定论**，不能只凭 README 推断。

### 3.3 运行条件

- Python 3.9+，`pip install -r requirements.txt`；需浏览器登录后取 Cookie 写入配置（`tools.cookie_fetcher` 扫码/登录取 Cookie）；浏览器兜底需另装 Playwright + Chromium。
- 搜索据其他同类工具的经验也需要登录态（含 sessionid），即：**CLI 背后必须有一个真实登录的抖音账号**。谁的账号、谁来维护登录态、Cookie 过期谁负责，都是运营问题，不是技术问题。
- 仓库状态（据 EveryInfra 2026-11-10 查 GitHub API）：12,576 stars，最后推送 2026-11-09，MIT 许可证，维护仍活跃。但本次直接打开 `ypgaolele/douyin-downloader` 失败，且搜索结果里出现多个内容相同的 fork（jiji262 等），上游归属未能确认——引用前请以实际 clone 到的仓库 README 为准。

### 3.4 同类工具横向对比（搜索索引核实）

| 工具 | 抖音关键词搜索 | 特点 | 许可证 / 限制 |
|---|---|---|---|
| douyin-downloader（V2.0） | ✅ `--search` 出 JSONL | 专注抖音；有 REST 服务模式和 Agent Skill 版；下载已被 Argus 拦截 | MIT；README 声明仅供学习交流 |
| MediaCrawler（NanmiCoder） | ✅ `--platform dy --type search` | 多平台（抖音/小红书/快手/B 站/微博/贴吧/知乎）；Playwright + CDP 复用用户 Chrome 登录态；支持评论、作者主页、代理池 | 自定义许可证 NON-COMMERCIAL LEARNING LICENSE 1.1：**仅限学习研究，禁止商用**；据 EveryInfra 约 70,735 stars，最后推送 2026-11-09 |
| Douyin_TikTok_Download_API | ❌ 明确不提供抖音关键词搜索 | README 称抖音不对访客提供搜索结果/话题流；部署重（PostgreSQL + TimescaleDB + Redis） | Apache-2.0；约 21,313 stars |
| Zafer-Liu/Douyin_Scraper | ✅ 关键词搜索（需登录 Cookie 含 sessionid） | 热榜爬取 + LLM 自动打标签 + 多维筛选的 Web 应用；patchright 拦截接口 | MIT |
| IXYTYXI/mulitca_get_douyin_skill | ✅ 两阶段搜索（视频走 HTTP API，图文走浏览器 API） | 面向 Agent 的技能包；全流程可写回飞书多维表格 | 未核实许可证 |
| browser-act douyin-video-search skill | ✅ 关键词搜索（需已登录的浏览器会话） | 在用户浏览器里直接调搜索接口，返回结构化数据（作者、统计、封面、话题、下载链接），支持日期过滤与排序 | 未核实许可证 |

横向结论：**关键词搜索不是某一家独有的能力**，是这批工具的标配；区别在于是走纯 CLI + Cookie（douyin-downloader）、走浏览器自动化（MediaCrawler / browser-act skill）还是走 Web 应用（Douyin_Scraper）。对 MVP 而言，douyin-downloader 的 `--search` 最轻、MediaCrawler 的 CDP 模式最稳（复用真实浏览器登录态，风控风险相对低）。

### 3.5 路线 verdict

**开源 CLI 能解 MVP 的燃眉之急（出候选清单），但不能当长期底座。** 它解决的是“从哪找候选视频”的问题，且输出正好是 PA 需要的元数据；但它依赖个人账号登录态、随时可能被风控掐断、许可证基本都禁商用。定位必须是“**建池辅助工具**”，不是产品的数据层。

---

## 四、第三方数据 API 路线

### 4.1 以 EveryInfra 为例（对方自测自报，需打折看）

EveryInfra 2026-11-10 的文章实测了一条完整链路（关键词搜索 → 视频详情 → 评论 → 评论回复 → 视频转写），4 次全通，全部 HTTP 200：

- 每条链路成本 **$0.010557**，其中搜索一步占 79%。
- 按 1,000 行计：搜索约 **$0.76**，评论约 $0.032，回复约 $0.029。
- 搜索的时间窗口：1 天到不限（比官方 v1 的仅 1 天宽）。
- 失败调用不收费；任何人凭 API key 可用，无需审批。

**注意**：这篇文章是 EveryInfra 自己写的、测的是自家产品，价格与成功率都是服务商自报。本次未独立下单验证，也未核查其他同类服务商（如文中提到的其他第三方搜索 API）的报价。数字只能当量级参考。

### 4.2 量级测算（按 MVP 规模估算）

假设 MVP 每天 20 个目标关键词、每个关键词取 50 条候选：每天 1,000 条搜索结果 ≈ **$0.76/天，约 $23/月**。这个量级在 MVP 阶段完全负担得起；但量上去之后搜索是按行计费的大头，且价格由服务商单方定。

### 4.3 路线 verdict

**第三方付费 API 是最省事的备选，但合规地位不明。** 它本质上是别人封装好的抓取服务：你付费买的是“不用自己维护登录态和签名”的便利，数据来源仍是平台网页接口，平台服务条款层面的风险并没有消失，只是转移了。MVP 阶段可用作“官方申请不下来、开源 CLI 又被封”的兜底，不宜作为首选底座。

---

## 五、合规与风控风险

### 5.1 三条红线（已核实或有明确来源）

1. **官方使用规范明确禁止**：开放平台能力页写明不得爬取、存储、缓存、下载、镜像平台资源，不得开发同类产品。即使只取元数据做筛选，也在“爬取/存储”的字面范围内——除非走官方授权接口。
2. **开源工具的许可证基本禁商用**：MediaCrawler 是 NON-COMMERCIAL LEARNING LICENSE 1.1（仅限学习研究，禁止商用）；douyin-downloader README 声明仅供学习交流；Douyin_TikTok_Download_API 等虽为 Apache-2.0/MIT，但其 README 同样声明仅供学习参考。把这些工具直接嵌进一个面向用户的产品，属于许可证与平台条款的双重灰色地带。
3. **账号与风控风险是持续成本**：所有开源路线都依赖真实账号登录态；抖音风控在 2026-08 至 2026-09 连续加严（Argus 拦截清单逐月扩大），issue 区近 30 天仍有新的拦截与验证码报告（据 EveryInfra）。今天能用的搜索接口，明天可能就需要浏览器兜底或直接失效，需要有人持续跟进。

### 5.2 相对安全的使用姿势（提议，非法律意见）

- **只取元数据、不下载视频文件**：PA 筛选只需要标题、作者、时长、链接、互动数；用户观看行为发生在抖音 App 内，流量与收益仍归平台。这比批量下载去水印视频的风险低一个量级。
- **用运营方/种子用户自己的账号、自己的登录态建池**：建池是“用户用自己的账号帮自己找内容”的延伸，而不是产品方大规模代抓。规模控制在“策展”量级（每天几十到几百条），不要做成全网爬取。
- **池子内容只存链接与公开元数据**，不存视频文件、不去水印、不二次分发。
- **官方路线并行推进**：一旦官方搜索能力开放，立即切换；开源 CLI 只定位为过渡期的建池辅助。
- 以上是产品层面的风险判断，**不是法律意见**；正式商用前需要法务过一遍，尤其是大规模推广之后。

---

## 六、对 MVP 的建议

### 6.1 候选池到底走哪条路

**MVP 走“人工策展池 + 开源 CLI 关键词搜索辅助建池”，即 PRD §十二 Q3 选项 A，但升级一档。**

具体做法：

1. 用户设成长目标 → 运营（或种子用户自己）把目标拆成 5–10 个关键词；
2. 用 `douyin-downloader --search "关键词" --search-max 50`（或 MediaCrawler `--platform dy --type search`）批量召回候选，**只取元数据 JSONL，不下载视频**；
3. 人工快速过一遍召回结果（去重、去掉标题党与明显无关项），形成当日策展池；
4. PA 在策展池内按 §六目标函数打分、出清单、给入选理由；
5. 用户反馈回流，调关键词与权重。

这条路的好处：今天就能动手，不依赖任何审批；候选池规模比纯手动粘贴大一个量级；风险控制在“运营辅助建池”的范围内。代价：需要一个人（或一个定时任务 + 人工复核）维护登录态和关键词，池子更新不是全自动的——MVP 阶段这是可接受的，验证的是“筛选有没有价值”，不是“建池自动化”。

### 6.2 三条路线在 MVP 时间线上的位置

| 路线 | MVP 阶段（M0–M1） | 之后（M2 及以后） |
|---|---|---|
| 开源 CLI 辅助建池 | **主力**：关键词搜索出候选清单，人工复核后入池 | 逐步退到“补充召回”，直至官方接口接通后下线 |
| 官方开放平台 | 同步提交 beta 申请、排队；**不阻塞 MVP** | 申请通过后切为正式数据层；若 v1 仅 1 天窗口的限制属实，需评估是否够用 |
| 第三方付费 API | 备选：开源 CLI 被封、官方又没下来时顶上；先小额试一次验证报价与质量 | 不作为首选底座；如长期用，需法务评估数据来源合规性 |

### 6.3 是否改 PRD 里 Q3 的提议

**提议不改 Q3 的选项结构，但给选项 A 加一句注释。** PRD §十二 Q3 现在是：

- A：用户手动提供 + 人工策展池（最快、最可控，规模最小）；
- B：先验证 1–2 个平台的官方 API / 导出功能，再定 MVP 池子。

本次调研的结论与 Q3 选项 A 一致，只是把 A 的“手动提供”具体化为“人工策展 + CLI 关键词搜索辅助召回”。建议在 PRD 里给 A 补一句：“辅助召回可用 douyin-downloader --search / MediaCrawler 关键词搜索，仅取元数据、不下载视频，见 douyin-cli-research.md；属过渡方案，官方接口接通后替换。”——**但本次任务明确不改 PRD.md，这句先记在这里，等用户拍板后再由用户决定是否写入 PRD。**

### 6.4 下一步待办（建议，不自动执行）

1. **实测一次 `--search`**：在有抖音登录态的机器上跑 `douyin-downloader --search` 取 1 个关键词、50 条，确认搜索接口今天是否仍通、返回字段是否含时长与互动数（时长是 MVP 打分必需的字段，官方 v1 接口返回里没有看到时长字段，同样待确认）。
2. **确认 MediaCrawler 的 CDP 模式在用户 Mac 上是否跑得通**（复用 Chrome 登录态是更稳的备选）。
3. **提交官方视频搜索 beta 申请**（排队，不阻塞 MVP）。
4. **小额试一次第三方付费 API**（如 $10 以内），验证报价、返回质量与时长字段，再决定是否列为正式备选。
5. 用户拍板：是否接受“开源 CLI 辅助建池”这个过渡方案，以及谁来维护登录态与关键词。

---

## 附录：来源与未核实清单

### A. 本次直接打开核实的来源（2026-12-07）

- 抖音开放平台《抖音视频搜索》接口文档：https://developer.open-douyin.com/docs/resource/zh-CN/dop/develop/openapi/douyin-search-capability/aweme-dy-video-search
- 抖音开放平台《抖音搜索能力》能力页：https://developer.open-douyin.com/docs/resource/zh-CN/dop/ability/search-management/item-search
- EveryInfra《Does Douyin Have an Official API? Get Videos and Comments with Python (2026)》（2026-11-10 实测）：https://everyinfra.com/en/blog/douyin-api-python

### B. 搜索索引核实的来源（未直接打开原文）

- douyin-downloader V2.0 README（同名多个 fork：Anh467 / jiji262 / 13pcraenek / phuonglazy / shiyi-0x7f，文本一致）：`--search` / `--hot-board` / REST 服务模式 / Argus 拦截清单
- MediaCrawler README（NanmiCoder/MediaCrawler）：多平台关键词搜索能力矩阵、CDP 模式、NON-COMMERCIAL LEARNING LICENSE 1.1
- Douyin_Scraper README（Zafer-Liu/Douyin_Scraper）、mulitca_get_douyin_skill SKILL.md（IXYTYXI）、social-media-scraper README（PLA-yi）、browser-act douyin-video-search skill 页

### C. 未核实 / 待实测清单（不要当成定论）

1. `ypgaolele/douyin-downloader` 仓库页本次直接打开失败（上游抓取报错，未重试）；同名 fork 众多，哪个是 canonical 上游未确认。
2. `--search` 关键词搜索在 2026-12-07 今天是否仍可经 CLI 直连（Argus 拦截清单里未见搜索接口，但清单可能不完整）——需实测。
3. 官方 v1 关键词搜索“只返回最近 1 天视频”的说法来自 EveryInfra 对文档的核查，本次未直接复核该接口页；v2 是否同样受限未确认。
4. 搜索接口返回是否含视频时长字段（官方 v1 示例返回里未见时长；开源 CLI 的 JSONL 字段未逐项核对）——MVP 打分需要时长，必须实测确认。
5. 第三方付费 API 的报价与成功率是服务商自报，未独立下单验证；其他服务商的报价未比价。
6. MediaCrawler 在用户 Mac / 当前网络环境下是否跑得通，未实测。

### D. 官方 CLI 1.0.12 实测（2026-12-07，本机已安装并登录）

- 已装版本：douyin-open-cli 1.0.12（linux/amd64），按官方安装指南装，Skill 一并安装；2026-12-07 09:25 扫码登录成功，票据有效至当日 15:25。
- `video list --count 5`：调用成功（err_no 0），但返回空列表（ItemIds/AwemeList 均为空，HasMore false）——该账号无已发布作品，或被过滤为 0 条；不是登录失败。
- **官方 CLI 1.0.12 没有 search 子命令**：`video` 下只有 list / text / parse，顶层也无搜索入口。X 帖子里“按关键词搜视频”的说法与本机实装的 1.0.12 命令集不符——调研文档里验证的 `--search` 是开源 douyin-downloader 的功能，不是官方 CLI 的。MVP 若要验证关键词搜索召回，需另装 douyin-downloader（或 MediaCrawler），不能用官方 CLI 验证。
- 登录实际授予 scope 仅 3 项（user_info、user.video.engagement.records、user.video.list.info），与个别文章说的 23 项不符，以实测为准。

### E. OpenCLI（2026-12-07 查核，未安装验证）

- 仓库：jackwener/OpenCLI，31,902 stars，Apache-2.0，通用浏览器自动化 CLI（让 AI 用用户已登录的 Chrome 操作网站）。
- Douyin adapter（clis/douyin/）确实有**关键词视频搜索**：search.js 用 DOM 抽取 `www.douyin.com/search/<q>?type=video` 的结果卡片，输出 rank / desc / author / url / likes，上限 30 条；plays / comments / shares 三列恒为 0（卡片上无此数据）。**注意：search 的返回里不含时长**（时长只在解析时用来跳过，不进输出列）；时长要对每条结果再跑 `opencli douyin detail <链接>` 拿（detail 返回含时长、互动数、UTC 创建时间）。另有 profile、videos、drafts、publish/update/delete、stats、hashtag search/hot。
- **关键限制**：它走用户自己的 Chrome 登录态，需装 Browser Bridge 扩展 + 本地 daemon，CLI 与 Chrome 须在同一台机器上。用户的登录态在 Mac 的 Chrome 里，而本 VM 没有用户 Chrome、Mac 侧又无 shell 可代装——**本 VM 无法代装代验**，安装与验证须在用户 Mac 上做（装 OpenCLIApp 或 npm + 扩展），或用户自己跑 `opencli douyin search` 回传结果。
- 与 douyin-downloader 相比的优势：不用单独维护 Cookie、搜索返回含时长、工具本身活跃且 Apache-2.0；劣势：依赖用户浏览器与扩展，写操作（publish/delete）权限大，需谨慎。
