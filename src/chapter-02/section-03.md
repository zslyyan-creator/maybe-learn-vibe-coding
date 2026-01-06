# 2.3 Codex CLI

> *"OpenAI 的 Codex CLI 是另一个强大的选择，特别是如果你已经在使用 OpenAI 的生态系统。"*

---

## 简介

Codex CLI 是 OpenAI 推出的命令行 AI 编程工具，基于 GPT 系列模型。它与 Claude Code 类似，都是面向项目级开发的 AI 助手。

### 核心特点

| 特点 | 说明 |
|:---|:---|
| GPT 模型 | 使用 GPT-4、GPT-4o 等模型 |
| 多模态 | 支持图片输入（如截图、设计稿） |
| 沙箱执行 | 代码在安全沙箱中执行 |
| 自动修复 | 遇到错误会自动尝试修复 |

### 与 Claude Code 的对比

```mermaid
graph TB
    subgraph claude[Claude Code]
        c1[Claude 模型]
        c2[更强的推理能力]
        c3[更长的上下文]
    end

    subgraph codex[Codex CLI]
        d1[GPT 模型]
        d2[多模态支持]
        d3[OpenAI 生态集成]
    end
```

---

## 安装步骤

### 前置要求

- **操作系统**：macOS、Linux 或 Windows
- **Node.js**：版本 18 或更高
- **OpenAI 账户**：需要有 API 访问权限

### 安装命令

```bash
npm install -g @openai/codex
```

验证安装：

```bash
codex --version
```

### 配置 API Key

Codex CLI 需要 OpenAI API Key：

```bash
# 方式一：环境变量
export OPENAI_API_KEY="your-api-key-here"

# 方式二：配置文件
codex config set api_key "your-api-key-here"
```

> **提示**
>
> API Key 可以在 [platform.openai.com](https://platform.openai.com/api-keys) 获取。

---

## 费用说明

Codex CLI 采用按量付费模式：

| 模型 | 输入价格 | 输出价格 |
|:---|:---|:---|
| GPT-4o | $2.50/百万 token | $10/百万 token |
| GPT-4o-mini | $0.15/百万 token | $0.60/百万 token |
| GPT-4 Turbo | $10/百万 token | $30/百万 token |

### 成本控制建议

1. **日常任务用 GPT-4o-mini**：便宜且速度快
2. **复杂任务用 GPT-4o**：能力更强
3. **设置消费限额**：在 OpenAI 后台设置月度限额

---

## 基础使用

### 启动 Codex

```bash
cd /path/to/your/project
codex
```

### 基本对话

```
你：分析这个项目的结构

Codex：让我查看项目文件...
[扫描目录]
这是一个 Python 项目，结构如下：
- src/：源代码目录
- tests/：测试目录
- requirements.txt：依赖文件
...
```

### 常用参数

```bash
# 指定模型
codex --model gpt-4o

# 自动确认模式（危险，谨慎使用）
codex --yolo

# 指定工作目录
codex --cwd /path/to/project
```

---

## 特色功能

### 功能一：多模态输入

Codex 支持图片输入，这在某些场景下很有用：

```
你：[粘贴设计稿截图]
    根据这个设计稿，创建对应的 HTML/CSS

Codex：我看到这是一个登录页面的设计，包含：
- 顶部 Logo
- 用户名输入框
- 密码输入框
- 登录按钮
让我来实现...
```

### 功能二：自动错误修复

当代码执行出错时，Codex 会自动尝试修复：

```
Codex：[执行代码]
出现错误：ModuleNotFoundError: No module named 'requests'

自动修复：安装缺失的依赖
[执行] pip install rs

重新运行...
成功！
```

### 功能三：沙箱执行

代码在隔离的沙箱环境中执行，更安全：

```mermaid
graph LR
    A[你的代码] --> B[沙箱环境]
    B --> C[执行结果]
    B -.-> D[不影响主系统]
```

---

## AGENTS.md 配置

类似于 Claude Code 的 CLAUDE.md，Codex 使用 AGENTS.md 作为项目配置文件：

```markdown
# Project Configuration

## Overview
This is a web application for task management.

## Tech Stack
- Frontend: Vue.js 3
- Backend: FastAPI
- Database: SQLite

## Coding Standards
- Use type hints in Python
- Follow PEP 8 style guide
- Write docstrings for all functions

## Important Notes
- Do not modify files in `config/` directory
- All API endpoints should be documented
```

---

## 使用场景建议

### 适合使用 Codex 的场景

1. **已有 OpenAI 订阅**：充分利用现有资源
2. **需要多模态**：处理设计稿、截图等
3. **Python 项目**：GPT 对 Python 的支持很好
4. **快速原型**：自动修复功能加速迭代

### 不太适合的场景

1. **长上下文项目**：Claude 的上下文更长
2. **复杂推理任务**：Claude 的推理能力更强
3. **预算有限**：按量付费可能超支

---

## 常见问题

### Q1：API Key 无效

检查：
- Key 是否正确复制（没有多余空格）
- 账户是否有余额
- Key 是否有相应权限

### Q2：响应很慢

可能原因：
- 使用了较慢的模型（如 GPT-4）
- 网络问题
- OpenAI 服务繁忙

解决：尝试使用 GPT-4o-mini，或稍后重试。

### Q3：费用超出预期

建议：
- 在 OpenAI 后台设置消费限额
- 使用 `codex --model gpt-4o-mini` 降低成本
- 定期检查使用量

---

## 本节小结

> **核心观点**
>
> Codex CLI 是 OpenAI 生态中的 AI 编程工具，特点是多模态支持和自动错误修复。采用按量付费，适合已有 OpenAI 订阅或需要处理图片输入的场景。

下一节，我们来看看 Google 的免费选择：Gemini CLI。

---

[← 上一节：2.2 Claude Code](./section-02.md) | [下一节：2.4 Gemini CLI →](./section-04.md)
