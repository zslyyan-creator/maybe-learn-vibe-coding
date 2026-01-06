# 7.4 使用体验

> *"自己做的工具，用起来就是舒服。"*

---

## 日常使用流程

### 添加新单词

在阅读技术文档时遇到生词：

```bash
$ vocab add ephemeral
正在查询 ephemeral...
✅ 已添加: ephemeral
   释义: lasting for a very short time
   例句: ephemeral pleasures
```

### 每日复习

每天早上花 10-15 分钟复习：

```bash
$ vocab review
📚 今日需复习 12 个单词

idempotent
按回车显示释义...
释义: denoting an element of a set which is unchanged in value when multiplied or otherwise operated on by itself
例句: an idempotent operation in computing

评分 (0=忘了 3=勉强 4=记得 5=轻松): 4

...

✅ 复习完成！
```

### 查看统计

```bash
$ vocab stats
📊 学习统计

总单词数: 156
  - 学习中: 23
  - 复习中: 89
  - 已掌握: 44

今日复习: 12 个
连续学习: 15 天
```

---

## 使用一个月后的感受

### 优点

1. **快速添加**：遇到生词，一条命令就能添加
2. **符合习惯**：命令行操作，不用离开终端
3. **间隔合理**：SM-2 算法确实有效
4. **数据可控**：SQLite 文件，随时可以备份

### 发现的问题

1. **例句不够**：免费 API 的例句质量一般
2. **没有发音**：纯文字，没有音频
3. **手机不方便**：只能在电脑上用

---

## 迭代改进

### 改进一：添加更多例句来源

```python
# 增加备用词典 API
def lookup_word_enhanced(word: str) -> dict:
    # 先尝试主 API
    result = lookup_from_primary(word)
    if result and result['example']:
        return result

    # 备用 API
    result = lookup_from_backup(word)
    return result
```

### 改进二：添加快捷键

```python
# 复习时的快捷键
# 1-5: 直接评分
# s: 跳过
# q: 退出
```

### 改进三：导出为 Anki 格式

```python
@cli.command()
@click.argument('filename')
def export_anki(filename):
    """导出为 Anki 格式"""
    words = get_all_words()

    with open(filename, 'w') as f:
        for word in words:
            # Anki 的 TSV 格式
            f.write(f"{word['word']}\t{word['definition']}\n")

    console.print(f"✅ 已导出 {len(words)} 个单词到 {filename}")
```

---

## 学习效果

使用一个月后的数据：

| 指标 | 数值 |
|:---|:---|
| 添加单词 | 156 个 |
| 已掌握 | 44 个 (28%) |
| 平均每日复习 | 15 个 |
| 平均记忆周期 | 12 天 |

主观感受：
- 阅读技术文档更顺畅了
- 很多词从"眼熟"变成"真的认识"
- 养成了记录生词的习惯

---

## 本节小结

> **核心观点**
>
> 自己做的工具用起来很舒服：
> - 完全符合自己的使用习惯
> - 可以随时根据需要改进
> - 学习效果确实不错

下一节，我们来反思个人工具和生产级应用的区别。

---

[← 上一节：7.3 实现过程](./section-03.md) | [下一节：7.5 反思 →](./section-05.md)
