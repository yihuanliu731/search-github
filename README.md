# GitHub 热门项目搜索 Skill

一个 AI Agent Skill，帮助快速发现和追踪 GitHub 上的热门开源项目，并自动推送到飞书。

## 功能特性

- **多维度搜索**：支持按语言、星数、更新时间、主题等条件筛选
- **场景化公式**：预置多种搜索公式，快速定位爆火项目、潜力项目、冷门宝藏
- **API 集成**：提供 GitHub API 查询示例，支持 jq 解析
- **飞书通知**：搜索结果自动推送到飞书群，方便团队共享

## 快速开始

### 1. 配置飞书 Webhook

```bash
# 复制配置模板
cp .env.example .env

# 编辑 .env，填入你的飞书 Webhook URL
```

### 2. 使用示例

```
帮我搜索最近 3 个月内 star 数超过 500 的 Python AI 项目
```

```
找一下本周 GitHub 上最热门的 Rust 项目
```

```
搜索 LLM 相关的新项目，要求最近有更新
```

## 搜索场景

| 场景 | 描述 | 适用情况 |
|------|------|---------|
| 🔥 爆火项目 | 新项目 + 高 star | 追踪最新技术趋势 |
| 📈 活跃老牌 | 经典项目 + 持续维护 | 寻找稳定可靠的工具 |
| 🌱 潜力项目 | 早期项目 + 有热度 | 提前布局新兴技术 |
| 🔬 冷门宝藏 | star 低但有人使用 | 发现实用小工具 |
| 🤖 AI/LLM | LLM、Agent 相关 | 追踪 AI 领域动态 |

## 核心搜索语法

```bash
# 最近爆火项目
created:>2025-11-01 stars:>500 archived:false

# AI 项目热门榜
topic:llm stars:>100 pushed:>2026-01-01

# 特定语言热门
language:python stars:>500 pushed:>2026-01-01
```

## 飞书通知

搜索完成后，结果会自动推送到配置的飞书群：

```
🔥 GitHub 热门项目推荐
📅 2026-02-01 10:30:00

⭐ 15000 | owner/repo-name | 项目描述...
⭐ 12000 | owner/repo-name | 项目描述...
...
```

## 文件结构

```
search-github/
├── .claude/skills/search-github/
│   └── SKILL.md          # 技能定义文件
├── .env.example          # 环境变量模板
├── .env                  # 环境变量配置（需自行创建）
├── .gitignore            # Git 忽略配置
└── README.md             # 本文件
```

## 环境变量

| 变量 | 必填 | 说明 |
|------|------|------|
| `FEISHU_WEBHOOK_URL` | 是 | 飞书机器人 Webhook 地址 |
| `GITHUB_TOKEN` | 否 | GitHub Token，提高 API 限制 |

## 注意事项

- GitHub API 未认证限制 10 次/分钟，建议配置 Token
- 飞书 Webhook 有频率限制，避免短时间大量发送
- 搜索结果默认限制 10 条，避免消息过长
