# 2.2 Claude Code

> *"Claude Code 是我目前的主力工具，它改变了我对 AI 编程的认知。"*

---

## 简介

Claude Code 是 Anthropic 公司推出的官方 CLI 工具，基于 Claude 系列模型。它不是一个简单的聊天工具，而是一个能够理解项目、执行命令、读写文件的"AI 开发助手"。

### 核心特点

```mermaid
graph TB
    A[Claude Code] --> B[项目级理解]
    A --> C[文件读写]
    A --> D[命令执行]
    A --> E[多轮对话]
    A --> F[上下文管理]
```

| 特点 | 说明 |
|:---|:---|
| 项目级理解 | 能读取整个项目的文件，理解代码结构 |
| 文件读写 | 可以直接创建、修改、删除文件 |
| 命令执行 | 可以运行 shell 命令，如 npm、git 等 |
| 多轮对话 | 支持连续对话，记住上下文 |
| 上下文管理 | 通过 CLAUDE.md 等文件管理项目上下文 |

---

## 安装步骤

### 前置要求

在安装 Claude Code 之前，请确保你的系统满足以下要求：

- **操作系统**：macOS、Linux 或 Windows（WSL）
- **Node.js**：版本 18 或更高
- **npm**：随 Node.js 一起安装

检查 Node.js 版本：

```bash
node --version
# 应该显示 v18.x.x 或更高
```

如果没有安装 Node.js，可以从 [nodejs.org](https://nodejs.org/) 下载安装。

### 安装命令

打开终端，执行以下命令：

```bash
npm install -g @anthropic-ai/claude-code
```

验证安装：

```bash
claude --version
```

如果显示版本号，说明安装成功。

### 首次配置

首次运行 Claude Code 需要进行身份验证：

```bash
claude
```

系统会提示你登录 Anthropic 账户。你可以选择：

1. **使用浏览器登录**：会打开浏览器进行 OAuth 认证
2. **使用 API Key**：如果你有 API Key，可以直接输入

> **提示**
>
> 如果你还没有 Anthropic 账户，需要先在 [console.anthropic.com](https://console.anthropic.com/) 注册。

---

## 订阅方案

Claude Code 的使用需要付费，有以下几种方案：

### 方案一：Claude Pro 订阅

- **价格**：$20/月
- **包含**：Claude.ai 网页版 + Claude Code
- **限制**：有使用量限制，但对个人学习足够

### 方案二：API 按量付费

- **价格**：按 token 计费
- **Claude 3.5 Sonnet**：输入 $3/百万 token，输出 $15/百万 token
- **Claude 3.5 Opus**：输入 $15/百万 token，输出 $75/百万 token

### 我的建议

对于初学者，我建议从 **Claude Pro 订阅** 开始：

- 价格固定，不用担心超支
- 包含网页版，可以两边配合使用
- 对于学习和小项目足够用

---

## 基础使用

### 启动 Claude Code

在项目目录下启动：

```bash
cd /path/to/your/project
claude
```

Claude Code 会自动扫描当前目录，建立项目上下文。

### 基本对话

启动后，你可以直接用自然语言和它对话：

```
你：这个项目是做什么的？

Claude：让我看看项目结构...
[读取文件]
这是一个 React 项目，主要功能是...
```

### 常用命令

Claude Code 支持一些特殊命令：

| 命令 | 功能 |
|:---|:---|
| `/help` | 显示帮助信息 |
| `/clear` | 清除当前对话 |
| `/compact` | 压缩对话历史，保留上下文 |
| `/init` | 初始化项目配置 |
| `/cost` | 显示当前会话的 token 消耗 |

### 文件操作示例

```
你：创建一个 utils/helper.js 文件，包含一个格式化日期的函数

Claude：好的，我[创建文件 utils/helper.js]

/**
 * 格式化日期
 * @param {Date} date - 日期对象
 * @param {string} format - 格式字符串
 * @returns {string} 格式化后的日期字符串
 */
export function formatDate(date, format = 'YYYY-MM-DD') {
  // ... 实现代码
}

文件已创建。
```

---

## CLAUDE.md 配置

CLAUDE.md 是 Claude Code 的核心配置文件，用于告诉 AI 关于项目的重要信息。

### 创建 CLAUDE.md

在项目根目录创建 `CLAUDE.md` 文件：

```bash
touch CLAUDE.md
```

### 基本结构

```markdown
# 项目说明

## 项目概述
这是一个 [项目类型]，用于 [主要功能]。

## 技术栈
- 前端：React + TypeScript
- 后端：Node.js + Express
- 数据库：PostgreSQL

## 目录结构
- `src/` - 源代码
- `tests/` - 测试文件
- `docs/` - 文档

## 编码规范
- 使用 ESLint + Prettier
- 组件使用函数式写法
- 变量命名使用 camelCase

## 重要说明
- 不要修改 `config/` 目录下的文件
- 所有 API 请求都要经过 `src/api/` 模块
- 敏感信息不要硬编码

## 当前任务
[在这里记录当前正在进行的任务]
```

### 为什么需要 CLAUDE.md

```mermaid
graph LR
    A[没有 CLAUDE.md] --> B[AI 需要猜测项目信息]
    B --> C[可能生成不一致的代码]

    D[有 CLAUDE.md] --> E[AI 了解项目背景]
    E --> F[生成符合规范的代码]
```

CLAUDE.md 的作用：

1. **提供项目背景**：让 AI 了解项目是做什么的
2. **统一编码风格**：确保生成的代码符合项目规范
3. **设置边界**：告诉 AI 哪些文件不能改
4. **记录进度**：跟踪当前的开发任务

---

## 进阶技巧

### 技巧一：使用 /init 初始化

首次在项目中使用 Claude Code 时，运行：

`bash
claude /init
```

它会自动分析项目结构，生成初始的 CLAUDE.md。

### 技巧二：分步骤执行

对于复杂任务，不要一次性提出所有需求：

```
# 不好的方式
你：创建一个完整的用户管理系统，包括注册、登录、权限管理...

# 好的方式
你：我们来创建用户管理系统。先从用户注册开始，创建注册表单组件。
[完成后]
你：很好，现在添加表单验证逻辑。
[完成后]
你：接下来创建注册 API 接口。
```

### 技巧三：让 AI 先理解再动手

```
你：在开始之前，先阅读 src/components/ 目录下的现有组件，
    了解项目的组件编写风格，然后再创建新组件。

Claude：好的，让我先看看现有的组件...
[读取文件]
我注意到项目使用了以下模式：
1. 函数式组件 + Hooks
2. Props 使用 TypeScript 接口定义
3. 样式使用 CSS Modules
...
现在我来按照这个风格创建新组件。
```

### 技巧四：善用 /compact

当对话变长时，使用 `/compact` 压缩历史：

```
你：/compact

Claude：已压缩对话历史，保留了关键上下文。
当前项目状态：
- 已完成：用户注册功能
- 进行中：用户登录功能
- 待开始：权限管理
```

---

## 常见问题

### Q1：安装时报错 "permission denied"

尝试使用 sudo（Linux/macOS）：

```bash
sudo npm install -g @anthropic-ai/claude-code
```

或者配置 npm 全局目录权限。

### Q2：登录时浏览器没有自动打开

手动复制终端显示的 URL，在浏览器中打开。

### Q3：响应速度很慢

可能的原因：
- 网络问题：检查网络连接
- 项目太大：使用 `.claudeignore` 排除不需要的文件
- 模型选择：Sonnet 比 Opus 快

### Q4：token 消耗太快

- 使用 `/compact` 压缩历史
- 避免让 AI 读取大文件
- 精简 CLAUDE.md 内容

---

## 本节小结

> **核心观点**
>
> Claude Code 是一个功能强大的 AI 编程助手，支持项目级理解、文件操作、命令执行。通过 CLAUDE.md 配置文件，可以让 AI 更好地理解项目背景。建议从 Claude Pro 订阅开始，逐步熟悉各项功能。

下一节，我们来看看 OpenAI 的 Codex CLI。

---

[← 上一节：2.1 工具全景图](./section-01.md) | [下一节：2.3 Codex CLI →](./section-03.md)
