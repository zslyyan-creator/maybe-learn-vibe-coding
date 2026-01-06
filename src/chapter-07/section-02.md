# 7.2 系统设计

> *"简单的需求，简单的设计。"*

---

## 系统架构

```mermaid
graph TB
    subgraph 用户界面
        A[CLI 命令行]
        B[Web 界面]
    end

    subgraph 核心逻辑
        C[单词管理]
        D[复习调度]
        E[统计分析]
    end

    subgraph 数据层
        F[SQLite 数据库]
        G[配置文件]
    end

    A --> C
    A --> D
    B --> C
    B --> E
    C --> F
    D --> F
    E --> F
```

---

## 数据模型

### 单词表

```sql
CREATE TABLE words (
    id INTEGER PRIMARY KEY,
    word TEXT NOT NULL UNIQUE,
    definition TEXT,
    example TEXT,
    phonetic TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_reviewed TIMESTAMP,
    next_review TIMESTAMP,
    review_count INTEGER DEFAULT 0,
    ease_factor REAL DEFAULT 2.5,
    interval INTEGER DEFAULT 1,
    status TEXT DEFAULT 'learning'  -- learning, reviewing, mastered
);
```

### 复习记录表

```sql
CREATE TABLE reviews (
    id INTEGER PRIMARY KEY,
    word_id INTEGER,
    reviewed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    quality INTEGER,  -- 0-5 评分
    FOREIGN KEY (word_id) REFERENCES words(id)
);
```

---

## 间隔重复算法

采用简化版的 SM-2 算法：

```python
def calculate_next_review(quality: int, ease_factor: float, interval: int):
    """
    计算下次复习时间

    quality: 0-5 的评分
        0-2: 忘记了，重新学习
        3: 勉强记得
        4: 记得
        5: 轻松记得

    返回: (new_interval, new_ease_factor)
    """
    if quality < 3:
        # 忘记了，重置
        return 1, max(1.3, ease_factor - 0.2)

    # 更新 ease factor
    new_ef = ease_factor + (0.1 - (5 - quality) * (0.08 + (5 - quality) * 0.02))
    new_ef = max(1.3, new_ef)

    # 计算新间隔
    if interval == 1:
        new_interval = 1
    elif interval == 2:
        new_interval = 6
    else:
        new_interval = int(interval * new_ef)

    return new_interval, new_ef
```

---

## CLI 命令设计

```bash
# 添加单词
vocab add <word>

# 开始复习
vocab review

# 查看统计
vocab stats

# 列出所有单词
vocab list [--status learning|reviewing|mastered]

# 导出词库
vocab export <filename>

# 导入词库
vocab import <filename>

# 查询单词
vocab search <keyword>
```

---

## 项目结构

```
vocab-cli/
├── vocab/
│   ├── __init__.py
│   ├── cli.py          # 命令行入口
│   ├── models.py       # 数据模型
│   ├── database.py     # 数据库操作
│   ├── scheduler.py    # 复习调度
│   ├── dictionary.py   # 词典查询
│   └── stats.py        # 统计分析
├── web/
│   ├── app.py          # Flask 应用
│   └── templates/
├── data/
│   └── vocab.db        # SQLite 数据库
├── setup.py
└── README.md
```

---

## 本节小结

> **核心观点**
>
> 系统设计保持简单：
> - SQLite 存储，无需额外数据库
> - SM-2 算法实现间隔重复
> - CLI 为主，Web 为辅
> - 模块化结构，易于扩展

下一节，我们进入实现阶段。

---

[← 上一节：7.1 项目背景](./section-01.md) | [下一节：7.3 实现过程 →](./section-03.md)
