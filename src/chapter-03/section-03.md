# 3.3 常用命令速查

> *"熟练掌握常用命令，可以大大提升工作效率。"*

---

## Claude Code 命令速查

### 基础命令

| 命令 | 功能 | 示例 |
|:---|:---|:---|
| `claude` | 启动 Claude Code | `claude` |
| `claude --help` | 显示帮助 | `claude --help` |
| `claude --version` | 显示版本 | `claude --version` |

### 会话内命令

| 命令 | 功能 | 说明 |
|:---|:---|:---|
| `/help` | 显示帮助 | 查看所有可用命令 |
| `/clear` | 清除对话 | 开始新的对话，不保留历史 |
| `/compact` | 压缩历史 | 保留上下文摘要，释放 token |
| `/cost` | 显示消耗 | 查看当前会话的 token 使用量 |
| `/init` | 初始化项目 | 生成 CLAUDE.md 配置文件 |
| `/rewind` | 回退操作 | 撤销最近的文件修改 |
| `/diff` | 显示差异 | 查看文件修改的 diff |

### 快捷键

| 快捷键 | 功能 |
|:---|:---|
| `Ctrl+C` | 中断当前操作 |
| `Ctrl+D` | 退出 Claude Code |
| `↑` / `↓` | 浏览历史输入 |
| `Tab` | 自动补全 |
| `Shift+Tab` | 切换到 Plan 模式 |

### 启动参数

```bash
# 指定工作目录
claude --cwd /path/to/project

# 跳过权限确认（危险）
claude --dangerously-skip-permissions

# 使用特定模型
claude --model claude-3-opus

# 静默模式
claude --quiet
```

---

## Codex CLI 命令速查

### 基础命令

| 命令 | 功能 | 示例 |
|:---|:---|:---|
| `codex` | 启动 Codex | `codex` |
| `codex --help` | 显示帮助 | `codex --help` |
| `codex config` | 配置管理 | `codex config set api_key xxx` |

### 会话内命令

| 命令 | 功能 |
|:---|:---|
| `/help` | 显示帮助 |
| `/clear` | 清除对话 |
| `/model` | 切换模型 |
| `/exit` | 退出 |

### 启动参数

```bash
# 指定模型
codex --model gpt-4o

# 自动确认模式（危险）
codex --yolo

# 指定工作目录
codex --cwd /path/to/project

# 单次执行
codex run "创建一个 hello world 程序"
```

---

## Gemini CLI 命令速查

### 基础命令

| 命令 | 功能 | 示例 |
|:---|:---|:---|
| `gemini` | 启动 Gemini CLI | `gemini` |
| `gemini chat` | 交互式对话 | `gemini chat` |
| `gemini auth` | 身份验证 | `gemini auth login` |
| `gemini config` | 配置管理 | `gemini config` |

### 会话内命令

| 命令 | 功能 |
|:---|:---|
| `/help` | 显示帮助 |
| `/clear` | 清除对话 |
| `/model` | 切换模型 |
| `/quit` | 退出 |

### 启动参数

```bash
# 使用 Gemini Flash（更快）
gemini --model gemini-flash

# 使用 Gemini Pro（更强）
gemini --model gemini-pro

# 单次执行
gemini run "解释这段代码的作用"
```

---

## iFlow 命令速查

### 基础命令

| 命令 | 功能 | 示例 |
|:---|:---|:---|
| `iflow` | 启动 iFlow | `iflow` |
| `iflow chat` | 交互式对话 | `iflow chat` |
| `iflow config` | 配置管理 | `iflow config` |
| `iflow models` | 查看可用模型 | `iflow models` |

### 配置命令

```bash
# 设置模型提供商
iflow config set provider openai-compatible

# 设置 API 端点
iflow config set endpoint https://api.example.com

# 设置模型
iflow config set model gpt-3.5-turbo
```

---

## 通用技巧

### 技巧一：命令组合

```bash
# 在特定目录启动，使用特定模型
claude --cwd ~/projects/myapp --model claude-3-sonnet
```

### 技巧二：别名设置

在 `~/.bashrc` 或 `~/.zshrc` 中添加：

```bash
# Claude Code 别名
alias cc="claude"
alias ccp="claude --cwd ~/projects"

# Gemini CLI 别名
alias gm="gemini"
alias gmf="gemini --model gemini-flash"

# 快速启动项目
alias myproject="cd ~/projects/myapp && claude"
```

### 技巧三：环境变量

```bash
# 设置默认模型
export CLAUDE_MODEL="claude-3-sonnet"
export OPENAI_MODEL="gpt-4o"

# 设置 API Key（不推荐明文，仅示例）
export ANTHROPIC_API_KEY="your-key"
export OPENAI_API_KEY="your-key"
```

---

## 命令对照表

| 功能 | Claude Code | Codex CLI | Gemini CLI |
|:---|:---|:---|:---|
| 启动 | `claude` | `codex` | `gemini` |
| 帮助 | `/help` | `/help` | `/help` |
| 清除对话 | `/clear` | `/clear` | `/clear` |
| 压缩历史 | `/compact` | - | - |
| 回退 | `/rewind` | - | - |
| 退出 | `Ctrl+D` | `/exit` | `/quit` |
| 切换模型 | `--model` | `/model` | `/model` |

---

## 本节小结

> **核心观点**
>
> 熟练掌握常用命令可以大大提升效率。建议：
> 1. 记住最常用的 5-10 个命令
> 2. 设置别名简化输入
> 3. 打印一份速查表放在手边
>
> 完整的命令参考请见附录 B。

下一节，我们来设计高效的工作流。

---

[← 上一节：3.2 上下文管理](./section-02.md) | [下一节：3.4 工作流设计 →](./section-04.md)
