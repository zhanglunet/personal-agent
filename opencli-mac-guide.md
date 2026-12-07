# OpenCLI Mac 版安装与抖音搜索验证指南

> 写给 john：2026-12-07。来源：jackwener/OpenCLI 仓库 README 与 `clis/douyin/search.js` 源码（已逐行核对命令定义）。
> 目的：验证抖音关键词搜索今天是否可用、返回字段里有没有 MVP 打分要的时长。

## 先说结论：搜索本身不返回时长

我上午跟你说的“搜索返回含时长”要纠正一下。源码核对后：

- `opencli douyin search <关键词>` 返回的字段只有：**rank（排名）、desc（文案）、author（作者）、url（视频链接）、likes（点赞数）**；plays / comments / shares 三列恒为 0（搜索结果卡片上本来就没有这些数，工具不编造）。
- **时长不在 search 的返回里**。时长要对每条结果再跑一次 `opencli douyin detail <视频链接>` 拿，detail 返回文案、作者、互动数、UTC 创建时间、**时长**、音乐、媒体链接。
- 所以验证是两步：search 拿候选 → detail 逐条拿时长。两步都通，Q3 的“人工策展池 + CLI 关键词搜索辅助建池”才算有数据路。

## 为什么走这条路

- 官方抖音 CLI（1.0.12）没有 search 命令；douyin-downloader 上游仓库已 404、镜像 clone 被拒，装不上。
- OpenCLI 的抖音 adapter 是现成的（31,902 stars，Apache-2.0），search 用 DOM 抽取搜索结果页，不依赖签名接口。
- 它不靠单独的 Cookie，走你自己 Chrome 的登录态。

## 前提（缺一不可）

1. 在 Mac 上操作（本 VM 没有你的 Chrome，装不了也验不了）。
2. Mac 上的 Chrome 已登录 www.douyin.com（能正常看到搜索结果）。
3. Node.js ≥ 20.18.1（只在选 npm 安装方式时需要；用 OpenCLIApp 则不需要）。

## 安装步骤

### 第 1 步：装 OpenCLI（二选一，推荐 A）

**A. OpenCLIApp（推荐，macOS）**
- 打开 https://opencli.info/download ，下载最新版 App，安装后打开一次。
- 在 App 的 System 页面点安装（或修复）`opencli` 命令。

**B. npm 全局安装**
```bash
node --version   # 确认 ≥ 20.18.1
npm install -g @jackwener/opencli
```

### 第 2 步：装 Browser Bridge 扩展

- 打开 Chrome 网上应用店，搜 **OpenCLI**，安装官方扩展。
- 也可以从仓库 Releases 页下载 `opencli-extension-v{版本}.zip`，解压后在 `chrome://extensions` 开开发者模式、点“加载已解压的扩展程序”。

### 第 3 步：自检

```bash
opencli doctor
```

doctor 全部通过才算接通。常见卡点：扩展没连上（重开 Chrome 再试）、多个 Chrome Profile 时要先 `opencli profile list` 选对登录了抖音的那一个。

### 第 4 步：跑搜索验证

```bash
opencli douyin search "AI 编程" --limit 5 -f json
```

- `--limit` 范围 1–30，默认 10。
- 不加 `-f json` 时默认也是 JSON 输出；如果 `-f json` 报错，直接去掉它再跑。

**预期结果**：返回 5 行，每行有 rank / desc / author / url / likes。

**如果报错**：
- 提示 login wall / AuthRequired：Chrome 里先打开 www.douyin.com 确认已登录，再重跑。
- 提示 timeout / 没渲染出卡片：同样先在 Chrome 里手动搜一次同一个词，确认能看到结果卡片，再重跑。

### 第 5 步：对一条结果查时长

从第 4 步的输出里挑一条 url，跑：

```bash
opencli douyin detail <视频链接> -f json
```

看返回里有没有 duration（时长）。有，就把两步的输出都发我，我来核对字段并记进调研文档。

## 只用读命令，别碰写命令

这个 adapter 还有 `draft`（传视频存草稿）、`publish`（定时发布）、`update`、`delete` 这些写操作。验证阶段只用 `search`、`detail`、`profile`、`videos` 这类读命令，**不要跑 publish / delete / update**。

## 花费

开源免费。唯一成本是你的时间：装 App + 扩展约 10 分钟。
