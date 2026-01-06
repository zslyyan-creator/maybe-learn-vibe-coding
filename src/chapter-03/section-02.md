# 3.2 上下文管理

> *"上下文是氛围编程的第一性要素。没有好的上下文，再强的模型也无能为力。"*

---

## 什么是上下文

在氛围编程中，"上下文"指的是 AI 在处理你的请求时能够"看到"的所有信息：

```mermaid
graph TB
    subgraph context[AI 的上下文]
        A[当前对话历史]
        B[项目文件内容]
        C[配置文件 CLAUDE.md 等]
        D[你提供的额外信息]
    end

    context --> E[AI 的理解]
    E --> F[生成的结果]
```

上下文的质量直接影响 AI 的表现：

| 上下文质量 | AI 表现 |
|:---|:---|
| 充分、准确 | 生成符合项目风格的高质量代码 |
| 不足 | 生成通用代码，可能不符合项目规范 |
| 错误 | 生成错误的代码 |
| 过多、混乱 | AI 可能抓不住重点 |

---

## 上下文的来源

### 来源一：项目配置文件

不同工具使用不同的配置文件：

| 工具 | 配置文件 |
|:---|:---|
| Claude Code | `CLAUDE.md` |
| Codex CLI | `AGENTS.md` |
| Gemini CLI | `GEMINI.md` |
| 通用 | `README.md`, `.cursorrules` |

### 来源二：对话历史

AI 会记住当前会话中的对话内容。但要注意：

- 对话太长会消耗大量 token
- 早期的对话可能被"遗忘"（上下文窗口限制）
- 需要定期整理和压缩

### 来源三：项目文件

AI 可以读取项目中的文件：

- 源代码文件
- 配置文件
- 文档
- 测试文件

### 来源四：你主动提供的信息

- 需求描述
- 设计文档
- 参考资料
- 错误日志

---

## CLAUDE.md 最佳实践

CLAUDE.md 是 Claude Code 的核心配置文件，写好它能大大提升 AI 的表现。

### 基本结构

```markdown
# 项目名称

## 项目概述
[一两句话描述项目是什么、做什么]

## 技术栈
- 语言：[编程语言]
- 框架：[使用的框架]
- 数据库：[数据库类型]
- 其他：[其他重要技术]

## 目录结构
```
src/
├── components/    # React 组件
├── pages/         # 页面组件
├── api/           # API 调用
├── utils/         # 工具函数
└── types/         # TypeScript 类型定义
```

## 编码规范
- [规范 1]
- [规范 2]
- [规范 3]

## 重要约定
- [约定 1：比如不要修改某些文件]
- [约定 2：比如 API 调用必须经过某个模块]

## 当前状态
[项目当前的开发状态、进行中的任务]

## 注意事项
[特别需要注意的事项]
```

### 实际示例

```markdown
# 任务管理系统

## 项目概述
一个团队任务管理 Web 应用，支持任务创建、分配、跟踪和统计。

## 技术栈
- 前端：React 18 + TypeScript + Ant Design
- 后端：Node.js + Express + TypeORM
- 数据库：PostgreSQL
- 状态管理：Zustand
- 构建工具：Vite

## 目录结构
```
├── client/                 # 前端代码
│   ├── src/
│   │   ├── components/     # 可复用组件
│   │   ├── pages/          # 页面组件
│   │   ├── stores/         # Zustand stores
│   │   ├── api/            # API 调用封装
│   │   ├── hooks/          # 自定义 Hooks
│   │   └── types/          # 类型定义
│   └── package.json
├── server/                 # 后端代码
│   ├── src/
│   │   ├── controllers/    # 控制器
│   │   ├── services/       # 业务逻辑
│   │   ├── entities/       # 数据库实体
│   │   ├── middlewares/    # 中间件
│   │   └── routes/         # 路由定义
│   └── package.json
└── shared/           享代码
    └── types/              # 共享类型定义
```

## 编码规范
- 使用函数式组件和 Hooks，不使用 class 组件
- 所有组件和函数必须有 TypeScript 类型定义
- API 响应统一使用 { code, data, message } 格式
- 错误处理使用自定义 AppError 类
- 使用 ESLint + Prettier 格式化代码

## 重要约定
- 不要直接修改 shared/types/ 下的文件，修改前先讨论
- 所有数据库操作必须通过 Service 层，Controller 不直接操作数据库
- 敏感配置放在 .env 文件，不要硬编码
- 新增 API 必须同时更新 API 文档（docs/api.md）

## 当前状态
- ✅ 用户认证模块已完成
- ✅ 任务 CRUD 已完成
- 🚧 任务分配功能开发中
- ⏳ 统计报表待开发

## 注意事项
- 数据库连接配置在 server/.env，本地开发需要先配置
- 前端开发服务器端口 3000，后端 API 端口 8080
- 运行 `npm run dev` 同时启动前后端
```

---

## Memory Bank 模式

对于复杂项目，我推荐使用 "Memory Bank" 模式来组织上下文：

### 目录结构

```
project/
├── memory-bank/
│   ├── @architecture.md      # 架构设计
│   ├── @conventions.md       # 编码约定
│   ├── @current-task.md      # 当前任务
│   ├── @progress.md          # 进度记录
│   └── @decisions.md         # 决策记录
├── CLAUDE.md                 # 主配置文件
└── src/
    └── ...
```

### 各文件的作用

| 文件 | 内容 | 更新频率 |
|:---|:---|:---|
| @architecture.md | 系统架构、模块划分、数据流 | 架构变更时 |
| @conventions.md | 编码规范、命名约定、最佳实践 | 很少更新 |
| @current-task.md | 当前正在进行的任务详情 | 每次任务切换 |
| @progress.md | 已完成的工作、里程碑 | 每次完成任务 |
| @decisions.md | 重要的技术决策及原因 | 做决策时 |

### CLAUDE.md 引用 Memory Bank

```markdown
# 项目配置

## 重何工作之前，请先阅读以下文件：
- memory-bank/@architecture.md - 了解系统架构
- memory-bank/@conventions.md - 了解编码规范
- memory-bank/@current-task.md - 了解当前任务

完成任务后，请更新：
- memory-bank/@progress.md - 记录完成的工作

## 项目概述
[简要描述]

## 快速参考
[最常用的信息]
```

---

## 上下文管理技巧

### 技巧一：定期压缩对话

当对话变长时，使用 `/compact` 命令：

```
你：/compact

AI：已压缩对话历史。当前上下文摘要：
- 项目：任务管理系统
- 已完成：用户登录、任务列表
- 进行中：任务详情页
- 关键决策：使用 Zustand 管理状态
```

### 技巧二：新任务新会话

每个独立任务使用新的会话：

```mermaid
graph LR
    A[任务 A] --> B[会话 1]
    C[任务 B] --> D[会话 2]
    E[任务 C] --> F[会话 3]
```

好处：
- 上下文更聚焦
- 避免不相关信息干扰
- 更容易回溯

### 技巧三：主动提供关键文件

不要等 AI 去找，主动告诉它：

```
你：在开始之前，请先阅读以下文件：
    1. src/types/user.ts - 用户类型定义
    2. src/api/user.ts - 现有的用户 API
    3. src/components/UserList.tsx - 参考组件风格

    阅读完告诉我你的理解。
```

### 技巧四：使用 .claudeignore

排除不需要的文件，减少噪音：

```gitignore
# .claudeignore
node_modules/
dist/
build/
*.log
*.lock
.git/
coverage/
```

### 技巧五：记录重要决策

在 memory-bank/@decisions.md 中记录：

```markdown
# 技术决策记录

## 2025-01-05: 状态管理方案

### 决策
使用 Zustand 而不是 Redux

### 原因
1. 项目规模中等，不需要 Redux 的复杂性
2. Zustand API 更简洁，学习成本低
3. 与 React 18 配合更好

### 影响
- 所有全局状态放在 src/stores/ 目录
- 每个功能模块一个 store 文件
```

---

## 常n### Q1：上下文太长怎么办？

1. 使用 `/compact` 压缩
2. 开新会话
3. 精简 CLAUDE.md
4. 使用 .claudeignore 排除文件

### Q2：AI 好像忘记了之前说的？

1. 重要信息写入 CLAUDE.md
2. 在提示词中重复关键信息
3. 使用 memory-bank 持久化

### Q3：如何让 AI 记住项目风格？

1. 在 CLAUDE.md 中明确说明
2. 提供示例代码作为参考
3. 让 AI 先阅读现有代码再动手

---

## 本节小结

> **核心观点**
>
> 上下文管理是氛围编程的核心技能。通过 CLAUDE.md 配置文件、Memory Bank 模式、定期压缩对话等方法，可以让 AI 始终保持对项目的准确理解。记住：好的上下文 = 好的结果。

下一节，我们来看看各工具的常用命令速查。

---

[← 上一节：3.1 提示词的艺术](./section-01.md) | [下一节：3.3 常用命令速查 →](./section-03.md)
