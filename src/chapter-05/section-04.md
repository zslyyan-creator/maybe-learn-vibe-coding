# 5.4 部署与使用

> *"做出来只是第一步，用起来才是关键。"*

---

## 本地部署

### 安装依赖

```bash
# 创建虚拟环境
python -m venv venv
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate   # Windows

# 安装依赖
pip install flask
```

### 准备数据

1. 将待标注的图片放入 `data/images/` 目录
2. 按照命名规则：`{id}_a.jpg` 和 `{id}_b.jpg`
3. 编辑 `data/pairs.json`，配置图片对

```json
{
  "pairs": [
    {"id": "001", "image_a": "001_a.jpg", "image_b": "001_b.jpg"},
    {"id": "002", "image_a": "002_a.jpg", "image_b": "002_b.jpg"}
  ]
}
```

### 启动服务

```bash
python app.py
```

打开浏览器访问 `http://localhost:5000`

---

## 实际使用效果

### 标注效率

在实际使用中，标注效率大大提升：

| 方式 | 每对耗时 | 100 对耗时 |
|:---|:---|:---|
| Excel + 手动打开图片 | 30-60 秒 | 50-100 分钟 |
| 标注系统 | 5-10 秒 | 8-17 分钟 |

**效率提升约 5-6 倍！**

### 用户反馈

让同事试用后，收到的反馈：

> "比之前用 Excel 方便多了！"
>
> "键盘快捷键很好用，不用动鼠标。"
>
> "能不能加个放大图片的功能？"

### 后续优化

根据反馈，我又添加了几个功能：

```
我：请添加点击图片放大查看的功能。

AI：好的，我来添加图片放大功能...
    [添加模态框和点击事件]
```

```
我：请添加标注历史查看功能，可以看到之前标注过的结果。

AI：好的，我来添加历史查看页面...
    [创建 history.html 和相关 API]
```

---

## 数据导出

标注完成后，可以导出结果：

### 方式一：直接访问 API

```bash
curl http://localhost:5000/api/export > results.json
```

### 方式二：页面上点击导出按钮

标注完成后，页面会显示"导出结果"按钮。

### 导出格式

```json
{
  "results": [
    {
      "pair_id": "001",
      "result": "a",
      "timestamp": "2025-01-06T10:30:00"
    },
    {
      "pair_id": "002",
      "result": "b",
      "timestamp": "2025-01-06T10:30:15"
    }
  ],
  "current_index": 100
}
```

### 转换为训练数据

```python
# 将标注结果转换为模型训练格式
import json

with open('results.json') as f:
    data = json.load(f)

training_data = []
for item in data['results']:
    pair_id = item['pair_id']
    result = item['result']

    if result == 'a':
        # A 比 B 好
        training_data.append({
            'winner': f'{pair_id}_a.jpg',
            'loser': f'{pair_id}_b.jpg'
        })
    elif result == 'b':
        # B 比 A 好
        training_data.append({
          ': f'{pair_id}_b.jpg',
            'loser': f'{pair_id}_a.jpg'
        })
    # 'same' 的情况可以忽略或特殊处理

print(f"生成 {len(training_data)} 条训练数据")
```

---

## 多人协作

如果需要多人同时标注，可以：

### 方案一：分配不同的数据集

```
data/
├── user1/
│   ├── images/
│   ├── pairs.json
│   └── results.json
├── user2/
│   ├── images/
│   ├── pairs.json
│   └── results.json
```

每个用户运行独立的实例。

### 方案二：部署到内网服务器

```bash
# 允许局域网访问
python app.py --host 0.0.0.0 --port 5000
```

其他人通过 `http://服务器IP:5000` 访问。

> **注意**：多人同时标注同一数据集可能会有冲突，建议分配不同的数据子集。

---

## 常见问题

### Q1：图片太大，加载很慢

**解决**：预先压缩图片，或添加图片懒加载。

```python
# 使用 Pillow 压缩图片
from PIL import Image

def compress_image(input_path, output_path, max_size=800):
    img = Image.open(input_path)
    img.thumbnail((max_size, max_size))
    img.save(output_path, quality=85)
```

### Q2：不小心关闭了浏览器，进度丢失了吗？

**不会**。每次标注都会立即保存到 `results.json`，重新打开会从上次的位置继续。

### Q3：想要修改之前的标注怎么办？

可以使用"上一对"按钮回退，或者直接编辑 `results.json` 文件。

---

## 本节小结

> **核心观点**
>
> 标注系统成功部署并投入使用：
> - 本地部署简单，几分钟就能启动
> - 标注效率提升 5-6 倍
> - 支持数据导出，方便后续处理
> - 可以扩展支持多人协作

下一节，我们来反思这个项目中关于数据安全的考量。

---

[← 上一节：5.3 实现过程](./section-03.md) | [下一节：5.5 反思：数据安全的边界 →](./section-05.md)
