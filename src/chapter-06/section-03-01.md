# 6.3.1 第一阶段：搭建基础框架

> *"开发日志 - 第一周"*

---

## Day 1：项目初始化

### 目标

搭建项目的基础框架，包括前后端项目结构。

### 过程

```
我：请帮我创建一个 AI 分镜系统的项目框架。
    后端用 FastAPI，前端用 Vue 3。
    先创建基础的项目结构和配置文件。

AI：好的，我来创建项目框架...
    [创建 backend/ 目录结构]
    [创建 frontend/ 目录结构]
    [创建配置文件]
```

AI 很快生成了基础框架：

```
storyboard-ai/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── routers/
│   │   │   └── __init__.py
│   │   ├── services/
│   │   │   └── __init__.py
│   │   └── models/
│   │       └── __init__.py
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── App.vue
│   │   ├── main.js
│   │   ├── views/
│   │   ├── components/
│   │   └── api/
│   ├── package.json
│   └── vite.config.js
└── README.md
```

### 遇到的问题

**问题**：Vue 3 项目的 Vite 配置有些过时。

**解决**：让 AI 更新到最新的配置方式。

### 今日成果

- ✅ 后端框架搭建完成
- ✅ 前端框架搭建完成
- ✅ 开发环境可以正常运行

---

## Day 2：基础 API 开发

### 目标

实现基础的 API 接口，打通前后端。

### 过程

```
我：请实现以下 API：
    1. POST /api/parse - 接收剧本文本，返回解析结果（先返回 mock 数据）
    2. POST /api/generate - 生成分镜（先返回 mock 数据）
    3. GET /api/status - 获取生成状态

AI：好的，我来实现这些 API...
```

```python
# backend/app/routers/storyboard.py
from fastapi import APIRouter, HTTPException
from pydantic import BaseModel
from typing import List, Optional

router = APIRouter(prefix="/api", tags=["storyboard"])

class ScriptInput(BaseModel):
    text: str
    style: Optional[str] = "anime"

class Shot(BaseModel):
    id: int
    description: str
    dialogue: Optional[str]
    image_url: Optional[str]

class StoryboardResponse(BaseModel):
    shots: List[Shot]
    status: str

@router.post("/parse")
async def parse_script(script: ScriptInput):
    # TODO: 实际的解析逻辑
    return {
        "scenes": [
            {
                "id": 1,
                "location": "教室",
                "characters": ["小明", "小红"],
                "events": ["小明望向窗外", "小红进入"]
            }
        ]
    }

@router.post("/generate")
async def generate_storyboard(script: ScriptInput):
    # TODO: 实际的生成逻辑
    return StoryboardResponse(
        shots=[
        Shot(id=1, description="教室全景", dialogue=None, image_url=None),
            Shot(id=2, description="小明特写", dialogue=None, image_url=None),
        ],
        status="completed"
    )
```

### 前端对接

```vue
<!-- frontend/src/views/Home.vue -->
<template>
  <div class="container">
    <h1>AI 分镜生成器</h1>
    <textarea v-model="script" placeholder="请输入剧本..."></textarea>
    <button @click="generate">生成分镜</button>

    <div v-if="loading">生成中...</div>

    <div v-if="storyboard" class="storyboard">
      <div v-for="shot in storyboard.shots" :key="shot.id" class="shot">
        <div class="shot-image">
          <img v-if="shot.image_url" :src="shot.image_url" />
          <div v-else class="placeholder">待生成</div>
        </div>
        <div class="shot-info">
          <p>{{ shot.description }}</p>
          <p v-if="shot.dialogue">"{{ shot.dialogue }}"</p>
        </div>
      </div>
    </div>
  </div>
</template>
```

### 今日成果

- ✅ 基础 API 实现（mock 数据）
- ✅ 前后端联调成功
- ✅ 基础 UI 框架完成

---

## Day 3：完善项目配置

### 目标

完善开发环境配置，添加必要的工具。作

1. **添加 CORS 配置**

```python
# backend/app/main.py
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],
    allow_methods=["*"],
    allow_headers=["*"],
)
```

2. **添加环境变量管理**

```python
# backend/app/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    ANTHROPIC_API_KEY: str = ""
    SD_API_URL: str = "http://localhost:7860"

    class Config:
        env_file = ".env"

settings = Settings()
```

3. **添加日志配置**

```pyt logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
logger = logging.getLogger(__name__)
```

### 今日成果

- ✅ 开发环境配置完善
- ✅ 环境变量管理
- ✅ 日志系统

---

## 第一阶段总结

| 任务 | 状态 | 耗时 |
|:---|:---|:---|
| 项目框架搭建 | ✅ | 2 小时 |
| 基础 API 开发 | ✅ | 3 小时 |
| 前端基础页面 | ✅ | 2 小时 |
| 配置完善 | ✅ | 1 小时 |
| **总计** | - | **8 小时** |

### 经验总结

1. **AI 生成框架很快**：基础的项目结构几分钟就能生成
2. **细节需要调整**：配置文件、依赖版本等需要人工检查
3. **Mock 数据先行**：先用假数据跑通流程，再逐步替换

---

[← 上一节：6.3 实现过程](./section-03.md) | [下一节：6.3.2 第二阶段 →](./section-03-02.md)
