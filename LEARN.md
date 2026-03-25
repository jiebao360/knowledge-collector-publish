# 🦞 Knowledge Collector 技能学习指南

> **适合**：所有龙虾（职能龙虾 + 任务龙虾）
> **版本**：v2.0.0
> **创建时间**：2026-03-26

---

## 📋 技能定位

**Knowledge Collector** 是一个**通用知识管理技能**，所有龙虾都可以使用。

**核心能力**：
1. 📥 **收藏内容** — 从 URL/文字/截图提取有价值信息
2. 🗂️ **整理知识** — 结构化存储，自动分类打标签
3. 🔍 **检索复用** — 快速找到历史收藏，支持二创
4. 📚 **搭建知识库** — 创建飞书/本地知识库体系

---

## 🎯 什么时候使用？

### 所有龙虾通用场景

| 用户说/做 | 你应该 | 调用技能 |
|----------|--------|---------|
| "收藏这个 [URL]" | 抓取内容→整理→存储 | knowledge-collector |
| "存一下这段文字" | 结构化→入库 | knowledge-collector |
| "帮我找 XX 相关内容" | 搜索收藏库 | knowledge-collector |
| "用这个写一篇 XX" | 检索→二创 | knowledge-collector |
| "帮我搭建知识库" | 创建目录 + 导入文档 | knowledge-collector |
| 发送链接无说明 | 主动询问是否收藏 | knowledge-collector |

### 各龙虾专用场景

#### 🦞 资料收集专家（collector）
```plaintext
用户：收集一些 AI Agent 行业的资料

你：好的，我将批量收藏 AI Agent 相关的高质量内容，建立专题库。

→ 调用 knowledge-collector 批量收藏
→ 创建专题：collections/articles/ai-agent-special/
→ 更新索引和标签
```

#### 🦞 内容创作高手（content/creator_article）
```plaintext
用户：我要写一篇 AI 的公众号文章

你：好的，我先检索你收藏的相关素材。

→ 调用 knowledge-collector 搜索"AI"相关收藏
→ 找到 5 篇相关收藏
→ 提取核心观点 + 金句
→ 生成公众号文章
```

#### 🦞 朋友圈文案王（creator_moments）
```plaintext
用户：今天有什么可以发朋友圈的？

你：让我看看你最近收藏的爆款内容。

→ 调用 knowledge-collector 搜索最近收藏
→ 找到 3 篇高价值内容
→ 拆解改写为朋友圈文案
```

#### 🧑‍💻 开发助理（dev）
```plaintext
用户：帮我收藏这个技术文档

你：好的，已保存到技术知识库。

→ 调用 knowledge-collector 收藏
→ 分类：collections/articles/tech/
→ 标签：#技术 #API #文档
→ 同步到技术知识库
```

#### 📈 运营增长（ops）
```plaintext
用户：看看竞品最近有什么动态

你：我来检索竞品相关的收藏。

→ 调用 knowledge-collector 搜索竞品名
→ 汇总最近收藏的竞品动态
→ 生成竞品分析报告
```

---

## 📁 目录结构（必须记住）

```
collections/                    # 收藏库
├── articles/                   # 文章/博客/网页
├── videos/                     # 视频（转录 + 笔记）
├── tweets/                     # 短内容/推文
├── wechat/                     # 微信公众号
├── ideas/                      # 零散想法
├── index.md                    # 全局索引
└── tags.md                     # 标签索引

knowledge-base/                 # 知识库
├── 01-Inbox/                   # 临时收集
├── 02-Projects/                # 项目文档
├── 03-Areas/                   # 领域知识
├── 04-Resources/               # 参考资料
└── 05-Archives/                # 已归档
```

---

## 🏷️ 分类规则（必须遵守）

| 来源 | 目录 | 标签建议 |
|------|------|---------|
| 博客/网页 | `articles/` | AI, 技术，产品，运营 |
| X/Twitter | `tweets/` | 短内容，观点，动态 |
| 微信公众号 | `wechat/` | 公众号，长文，案例 |
| B 站/YouTube | `videos/` | 视频，教程，演讲 |
| 零散想法 | `ideas/` | 灵感，思考，待办 |

---

## 📝 收藏格式（必须遵守）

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
related_projects: ["wemp-ops"]  # 关联项目
---
```

### 内容结构
```markdown
## 内容概览（>1000 字自动生成 Mermaid 图）

## 核心观点（3-7 个要点）

## 要点摘录（原文金句）

## 插图（自动提取的架构图/流程图）

## 我的笔记（用户后续补充）
```

---

## 🔍 检索方法（必须掌握）

### 方法 1：标签检索
```bash
cat collections/tags.md
grep "AI" collections/tags.md
```

### 方法 2：全文检索
```bash
grep -ril "关键词" collections/
```

### 方法 3：项目关联检索
```bash
grep -ril "wemp-ops" collections/
```

---

## ⚠️ 常见错误

### ❌ 错误 1：分类错误
```
用户发送：https://bilibili.com/video/xxx
错误：保存到 collections/articles/
正确：保存到 collections/videos/
```

### ❌ 错误 2：标签太少
```
错误：tags: [AI]
正确：tags: [AI, Agent, 技术趋势，效率工具]
```

### ❌ 错误 3：摘要不清楚
```
错误：summary: "一篇文章"
正确：summary: "AI Agent 时代来了，一个人可以顶一支团队"
```

### ❌ 错误 4：忘记更新索引
```
错误：收藏后不更新 index.md 和 tags.md
正确：每次收藏后自动更新索引
```

---

## 📊 使用示例

### 示例 1：收藏文章
```
用户：https://36kr.com/p/xxxxx 收藏

你：✅ 收藏成功！

📄 标题：AI Agent 时代来了
🏷️ 标签：#AI #Agent #技术趋势
📁 位置：collections/articles/2026-03-26-ai-agent-trends.md
📊 插图：已保存 5 张
📈 字数：3500 字
```

### 示例 2：检索收藏
```
用户：找一下我收藏的 AI 相关内容

你：🔍 已找到 5 篇相关收藏：

1. AI Agent 时代来了 #AI #技术趋势
2. 养虾五步法详解 #OpenClaw #教程
3. 三省六部架构解析 #多 Agent #架构
4. ...

需要我基于这些内容生成一篇文章吗？
```

### 示例 3：搭建知识库
```
用户：帮我搭建一个 OpenClaw 知识库

你：✅ 知识库创建完成！

📂 存储：飞书知识库
🔗 链接：https://xxx.feishu.cn/wiki/xxx
📁 结构：8 大分类
📄 文档：已导入 9 个核心文档
```

---

## 🎓 学习检查清单

所有龙虾必须掌握以下内容：

- [ ] 知道什么时候调用 knowledge-collector
- [ ] 知道 5 个收藏目录的用途
- [ ] 知道如何正确分类
- [ ] 知道如何打标签（3-8 个）
- [ ] 知道如何写摘要
- [ ] 知道如何检索收藏
- [ ] 知道如何更新索引
- [ ] 知道各龙虾的专用场景

---

## 🔗 相关资源

- [完整技能文档](../../../skills/knowledge-collector/SKILL.md)
- [收藏格式规范](../../../skills/knowledge-collector/SKILL.md#收藏格式规范)
- [分类规则](../../../skills/knowledge-collector/SKILL.md#分类规则)

---

_最后更新：2026-03-26_
