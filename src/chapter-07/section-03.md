# 7.3 实现过程

> *"简单项目，快速完成。"*

---

## 第一步：数据库模块

```
我：请实现 SQLite 数据库模块，包括：
    - 初始化数据库
    - 单词的 CRUD 操作
    - 复习记录的存储

AI：好的，我来实现数据库模块...
```

```python
# vocab/database.py
import sqlite3
from datetime import datetime
from pathlib import Path

DB_PATH = Path.home() / '.vocab' / 'vocab.db'

def init_db():
    """初始化数据库"""
    DB_PATH.parent.mkdir(parents=True, exist_ok=True)

    conn = sqlite3.connect(DB_PATH)
    cursor = conn.cursor()

    cursor.execute('''
        CREATE TABLE IF NOT EXISTS words (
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
            status TEXT DEFAULT 'learning'
        )
    ''')

    cursor.execute('''
        CREATE TABLE IF NOT EXISTS reviews (
            id INTEGER PRIMARY KEY,
            word_id INTEGER,
            reviewed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
            quality INTEGER,
            FOREIGN KEY (word_id) REFERENCES words(id)
        )
    ''')

    conn.commit()
    conn.close()

def add_word(word: str, definition: str = None, example: str = None):
    """添加单词"""
    conn = sqlite3.connect(DB_PATH)
    cursor = conn.cursor()

    try:
        cursor.execute('''
            INSERT INTO words (word, definition, example, next_review)
            VALUES (?, ?, ?, ?)
        ''', (word, definition, example, datetime.now()))
        conn.commit()
        return cursor.lastrowid
    except sqlite3.IntegrityError:
        return None  # 单词已存在
    finally:
        conn.close()

def get_words_to_review(limit: int = 20):
    """获取需要复习的单词"""
    conn = sqlite3.connect(DB_PATH)
    cursor = conn.cursor()

    cursor.execute('''
        SELECT * FROM words
        WHERE next_review <= ? AND status != 'mastered'
        ORDER BY next_review
        LIMIT ?
    ''', (datetime.now(), limit))

    words = cursor.fetchall()
    conn.close()
    return words
```

---

## 第二步：词典查询

```
我：请实现一个词典查询功能，从免费 API 获取单词释义和例句。

AI：好的，我来实现词典查询...
```

```python
# vocab/dictionary.py
import requests

def lookup_word(word: str) -> dict:
    """查询单词释义"""
    # 使用免费的词典 API
    url = f"https://api.dictionaryapi.dev/api/v2/entries/en/{word}"

    try:
        response = requests.get(url, timeout=5)
        if response.status_code == 200:
            data = response.json()[0]
            return {
                'word': data['word'],
                'phonetic': data.get('phonetic', ''),
                'definition': extract_definition(data),
                'example': extract_example(data)
            }
    except Exceptions e:
        print(f"查询失败: {e}")

    return None

def extract_definition(data: dict) -> str:
    """提取释义"""
    meanings = data.get('meanings', [])
    if meanings:
        definitions = meanings[0].get('definitions', [])
        if definitions:
            return definitions[0].get('definition', '')
    return ''

def extract_example(data: dict) -> str:
    """提取例句"""
    meanings = data.get('meanings', [])
    if meanings:
        definitions = meanings[0].get('definitions', [])
        if definitions:
            return definitions[0].get('example', '')
    return ''
```

---

## 第三步：复习调度

```python
# vocab/scheduler.py
from datetime import datetime, timedelta
from .database import update_word_review

def calculate_next_review(quality: int, ease_factor: float, interval: int):
    """SM-2 算法计算下次复习时间"""
    if quality < 3:
        return 1, max(1.3, ease_factor - 0.2)

    new_ef = ease_factor + (0.1 - (5 - quality) * (0.08 + (5 - quality) * 0.02))
    new_ef = max(1.3, new_ef)

    if interval == 1:
        new_interval = 1
    elif interval == 2:
        new_interval = 6
    else:
        new_interval = int(interval * new_ef)

    return new_interval, new_ef

def process_review(word_id: int, quality: int):
  处理复习结果"""
    word = get_word_by_id(word_id)

    new_interval, new_ef = calculate_next_review(
        quality,
        word['ease_factor'],
        word['interval']
    )

    next_review = datetime.now() + timedelta(days=new_interval)

    # 更新状态
    if new_interval > 21:
        status = 'mastered'
    elif new_interval > 7:
        status = 'reviewing'
    else:
        status = 'learning'

    update_word_review(
        word_id,
        next_review=next_review,
        interval=new_interval,
        ease_factor=new_ef,
        status=status
    )
```


## 第四步：CLI 实现

```python
# vocab/cli.py
import click
from rich.console import Console
from rich.table import Table
from .database import init_db, add_word, get_words_to_review
from .dictionary import lookup_word
from .scheduler import process_review

console = Console()

@click.group()
def cli():
    """英语单词学习工具"""
    init_db()

@cli.command()
@click.argument('word')
def add(word):
    """添加新单词"""
    console.print(f"正在查询 [bold]{word}[/bold]...")

    info = lookup_word(word)
    if info:
        word_id = add_word(
            word=info['word'],
            definition=info['definiti
            example=info['example']
        )
        if word_id:
            console.print(f"✅ 已添加: {word}")
            console.print(f"   释义: {info['definition']}")
            if info['example']:
                console.print(f"   例句: {info['example']}")
        else:
            console.print(f"⚠️ 单词已存在")
    else:
        console.print(f"❌ 未找到单词: {word}")

@cli.command()
def review():
    """开始复习"""
    words = get_words_to_review()

    if not words:
        console.print("🎉 没有需要复习的单词！")
        return

    console.print(f"📚 今日需复习 {len(wordn")

    for word in words:
        console.print(f"\n[bold blue]{word['word']}[/bold blue]")
        input("按回车显示释义...")

        console.print(f"释义: {word['definition']}")
        if word['example']:
            console.print(f"例句: {word['example']}")

        quality = click.prompt(
            "评分 (0=忘了 3=勉强 4=记得 5=轻松)",
            type=int
        )
        process_review(word['id'], quality)

    console.print("\n✅ 复习完成！")

@cli.command()
def stats():
    """查看统计"""
    # 统计实现...
    pass

if __name__ == '__main__':
    cli()
```

---

## 实现总结

| 模块 | 耗时 | 说明 |
|:---|:---|:---|
| 数据库 | 1 小时 | AI 一次生成，略作调整 |
| 词典查询 | 30 分钟 | 找 API + 实现 |
| 复习调度 | 1 小时 | SM-2 算法实现 |
| CLI | 1.5 小时 | 使用 Click + Rich |
| 测试调试 | 1 小时 | 修复各种小问题 |
| **总计** | **5 小时** | - |

---

## 本节小结

> **核心观点**
>
> 简单项目实现很快：
> - 5 小时完成核心功能
> - AI 生成的代码质量不错
> - 主要时间花在调试和完善

下一节，我们来看看实际使用体验。

---

[← 上一节：7.2 系统设计](./section-02.md) | [下一节：7.4 使用体验 →](./section-04.md)
