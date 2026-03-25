# 🦞 Knowledge Collector 技能发布指南

> **版本**：v2.0.0  
> **创建时间**：2026-03-26  
> **作者**：来合火

---

## 📦 发布准备完成

本地仓库已准备就绪，位于：
```
/Users/laihehuo/.openclaw/workspace-main/skills/knowledge-collector-publish/
```

### 仓库结构
```
knowledge-collector-publish/
├── SKILL.md          # 技能主文档
├── README.md         # 使用说明
├── LEARN.md          # 学习指南
├── package.json      # npm 包配置
├── LICENSE           # MIT 许可证
└── .gitignore        # Git 忽略文件
```

---

## 🚀 发布方式

### 方式 1：使用 GitHub CLI（推荐）

```bash
# 1. 登录 GitHub
cd /Users/laihehuo/.openclaw/workspace-main/skills/knowledge-collector-publish
gh auth login

# 2. 创建仓库并推送
gh repo create jiebao360/knowledge-collector --public --source=. --remote=origin --push
```

### 方式 2：手动创建 GitHub 仓库

```bash
# 1. 访问 https://github.com/new
# 2. 填写以下信息：
#    - Repository name: knowledge-collector
#    - Description: Knowledge Collector — 通用知识管理技能
#    - Visibility: Public
#    - 不要勾选 "Add a README file"
# 3. 点击 "Create repository"

# 4. 推送代码
cd /Users/laihehuo/.openclaw/workspace-main/skills/knowledge-collector-publish
git remote add origin https://github.com/jiebao360/knowledge-collector.git
git branch -M main
git push -u origin main
```

### 方式 3：使用 GITHUB_TOKEN

```bash
# 1. 获取 GitHub Token
#    访问 https://github.com/settings/tokens
#    创建新 token，勾选 repo 权限

# 2. 设置环境变量
export GITHUB_TOKEN=your_token_here

# 3. 推送
cd /Users/laihehuo/.openclaw/workspace-main/skills/knowledge-collector-publish
git push -u origin main
```

---

## 📋 Clawhub 发布（OpenClaw 技能市场）

GitHub 仓库创建完成后，可以发布到 Clawhub 技能市场：

### 步骤 1：准备 clawhub.json

```json
{
  "name": "knowledge-collector",
  "version": "2.0.0",
  "description": "通用知识管理技能，让所有龙虾都能收藏外部内容、搭建知识库、检索历史收藏、基于收藏二创",
  "author": "来合火",
  "license": "MIT",
  "repository": "https://github.com/jiebao360/knowledge-collector",
  "keywords": ["knowledge", "collector", "bookmark", "library", "content"],
  "main": "SKILL.md"
}
```

### 步骤 2：发布到 Clawhub

```bash
# 安装 clawhub CLI（如果未安装）
npm install -g clawhub

# 登录 Clawhub
clawhub login

# 发布技能
cd /Users/laihehuo/.openclaw/workspace-main/skills/knowledge-collector-publish
clawhub publish
```

---

## 📊 发布清单

### 发布前检查
- [ ] SKILL.md 内容完整
- [ ] README.md 包含使用说明
- [ ] LEARN.md 包含学习指南
- [ ] package.json 配置正确
- [ ] LICENSE 文件存在
- [ ] .gitignore 配置正确

### 发布后检查
- [ ] GitHub 仓库创建成功
- [ ] 所有文件已推送
- [ ] 仓库可见性为 Public
- [ ] README 在 GitHub 上正确显示
- [ ] Clawhub 发布成功（可选）

---

## 🔗 发布后链接

### GitHub 仓库
- URL: https://github.com/jiebao360/knowledge-collector
- 安装命令：`npx skills add jiebao360/knowledge-collector -g -y`

### Clawhub 技能页（发布后）
- URL: https://clawhub.ai/jiebao360/knowledge-collector
- 安装命令：`clawhub install jiebao360/knowledge-collector`

---

## 📝 版本发布说明

### v2.0.0（2026-03-26）

**新功能**：
- 🎉 整合 knowledge-base-builder 和 content-collector 为一个通用技能
- 🦞 所有 27 只龙虾都可以学习使用
- 📚 支持飞书/本地两种知识库存储方式
- 🖼️ 自动提取文章插图（架构图/流程图/数据图）
- 📊 >1000 字文章自动生成 Mermaid 概览图
- 🔗 Obsidian 同步支持

**改进**：
- 简化调用接口，统一 action 参数
- 优化分类规则，支持 5 类内容
- 增强检索功能，支持项目关联检索
- 完善学习指南，所有龙虾可学习

**兼容性**：
- 向下兼容 v1.0.0 配置
- 原有收藏内容自动迁移

---

## 👥 维护者

- **作者**：来合火
- **GitHub**：https://github.com/jiebao360
- **OpenID**：ou_995935d46da42f3847a5c8caa536353c

---

_最后更新：2026-03-26_
