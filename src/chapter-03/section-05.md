# 3.5 我的个人配置

> *"分享我的配置，希望能给你一些参考。"*

---

## 终端环境

### Shell 配置

我使用 Zsh + Oh My Zsh，以下是相关配置：

```bash
# ~/.zshrc

# Oh My Zsh 配置
export ZSH="$HOME/.oh-my-zsh"
ZSH_THEME="robbyrussell"
plugins=(git node npm python docker)

source $ZSH/oh-my-zsh.sh

# ========== AI 工具别名 ==========

# Claude Code
alias cc="claude"
alias ccs="claude --model claude-3-sonnet"
alias cco="claude --model claude-3-opus"

# Gemini CLI
alias gm="gemini"
alias gmf="gemini --model gemini-flash"
alias gmp="gemini --model gemini-pro"

# 快速进入项目并启动 Claude
function ccproject() {
    cd ~/projects/$1 && claude
}

# ========== 环境变量 ==========

# API Keys（建议使用更安全的方式管理）
export ANTHROPIC_API_KEY="your-key-here"
export OPENAI_API_KEY="your-key-here"

# 默认编辑器
export EDITOR="code"

# ========== 实用函数 ==========

# 快速创建新项目并初始化
function newproject() {
    mkdir -p ~/projects/$1
    cd ~/projects/$1
    git init
    touch CLAUDE.md README.md
    echo "# $1" > README.md
    echo "# $1 项目配置" > CLAUDE.md
    claude /init
}

# 备份当前项目
function backup() {
    local project_name=$(basename $(pwd))
    local backup_dir=~/backups/$project_name
    local timestamp=$(date +%Y%m%d_%H%M%S)
    mkdir -p $backup_dir
    tar -czf $backup_dir/${timestamp}.tar.gz --exclude=node_modules --exclude=.git .
    echo "备份完成: $backup_dir/${timestamp}.tar.gz"
}
```

### 终端工具

我使用的终端工具：

| 工具 | 用途 | 安装 |
|:---|:---|:---|
| Warp | 主力终端 | 官网下载 |
| tmux | 会话管理 | `brew install tmux` |
| fzf | 模糊搜索 | `brew install fzf` |
| bat | 代码高亮 | `brew install bat` |
| eza | 更好的 ls | `brew install eza` |

---

## VS Code 配置

### 推荐扩展

```json
// 我常用的扩展
{
    "recommendations": [
        "ms-python.python",
        "dbaeumer.vscode-eslint",
        "esbenp.prettier-vscode",
        "bradlc.vscode-tailwindcss",
        "lokalise.i18n-ally",
        "gruntfuggly.todo-tree",
        "eamodio.gitlens",
        "usernamehw.errorlens",
        "christian-kohler.path-intellisense"
    ]
}
```

### 设置

```json
// settings.json
{
    // 编辑器
    "editor.fontSize": 14,
    "editor.tabSize": 2,
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "esbenp.prettier-vscode",

    // 终端
    "terminal.integrated.fontSize": 13,
    "terminal.integrated.defaultProfile.osx": "zsh",

    // 文件
    "files.autoSave": "onFocusChange",
    "files.exclude": {
        "**/node_modules": true,
        "**/.git": true,
        "**/dist": true
    },

    // Git
    "git.autofetch": true,
    "git.confirmSync": false
}
```

---

## CLAUDE.md 模板

这是我常用的 CLAUDE.md 模板：

```markdown
# [项目名称]

## 重要提示
在开始任何工作之前，请先阅读：
- memory-bank/@architecture.md（系统架构）
- memory-bank/@conventions.md（编码规范）
- memory-bank/@current-task.md（当前任务）

## 项目概述
[一两句话描述]

## 技术栈
- 语言：
- 框架：
- 数据库：
- 其他：

## 目录结构
```
src/
├── ...
```

## 编码规范
- [ ] 规范 1
- [ ] 规范 2

## 禁止事项
- ❌ 不要修改 [文件/目录]
- ❌ 不要 [某种操作]

## 常用命令
```bash
# 启动开发服务器
npm run dev

# 运行测试
npm test

# 构建
npm run build
```

## 当前状态
- ✅ 已完成：
- 🚧 进行中：
- ⏳ 待开始：
```

---

## Memory Bank 模板

### @architecture.md

```markdown
# 系统架构

## 整体架构

```mermaid
graph TB
    A[前端] --> B[API 网关]
    B --> C[业务服务]
    C --> D[数据库]
```

## 模块划分

### 模块 1：[名称]
- 职责：
- 主要文件：
- 依赖：

### 模块 2：[名称]
- 职责：
- 主要文件：
- 依赖：

## 数据流

[描述数据如何在系统中流动]

## 关键设计决策

| 决策 | 原因 | 日期 |
|:---|:---|:---|
| 使用 X 而不是 Y | 因为... | 2025-01-01 |
```

### @conventions.md

```markdown
# 编码规范

## 命名规范

| 类型 | 规范 | 示例 |
|:---|:---|:---|
| 文件名 | kebab-case | `user-service.ts` |
| 类名 | PascalCase | `UserService` |
| 函数名 | camelCase | `getUserById` |
| 常量 | UPPER_SNAKE | `MAX_RETRY_COUNT` |

## 代码风格

- 使用 2 空格缩进
- 字符串使用单引号
- 语句末尾加分号
- ...

## Git 提交规范

```text
<type>(<scope>): <subject>

<body>

<footer>
```

类型：feat, fix, docs, style, refactor, test, chore

## 注释规范

- 复杂逻辑必须有注释
- 公共 API 必须有 JSDoc
- TODO 格式：`// TODO(author): description`
```

### @current-task.md

```markdown
# 当前任务

## 任务信息
- **任务名称**：[名称]
- **开始时间**：[日期]
- **预计完成**：[日期]
- **负责人**：[姓名]

## 任务描述
[详细描述]

## 验收标准
- [ ] 标准 1
- [ ] 标准 2
- [ ] 标准 3

## 实现计划
1. [ ] 步骤 1
2. [ ] 步骤 2
3. [ ] 步骤 3

## 相关文件
- `src/xxx.ts`
- `src/yyy.ts`

## 备注
[其他需要注意的事项]
```

### @progress.md

```markdown
# 开发进度

## 2025-01-06

### 完成的工作
- ✅ 实现了用户登录功能
- ✅ 添加了表单验证

### 遇到的问题
- 问题 1：[描述]
  - 解决方案：[方案]

### 明天计划
- [ ] 任务 1
- [ ] 任务 2

---

## 2025-01-05

### 完成的工作
- ✅ 项目初始化
- ✅ 搭建基础框架

...
```

---

## .claudeignore 配置

```gitignore
# 依赖目录
node_modules/
vendor/
.venv/
__pycache__/

# 构建产物
dist/
build/
*.pyc
*.pyo

# 日志和缓存
*.log
.cache/
.pytest_cache/

# IDE 配置
.idea/
.vscode/
*.swp
*.swo

# 系统文件
.DS_Store
Thumbs.db

# 敏感文件
local
*.pem
*.key
credentials.json

# 大文件
*.zip
*.tar.gz
*.mp4
*.mov

# 测试覆盖率
coverage/
.nyc_output/
```

---

## 项目模板结构

我常用的项目初始结构：

```
my-project/
├── .claudeignore
├── .gitignore
├── CLAUDE.md
├── README.md
├── package.json (或其他依赖文件)
├── memory-bank/
│   ├── @architecture.md
│   ├── @conventions.md
│   ├── @current-task.md
│   ├── @progress.md
│   └── @decisions.md
├── src/
│   └── ...
├── tests/
│   └── ...
└── docs/
    └── ...
```

---

## 本节小结

> **核心观点**
>
> 好的配置可以大大提升效率。建议：
> 1. 根据自己的习惯定制终端环境
> 2备好项目模板，快速启动新项目
> 3. 使用 Memory Bank 模式管理复杂项目
> 4. 定期备份和整理配置

---

## 第三章总结

在这一章，我们学习了：

1. **提示词的艺术**：明确具体、提供上下文、说明约束、指定格式
2. **上下文管理**：CLAUDE.md 配置、Memory Bank 模式、定期压缩
3. **常用命令速查**：各工具的常用命令和快捷键
4. **工作流设计**：单次任务流程、多步骤任务流程、Git 集成
5. **个人配置**：终端环境、VS Code、项目模板

掌握了这些技巧，你已经具备了进行氛围编程的基础能力。

下一章，我们将进入实战环节，从一个简单的项目开始：婚礼请柬。

---

[← 上一节：3.4 工作流设计](./section-04.md) | [下一章：第四章 初次尝试——婚礼请柬 →](../chapter-04/README.md)
