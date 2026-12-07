# douyin-downloader 安装与 --search 验证记录

- **验证日期**：2026-12-07（09:30–09:35 CST）
- **结论先行**：**安装失败，`--search` 未能验证。** 任务指定的两个来源都从本 VM 不可达：GitHub 上游仓库已不存在（404）；GitCode 镜像网页能打开，但 git clone 被拒（418）。按任务要求，未改用其他同名仓库/分叉。`--search` 今天是否能用、返回字段是否含时长，仍是未知数。
- **背景**：官方 CLI（douyin-open-cli 1.0.12，已装已登录）没有 search 命令；调研文档（douyin-cli-research.md §三）称开源 douyin-downloader 有 `--search "关键词"` 出元数据 JSONL 的功能。本次验证就是要实测这一点。

---

## 一、来源核查结果

### 1. GitHub 上游：仓库已不存在

`https://github.com/ypgaolele/douyin-downloader` 三路核查全部 404（2026-12-07 实测）：

- 网页：`curl https://github.com/ypgaolele/douyin-downloader` → 404
- GitHub API：`GET https://api.github.com/repos/ypgaolele/douyin-downloader` → `{"message":"Not Found","status":"404"}`
- 下载包：`https://codeload.github.com/ypgaolele/douyin-downloader/zip/refs/heads/main` → 404

`git clone` 报错为 `fatal: could not read Username for 'https://github.com'`（无交互终端时无法弹认证提示），根因就是仓库不存在。注意：此前调研（2026-12-07 上午）还能在搜索索引里看到该仓库的 README 内容，说明仓库是**最近才删库/改名/转私有**，不是一直不存在。

GitHub 搜索 `douyin-downloader in:name` 现有 389 个结果，排第一的是 `jiji262/douyin-downloader`（12,773 stars）——很可能是存活的分叉，但按任务要求**未改用**，只记录在此供用户决策时参考。

### 2. GitCode 镜像：网页通、git 不通

`https://gitcode.com/GitHub_Trending/do/douyin-downloader`：

- 仓库页：`curl` → 200，能打开
- `git clone https://gitcode.com/GitHub_Trending/do/douyin-downloader` → `fatal: unable to access ... The requested URL returned error: 418`
- `git clone https://gitcode.com/GitHub_Trending/do/douyin-downloader.git` → 同样 418
- 归档下载 `/-/archive/main/...zip` 与 `/-/archive/master/...zip` → 200 但返回的是 6KB 的 HTML（单页应用壳），不是 ZIP
- API v5：`GET /api/v5/repos/GitHub_Trending/do/douyin-downloader` → 404
- API v4（GitLab 风格）：`GET /api/v4/projects/GitHub_Trending%2Fdo%2Fdouyin-downloader` → 404

418 是 GitCode 对 git 智能协议请求的拦截（反爬），与仓库本身是否存在无关。本 VM 走出口代理，换 UA/重试大概率也绕不过，未再反复试。

---

## 二、尝试清单（命令与结果）

| # | 尝试 | 结果 |
|---|---|---|
| 1 | `git clone https://github.com/ypgaolele/douyin-downloader` | 失败，仓库 404 |
| 2 | `curl` GitHub 仓库页 / API / codeload | 全部 404，确认仓库已不存在 |
| 3 | `git clone https://gitcode.com/GitHub_Trending/do/douyin-downloader` | 失败，418 |
| 4 | `git clone .../douyin-downloader.git`（带 .git 后缀） | 失败，418 |
| 5 | GitCode `/-/archive/main|master/...zip` 下载 | 200 但内容为 HTML，不是压缩包 |
| 6 | GitCode API v5 / v4 | 404 |

环境：Python 3.12.3、git 2.43.0、磁盘余量 94G。安装步骤（venv、`pip install -r requirements.txt`）因没拿到源码而**未执行**，`~/workspace/tools/douyin-downloader/` 为空目录，未写入任何文件。

---

## 三、--search 实测结果

**未执行，无结果。** 原因：工具源码没拿到，`--help` 和 `--search "AI 编程"` 都没跑成。

因此以下两项仍未知：

- `--search` 在 2026-12-07 今天是否仍可经 CLI 直连（Argus 拦截清单里未见搜索接口，但清单可能不完整——调研文档附录 C 第 2 条，原样保留）；
- 搜索返回的 JSONL 是否含视频时长、点赞数、作者、链接字段（时长是 MVP 打分必需字段——调研文档附录 C 第 4 条，原样保留）。

## 四、登录态卡点

**未走到需要 Cookie 的一步。** 工具都没拿到，无从谈登录态。本次未向用户索要 Cookie，也未把任何 Cookie 写进文件、日志或汇报。

如后续拿到源码，登录态的已知情况（据调研文档 §三）：`--search` 据同类工具经验需要登录态（含 sessionid）；工具自带 `tools.cookie_fetcher`（弹浏览器登录取 Cookie）。本 VM 无桌面浏览器，`cookie_fetcher` 弹浏览器登录大概率跑不通；可行做法是用户在自己 Mac 浏览器登录抖音后取 Cookie（具体取法届时再对着 README 确认），或改用 MediaCrawler 的 CDP 模式复用用户 Chrome 登录态。

---

## 五、下一步建议（需用户拍板，不自动执行）

1. **用户在自己 Mac 上 clone 验证**：Mac 走直连网络，不经过本 VM 的出口代理，`git clone https://github.com/jiji262/douyin-downloader`（现存活的同名大分叉，12,773 stars）或 GitCode 镜像大概率能通；clone 到后把目录传回本 VM，或直接在 Mac 上跑 `--search "AI 编程" --search-max 5` 验证，把 JSONL 结果发回。
2. **改用 MediaCrawler 验证关键词搜索**：NanmiCoder/MediaCrawler（约 7 万 stars）同样支持抖音关键词搜索，CDP 模式复用用户 Chrome 登录态，相对更稳；但这是换工具，需用户另行确认，且其许可证为仅限学习研究的非商用许可。
3. **第三方付费 API 小额试一次**：如调研文档 §四，约 $0.76/千行搜索结果，可验证报价与返回字段（含时长），不依赖任何开源仓库存活。
4. **等官方 CLI 后续版本**：1.0.12 已是最新（`self update --check` 确认无更新），且无 search 命令；官方搜索能力页仍写“实验能力，现不对外开放”，短期内指望不上。

另：调研文档附录 C 第 1 条（上游仓库页此前打开失败）现已闭合——仓库已确认不存在，不是单纯的打开失败；调研文档本身本次未改动。
