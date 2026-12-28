# DeepSeek Skills

<div align="center">

[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](./LICENSE)

</div>

一套为 [DeepSeek Harness](https://github.com/deepseek-ai) 设计的可扩展 Skill 集合，通过模块化指令提升 AI 对话与开发效率。

---

## 📦 内置 Skills

### `chat-polisher` — 对话智能润色

在 AI 对话中自动润色用户的输入，将口语化、模糊或简短的表达转化为**结构清晰、意图明确、细节充分**的高质量提示词。

**适用场景：**
- 简短模糊的提问（如"帮我写个方案"）
- 口语化/随意表达（如"那个bug你帮我看看"）
- 缺少关键细节（未说明格式、场景等）
- 存在歧义需要澄清

**效果预览：**

| 原始输入 | 润色后 |
|---------|--------|
| 帮我写个方案 | 请帮我撰写一份项目方案，包含：项目背景与目标、实施方案与步骤、预期成果与评估标准、时间规划与资源需求。请告诉我这是什么类型的项目？目标受众是谁？ |
| 那段代码有个bug你帮我看看 | 我在调试一段代码时遇到了错误，请你帮我排查问题：<br>**语言/框架**：{待补充}<br>**错误现象**：{待补充具体报错信息}<br>**代码片段**：```{语言}\n{粘贴代码}\n```\n请指出问题所在并提供修复方案。 |
| 翻译这段文字 | 请将以下内容从中文翻译为英文：<br>**原文**：{粘贴原文}<br>**要求**：<br>- 保留专业术语的准确表达<br>- 适配目标场景的语气风格<br>- 必要时提供翻译备注说明 |

[📖 查看完整文档](./chat-polisher/SKILL.md)

---

### `code-research` — 编码前 GitHub 调研

在编写代码前，自动在 GitHub 上搜索相关开源项目，获取参考和灵感，避免重复造轮子。

**适用场景：**
- 需要编写代码或实现新功能
- 开始新的编码任务
- 构建可能有现成方案的功能

**工作流程：**
1. **分析任务** — 提取关键技术概念
2. **搜索 GitHub** — 使用 `web_search` 查找相关项目
3. **评估结果** — 根据 Stars、提交活跃度、README 质量筛选
4. **提取洞察** — 记录架构模式、技术栈、设计决策
5. **开始实现** — 基于调研结果编写代码

[📖 查看完整文档](./code-research/SKILL.md)

---

### `code-runner-fix` — 写完即跑，遇错即修

写完代码后**自动运行**，遇到错误时将问题列为编号列表，**依次修复**直到代码成功运行。支持 Python / Node.js / Go / Rust / Java / Shell 等多种语言。

**适用场景：**
- 编写脚本后需要验证能否正常运行
- 调试报错的代码，一次性收集所有错误后统一修复
- 确保代码从写完到跑通全流程闭环

**工作流程：**
1. **写代码** — 根据需求写出完整可运行的代码
2. **运行代码** — 自动选择对应语言的运行命令
3. **收集所有错误** — 整理成编号表格（类型 / 描述 / 位置 / 原始信息）
4. **依次修复** — 从 #1 开始逐个解决所有问题
5. **验证循环** — 重新运行，超过 3 轮未解决则停止并报告

[📖 查看完整文档](./code-runner-fix/SKILL.md)

---

## 🚀 快速开始

### 本地使用

将本仓库克隆到本地，SKILL.md 文件会被 DeepSeek Harness 自动识别：

```bash
git clone https://github.com/tanle-mtr/deepseek-skills.git
cd deepseek-skills
```

### 添加新 Skill

每个 Skill 是一个独立目录，包含一个 `SKILL.md` 文件：

```
skill/
├── chat-polisher/
│   └── SKILL.md      # 必要：Skill 定义文件
├── code-research/
│   └── SKILL.md
├── code-runner-fix/
│   └── SKILL.md
└── your-skill/
    └── SKILL.md      # 创建新 Skill
```

**SKILL.md 模板：**

```markdown
---
name: your-skill-name
description: 用一句话描述这个 skill 的功能
whenToUse: 触发此 skill 的中文描述
---

# Your Skill Name

## Purpose
{功能描述}

## How to Use
{使用步骤}
```

---

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

### 贡献流程

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

### 编写 Skill

- 保持 SKILL.md 简洁清晰
- 提供实用的示例
- 确保 instructions 可直接被执行

---

## 💖 支持作者

如果这个项目对你有帮助，欢迎请我喝杯咖啡！

<div align="center">
  <img src="sponsor.png" alt="赞助二维码" width="200" />
  <p><small>微信/支付宝收款码</small></p>
</div>

---

## 📄 License

[MIT License](./LICENSE)

---

## 🔗 相关链接

- [DeepSeek Harness](https://github.com/deepseek-ai)
- [GitHub 仓库](https://github.com/tanle-mtr/deepseek-skills)
