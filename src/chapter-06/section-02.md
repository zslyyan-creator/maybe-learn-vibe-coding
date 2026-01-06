# 6.2 系统设计

> *"复杂系统需要清晰的架构。"*

---

## 整体架构

经过和 AI 的多轮讨论，我确定了以下架构：

```mermaid
graph TB
    subgraph 输入层
        A[用户输入剧本]
    end

    subgraph 处理层
        B[文本解析模块]
        C[分镜规划模块]
        D[提示词生成模块]
    end

    subgraph 生成层
        E[图像生成 API]
    end

    subgraph 输出层
        F[分镜展示页面]
        G[导出功能]
    end

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

### 模块职责

| 模块 | 职责 | 技术方案 |
|:---|:---|:---|
| 文本解析 | 从剧本提取结构化信息 | LLM（Claude/GPT） |
| 分镜规划 | 决定镜头划分和构图 | LLM + 规则 |
| 提示词生成 | 生成图像生成的提示词 | LLM |
| 图像生成 | 生成分镜画面 | Stable Diffusion / DALL-E |
| 前端展示 | 展示和编辑分镜 | React / Vue |

---

## 数据流设计

```mermaid
sequenceDiagram
    participant U as 用户
    participant F as 前端
    participant B as 后端
    participant LLM as 大语言模型
    participant IMG as 图像生成

    U->>F: 输入剧本
    F->>B: 提交剧本
    B->>LLM: 解析剧本
    LLM->>B: 返回结构化数据
    B->>LLM: 生成分镜规划
    LLM->>B: 返回分镜列表
    loop 每个分镜
        B->>LLM: 生成图像提示词
        LLM->>B: 返回提示词
        B->>IMG: 生成图像
        IMG->>B: 返回图像
    end
    B->>F: 返回完整分镜
    F->>U: 展示分镜
```

---

## 核心数据结构

### 剧本解析结果

```json
{
  "title": "放学后",
  "scenes": [
    {
      "id": 1,
      "location": "教室",
      "time": "下午",
      "atmosphere": "安静、温暖",
      "characters": ["小明", "小红"],
      "events": [
        {
          "type": "action",
          "character": "小明",
          "content": "坐在窗边，望着窗外发呆"
        },
        {
          "type": "action",
          "character": "小红",
          "content": "推门进入"
        },
        {
          "type": "dialogue",
          "character": "小红",
          "content": "小明，放学了，一起回家吧！"
        }
      ]
    }
  ]
}
```

### 分镜规划结果

```json
{
  "storyboard": [
    {
      "shot_id": 1,
      "shot_type": "establishing",
      "description": "教室全景，下午阳光透过窗户",
      "duration": 2,
      "camera": "固定镜头",
      "characters": [],
      "dialogue": null
    },
    {
      "shot_id": 2,
      "shot_type": "medium",
      "description": "小明坐在窗边，侧脸特写，望向窗外",
      "duration": 3,
      "camera": "固定镜头",
      "characters": ["小明"],
      "dialogue": null,
      "emotion": "沉思"
    },
    {
      "shot_id": 3,
      "shot_type": "medium",
      "description": "教室门被推开，小红出现在门口",
      "duration": 2,
      "camera": "固定镜头",
      "characters": ["小红"],
      "dialogue": "小明，放学了，一起回家吧！"
    }
  ]
}
```

---

## 技术选型

### 后端

| 组件 | 选择 | 原因 |
|:---|:---|:---|
| 框架 | FastAPI | 异步支持好，适合 AI 调用 |
| LLM | Claude API | 理解能力强 |
| 图像生成 | Stable Diffusion | 可本地部署，成本可控 |

### 前端

| 组件 | 选择 | 原因 |
|:---|:---|:---|
| 框架 | Vue 3 | 轻量、易上手 |
| UI | Element Plus | 组件丰富 |
| 状态管理 | Pinia | Vue 3 推荐 |

---

## 项目结构

```
storyboard-ai/
├── backend/
│   ├── app/
│   │   ├── main.py           # FastAPI 入口
│   │   ├── routers/          # API 路由
│   │   ├── services/         # 业务逻辑
│   │   │   ├── parser.py     # 剧本解析
│   │   │   ├── planner.py    # 分镜规划
│   │   │   ├── prompter.py   # 提示词生成
│   │   │   └── generator.py  # 图像生成
│   │   └── models/           # 数据模型
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── views/            # 页面
│   │   ├── components/       # 组件
│   │   ├── stores/           # 状态管理
│   │   └── api/              # API 调用
│   └── packn└── README.md
```

---

## 本节小结

> **核心观点**
>
> 系统设计确定了：
> 1. 四层架构：输入 → 处理 → 生成 → 输出
> 2. 核心模块：文本解析、分镜规划、提示词生成、图像生成
> 3. 技术选型：FastAPI + Vue 3 + Claude + Stable Diffusion

下一节，我们进入实现阶段。

---

[← 上一节：6.1 项目背景](./section-01.md) | [下一节：6.3 实现过程 →](./section-03.md)
