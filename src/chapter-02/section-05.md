# 2.5 iFlow：平民的选择

> *"不是每个人都能负担得起每月 $20 的订阅，但每个人都应该有机会尝试氛围编程。"*

---

## 简介

iFlow 是一个社区驱动的 AI 编程工具，它的核心理念是：**让每个人都能免费使用 AI 编程**。

它类似于 Gemini CLI，但有一些独特的优势：

- 完全免费
- 支持多种模型
- 社区维护，持续更新

### 为什么叫"平民的选择"

| 工具 | 月费用 | 适合人群 |
|:---|:---|:---|
| Claude Code | $20+ | 专业开发者、有预算 |
| Codex CLI | 按量付费 | 已有 OpenAI 订阅 |
| Gemini CLI | 免费（有限额） | 轻量使用 |
| iFlow | 完全免费 | 学生、预算有限者 |

---

## 安装步骤

> **说明**
>
> iFlow 的具体安装方式可能会随版本更新而变化。以下是截至本书写作时的安装方法，请以官方文档为准。

### 前置要求

- **操作系统**：macOS、Linux 或 Windows
- **Python**：版本 3.8 或更高（部分版本需要）
- **Node.js**：版本 18 或更高（部分版本需要）

### 安装方式

```bash
# 方式一：通过 pip 安装（如果是 Python 版本）
pip install iflow-cli

# 方式二：通过 npm 安装（如果是 Node 版本）
npm install -g iflow-cli

# 方式三：直接下载二进制文件
# 从官方 GitHub Release 页面下载
```

### 验证安装

```bash
iflow --version
```

### 首次配置

iFlow 通常需要配置模型来源：

```bash
iflow config
```

根据提示选择：
- 使用的模型提供商
- API 端点（如果使用自定义端点）
- 其他偏好设置

---

## 核心特点

### 特点一：多模型支持

iFlow 支持接入多种模型：

```mermaid
graph TB
    A[iFlow] --> B[OpenAI 兼容 API]
    A --> C[本地模型]
    A --> D[其他云服务]

    B --> B1[GPT 系列]
    B --> B2[Claude 兼容]
    C --> C1[Ollama]
    C --> C2[LM Studio]
```

这意味着你可以：
- 使用免费的 API 端点
- 连接本地运行的模型
- 灵活切换不同的模型

### 特点二：轻量级

iFlow 的设计理念是轻量：

- 安装包小
- 资源占用低
- 启动速度快

### 特点三：社区驱动

作为开源项目：
- 持续有社区贡献
- 问题反馈响应快
- 功能更新频繁

---

## 基础使用

### 启动 iFlow

```bash
cd /path/to/your/project
iflow
```

### 基本对话

```
你：帮我写一个读取 JSON 文件的 Python 函数

iFlow：好的，这是一个读取 JSON 文件的函数：

```python
import json
from pathlib import Path

def read_json(file_path: str) -> dict:
    """
    读取 JSON 文件并返回字典

    Args:
        file_path: JSON 文件路径

    Returns:
        解析后的字典
    """
    path = Path(file_path)
    if not path.exists():
        raise FileNotFoundError(f"文件不存在: {file_path}")

    with open(path, 'r', encoding='utf-8') as f:
        return json.load(f)
```

需要我代码吗？
```

### 常用命令

| 命令 | 功能 |
|:---|:---|
| `iflow chat` | 启动对话模式 |
| `iflow config` | 配置设置 |
| `iflow models` | 查看可用模型 |
| `iflow help` | 显示帮助 |

---

## 配置技巧

### 连接免费 API

iFlow 的一大优势是可以连接各种免费的 API 端点：

```yaml
# iflow 配置示例
model:
  provider: openai-compatible
  endpoint: https://free-api-endpoint.example.com
  model: gpt-3.5-turbo
```

> **警告**
>
> 使用第三方 API 端点时，请注意：
> - 不要传输敏感数据
> - 了解服务的隐私政策
> - 免费服务可能不稳定

### 连接本地模型

如果你有本地运行的模型（如通过 Ollama）：

```yaml
model:
  provider: ollama
  endpoint: http://localhost:11434
  model: codellama
```

这样可以：
- 完全免费使用
- 数据不出本地
- 不受网络限制

---

## 使用场景

### 最适合的场景

1. **学习入门**：零成本开始学习氛围编程
2. **简单任务**：写小脚本、解释代码
3. **隐私敏感**：配合本地模型使用
4. **网络受限**：可以使用本地模型

### 局限性

1. **能力上限**：取决于接入的模型
2. **稳定性**：免费服务可能不稳定
3. **功能完整性**：可能不如商业工具完善

---

## 与其他工具的配合

我的建议是把 iFlow 作为"备用工具"：

```mermaid
graph TB
    A[日常工作] --> B{预算情况}
    B -->|有预算| C[Claude Code 主力]
    B -->|预算有限| D[Gemini CLI 主力]
    B -->|零预算| E[iFlow 主力]

    C --> F[iFlow 备用]
    D --> F
```

**具体策略**：

| 情况 | 策略 |
|:---|:---|
| 有订阅 | Claude Code 为主，iFlow 做简单任务 |
| 免费用户 | Gemini CLI 为主，iFlow 做补充 |
| 完全免费 | iFlow + 本地模型 |

---

## 常见问题

### Q1：连接不上 API

检查：
- 网络是否正常
- API 端点是否正确
- 端点是否还在服务

### Q2：响应质量差

可能原因：
- 使用的模型能力有限
- 尝试切换到更强的模型
- 提供更详细的上下文

### Q3：如何找到免费 API

建议：
- 关注相关社区和论坛
- 注意免费 API 的使用条款
- 不要过度依赖单一免费服务

---

## 本节小结

> **核心观点**
>
> iFlow 是一个免费的 AI 编程工具，支持多种模型接入，适合预算有限的学习者。虽然能力取决于接入的模型，但作为入门和备用工具是很好的选择。

下一节，我们来做一个工具对比，帮助你做出最终选择。

---

[← 上一节：2.4 Gemini CLI](./section-04.md) | [下一节：2.6 工具对比与选择建议 →](./section-06.md)
