# 6.3.3 第三阶段：图像生成集成

> *"开发日志 - 第三周"*

---

## Day 8-9：图像生成提示词

### 目标

将分镜描述转换为图像生成的提示词。

### 挑战

图像生成模型（如 Stable Diffusion）需要特定格式的提示词：

```
# 分镜描述（人类语言）
"教室全景，下午的阳光从窗户斜射进来，空旷的教室里只有小明一人"

# 图像生成提示词（模型语言）
"anime style, classroom interior, afternoon sunlight through windows,
empty classroom, warm lighting, detailed background, high quality"
```

### 提示词转换服务

```python
# backend/app/services/prompter.py

IMAGE_PROMPT_TEMPLATE = """
将以下分镜描述转换为 Stable Diffusion 的图像生成提示词。

分镜信息：
- 画面描述：{description}
- 镜头类型：{shot_type}
- 情绪氛围：{emotion}
- 出场人物：{characters}
- 画师备注：{notes}

要求：
1. 使用英文
2. 包含画风标签（anime style）
3. 包含质量标签（high quality, detailed）
4. 描述构图和光线
5. 如果有人物，描述其外观和表情

输出格式：
{{
  "positive_prompt": "正向提示词",
  "negative_prompt": "负向提示词（要避免的元素）"
}}
"""

async def generate_image_prompt(shot: dict) -> dict:
    """生成图像提示词"""

    prompt = IMAGE_PROMPT_TEMPLATE.format(
        description=shot['description'],
        shot_type=shot['shot_type'],
        emotion=shot['emotion'],
        characters=', '.join(shot.get('characters', [])),
        notes=shot.get('notes', '')
    )

    response = client.messages.create(
        model="claude-3-haiku-20240307",  # 用更快的模型
        max_tokens=1024,
        messages=[{"role": "user", "content": prompt}]
    )

    return json.loads(response.content[0].text)
```

### 生成效果

输入分镜：
```json
{
  "description": "小明的侧面中景，坐在窗边，目光望向窗外，表情若有所思",
  "shot_type": "medium",
  "emotion": "沉思、期待",
  "characters": ["小明"],
  "notes": "窗外的光线照在脸上，形成明暗对比"
}
```

输出提示词：
```json
{
  "positive_prompt": "anime style, medium shot, young male student sitting by window, side profile view, looking outside, thoughtful expression, classroom setting, afternoon sunlight on face, dramatic lighting, light and shadow contrast, detailed, high quality, beautiful anime art",
  "negative_prompt": "low quality, blurry, distorted, ugly, bad anatomy, extra limbs, watermark, signature"
}
```

---

## Day 10-11：对接图像生成 API

### 选择方案

| 方案 | 优点 | 缺点 |
|:---|:---|:---|
| DALL-E 3 | 质量高、简单 | 贵、风格不够动漫 |
| Midjourney | 质量最高 | 没有 API |
| Stable Diffusion | 可控、便宜 | 需要部署 |

最终选择：**本地部署 Stable Diffusion WebUI**

### 部署 SD WebUI

```bash
# 克隆仓库
git clone https://github.com/AUTOMATIC1111/stable-diffusion-webui.git
cd stable-diffusion-webui

# 下载动漫风格模型（如 Anything V5）
# 放入 models/Stable-diffusion/

# 启动（开启 API）
./webui.sh --api
```

### 实现图像生成服务

```python
# backend/app/services/generator.py
import aiohttp
import base64
from app.config import settings

SD_API_URL = settings.SD_API_URL  # http://localhost:7860

async def generate_image(positive_prompt: str, negative_prompt: str) -> str:
    """调用 Stable Diffusion 生成图像"""

    payload = {
        "prompt": positive_prompt,
        "negative_prompt": negative_prompt,
        "steps": 30,
        "cfg_scale": 7,
        "width": 768,
        "height": 512,  # 16:9 比例，适合分镜
        "sampler_name": "DPM++ 2M Karras",
    }

    async with aiohttp.ClientSession() as session:
        async with session.post(
            f"{SD_API_URL}/sdapi/v1/txt2img",
            json=payload
        ) as response:
            result = await response.json()

    # 返回 base64 编码的图像
    return result['images'][0]

async def save_image(base64_data: str, filename: str) -> str:
    """保存图像到文件"""
    import os

    output_dir = "output/images"
    os.makedirs(output_dir, exist_ok=True)

    filepath = os.path.join(output_dir, filename)

    image_data = base64.b64decode(base64_data)
    with open(filepath, 'wb') as f:
        f.write(image_data)

    return filepath
```

### 整合到主流程

```python
# backend/app/services/storyboard.py

async def generate_storyboard_with_images(script_text: str) -> dict:
    """生成带图像的完整分镜"""

    # 1. 解析和规划（之前实现的）
    storyboard = await generate_storyboard(script_text)

    # 2. 为每个镜头生成图像
    for shot in storyboard['shots']:
        logger.info(f"生成镜头 {shot['id']} 的图像...")

        # 生成提示词
        prompts = await generate_image_prompt(shot)

        # 生成图像
        image_base64 = await generate_image(
            prompts['positive_prompt'],
            prompts['negative_prompt']
        )

        # 保存图像
        filename = f"shot_{shot['id']:03d}.png"
        filepath = await save_image(image_base64, filename)

        shot['image_path'] = filepath
        shot['prompts'] = prompts

    return storyboard
```

---

## Day 12：初步效果

### 测试结果

生成了第一版完整的分镜！

生成的分镜包含了完整的画面描述、镜头信息和 AI 生成的配图。每个镜头都有对应的提示词记录，方便后续调整和优化。

### 发现的问题

1. **人物不一致**：每个镜头的"小明"长得都不一样
2. **风格不统一**：有的镜头偏写实，有的偏卡通
3. **构图不准确**：镜头类型（特写/中景）不够准确

这些问题将在下一阶段解决。

---

## 第三阶段总结

| 任务 | 状态 | 耗时 |
|:---|:---|:---|
| 提示词转换服务 | ✅ | 4 小时 |
| SD WebUI 部署 | ✅ | 3 小时 |
| 图像生成服务 | ✅ | 4 小时 |
| 流程整合 | ✅ | 3 小时 |
| **总计** | - | **14 小时** |

### 经验总结

1. **图像生成是瓶颈**：每张图需要 10-30 秒，整体流程较慢
2. **提示词质量很重要**：直接影响生成效果
3. **一致性是难题**：这是下一阶段要解决的核心问题

---

[← 上一节：6.3.2 第二阶段](./section-03-02.md) | [下一节：6.3.4 第四阶段 →](./section-03-04.md)
