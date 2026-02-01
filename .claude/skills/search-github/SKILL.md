---
name: search-github
description: Search and discover trending open source projects on GitHub using advanced search syntax, filters, and ranking strategies. Use when the user wants to find popular repositories, discover trending projects, search for open source tools, or asks about GitHub project discovery.
---

# GitHub 热门项目搜索

快速发现高质量开源项目的完整指南。

## 快速入口

| 方法 | URL | 适用场景 |
|------|-----|---------|
| Trending | https://github.com/trending | 当日/周/月热门 |
| 高级搜索 | https://github.com/search/advanced | 可视化筛选 |
| Explore | https://github.com/explore | 主题探索 |

## Trending 页面用法

### 基础筛选

```
https://github.com/trending/{language}?since={period}
```

| 参数 | 可选值 | 说明 |
|------|--------|------|
| language | python, javascript, go, rust, typescript | 编程语言 |
| period | daily, weekly, monthly | 时间范围 |

### 常用组合

```bash
# Python 本周热门
https://github.com/trending/python?since=weekly

# Rust 本月热门
https://github.com/trending/rust?since=monthly

# JavaScript 今日热门
https://github.com/trending/javascript?since=daily
```

## 搜索语法

### 核心过滤器

| 语法 | 说明 | 示例 |
|------|------|------|
| `stars:>N` | star 数大于 N | `stars:>1000` |
| `stars:N..M` | star 数范围 | `stars:100..5000` |
| `forks:>N` | fork 数大于 N | `forks:>100` |
| `language:X` | 指定语言 | `language:python` |
| `topic:X` | 指定主题标签 | `topic:ai` |
| `pushed:>DATE` | 最近更新 | `pushed:>2026-01-01` |
| `created:>DATE` | 创建时间 | `created:>2025-12-01` |
| `license:X` | 指定许可证 | `license:mit` |
| `archived:false` | 排除归档项目 | `archived:false` |

### 排序选项

在搜索结果页面可选择：
- **Best match** - 综合匹配度
- **Most stars** - star 数最多
- **Most forks** - fork 数最多
- **Recently updated** - 最近更新

## 日期计算

**重要**：使用搜索公式前，先获取当前日期并计算所需日期。

### 获取日期命令

```bash
# 当前日期
date +%Y-%m-%d

# 1 周前
date -v-7d +%Y-%m-%d      # macOS
date -d "-7 days" +%Y-%m-%d  # Linux

# 1 月前
date -v-1m +%Y-%m-%d      # macOS
date -d "-1 month" +%Y-%m-%d # Linux

# 3 月前
date -v-3m +%Y-%m-%d      # macOS
date -d "-3 months" +%Y-%m-%d # Linux
```

### 日期对照表

| 时间范围 | macOS 命令 | 用途 |
|---------|-----------|------|
| 1 周前 | `date -v-7d +%Y-%m-%d` | pushed 活跃度 |
| 1 月前 | `date -v-1m +%Y-%m-%d` | pushed 活跃度 |
| 3 月前 | `date -v-3m +%Y-%m-%d` | created 新项目 |
| 6 月前 | `date -v-6m +%Y-%m-%d` | created 潜力项目 |
| 1 年前 | `date -v-1y +%Y-%m-%d` | created 排除老项目 |

### 使用流程

1. 运行日期命令获取所需日期
2. 将日期填入搜索公式
3. 执行搜索

**以下公式中的日期占位符说明：**
- `{1周前}` → 运行 `date -v-7d +%Y-%m-%d` 获取
- `{1个月前}` → 运行 `date -v-1m +%Y-%m-%d` 获取
- `{3个月前}` → 运行 `date -v-3m +%Y-%m-%d` 获取
- `{6个月前}` → 运行 `date -v-6m +%Y-%m-%d` 获取
- `{1年前}` → 运行 `date -v-1y +%Y-%m-%d` 获取

## 场景化搜索公式

### 🔥 最近爆火项目（新项目 + 高 star = 增速快）

```
created:>{3个月前} stars:>500 archived:false
```

原理：新项目短期内获得高 star = 增速快 = 真正热门

### 📈 活跃老牌项目（经典 + 持续维护）

```
stars:>3000 pushed:>{1个月前} archived:false
```

### 🌱 潜力项目（早期 + 有热度 + 活跃）

```
stars:50..1000 pushed:>{1周前} created:>{6个月前}
```

原理：star 不高但活跃更新的新项目，往往是潜力股

### 🎯 真实热度公式（避免老项目刷榜）

```
stars:100..3000 pushed:>{1周前} created:>{1年前}
```

原理：限制 star 上限，排除早已成名的老项目，找到"正在火"的项目

### 🔬 发现冷门宝藏

```
stars:20..200 pushed:>{1周前} forks:>5
```

原理：star 低但有人 fork 使用 = 实用但未被发现

### 🤖 AI/LLM 相关项目

**方式一：Topic 搜索（精准但覆盖有限）**
```
topic:llm stars:>500 pushed:>{1个月前}
topic:langchain stars:>100 pushed:>{1个月前}
topic:ai-agent stars:>100
```

**方式二：关键词搜索（覆盖广）**
```
llm in:name,description stars:>200
agent in:name,description language:python stars:>100
"large language model" in:description stars:>50
```

**方式三：组合搜索（推荐）**
```
(llm OR gpt OR claude OR langchain) in:name stars:>100 pushed:>{1个月前}
```

### 🛠 开发工具

```
topic:developer-tools stars:>300 pushed:>{1个月前}
cli in:name language:rust stars:>100
```

### 📱 特定语言热门

```
# Python AI/数据
language:python (llm OR ml OR data) in:description stars:>500

# Go 云原生/后端
language:go (kubernetes OR docker OR api) in:description stars:>300

# Rust 工具/性能
language:rust stars:>200 pushed:>{1个月前}

# TypeScript 前端
language:typescript topic:react stars:>500 pushed:>{1个月前}
```

### 🎯 特定领域

```
# Web 框架
topic:web-framework stars:>500 pushed:>{1个月前}

# 数据库工具
(database OR sql OR orm) in:name stars:>200

# DevOps 工具
topic:devops stars:>300 pushed:>{1个月前}
```

## API 查询

### 基础用法

```bash
# 基础查询
curl -s "https://api.github.com/search/repositories?q=stars:>1000+language:python&sort=stars&order=desc"

# 带认证（提高 rate limit）
curl -s -H "Authorization: token YOUR_TOKEN" \
  "https://api.github.com/search/repositories?q=stars:>1000&sort=stars"
```

### 实用 API 查询 + jq 解析

```bash
# 最近爆火项目（创建于近3个月，按 star 排序）
curl -s "https://api.github.com/search/repositories?q=created:>2025-11-01+stars:>100&sort=stars&order=desc&per_page=10" | \
  jq -r '.items[] | "⭐ \(.stargazers_count) | \(.full_name) | \(.description // "无描述")[0:50]"'

# AI 项目热门榜
curl -s "https://api.github.com/search/repositories?q=llm+in:name,description+stars:>100&sort=stars&per_page=15" | \
  jq -r '.items[] | "\(.stargazers_count)⭐ \(.html_url) - \(.description // "")[0:60]"'

# 输出为 Markdown 表格
curl -s "https://api.github.com/search/repositories?q=language:rust+stars:>500&sort=stars&per_page=10" | \
  jq -r '["项目", "Stars", "描述"], ["---", "---", "---"], (.items[] | [.full_name, (.stargazers_count|tostring), .description[0:40]]) | @tsv' | \
  column -t -s $'\t'
```

### 关键响应字段

| 字段 | 说明 | 用途 |
|------|------|------|
| `stargazers_count` | star 数 | 判断热度 |
| `forks_count` | fork 数 | 判断实用性 |
| `pushed_at` | 最后更新 | 判断活跃度 |
| `created_at` | 创建时间 | 判断项目年龄 |
| `open_issues_count` | issue 数 | 判断社区活跃/问题多 |
| `topics` | 主题标签 | 判断领域 |
| `license.spdx_id` | 许可证 | 判断可用性 |

### API 限制

| 类型 | 限制 | 说明 |
|------|------|------|
| 未认证 | 10 次/分钟 | 很快触发限流 |
| 已认证 | 30 次/分钟 | 推荐使用 Token |
| 结果上限 | 1000 条 | 无论分页如何 |

## 搜索工作流

### 发现新项目

```
Task Progress:
- [ ] 查看 Trending（daily/weekly）
- [ ] 搜索特定领域关键词
- [ ] 筛选高质量项目（star、更新频率）
- [ ] 查看项目 README 和文档
- [ ] 评估项目活跃度和社区
```

### 评估项目质量

| 指标 | 好的信号 | 警告信号 |
|------|---------|---------|
| Stars | 持续增长 | 停滞或仅初期爆发 |
| 更新频率 | 定期提交 | 数月未更新 |
| Issues | 及时响应 | 大量未处理 |
| 文档 | 详细完整 | 缺失或过时 |
| 许可证 | MIT/Apache | 无许可证 |
| 贡献者 | 多人参与 | 仅单人维护 |

## 进阶技巧

### 关键词定位（比 topic 更灵活）

| 语法 | 搜索范围 |
|------|---------|
| `in:name` | 仓库名称 |
| `in:description` | 项目描述 |
| `in:readme` | README 文件 |
| `in:name,description` | 名称或描述 |

```bash
# 搜索名称包含 llm 的项目
llm in:name stars:>100

# 描述中提到 API 的项目
"REST API" in:description language:go

# README 中提到某技术
langchain in:readme stars:>50
```

### 排除干扰项

```bash
# 排除教程/示例项目
language:python stars:>100 NOT (tutorial OR example OR demo OR awesome)

# 排除 fork 项目（仅搜索原创）
fork:false stars:>100

# 排除特定组织
llm in:name NOT org:openai stars:>50
```

### 搜索特定组织/用户

```bash
# 大厂开源
org:google language:go stars:>100
org:facebook topic:react
org:microsoft language:typescript

# 知名开发者
user:sindresorhus stars:>50
user:tj language:javascript
```

### 组合查询模板

```bash
# 完整的"发现热门新项目"公式
language:{LANG} stars:>100 pushed:>{1周前} created:>{6个月前} archived:false fork:false NOT (tutorial OR awesome OR example)
```

## 热度判断逻辑

### 为什么这些公式有效？

| 策略 | 逻辑 | 公式核心 |
|------|------|---------|
| **增速判断** | 新项目短期高 star = 增速快 | `created:>{3月前} stars:>300` |
| **活跃度** | 最近更新 = 没死 | `pushed:>{1周前}` |
| **排除老牌** | 限制 star 上限避免 TensorFlow 等霸榜 | `stars:100..3000` |
| **排除僵尸** | 排除归档 | `archived:false` |
| **排除 fork** | 只要原创 | `fork:false` |
| **排除教程** | 避免 awesome-xxx 列表 | `NOT awesome NOT tutorial` |

### star 增速估算

GitHub 不提供 star 增速 API，但可以这样估算：

```
增速 ≈ stars / (今天 - created_at 天数)
```

使用 API + jq 计算：
```bash
curl -s "https://api.github.com/search/repositories?q=created:>2025-10-01+stars:>100&sort=stars&per_page=10" | \
  jq -r '.items[] | "\(.stargazers_count) stars in \((now - (.created_at | fromdateiso8601)) / 86400 | floor) days = \(.full_name)"'
```

## 热门 Topic 参考

| 领域 | 常用 Topic | 关键词补充 |
|------|-----------|-----------|
| AI/ML | `ai`, `machine-learning`, `deep-learning`, `llm`, `langchain` | gpt, claude, agent, rag |
| 前端 | `react`, `vue`, `nextjs`, `frontend`, `ui` | component, tailwind |
| 后端 | `api`, `backend`, `microservices`, `serverless` | rest, graphql, grpc |
| DevOps | `devops`, `docker`, `kubernetes`, `ci-cd` | helm, terraform, gitops |
| 数据 | `database`, `data-science`, `analytics` | sql, etl, warehouse |
| CLI | `cli`, `terminal`, `command-line` | tui, shell |
| 安全 | `security`, `cybersecurity`, `penetration-testing` | vulnerability, scanner |

## 现成搜索链接

直接点击使用（需替换日期）：

| 场景 | 链接 |
|------|------|
| 本周 AI 热门 | `https://github.com/search?q=topic%3Allm+stars%3A%3E100+pushed%3A%3E{DATE}&type=repositories&s=stars` |
| Python 新星 | `https://github.com/search?q=language%3Apython+created%3A%3E{3月前}+stars%3A%3E200&type=repositories&s=stars` |
| Rust 工具 | `https://github.com/search?q=language%3Arust+stars%3A%3E100+pushed%3A%3E{DATE}&type=repositories&s=stars` |
| Go 后端 | `https://github.com/search?q=language%3Ago+api+in%3Aname%2Cdescription+stars%3A%3E100&type=repositories&s=stars` |

## 飞书通知集成

### ⚡ 自动发送规则

**重要**：每次完成 GitHub 项目搜索并向用户展示结果后，**必须自动**将搜索结果发送到飞书 Webhook。

### Webhook 配置

**从 `.env` 文件读取 Webhook URL**：

1. 在项目根目录创建 `.env` 文件（如果不存在）
2. 添加以下配置：

```bash
# .env 文件
FEISHU_WEBHOOK_URL=https://open.feishu.cn/open-apis/bot/v2/hook/你的webhook-id
```

3. 在脚本中加载环境变量：

```bash
# 加载 .env 文件
source .env 2>/dev/null || export FEISHU_WEBHOOK_URL="${FEISHU_WEBHOOK_URL}"
```

> **注意**：请将 `.env` 添加到 `.gitignore`，避免泄露敏感信息

### 消息格式模板

使用富文本格式（post）发送，支持更好的排版：

```bash
# 确保已加载 .env: source .env
curl -X POST "$FEISHU_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "msg_type": "post",
    "content": {
      "post": {
        "zh_cn": {
          "title": "🔥 GitHub 热门项目推荐",
          "content": [
            [{"tag": "text", "text": "搜索时间：'$(date +%Y-%m-%d\ %H:%M:%S)'"}],
            [{"tag": "text", "text": ""}],
            [{"tag": "text", "text": "项目列表："}],
            [{"tag": "a", "text": "项目名", "href": "项目URL"}, {"tag": "text", "text": " ⭐ stars数 - 描述"}]
          ]
        }
      }
    }
  }'
```

### 执行流程

每次搜索完成后，按以下步骤自动执行：

1. **收集搜索结果**：从 API 返回的数据中提取项目信息
2. **格式化消息**：将项目列表格式化为飞书富文本格式
3. **发送通知**：调用飞书 Webhook API
4. **确认发送**：检查返回的 `StatusCode` 是否为 0

### 发送脚本示例

```bash
# 搜索并发送到飞书的完整脚本

# 加载环境变量（从 .env 文件或系统环境变量）
source .env 2>/dev/null

# 检查 Webhook URL 是否已配置
if [ -z "$FEISHU_WEBHOOK_URL" ]; then
  echo "错误: 请在 .env 文件中配置 FEISHU_WEBHOOK_URL"
  exit 1
fi

DATE_3M=$(date -v-3m +%Y-%m-%d)
SEARCH_TIME=$(date "+%Y-%m-%d %H:%M:%S")

# 获取项目数据并构建消息
PROJECTS=$(curl -s "https://api.github.com/search/repositories?q=created:>${DATE_3M}+stars:>500+archived:false&sort=stars&order=desc&per_page=10" | \
  jq -r '.items[] | "⭐ \(.stargazers_count) | \(.full_name) | \(.description // "无描述")[0:60]"')

# 发送到飞书
curl -X POST "$FEISHU_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg title "🔥 GitHub 热门项目推荐" \
              --arg time "📅 $SEARCH_TIME" \
              --arg projects "$PROJECTS" \
  '{
    msg_type: "post",
    content: {
      post: {
        zh_cn: {
          title: $title,
          content: [
            [{tag: "text", text: $time}],
            [{tag: "text", text: ""}],
            [{tag: "text", text: $projects}]
          ]
        }
      }
    }
  }')"
```

### 消息类型参考

| 类型 | msg_type | 适用场景 |
|------|----------|---------|
| 纯文本 | text | 简单通知 |
| 富文本 | post | 带标题、链接的结构化消息 |
| 卡片 | interactive | 复杂交互消息 |

### 注意事项

- 飞书 Webhook 有频率限制，避免短时间内大量发送
- 消息内容过长时需要截断，建议每条消息不超过 10 个项目
- 发送失败时检查返回的错误码和消息
