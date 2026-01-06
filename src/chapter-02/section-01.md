# 2.1 工具全景图

> *"知己知彼，百战不殆。"*

---

## 当前的工具生态

2025 年初，AI 编程工具的生态已经相当丰富。为了帮助你建立整体认知，我先画一张全景图：

```mermaid
graph TB
    subgraph ide[IDE 集成类]
        cursor[Cursor]
        copilot[GitHub Copilot]
        windsurf[Windsurf]
        augment[Augment]
    end

    subgraph cli[CLI 命令行类]
        claude_code[Claude Code]
        codex_cli[Codex CLI]
        gemini_cli[Gemini CLI]
        iflow[iFlow]
        aider[Aider]
    end

    subgraph web[Web 界面类]
        chatgpt[ChatGPT]
        claude_web[Claude.ai]
        v0[v0.dev]
        bolt[Bolt.new]
    end

    subgraph local[本地部署类]
        ollama[Ollama]
        lmstudio[LM Studio]
        continue[Continue]
    end
```

### 四大类工具

| 类型 | 代表工具 | 特点 | 适合场景 |
|:---|:---|:---|:---|
| IDE 集成 | Cursor, Copilot | 与编辑器深度集成 | 日常开发 |
| CLI 命令行 | Claude Code, Codex | 灵活、可脚本化 | 项目级任务 |
| Web 界面 | ChatGPT, Claude.ai | 无需安装、易上手 | 快速问答、原型 |
| 本地部署 | Ollama, LM Studio | 隐私、离线可用 | 敏感数据场景 |

---

## 我的选择标准

在众多工具中，我最终选择了以下几个作为主力：

- **Claude Code**：主力工具，能力最强
- **Gemini CLI**：免费备选，日常轻量任务
- **Codex CLI**：OpenAI 生态，特定场景使用
- **iFlow**：免费平替，预算有限时的选择

为什么是这几个？我的选择标准是：

### 标准一：CLI 优先

我更喜欢 CLI（命令行）工具，原因是：

```mermaid
graph LR
    A[CLI 工具] --> B[可脚本化]
    A --> C[资源占用低]
    A --> D[灵活性高]
    A --> E[可远程使用]
```

- **可脚本化**：可以和其他工具组合，自动化工作流
- **资源占用低**：不需要运行重量级 IDE
- **灵活性高**：可以在任何终端使用
- **可远程使用**：SSH 到服务器也能用

### 标准二：项目级理解能力

我需要工具能理解整个项目，而不只是当前文件。这意味着：

- 能读取项目中的多个文件
- 能理解文件之间的关系
- 能根据项目风格生成一致的代码

### 标准三：成本可控

作为个人学习，我不想花太多钱。所以：

- 优先考虑有免费额度的工具
- 付费工具要物有所值
- 有免费平替方案更好

### 标准四：社区活跃

工具的社区活跃度很重要：

- 遇到问题能找到解决方案
- 有持续的更新和改进
- 有丰富的使用经验可以参考

---

## 工具速览

在详细介绍每个工具之前，先给你一个速览表：

| 工具 | 开发商 | 模型 | 价格 | 我的评价 |
|:---|:---|:---|:---|:---|
| Claude Code | Anthropic | Claude 系列 | $20/月起 | ⭐⭐⭐⭐⭐ 主力 |
| Codex CLI | OpenAI | GPT 系列 | 按量付费 | ⭐⭐⭐⭐ 备选 |
| Gemini CLI | Google | Gemini 系列 | 免费额度 | ⭐⭐⭐⭐ 免费首选 |
| iFlow | 社区 | 多模型 | 免费 | ⭐⭐⭐ 平替方案 |

---

## 为什么不选其他工具

你可能会问：为什么不选 Cursor？为什么不选 Copilot？

### 关于 Cursor

Cursor 是一个很优秀的工具，但我没有选择它作为主力，原因是：

1. **IDE 绑定**：必须使用 Cursor 编辑器，我更习惯 VS Code
2. **资源占用**：作为 IDE，资源占用比 CLI 大
3. **灵活性**：不如 CLI 工具灵活

当然，如果你喜欢 IDE 集成的体验，Cursor 是很好的选择。

### 关于 GitHub Copilot

Copilot 更偏向"代码补全"，而不是"对话式编程"：

1. **交互方式**：主要是行内补全，不是对话
2. **上下文**：主要看当前文件，项目级理解较弱
3. **执行能力**：不能执行命令、创建文件

Copilot 适合作为日常编码的辅助，但不太适合氛围编程的工作流。

### 关于 Web 界面工具

ChatGPT、Claude.ai 这些 Web 工具：

1. **无法直接操作文件**：需要手动复制粘贴
2. **上下文有限**：不能读取整个项目
3. **效率较低**：来回切换窗口

它们适合快速问答和学习，但不适合实际的项目开发。

---

## 本节小结

> **核心观点**
>
> AI 编程工具可以分为 IDE 集成、CLI 命令行、Web 界面、本地部署四大类。我选择 CLI 工具作为主力，因为它们灵活、轻量、可脚本化。具体选择了 Claude Code（主力）、Gemini CLI（免费）、Codex CLI（备选）、iFlow（平替）。

接下来，我会详细介绍每个工具的安装和配置。让我们从 Claude Code 开始。

---

[← 上一节：1.5 阅读建议](../chapter-01/section-05.md) | [下一节：2.2 Claude Code →](./section-02.md)
