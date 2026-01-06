# 5.2 系统设计

> *"好的设计是成功的一半。"*

---

## 与 AI 讨论架构

在开始编码之前，我先和 AI 讨论了系统架构：

```
我：我想做一个图片成对比较的标注系统，需求是：
    - 并排显示两张图片
    - 用户选择哪张更好
    - 保存标注结果
    - 本地部署，数据不能外泄

    你建议用什么技术方案？

AI：对于这个需求，我建议以下方案：

    前端：
    - 纯 HTML/CSS/JavaScript
    - 或者使用轻量级框架如 Vue.js
    - 不需要复杂的前端框架

    后端：
    - Python + Flask（轻量级）
    - 或 Python + FastAPI（更现代）
    - 提供 API 接口

    数据存储：
    - 简单方案：JSON 文件
    - 进阶方案：SQLite 数据库

    建议使用 Flask + JSON 文件，最简单直接。

我：好的，就用 Flask + JSON。请帮我设计一下系统架构。
```

---

## 系统架构

```mermaid
graph TB
    subgraph 前端
        A[浏览器] --> B[HTML 页面]
        B --> C[JavaScript]
    end

    subgraph 后端
        D[Flask 服务器]
        E[API 接口]
        D --> E
    end

    subgraph 数据
        F[图片文件夹]
        G[标注结果 JSON]
        H[配置文件]
    end

    C <--> E
    E --> F
    E --> G
    E --> H
```

### 组件说明

| 组件 | 技术 | 职责 |
|:---|:---|:---|
| 前端页面 | HTML/CSS/JS | 显示图片、接收用户输入 |
| Flask 服务器 | Python Flask | 提供 API、处理业务逻辑 |
| 图片文件夹 | 本地文件系统 | 存储待标注的图片 |
| 标注结果 | JSON 文件 | 存储标注结果 |

---

## API 设计

```
我：请设计 API 接口。

AI：好的，以下是 API 设计：
```

### API 列表

| 接口 | 方法 | 功能 |
|:---|:---|:---|
| `/api/pair` | GET | 获取当前待标注的图片对 |
| `/api/label` | POST | 提交标注结果 |
| `/api/progress` | GET | 获取标注进度 |
| `/api/prev` | POST | 回退到上一对 |
| `/api/skip` | POST | 跳过当前对 |
| `/api/export` | GET | 导出标注结果 |

### 接口详情

```yaml
# 获取当前图片对
GET /api/pair
Response:
  {
    "index": 0,
    "total": 100,
    "image_a": "/images/001_a.jpg",
    "image_b": "/images/001_b.jpg",
    "pair_id": "001"
  }

# 提交标注结果
POST /api/label
Body:
  {
    "pair_id": "001",
    "result": "a"  # a/b/same
  }
Response:
  {
    "success": true,
    "next_index": 1
  }

# 获取进度
GET /api/progress
Response:
  {
    "labeled": 50,
    "total": 100,
    "percentage": 50.0
  }
```

---

## 数据结构设计

### 图片组织方式

```
data/
├── images/           # 图片文件夹
│   ├── 001_a.jpg    # 第1对的图片A
│   ├── 001_b.jpg    # 第1对的图片B
│   ├── 002_a.jpg    # 第2对的图片A
│   ├── 002_b.jpg    # 第2对的图片B
│   └── ...
├── pairs.json        # 图片对配置
└── results.json      # 标注结果
```

### pairs.json 格式

```json
{
  "pairs": [
    {
      "id": "001",
      "image_a": "001_a.jpg",
      "image_b": "001_b.jpg"
    },
    {
      "id": "002",
      "image_a": "002_a.jpg",
      "image_b": "002_b.jpg"
    }
  ]
}
```

### results.json

```json
{
  "results": [
    {
      "pair_id": "001",
      "result": "a",
      "timestamp": "2025-01-06T10:30:00",
      "labeler": "user1"
    }
  ],
  "current_index": 1
}
```

---

## 前端页面设计

### 页面布局

```
+------------------------------------------+
|              标注系统                      |
|          进度: 50/100 (50%)               |
+------------------------------------------+
|                    |                      |
|     [图片 A]       |      [图片 B]        |
|                    |                      |
|                    |                      |
----------------------------------+
|  [1] A 更好    [2] B 更好    [3] 差不多   |
+------------------------------------------+
|     [← 上一对]              [跳过 →]      |
+------------------------------------------+
|  快捷键: 1=A好  2=B好  3=差不多  ←=上一对  |
+------------------------------------------+
```

### 交互流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant F as 前端
    participant B as 后端

    U->>F: 打开页面
    F->>B: GET /api/pair
    B->>F: 返回图片对信息
    F->>U: 显示两张图片

    U->>F: 点击"A更好"
    F->>B: POST /api/label {result: "n    B->>F: 返回成功，下一对索引
    F->>B: GET /api/pair
    B->>F: 返回下一对图片
    F->>U: 显示下一对图片
```

---

## 项目结构

```
labeling-system/
├── app.py              # Flask 主程序
├── config.py           # 配置文件
├── requirements.txt    # Python 依赖
├── static/
│   ├── css/
│   │   └── style.css   # 样式文件
│   └── js/
│       └── main.js     # 前端逻辑
├── templates/
│   └── index.html      # 页面模板
└── data/
    ├── images/         # 图片文件夹
    ├── pairs.json      # 图片对配置
    └── results.json    # 标注结果
```

---

## 技术选型确认

| 组件 | 选择 | 原因 |
|:---|:---|:---|
| 后端框架 | Flask | 轻量、简单、我熟悉 Python |
| 前端 | 原生 JS | 需求简单，不需要框架 |
| 数据存储 | JSON 文件 | 简单、易于备份和迁移 |
| 部署 | 本地运行 | 数据安全要求 |

---

## 本节小结

> **核心观点**
>
> 系统设计阶段完成了：
> 1. 确定技术栈：Flask + 原生 JS + JSON
> 2. 设计 API 接口：6 个核心接口
> 3. 设计数据结构：图片组织和结果存储
> 4. 规划项目结构：清晰的目录组织
>
> 有了这个设计，实现阶段会更加顺畅。

下一节，我们进入实现阶段。

---

[← 上一节：5.1 项目背景](./section-01.md) | [下一节：5.3 实现过程 →](./section-03.md)
