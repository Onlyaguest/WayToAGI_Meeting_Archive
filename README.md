# 📋 Meeting Archive Manager — 会议归档管家

> 一键把散落的飞书历史会议整理成结构化归档表。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 它做什么

搜索飞书历史会议 → 批量拉取智能纪要和文字稿 → 结构化归档到飞书 Base。

## 快速开始

```bash
# 安装 lark-cli (https://github.com/larksuite/cli)
npm install -g @anthropic-ai/lark-cli

# 认证
lark-cli auth login --domain vc,base,docs
```

### OpenClaw / Claude Code / Trae / Codex

```bash
git clone https://github.com/Onlyaguest/WayToAGI_Meeting_Archive.git
# Agent 自动读取 SKILL.md
```

## 常用指令

```plaintext
帮我搜索所有包含"WaytoAGI"的飞书会议，拉取纪要和文字稿链接，全部归档到飞书 Base。
```

```plaintext
归档表里有些会议的嘉宾和摘要是空的，帮我从智能纪要里提取补全。
```

```plaintext
帮我检查最近一周有没有新会议还没归档，有的话自动补上。
```

## 真实数据

用 WAYtoAGI 社区验证：
- 搜索到 118 场历史会议
- 批量拉取智能纪要和文字稿链接
- 全部归档到飞书 Base，按板块分类

## 归档表字段

| 字段 | 说明 |
|------|------|
| 会议日期 | YYYY-MM-DD |
| 会议主题 | 标题 |
| 板块 | 未来硅世界/共学直播/训练营等 |
| 主要嘉宾 | 讲师/嘉宾 |
| 内容摘要 | 核心话题 |
| 回放链接 | 会议回放 |
| 文字稿链接 | 逐字稿文档 |
| 智能纪要链接 | AI 生成的纪要 |
| 时长 | 会议时长 |
| 组织者 | 发起人 |

## 与其他 Skill 的关系

| Skill | 职责 |
|---|---|
| **Meeting Archive** | 历史会议 → 结构化归档（资产管理） |
| Live Replay | 单场直播 → 精华文档（即时处理） |
| Study Reviver | 文档 → 学习路径（知识沉淀） |

三个独立运行，通过飞书 Base 松耦合。

## 依赖

- [lark-cli](https://github.com/larksuite/cli) >= 1.0.5
- 飞书应用权限：vc, base, docs
- 任意本地 Agent

## License

MIT
