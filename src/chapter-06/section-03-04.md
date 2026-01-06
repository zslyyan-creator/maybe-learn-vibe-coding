# 6.3.4 第四阶段：遇到的瓶颈与突破

> *"开发日志 - 第四周及之后"*

---

## 核心问题：人物一致性

### 问题描述

在生成多个镜头时，同一个人物在不同镜头中的外观完全不同：

```
镜头 1 的"小明"：黑色短发，圆脸
镜头 2 的"小明"：棕色长发，瓜子脸
镜头 3 的"小明"：金色头发，方脸
```

这是 AI 图像生成的经典难题——**角色一致性**。

### 尝试的解决方案

#### 方案一：详细的人物描述

在每个提示词中加入详细的人物描述：

```python
character_description = """
小明: young male student, 16 years old, short black hair,
brown eyes, wearing white school uniform shirt, gentle expression
"""

prompt = f"{character_description}, {shot_description}"
```

**效果**：有一定改善，但仍然不够一致。

#### 方案二：使用参考图（IP-Adapter）

使用 IP-Adapter 技术，提供参考图像：

```python
# 先生成一张"标准"的人物图
reference_image = await generate_character_reference("小明")

# 后续生成时使用参考图
payload = {
    "prompt": shot_prompt,
    "alwayson_scripts": {
        "ip-adapter": {
            "args": [reference_image, 0.6]  # 权重 0.6
        }
    }
}
```

**效果**：一致性明显提升，但有时会影响构图。

#### 方案三：LoRA 微调（未完成）

训练专门的人物 LoRA：

```
1. 收集/生成人物的多角度图像
2. 使用这些图像训练 LoRA
3. 生成时加载 LoRA
```

**状态**：这个方案需要较多时间，暂时搁置。

---

## 当前的折中方案

经过多次尝试，我采用了一个折中方案：

```python
async def generate_consistent_storyboard(script_text: str) -> dict:
    """生成一致性较好的分镜"""

    # 1. 解析剧本，提取人物
    parsed = await parse_script(script_text)
    characters = extract_characters(parsed)

    # 2. 为每个人物生成参考图和描述
    character_refs = {}
    for char in characters:
        ref = await generate_character_reference(char)
        character_refs[char] = ref

    # 3. 生成分镜时使用参考图
    storyboard = await generate_storyboard(script_text)

    for shot in storyboard['shots']:
        # 获取该镜头的人物参考图
        refs = [character_refs[c] for c in shot.get('characters', [])]

        # 生成图像（带参考图）
        image = await generate_image_with_reference(
            shot['prompts'],
            refs
        )
        shot['image'] = image

    return storyboard
```

### 效果评估

| 指标 | 无参考图 | 有参考图 |
|:---|:---|:---|
| 人物一致性 | 30% | 70% |
| 生成速度 | 快 | 较慢 |
| 构图准确性 | 高 | 中等 |

还不完美，但已经可以接受了。

---

## 其他优化

### 优化一：批量生成

```python
# 原来：串行生成
for shot in shots:
    image = await generate_image(shot)

# 优化后：并行生成（受限于 GPU 显存）
import asyncio

async def generate_batch(shots, batch_size=2):
    results = []
    for i in range(0, len(shots), batch_size):
        batch = shots[i:i+batch_size]
        tasks = [generate_image(s) for s in batch]
        batch_results = await asyncio.gather(*tasks)
        results.extend(batch_results)
    return results
```

### 优化二：缓存机制

```python
import hashlib

def get_cache_key(prompt: str) -> str:
    return hashlib.md5(prompt.encode()).hexdigest()

async def generate_image_cached(prompt: str) -> str:
    cache_key = get_cache_key(prompt)
    cache_path = f"cache/{cache_key}.png"

    if os.path.exists(cache_path):
        return cache_path

    image = await generate_image(prompt)
    save_image(image, cache_path)
    return cache_path
```

### 优化三：前端进度显示

```vue
<template>
  <div class="progress">
    <div class="progress-bar" :style="{width: progress + '%'}"></div>
    <span>{{ currentStep }} / {{ totalSteps }}</span>
  </div>
</template>

<script>
// 使用 WebSocket 实时更新进度
const ws = new WebSocket('ws://localhost:8000/ws/progress')
ws.onmessage = (event) => {
  const data = JSON.parse(event.data)
  this.progress = data.progress
  this.currentStep = data.current_step
}
</script>
```

---

## 当前状态

### 已完成

- ✅ 剧本解析
- ✅ 分镜规划
- ✅ 提示词生成
- ✅ 基础图像生成
- ✅ 参考图一致性方案
- ✅ 前端基础展示

#
- 🚧 人物一致性优化
- 🚧 前端编辑功能
- 🚧 导出功能

### 待开始

- ⏳ LoRA 微调方案
- ⏳ 多种画风支持
- ⏳ 视频生成（远期）

---

## 第四阶段总结

| 任务 | 状态 | 耗时 |
|:---|:---|:---|
| 一致性问题研究 | ✅ | 6 小时 |
| IP-Adapter 集成 | ✅ | 4 小时 |
| 性能优化 | ✅ | 3 小时 |
| 前端进度显示 | ✅ | 2 小时 |
| **总计** | - | **15 小时** |

### 经验总结

1. **有些问题没有完美解决方案**：人物一致性是行业难题，只能折中
2. **先做出来，再优化**：不要追求完美，先有一个可用的版本
3. **记录尝试过的方案**：即使失败了，也是宝贵的经验

---

[← 上一节：6.3.3 第三阶段](./section-03-03.md) | [下一节：6.4 遇到的困难 →](./section-04.md)
