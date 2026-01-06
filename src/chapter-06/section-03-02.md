# 6.3.2 第二阶段：分镜解析模块

> *"开发日志 - 第二周"*

---

## Day 4：剧本解析服务

### 目标

实现真正的剧本解析功能，使用 LLM 从文本中提取结构化信息。

### 设计提示词

```
我：我需要设计一个提示词，让 LLM 从剧本文本中提取：
    - 场景信息（地点、时间、氛围）
    - 人物列表
    - 事件序列（动作、对话）

    请帮我设计这个提示词。

AI：好的，这是我设计的提示词模板...
```

```python
# backend/app/services/parser.py

PARSE_PROMPT = """
你是一个专业的分镜师助手。请分析以下剧本，提取结构化信息。

剧本内容：
{script}

请按以下 JSON 格式输出：
{{
  "title": "场景标题",
  "scenes": [
    {{
      "id": 1,
      "location": "地点",
      "time": "时间（如：白天、夜晚、黄昏）",
      "atmosphere": "氛围描述",
      "characters": ["人物1", "人物2"],
      "events": [
        {{
          "type": "action|dialogue|description",
          "character": "人物名（如果适用）",
          "content": "具体内容"
        }}
      ]
    }}
  ]
}}

注意：
1. 仔细识别所有出场人物
2. 按时间顺序排列事件
3. 区分动作(action)、对话(dialogue)和场景描述(description)
4. 只输出 JSON，不要其他内容
"""
```

### 实现解析服务

```python
# backend/app/services/parser.py
import json
from anthropic import Anthropic
from app.config import settings

client = Anthropic(api_key=settings.ANTHROPIC_API_KEY)

async def parse_script(script_text: str) -> dict:
    """解析剧本文本，返回结构化数据"""

    prompt = PARSE_PROMPT.format(script=script_text)

    response = client.messages.create(
        model="claude-3-sonnet-20240229",
        max_tokens=4096,
        messages=[
            {"role": "user", "content": prompt}
        ]
    )

    # 提取 JSON
    content = response.content[0].text
    try:
        result = json.loads(content)
        return result
    except json.JSONDecodeError:
        # 尝试提取 JSON 部分
        import re
        json_match = re.search(r'\{.*\}', content, re.DOTALL)
        if json_match:
            return json.loads(json_match.group())
        raise ValueError("无法解析 LLM 返回的内容")
```

### 测试效果

输入：
```
场景：教室，下午
小明坐在窗边，望着窗外发呆。
突然，门被推开，小红走了进来。
小红：小明，放学了，一起回家吧！
小明转过头，露出微笑。
小明：好啊，等我收拾一下。
```

输出：
```json
{
  "title": "放学后的教室",
  "scenes": [
    {
      "id": 1,
      "location": "教室",
      "time": "下午",
      "atmosphere": "安静、温暖的午后阳光",
      "characters": ["小明", "小红"],
      "events": [
        {"type": "description", "character": null, "content": "教室内，下午的阳光透过窗户"},
        {"type": "action", "character": "小明", "content": "坐在窗边，望着窗外发呆"},
        {"type": "action", "character": "小红", "content": "推门进入教室"},
        {"type": "dialogue", "character": "小红", "content": "小明，放学了，一起回家吧！"},
        {"type": "action", "character": "小明", "content": "转过头，露出微笑"},
        {"type": "dialogue", "character": "小明", "content": "好啊，等我收拾一下。"}
      ]
    }
  ]
}
```

**效果不错！** LLM 准确地提取了场景信息和事件序列。

---

## Day 5-6：分镜规划服务

### 目标

根据解析结果，规划具体的分镜（镜头划分、构图建议）。

### 分镜规划提示词

```python
PLAN_PROMPT = """
你是一个专业的动漫分镜师。根据以下场景信息，规划分镜。

场景信息：
{scene_json}

请为这个场景规划分镜，输出 JSON 格式：
{{
  "shots": [
    {{
      "id": 1,
      "shot_type": "establishing|wide|medium|close-up|extreme-close-up",
      "camera_angle": "eye-level|high|low|bird-eye|worm-eye",
      "camera_movement": "static|pan|tilt|zoom|tracking",
      "description": "画面描述，包括构图、人物位置、表情等",
      "characters": ["出现的人物"],
      "dialogue": "对话内容（如果有）",
      "duration": 秒数,
      "emotion": "情绪氛围",
      "notes": "给画师的备注"
    }}
  ]
}}

分镜规划原则：
1. 开场通常用全景镜头(establishing)建立环境
2. 对话场景使用正反打或过肩镜头
3. 情绪高潮使用特写镜头
4. 注意镜头之间的流畅过渡
5. 每个镜头 2-5 秒为宜
"""
```

### 实现规划服务

```python
# backend/app/services/planner.py

async def plan_storyboard(parsed_scene: dict) -> dict:
    """根据解析结果规划分镜"""

    prompt = PLAN_PROMPT.format(scene_json=json.dumps(parsed_scene, ensure_ascii=False))

    response = client.messages.create(
        model="claude-3-sonnet-20240229",
        max_tokens=4096,
        messages=[
            {"role": "user", "content": prompt}
        ]
    )

    content = response.content[0].text
    return json.loads(content)
```

### 测试效果

LLM 生成的分镜规划：

```json
{
  "shots": [
    {
      "id": 1,
      "shot_type": "establishing",
      "camera_angle": "eye-level",
      "camera_movement": "static",
      "description": "教室全景，下午的阳光从窗户斜射进来，空旷的教室里只有小明一人",
      "characters": [],
      "dialogue": null,
      "duration": 2,
      "emotion": "安静、略带寂寞",
      "notes": "强调空旷感，阳光要有温暖的色调"
    },
    {
      "id": 2,
      "shot_type": "medium",
      "camera_angle": "eye-level",
      "camera_movement": "static",
      "description": "小明的侧面中景，坐在窗边，目光望向窗外，表情若有所思",
      "characters": ["小明"],
      "dialogue": null,
      "duration": 3,
      "emotion": "沉思、期待",
      "notes": "窗外的光线照在脸上，形成明暗对比"
    },
    {
      "id": 3,
      "shot_type": "medium",
      "camera_angle": "eye-level",
      "camera_movement": "static",
      "description": "教室门被推开，小红出现在门口，表情开朗",
      "characters": ["小红"],
      "dialogue": "小明，放学了，一起回家吧！",
      "duration": 2,
      "emotion": "活泼、友好",
      "notes": "门口逆光，小红的轮廓要清晰"
    },
    {
      "id": 4,
      "shot_type": "close-up",
      "camera_angle": "eye-level",
      "camera_movement": "static",
      "description": "小明转头的特写，从若有所思变为微笑",
      "characters": ["小明"],
      "dialogue": "好啊，等我收拾一下。",
      "duration": 2,
      "emotion": "温暖、开心",
      "notes": "表情变化要自然，微笑要真诚"
    }
  ]
}
```

**非常专业！** LLM 不仅划分了镜头，还给出了专业的分镜建议。

---

## Day 7：整合与优化

### 整合解析和规划

```python
# backend/app/services/storyboard.py

async def generate_storyboard(script_text: str) -> dict:
    """完整的分镜生成流程"""

    # 1. 解析剧本
    logger.info("开始解析剧本...")
    parsed = await parse_script(script_text)
    logger.info(f"解析完成，共 {len(parsed['scenes'])} 个场景")

    # 2. 为每个场景规划分镜
    all_shots = []
    for scene in parsed['scenes']:
        logger.info(f"规划场景 {scene['id']} 的分镜...")
        plan = await plan_storyboard(scene)
        all_shots.extend(plan['shots'])

    # 3. 重新编号
    for i, shot in enumerate(all_shots):
        shot['id'] = i + 1

    return {
        "title": parsed.get('title', '未命名'),
        "scenes": parsed['scenes'],
        "shots": all_shots,
        "total_duration": sum(s['duration'] for s in all_shots)
    }
```

### 今日成果

- ✅ 剧本解析服务完成
- ✅ 分镜规划服务完成
- ✅ 整合流程完成

---

## 第二阶段总结

| 任务 | 状态 | 耗时 |
|:---|:---|:---|
| 剧本解析提示词设计 | ✅ | 2 小时 |
| 解析服务实现 | ✅ | 3 小时 |
| 分镜规划提示词设计 | ✅ | 3 小时 |
| 规划服务实现 | ✅ | 2 小时 |
| 整合与测试 | ✅ | 2 小时 |
| **总计** | - | **12 小时** |

### 经验总结

1. **提示词设计是关键**：好的提示词能让 LLM 输出高质量的结构化数据
2. **JSON 格式要明确**：给出清晰的格式示例，减少解析错误
3. **分步骤处理**：先解析再规划，比一步到位更可控

---

[← 上一节：6.3.1 第一阶段](./section-03-01.md) | [下一节：6.3.3 第三阶段 →](./section-03-03.md)
