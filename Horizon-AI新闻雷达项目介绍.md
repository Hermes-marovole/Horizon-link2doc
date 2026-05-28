# 🌅 Horizon — AI 新闻雷达项目全面介绍

> 作者：来自翡冷翠
> 原始仓库：[Thysrael/Horizon](https://github.com/Thysrael/Horizon)
> 整理日期：2026-05-29

---

## 一、项目概述

**Horizon** 是一个开源的 **AI 驱动个人新闻雷达**，由开发者 [Thysrael](https://github.com/Thysrael) 维护。它能从多个信息源自动抓取、去重、AI 打分过滤、补充背景、生成结构化 Markdown 日报，并支持多种分发方式。

**核心理念**：「你只需享受新闻，剩下交给 Horizon。」

| 项目 | 详情 |
|------|------|
| 仓库地址 | https://github.com/Thysrael/Horizon |
| 许可证 | MIT |
| Stars | ~4.9k |
| Forks | ~675 |
| 提交数 | 173+ |
| 语言 | Python |
| 包管理 | uv / pip |
| 在线演示 | https://thysrael.github.io/Horizon/ |
| 社区源分享站 | https://horizon1123.top |

---

## 二、为什么需要 Horizon？

好新闻分散在各处，坏信息却源源不断。Horizon 为你先完成第一轮筛选：

- 从 **Hacker News、Reddit、Telegram、RSS、Twitter/X、GitHub、OpenBB** 等多源抓取
- **合并重复新闻**，避免同一故事在不同平台反复出现
- 用 **AI 打分过滤**，只保留有价值的条目
- 为重要内容**补充背景解释和社区讨论**

但 Horizon 不只是一个摘要工具——它保留了"人的品味"：

- 你信任哪些信息源？
- 哪些评论改变了你对事件的理解？
- 哪些小众来源值得被更多人看见？

通过可定制的信息源、筛选标准、模型、语言、分发方式，Horizon 把这层"人味"保留下来。

---

## 三、核心功能

| 功能 | 说明 |
|------|------|
| 📡 **关注你的信息源** | 将 Hacker News、RSS、Reddit、Telegram、Twitter/X、GitHub Release/用户动态、OpenBB 金融新闻纳入同一条 pipeline |
| 🤖 **AI 打分过滤** | 使用 Claude、GPT、Gemini、DeepSeek、豆包、MiniMax、Ollama 或任意 OpenAI 兼容 API，为每条内容评分 0-10 |
| 🔗 **合并重复新闻** | 自动合并来自不同平台的相同故事 |
| 🔍 **补全背景知识** | 为陌生概念、公司、项目和技术术语补充网络搜索得到的背景解释 |
| 💬 **读取社区声音** | 收集并总结 Hacker News、Reddit 等来源的评论讨论 |
| 🌐 **双语日报** | 基于同一组信息源生成英文和中文日报 |
| 📝 **发布日报站点** | 将生成的 Markdown 发布为 GitHub Pages 静态日报站点 |
| 📧 **邮件分发** | 运行自托管 SMTP/IMAP 邮件列表，自动处理订阅与退订 |
| 🔔 **Webhook 推送** | 推送到飞书、钉钉、Slack、Discord 或自定义 Webhook |
| 🧙 **交互式向导** | 通过向导根据兴趣生成个性化信息源配置 |
| 🧩 **MCP 集成** | 内置 MCP Server，暴露 pipeline 步骤为 AI 助手可调用的工具 |

---

## 四、工作原理（Pipeline）

Horizon 的处理流程分为 7 个阶段：

```
配置 → 抓取 → 去重 → AI打分 → 内容丰富 → 总结生成 → 分发
```

| 阶段 | 说明 |
|------|------|
| **1. Define 定义** | 用一个 JSON 配置好信息源、阈值、模型、语言和分发方式 |
| **2. Fetch 抓取** | 并发拉取所有已配置信息源的最新内容 |
| **3. Deduplicate 去重** | 合并来自不同平台、指向同一故事或 URL 的内容 |
| **4. Score & Filter 打分** | 用 AI 对内容排序，只保留超过阈值的条目 |
| **5. Enrich 丰富** | 为重要内容补充搜索得到的背景信息和社区讨论 |
| **6. Summarize 总结** | 生成结构化的 Markdown 日报，包含摘要、标签和参考链接 |
| **7. Deliver 分发** | 发布到 GitHub Pages、邮件、Webhook（飞书等）、MCP 或本地文件 |

---

## 五、支持的信息源

| 信息源 | 抓取内容 | 评论收集 |
|--------|---------|---------|
| **Hacker News** | 按分数排序的热门文章 | ✅ 前 N 条评论 |
| **RSS / Atom** | 任意 RSS 或 Atom 订阅源 | — |
| **Reddit** | Subreddit 帖子 + 用户动态 | ✅ 前 N 条评论 |
| **Telegram** | 公开频道消息 | — |
| **Twitter / X** | 特定用户的推文 | ✅ 前 N 条回复 |
| **GitHub** | 用户动态 & 仓库 Release | — |
| **OpenBB** | 金融公司新闻（按观察列表/供应商） | — |

---

## 六、分发渠道

| 渠道 | 说明 |
|------|------|
| **GitHub Pages 日报站** | 将生成的 Markdown 复制到 `docs/` 目录，通过 GitHub Pages 发布每日更新的简报站点 |
| **邮件订阅** | 通过 SMTP/IMAP 发送每日简报给订阅者，自动处理订阅/退订 |
| **Webhook 通知** | 推送成功或失败结果到飞书、钉钉、Slack、Discord 或任意自定义 Webhook |
| **MCP Server** | 将 Horizon pipeline 步骤暴露为工具，AI 助手可调用抓取、打分、过滤、丰富、总结等能力 |

---

## 七、快速开始

### 7.1 安装

#### 方式 A：本地安装

```bash
git clone https://github.com/Thysrael/Horizon.git
cd Horizon

# 使用 uv 安装（推荐）
uv sync

# 需要测试/开发依赖时
uv sync --extra dev

# 或使用 pip
pip install -e .
```

如需启用可选的 OpenBB 金融新闻源：

```bash
uv sync --extra openbb
```

#### 方式 B：Docker

```bash
git clone https://github.com/Thysrael/Horizon.git
cd Horizon

# 配置环境
cp .env.example .env
cp data/config.example.json data/config.json
# 编辑 .env 和 data/config.json，填入 API 密钥和偏好设置

# 使用 Docker Compose 运行
docker compose run --rm horizon

# 或自定义时间窗口
docker compose run --rm horizon --hours 48
```

### 7.2 配置

#### 方式 A：交互式向导（推荐）

```bash
uv run horizon-wizard
```

向导会询问你的兴趣（如 "LLM 推理"、"嵌入式"、"web 安全"），自动推荐并生成 `data/config.json`，还可选让 AI 补充推荐小众源。

#### 方式 B：手动配置

```bash
cp .env.example .env
cp data/config.example.json data/config.json
```

最小手动配置示例：

```json
{
  "ai": {
    "provider": "openai",
    "model": "gpt-4",
    "api_key_env": "OPENAI_API_KEY"
  },
  "sources": {
    "rss": [
      { "name": "Simon Willison", "url": "https://simonwillison.net/atom/everything/" }
    ]
  },
  "filtering": {
    "ai_score_threshold": 6.0
  }
}
```

> `data/config.json` 里的任意字符串值都可以通过 `${VAR_NAME}` 引用环境变量，适合用于 `ai.base_url`、私有 RSS 链接、Webhook 地址等。

### 7.3 运行

```bash
# 本地安装
uv run horizon              # 默认 24 小时窗口
uv run horizon --hours 48   # 最近 48 小时

# Docker
docker compose run --rm horizon
docker compose run --rm horizon --hours 48
```

生成的报告保存在 `data/summaries/` 目录。

### 7.4 自动化

Horizon 适合作为 **GitHub Actions** 定时任务运行。仓库自带 [`.github/workflows/daily-summary.yml`](.github/workflows/daily-summary.yml) 工作流配置，可自动生成日报并部署到 GitHub Pages。

---

## 八、支持的 AI 模型

Horizon 支持以下 AI 提供商进行打分和总结：

- **Claude** (Anthropic)
- **GPT** (OpenAI)
- **Gemini** (Google)
- **DeepSeek**
- **豆 Doubao** (字节跳动)
- **MiniMax**
- **Ollama** (本地部署)
- **任意 OpenAI 兼容 API**

---

## 九、项目状态

### 已实现

- ✅ 多源采集（HN、RSS、Reddit、Telegram、X、GitHub、OpenBB）
- ✅ AI 打分与过滤
- ✅ 跨平台去重
- ✅ 内容背景补充
- ✅ 评论摘要
- ✅ 中英双语生成
- ✅ GitHub Pages 发布
- ✅ 邮件分发（含订阅/退订）
- ✅ Webhook 分发（飞书、钉钉、Slack、Discord）
- ✅ Docker 部署
- ✅ MCP 集成
- ✅ 交互式配置向导
- ✅ 时区配置（最新）

### 计划中的改进

- 更多来源类型（如 Discord）
- 每个来源的自定义评分提示词
- 在 GitHub 上发布正式 Release
- 发布到 PyPI，支持 `pip install horizon`

---

## 十、项目结构

```
Horizon/
├── .github/              # GitHub Actions 工作流
│   └── workflows/
│       └── daily-summary.yml
├── data/                 # 配置文件和生成的摘要
│   ├── config.example.json
│   └── summaries/        # 生成的日报存放处
├── docs/                 # 文档和截图
│   ├── configuration.md  # 完整配置指南
│   ├── scoring.md        # 打分机制说明
│   ├── scrapers.md       # 爬虫说明
│   └── assets/           # 截图资源
├── scripts/              # 脚本工具
├── src/                  # 核心源代码
│   └── mcp/              # MCP Server 实现
│       ├── README.md
│       └── integration.md
├── tests/                # 测试代码
├── .env.example          # 环境变量模板
├── .dockerignore
├── .gitignore
└── pyproject.toml        # 项目依赖与构建配置
```

---

## 十一、项目文档索引

| 文档 | 说明 |
|------|------|
| [配置指南](https://thysrael.github.io/Horizon/configuration) | AI 提供商、信息源、过滤、邮件、Webhook、GitHub Pages 和 MCP 配置 |
| [打分机制](https://thysrael.github.io/Horizon/scoring) | Horizon 如何评估和排序新闻条目 |
| [爬虫说明](https://thysrael.github.io/Horizon/scrapers) | 各信息源爬虫详情及扩展说明 |
| [MCP 工具参考](https://github.com/Thysrael/Horizon/blob/main/src/mcp/README.md) | MCP 兼容客户端的工具参考 |

---

## 十二、社区与支持

- **社区源分享站**：[horizon1123.top](https://horizon1123.top) — 提交你发现的有价值信息源
- **赞助方**：[优云智算 (Compshare)](https://www.compshare.cn/?ytag=GPU_YY_git_Horizon) — UCloud 旗下 AI 云平台，提供高性价比国模 Agent 套餐（49 元/月起）
- **感谢**：[LINUX.DO](https://linux.do/)、[HelloGitHub](https://hellogithub.com/)、[AIGC Link](https://xhslink.com/m/80ngts127cA)

---

*来自翡冷翠 — 2026-05-29*
