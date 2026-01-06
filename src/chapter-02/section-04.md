# 2.4 Gemini CLI

> *"免费的午餐确实存在——至少在 Google 这里。"*

---

## 简介

Gemini CLI 是 Google 推出的命令行 AI 工具，基于 Gemini 系列模型。它最大的优势是：**免费额度相当慷慨**。

对于预算有限的学习者来说，Gemini CLI 是一个很好的起点。

### 核心特点

| 特点 | 说明 |
|:---|:---|
| 免费额度 | 每天有免费使用额度 |
| Gemini 模型 | 使用 Gemini Pro、Gemini Flash 等 |
| Google 集成 | 与 Google 服务深度集成 |
| 多模态 | 支持图片、文档等输入 |

---

## 安装步骤

### 前置要求

- **操作系统**：macOS、Linux 或 Windows
- **Node.js**：版本 18 或更高
- **Google 账户**：需要登录 Google 账户

### 安装命令

```bash
npm install -g @google/gemini-cli
```

或者使用官方推荐的方式：

```bash
npx @google/gemini-cli
```

验证安装：

```bash
gemini --version
```

### 身份验证

首次使用需要登录 Google 账户：

```bash
gemini auth login
```

会打开浏览器进行 OAuth 认证。

---

## 免费额度说明

Gemini CLI 的免费额度政策（截至 2025 年初）：

| 模型 | 免费额度 | 超出后价格 |
|:---|:---|:---|
| Gemini Flash | 每分钟 15 次请求 | $0.075/百万 token |
| Gemini Pro | 每分钟 2 次请求 | $1.25/百万 token |

### 免费额度够用吗？

对于个人学习和小项目：**基本够用**。

```mermaid
graph LR
    A[日常学习] --> B[Gemini Flash]
    B --> C[免费额度足够]

    D[复杂项目] --> E[可能需要付费]
    E --> F[或配合其他工具]
```

我的建议：
- 日常练习和学习：用 Gemini CLI
- 重要项目：用 Claude Code 或 Codex

---

## 基础使用

### 启动 Gemini CLI

```bash
cd /path/to/your/project
gemini
```

### 基本对话

```
你：帮我分析这个 Python 文件的功能

Gemini：让我看看这个文件...
[读取文件]
这个文件实现了一个数据处理管道，主要功能包括：
1. 从 CSV 读取数据
2. 数据清洗和转换
3. 输出到数据库
...
```

### 常用命令

| 命令 | 功能 |
|:---|:---|
| `gemini chat` | 启动交互式对话 |
| `gemini run` | 执行单次任务 |
| `gemini auth` | 管理身份验证 |
| `gemini config` | 配置设置 |

### 指定模型

```bash
# 使用 Gemini Flash（更快、免费额度更多）
gemini --model gemini-flash

# 使用 Gemini Pro（更强）
gemini --model gemini-pro
```

---

## 特色功能

### 功能一：与 Google 服务集成

Gemini CLI 可以访问 Google 的各种服务：

```
你：搜索一下 "Python async best practices" 的最新文章

Gemini：[使用 Google 搜索]
找到以下相关文章：
1. "Async Python in 2025" - ...
2. "Best Practices for asyncio" - ...
...
```

### 功能二：文档理解

可以直接分析 Google Docs、PDF 等文档：

```
你：分析这个 PDF 文档的主要内容
[上传 PDF]

Gemini：这是一份技术规格文档，主要内容包括：
- 系统架构设计
- API 接口定义
- 数据库 schema
...
```

### 功能三：代码解释

Gemini 对代码解释做得不错：

```
你：解释这段代码的作用，用简单的语言

Gemini：这段代码做了以下事情：
1. 首先，它创建了一个空的列表来存储结果
2. 然后，它遍历输入的每个元素
3. 对每个元素，它检查是否满足条件
4. 如果满足，就添加到结果列表
5. 最后返回结果列表

简单来说，这是一个"过滤器"，只保留符合条件的元素。
```

---

## GEMINI.md 配置

类似其他工具，Gemini CLI 也支持项目配置文件：

```markdown
# Gemini Project Configuration

## Project Info
- Name: My Awesome Project
- Type: Web Application
- Language: TypeScript

## Context
This project is a task management application with the following features:
- User authentication
- Task CRUD operations
- Team collaboration

## Preferences
- Explain code in simple terms
- Use TypeScript strict mode
- Follow Airbnb style guide
```

---

## 使用场景建议

### 最适合的场景

1. **学习和练习**：免费额度足够日常学习
2. **代码解释**：Gemini 的解释能力不错
3. **文档处理**：与 Google Docs 集成方便
4. **快速问答**：简单问题快速得到答案

### 不太适合的场景

1. **大型项目开发**：免费额度可能不够
2. **复杂代码生成**：能力不如 Claude/GPT-4
3. **需要稳定性**：免费服务可能有波动

---

## 与其他工具配合

我的日常工作流是这样的：

```mermaid
graph TB
    A[任务类型] --> B{复杂度?}
    B -->|简单| C[Gemini CLI]
    B -->|中等| D[Codex CLI]
    B -->|复杂| E[Claude Code]

    C --> F[免费完成]
    D --> G[按量付费]
    E --> H[订阅使用]
```

**具体分工**：

| 任务 | 工具选择 | 原因 |
|:---|:---|:---|
| 代码解释 | Gemini | 免费、够用 |
| 简单脚本 | Gemini | 免费、快速 |
| 中等功能 | Codex | 能力更强 |
| 复杂项目 | Claude | 最强能力 |

---

## 常见问题

### Q1：登录失败

检查：
- 网络是否能访问 Google 服务
- 浏览器是否允许弹窗
- 尝试清除浏览器缓存后重试

### Q2：免费额度用完了

选项：
- 等待额度刷新（通常每天刷新）
- 切换到其他工具
- 升级到付费方案

### Q3：响应质量不如预期

建议：
- 尝试使用 Gemini Pro 而不是 Flash
- 提供更详细的上下文
- 对于复杂任务，考虑使用 Claude Code

---

## 本节小结

> **核心观点**
>
> Gemini CLI 是 Google 提供的免费 AI 编程工具，免费额度慷慨，适合学习和日常轻量任务。虽然能力不如 Claude 和，但作为免费工具已经相当不错。建议与其他工具配合使用。

下一节，我们来看看另一个免费选择：iFlow。

---

[← 上一节：2.3 Codex CLI](./section-03.md) | [下一节：2.5 iFlow：平民的选择 →](./section-05.md)
