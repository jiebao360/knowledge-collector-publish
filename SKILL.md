---
name: knowledge-collector
version: 2.0.0
description: >
  知识库与内容收集整合技能。收藏外部内容 → 结构化整理 → 存入知识库 → 支持检索和二创。
  Use when: (1) 用户分享链接/文字要求保存，(2) 用户说"收藏"/"存一下"/"记录"，
  (3) 用户要求搜索历史收藏，(4) 用户要求基于收藏内容二创，(5) 用户要搭建知识库，
  (6) 用户发送 URL 要求提取/总结，(7) 任何涉及知识沉淀的场景。
  所有龙虾都可学习使用此技能。
---

# 🦞 Knowledge Collector — 知识库与内容收集整合技能

> **定位**：所有龙虾的通用知识管理技能
> **版本**：v2.0.0（整合版）
> **适合**：所有职能龙虾、任务龙虾

---

## 📋 技能说明

本技能整合了**知识库建设**和**内容收集**两大核心能力，让每只龙虾都能：

1. **收藏内容** — 从 URL/文字/截图提取有价值信息
2. **整理知识** — 结构化存储，自动分类打标签
3. **检索复用** — 快速找到历史收藏，支持二创
4. **搭建知识库** — 创建飞书/本地知识库体系

---

## 🎯 适用场景

### 所有龙虾通用

| 场景 | 触发词 | 动作 |
|------|--------|------|
| 用户分享链接 | "收藏这个"/"存一下" | 抓取→整理→存储 |
| 用户发送文字 | "记录下来"/"保存" | 结构化→入库 |
| 用户要资料 | "找一下 XX 相关内容" | 搜索收藏库 |
| 用户要写作 | "用这个写一篇 XX" | 检索→二创 |
| 用户要知识库 | "帮我搭建知识库" | 创建目录+导入文档 |

### 各龙虾专用场景

| 龙虾 | 典型用途 |
|------|---------|
| 🦞 资料收集专家 | 批量收藏行业资料，建立专题库 |
| 🦞 内容创作高手 | 收藏素材，写作时快速调用 |
| 🦞 朋友圈文案王 | 收藏爆款文案，拆解改写 |
| 🦞 视频脚本导演 | 收藏视频脚本，提取分镜模板 |
| 🦞 图片素材达人 | 收藏配图，保存设计灵感 |
| 🧑‍💻 dev | 收藏技术文档，建立技术知识库 |
| 📈 ops | 收藏竞品动态，建立竞品库 |

---

## 📁 目录结构

```
collections/                    # 收藏库
├── articles/                   # 文章/博客/网页
│   ├── 2026-03-26-ai-agent-trends.md
│   └── images/                 # 插图（自动提取）
├── videos/                     # 视频（转录 + 笔记）
├── tweets/                     # 短内容/推文
├── wechat/                     # 微信公众号
├── ideas/                      # 零散想法
├── index.md                    # 全局索引（自动维护）
└── tags.md                     # 标签索引（自动维护）

knowledge-base/                 # 知识库
├── 01-Inbox/                   # 临时收集箱
├── 02-Projects/                # 项目文档
├── 03-Areas/                   # 领域知识
├── 04-Resources/               # 参考资料
└── 05-Archives/                # 已归档
```

---

## 🚀 核心工作流

### 工作流 1：收藏单篇内容

```
用户发送：https://xxx.com/article
      ↓
1. 抓取内容（Supadata API / web_fetch）
      ↓
2. 提取有价值插图（架构图/流程图/数据图）
      ↓
3. 结构化整理（标题/作者/摘要/标签）
      ↓
4. 生成 Mermaid 概览图（>1000 字自动）
      ↓
5. 保存到 collections/articles/
      ↓
6. 同步到 Obsidian 收藏/
      ↓
7. 更新 index.md + tags.md
      ↓
✅ 回复用户：收藏成功 + 摘要 + 标签
```

### 工作流 2：搭建知识库

```
用户说：帮我搭建知识库
      ↓
1. 确认存储方式（飞书/本地）
      ↓
2. 创建目录结构（PARA 体系）
      ↓
3. 导入核心文档模板
      ↓
4. 配置分类标签（8 大分类）
      ↓
5. 配置自动收录规则
      ↓
6. 生成使用指南
      ↓
✅ 回复用户：知识库链接 + 结构说明
```

### 工作流 3：检索 + 二创

```
用户说：用我收藏的 XX 内容写一篇 XX
      ↓
1. 搜索收藏库（tags.md / grep）
      ↓
2. 筛选相关内容（3-5 篇）
      ↓
3. 提取核心观点 + 金句
      ↓
4. 按目标平台风格生成（公众号/小红书）
      ↓
✅ 回复用户：生成内容 + 素材来源
```

---

## 📝 收藏格式规范

### YAML Frontmatter

```yaml
---
title: "文章标题"
source: "来源平台"
url: "原始链接"
author: "作者"
date_published: "发布日期"
date_collected: "收藏日期"
tags: [AI, 产品设计，电商]
category: "articles|videos|tweets|wechat|ideas"
language: "zh|en"
summary: "一句话摘要"
related_projects: ["wemp-ops", "xiaohongshu-ops"]  # 关联项目
---
```

### 内容结构

```markdown
## 内容概览（>1000 字自动生成 Mermaid 图）

## 核心观点（3-7 个要点）

## 要点摘录（原文金句）

## 插图（自动提取的架构图/流程图）

## 热门评论精选（视频类）

## 我的笔记（用户后续补充）
```

---

## 🏷️ 分类规则

| 来源 | 目录 | 标签建议 |
|------|------|---------|
| 博客/网页 | `articles/` | AI, 技术，产品，运营 |
| X/Twitter | `tweets/` | 短内容，观点，动态 |
| 微信公众号 | `wechat/` | 公众号，长文，案例 |
| B 站/YouTube | `videos/` | 视频，教程，演讲 |
| 零散想法 | `ideas/` | 灵感，思考，待办 |

---

## 🔍 检索方法

### 方法 1：标签检索
```bash
# 查看标签索引
cat collections/tags.md

# 搜索特定标签
grep "AI" collections/tags.md
```

### 方法 2：全文检索
```bash
# 搜索关键词
grep -ril "关键词" collections/

# 搜索标题
grep -ril "^title:" collections/articles/
```

### 方法 3：项目关联检索
```bash
# 搜索关联特定项目的收藏
grep -ril "wemp-ops" collections/
```

---

## 🎨 插图保存规范

### 判断标准
- ✅ 保存：架构图、流程图、框架图、对比图、数据可视化
- ❌ 不保存：装饰性 banner、logo、头像、广告

### 保存位置
```
collections/{category}/images/{slug}/01-描述.png
```

### 嵌入格式
```markdown
## 插图

![架构概览](images/ai-agent/01-architecture.png)
*图：AI Agent 系统架构概览*
```

---

## 📚 知识库搭建（PARA 体系）

### 飞书知识库结构
```
OpenClaw 个人知识库/
├── 📖 技术教程/
├── 🛠️ 实战案例/
├── 📄 产品文档/
├── 💡 学习笔记/
├── 🔥 热点资讯/
├── 🎨 设计技能/
├── 🔧 工具推荐/
└── 🎓 训练营/
```

### 本地知识库结构
```
knowledge-base/
├── 01-Inbox/          # 临时收集
├── 02-Projects/       # 项目文档
├── 03-Areas/          # 领域知识
├── 04-Resources/      # 参考资料
└── 05-Archives/       # 已归档
```

---

## 🤖 龙虾学习指南

### 所有龙虾必须掌握

1. **识别收藏意图**
   - 用户说"收藏"/"存一下"/"记录" → 调用本技能
   - 用户发送 URL → 主动询问是否收藏

2. **正确使用分类**
   - 文章 → `articles/`
   - 视频 → `videos/`
   - 短内容 → `tweets/`
   - 想法 → `ideas/`

3. **打好标签**
   - 每条 3-8 个标签
   - 覆盖主题、行业、用途

4. **写清楚摘要**
   - `summary` 一句话概括核心价值
   - 便于后续检索

### 职能龙虾进阶用法

| 龙虾 | 进阶用法 |
|------|---------|
| 🦞 资料收集专家 | 批量收藏 + 专题库建设 |
| 🦞 内容创作高手 | 收藏素材 → 写作时快速调用 |
| 🧑‍💻 dev | 技术文档库 + API 文档索引 |
| 📈 ops | 竞品动态库 + 市场情报 |

---

## ⚙️ 配置选项

### 基础配置（TOOLS.md）
```json
{
  "storage": "feishu",  // 或 "local"
  "obsidian_sync": true,
  "auto_extract_images": true,
  "auto_generate_mermaid": true
}
```

### Supadata API（优先方案）
```bash
# 环境变量
export SUPADATA_API_KEY="your_key"

# 网页抓取
python3 scripts/supadata_fetch.py web <url>

# 视频转录
python3 scripts/supadata_fetch.py transcript <url> --text --lang zh
```

### 降级方案
- Supadata 不可用 → `web_fetch` 工具
- B 站视频 → 本地 `bilibili_transcribe.sh` 脚本

---

## 📊 使用示例

### 示例 1：收藏文章
```
用户：https://36kr.com/p/xxxxx 这篇文章不错，收藏一下

龙虾：✅ 收藏成功！

📄 标题：AI Agent 时代来了
🏷️ 标签：#AI #Agent #技术趋势
📁 位置：collections/articles/2026-03-26-ai-agent-trends.md
📊 插图：已保存 5 张（架构图/流程图/对比图）
📈 字数：3500 字 | 阅读：10 分钟

已同步到 Obsidian 收藏/文章/
```

### 示例 2：搭建知识库
```
用户：帮我搭建一个 OpenClaw 知识库

龙虾：✅ 知识库创建完成！

📂 存储：飞书知识库
🔗 链接：https://xxx.feishu.cn/wiki/xxx
📁 结构：8 大分类（技术教程/实战案例/产品文档...）
📄 文档：已导入 9 个核心文档
🏷️ 分类：已配置自动归类规则

查看知识库：[链接]
```

### 示例 3：检索 + 二创
```
用户：用我收藏的 AI 相关内容写一篇小红书

龙虾：✅ 已找到 5 篇相关收藏，正在生成...

📕 标题：AI Agent 时代来了！一个人就是一支队伍🔥
📝 正文：（300-800 字，口语化 + emoji）
🏷️ 话题：#AI #效率工具 #一人公司 #Agent
📊 素材来源：
  - AI Agent 时代来了
  - 养虾五步法详解
  - 三省六部架构解析

需要我直接发布吗？
```

---

## ⚠️ 注意事项

### 权限要求（飞书模式）
- `bitable:app` — 多维表格
- `docs:doc` — 云文档
- `drive:file` — 云盘文件
- `wiki:space` — 知识库

### 文件大小
- 单个文档最大 10MB
- 图片自动压缩
- 视频转录文件单独存储

### 同步频率
- 收藏后即时同步
- 知识库每日 22:00 自动同步
- 变更实时同步（可选）

---

## 🐛 常见问题

### Q1: 收藏失败怎么办？
**A**: 检查 URL 是否可访问，或改用手动复制粘贴内容。

### Q2: 插图没保存？
**A**: 检查 `auto_extract_images` 配置，或手动保存。

### Q3: Obsidian 同步失败？
**A**: 检查 Obsidian Vault 路径配置，运行 `sync_to_obsidian.py` 手动同步。

### Q4: 能自定义分类吗？
**A**: 可以！修改 `collections/` 目录结构和 `tags.md`。

### Q5: 如何批量导入已有收藏？
**A**: 将 Markdown 文件放入对应目录，运行 `python3 scripts/rebuild_index.py` 重建索引。

---

## 🔗 相关资源

- [OpenClaw 文档](https://docs.openclaw.ai)
- [Clawhub 技能站](https://clawhub.ai)
- [飞书开放平台](https://open.feishu.cn)
- [Supadata API](https://supadata.ai)

---

## 📄 许可证

MIT License

---

## 👥 维护者

- **作者**: 来合火
- **版本**: v2.0.0（整合版）
- **创建时间**: 2026-03-26

---

_最后更新：2026-03-26_
