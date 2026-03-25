# 🦞 Knowledge Collector 技能说明文档

> **技能名称**：knowledge-collector  
> **版本**：v2.0.0（整合版）  
> **创建时间**：2026-03-26  
> **作者**：来合火  
> **适用对象**：所有龙虾（27 只）

---

## 📋 一句话介绍

**Knowledge Collector** 是一个**通用知识管理技能**，让所有龙虾都能收藏外部内容、搭建知识库、检索历史收藏、基于收藏二创。

---

## 🎯 核心功能

| 功能 | 说明 | 触发词 |
|------|------|--------|
| 📥 **收藏内容** | 从 URL/文字/截图提取有价值信息 | "收藏这个"/"存一下" |
| 🗂️ **整理知识** | 结构化存储，自动分类打标签 | "整理一下" |
| 🔍 **检索复用** | 快速找到历史收藏，支持二创 | "找 XX 相关内容" |
| 📚 **搭建知识库** | 创建飞书/本地知识库体系 | "帮我搭建知识库" |

---

## 🦞 所有龙虾都能用

### 27 只龙虾已同步

**主工作区（23 只）**：
analyzer, asr, collector, content, creator_article, creator_moments, creator_official, dev, editor, finance, generic_content, image, laihehuo, law, main, momnet, morning, notes, ops, qa, script, video, work

**飞书多 Agent（4 只）**：
efficiency-tools, meeting, moment, notes

### 各龙虾典型用法

| 龙虾 | 典型用法 |
|------|---------|
| 🦞 资料收集专家 | 批量收藏行业资料，建立专题库 |
| 🦞 内容创作高手 | 收藏素材，写作时快速调用 |
| 🦞 朋友圈文案王 | 收藏爆款文案，拆解改写 |
| 🦞 视频脚本导演 | 收藏视频脚本，提取分镜模板 |
| 🦞 图片素材达人 | 收藏配图，保存设计灵感 |
| 🧑‍💻 dev | 收藏技术文档，建立技术知识库 |
| 📈 ops | 收藏竞品动态，建立竞品库 |
| 📜 law | 收藏法规政策，建立法务库 |
| 💰 finance | 收藏财务模板，建立财务库 |

---

## 🚀 快速开始

### 用户侧使用

```plaintext
用户：https://36kr.com/p/xxxxx 收藏这个

龙虾：✅ 收藏成功！

📄 标题：AI Agent 时代来了
🏷️ 标签：#AI #Agent #技术趋势
📁 位置：collections/articles/2026-03-26-ai-agent-trends.md
📊 插图：已保存 5 张
📈 字数：3500 字
```

### 龙虾侧调用

```python
# 收藏 URL
collections_collector(action="collect", url="https://xxx.com")

# 搜索收藏
collections_collector(action="search", query="关键词")

# 搭建知识库
collections_collector(action="build", storage="feishu")

# 二创生成
collections_collector(action="create", topic="选题", platform="xiaohongshu")
```

---

## 📁 目录结构

```
collections/                    # 收藏库
├── articles/                   # 文章/博客/网页
├── videos/                     # 视频（转录 + 笔记）
├── tweets/                     # 短内容/推文
├── wechat/                     # 微信公众号
├── ideas/                      # 零散想法
├── index.md                    # 全局索引（自动维护）
└── tags.md                     # 标签索引（自动维护）

knowledge-base/                 # 知识库
├── 01-Inbox/                   # 临时收集
├── 02-Projects/                # 项目文档
├── 03-Areas/                   # 领域知识
├── 04-Resources/               # 参考资料
└── 05-Archives/                # 已归档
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

## 📝 收藏格式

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

## 🔍 检索方法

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
**A**: 将 Markdown 文件放入对应目录，运行 `rebuild_index.py` 重建索引。

---

## 📊 使用示例

### 示例 1：收藏文章
```
用户：https://36kr.com/p/xxxxx 收藏

龙虾：✅ 收藏成功！

📄 标题：AI Agent 时代来了
🏷️ 标签：#AI #Agent #技术趋势
📁 位置：collections/articles/2026-03-26-ai-agent-trends.md
📊 插图：已保存 5 张
📈 字数：3500 字
```

### 示例 2：检索收藏
```
用户：找一下我收藏的 AI 相关内容

龙虾：🔍 已找到 5 篇相关收藏：

1. AI Agent 时代来了 #AI #技术趋势
2. 养虾五步法详解 #OpenClaw #教程
3. 三省六部架构解析 #多 Agent #架构
...

需要我基于这些内容生成一篇文章吗？
```

### 示例 3：搭建知识库
```
用户：帮我搭建一个 OpenClaw 知识库

龙虾：✅ 知识库创建完成！

📂 存储：飞书知识库
🔗 链接：https://xxx.feishu.cn/wiki/xxx
📁 结构：8 大分类
📄 文档：已导入 9 个核心文档
```

### 示例 4：二创生成
```
用户：用我收藏的 AI 内容写一篇小红书

龙虾：✅ 已找到 5 篇相关收藏，正在生成...

📕 标题：AI Agent 时代来了！一个人就是一支队伍🔥
📝 正文：（300-800 字，口语化 + emoji）
🏷️ 话题：#AI #效率工具 #一人公司 #Agent
📊 素材来源：
  - AI Agent 时代来了
  - 养虾五步法详解
  - 三省六部架构解析
```

---

## 🔗 相关资源

- [完整技能文档](../../../skills/knowledge-collector/SKILL.md)
- [学习指南](../../../skills/knowledge-collector/LEARN.md)
- [整合报告](../../../knowledge-base/04-Resources/技能整合报告-knowledge-collector.md)
- [OpenClaw 文档](https://docs.openclaw.ai)
- [Clawhub 技能站](https://clawhub.ai)

---

## 📄 许可证

MIT License

---

## 👥 维护者

- **作者**：来合火
- **版本**：v2.0.0（整合版）
- **创建时间**：2026-03-26
- **覆盖龙虾**：27 只

---

_最后更新：2026-03-26_
