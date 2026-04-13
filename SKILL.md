---
name: lark-meeting-archive
version: 1.0.0
description: "会议归档管家：批量搜索飞书历史会议，自动拉取智能纪要和文字稿链接，结构化归档到飞书 Base。当用户需要整理历史会议记录、批量归档直播/共学/培训、补全缺失信息、按板块分类管理会议资产时使用。"
metadata:
  requires:
    bins: ["lark-cli"]
---

# Meeting Archive Manager — 会议归档管家

> **前置条件：** 需要 lark-cli 已安装并认证（`lark-cli auth login --domain vc,base,docs`）。

## 概述

社区/企业积累了大量飞书会议，但散落各处——有的有智能纪要，有的只有回放链接，有的什么都没留下。

Meeting Archive Manager 帮你：

1. **批量搜索** — 用关键词搜出所有相关会议
2. **自动拉取** — 每场会议的智能纪要、文字稿链接一键获取
3. **结构化归档** — 写入飞书 Base（日期/主题/板块/嘉宾/纪要/文字稿/回放）
4. **补全空字段** — 从纪要文档中提取嘉宾、内容摘要等缺失信息
5. **去重** — 同一场会议不重复归档

## 核心流程

```
用户说"帮我整理所有共学会议"
  → vc +search 搜索历史会议
    → vc +notes 批量拉取纪要/文字稿 token
      → docs +fetch 读取纪要补全信息（可选）
        → base +record-upsert 写入归档表
```

## 命令

### Step 1：搜索历史会议

```bash
# 按关键词搜索
lark-cli vc +search --query "共学" --format json

# 按时间范围搜索
lark-cli vc +search --query "WaytoAGI" --start "2024-01-01" --end "2026-04-13" --format json
```

返回每场会议的 meeting_id、标题、组织者、时间。

### Step 2：批量拉取纪要

```bash
# 单场
lark-cli vc +notes --meeting-ids "<meeting_id>" --format json

# 批量（逗号分隔）
lark-cli vc +notes --meeting-ids "<id1>,<id2>,<id3>" --format json
```

返回每场会议的：
- `note_doc_token` — 智能纪要文档 token
- `verbatim_doc_token` — 文字稿文档 token
- `create_time` — 创建时间

### Step 3：写入归档表

```bash
# 创建归档表（首次）
lark-cli base +table-create \
  --base-token <base_token> \
  --name "会议归档" \
  --fields '[
    {"type":"datetime","name":"会议日期","style":{"format":"yyyy-MM-dd"}},
    {"type":"text","name":"会议主题"},
    {"type":"text","name":"板块"},
    {"type":"text","name":"主要嘉宾"},
    {"type":"text","name":"内容摘要"},
    {"type":"text","name":"回放链接"},
    {"type":"text","name":"文字稿链接"},
    {"type":"text","name":"智能纪要链接"},
    {"type":"text","name":"时长"},
    {"type":"text","name":"组织者"}
  ]'

# 写入归档记录
lark-cli base +record-upsert \
  --base-token <base_token> \
  --table-id <table_id> \
  --json '{
    "会议日期": "2026-03-28 19:55:00",
    "会议主题": "未来硅世界第13期：对谈Happycapy创始人",
    "板块": "未来硅世界",
    "主要嘉宾": "Jarod（Happycapy创始人）",
    "内容摘要": "Agent范式变化、14天AI开发、定价策略、PH月榜第一",
    "回放链接": "https://applink.feishu.cn/...",
    "文字稿链接": "https://waytoagi.feishu.cn/docx/xxx",
    "智能纪要链接": "https://waytoagi.feishu.cn/docx/xxx",
    "时长": "2小时22分钟",
    "组织者": "AJ"
  }'
```

### Step 4：补全空字段（可选）

```bash
# 读取智能纪要文档，提取嘉宾和内容摘要
lark-cli docs +fetch --doc <note_doc_token> --format json
# AI 从纪要中提取嘉宾名单、核心话题，回填到归档表
```

## Use Cases

### Use Case 1：一键归档所有历史会议

```plaintext
帮我搜索所有包含"WaytoAGI"的飞书会议，拉取每场的智能纪要和文字稿链接，
全部归档到飞书 Base 里，按日期排序。
```

### Use Case 2：按板块分类整理

```plaintext
帮我把归档表里的会议按板块分类：未来硅世界、OpenClaw训练营、AI编程系列、
ComfyUI共学。没有板块标签的帮我根据标题自动分类。
```

### Use Case 3：补全缺失信息

```plaintext
归档表里有些会议的嘉宾和内容摘要是空的，帮我从智能纪要文档里提取补全。
```

### Use Case 4：查找特定会议

```plaintext
帮我找到所有关于"Agent"主题的会议，列出日期、嘉宾和纪要链接。
```

### Use Case 5：定期增量归档

```plaintext
帮我检查最近一周有没有新的会议还没归档，有的话自动补上。
```

## 技术架构

```
lark-cli 命令组合：
├── lark-vc      — 搜索会议 (+search) 和拉取纪要 (+notes)
├── lark-base    — 归档表读写
├── lark-doc     — 读取纪要文档补全信息（可选）
└── lark-calendar — 可选：关联日程信息
```

## 与其他 Skill 的关系

| Skill | 职责 | 数据流向 |
|---|---|---|
| Meeting Archive | 历史会议 → 结构化归档 | vc → base |
| Live Replay | 单场直播 → 精华文档 | 纪要 → docs |
| Study Reviver | 文档 → 学习路径 | docs → base → docs |

三个 Skill 独立运行，通过飞书 Base 松耦合：
- Meeting Archive 归档后，Live Replay 可以对任意一场生成精华文档
- Study Reviver 可以从归档表中挑选会议生成课程板块


---

## 故障自查

当命令返回空结果或报错时，按以下顺序排查：

### 1. 检查 lark-cli 版本
```bash
lark-cli --version
# 如果不是最新版，升级：
npm install -g @larksuite/cli@latest
```
版本过旧可能导致 API 响应解析异常（如搜索返回空但实际有数据）。

### 2. 检查认证状态
```bash
lark-cli auth status
# 确认 tokenStatus 为 valid，scope 包含所需权限
# 如果过期，重新授权：
lark-cli auth login --scope "<missing_scope>"
```

### 3. 检查应用后台权限
打开飞书开发者后台确认 scope 已开通（两层都要有）：
```
https://open.feishu.cn/app/<your_app_id>/permission
```
- 用户授权（auth login）✅
- 应用后台开通 scope ✅
- 两层都要有，缺一不可

### 4. 查看官方文档
```bash
# 查看命令参数
lark-cli <command> --help

# 查看 API schema
lark-cli schema <resource>.<method>
```
官方文档：https://github.com/larksuite/cli

### 5. 常见坑
- `docs +search` 返回字段是 `data.results` 不是 `data.items`
- `docs +search` 需要知识库成员权限才能搜到知识库内容
- `minutes` 需要单独的 `minutes:minutes:readonly` scope
- `base +table-create --fields` 字段过多时可能只创建部分，需逐个 `+field-create` 补建
- `docs +update --markdown` 必须用相对路径（`@./file.md`），不支持绝对路径

