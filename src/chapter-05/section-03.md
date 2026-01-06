# 5.3 实现过程

> *"设计完成，开始编码。"*

---

## 第一步：创建项目结构

```
我：请创建标注系统的项目结构，按照我们设计的目录组织。

AI：好的，我来创建项目结构。

    [创建目录和文件]

    项目结构已创建：
    labeling-system/
    ├── app.py
    ├── config.py
    ├── requirements.txt
    ├── static/
    │   ├── css/style.css
    │   └── js/main.js
    ├── templates/index.html
    └── data/
        ├── images/
        ├── pairs.json
        └── results.json
```

---

## 第二步：实现后端 API

### Flask 主程序

```
我：请实现 app.py，包含所有 API 接口。

AI：好的，这是 Flask 主程序：
```

```python
# app.py
from flask import Flask, jsonify, request, render_template, send_from_directory
import json
import os
from datetime import datetime

app = Flask(__name__)

# 配置
DATA_DIR = 'data'
IMAGES_DIR = os.path.join(DATA_DIR, 'images')
PAIRS_FILE = os.path.join(DATA_DIR, 'pairs.json')
RESULTS_FILE = os.path.join(DATA_DIR, 'results.json')

def load_pairs():
    """加载图片对配置"""
    with open(PAIRS_FILE, 'r') as f:
        return json.load(f)

def load_results():
    """加载标注结果"""
    if not os.path.exists(RESULTS_FILE):
        return {"results": [], "current_index": 0}
    with open(RESULTS_FILE, 'r') as f:
        return json.load(f)

def save_results(data):
    """保存标注结果"""
    with open(RESULTS_FILE, 'w') as f:
        json.dump(data, f, indent=2, ensure_ascii=False)

@app.route('/')
def index():
    """主页"""
    return render_template('index.html')

@app.route('/images/<path:filename>')
def serve_image(filename):
    """提供图片文件"""
    return send_from_directory(IMAGES_DIR, filename)

@app.route('/api/pair')
def get_pair():
    """获取当前待标注的图片对"""
    pairs_data = load_pairs()
    results_data = load_results()

    pairs = pairs_data['pairs']
    current_index = results_data['current_index']

    if current_index >= len(pairs):
        return jsonify({
            "finished": True,
            "message": "所有图片对已标注完成"
        })

    pair = pairs[current_index]
    return jsonify({
        "index": current_index,
        "total": len(pairs),
        "pair_id": pair['id'],
        "image_a": f"/images/{pair['image_a']}",
        "image_b": f"/images/{pair['image_b']}",
        "finished": False
    })

@app.route('/api/label', methods=['POST'])
def submit_label():
    """提交标注结果"""
    data = request.json
    pair_id = data.get('pair_id')
    result = data.get('result')  # 'a', 'b', 'same'

    results_data = load_results()

    # 添加标注结果
    results_data['results'].append({
        "pair_id": pair_id,
        "result": result,
        "timestamp": datetime.now().isoformat()
    })

    # 更新当前索引
    results_data['current_index'] += 1

    save_results(results_data)

    return jsonify({
        "success": True,
        "next_index": results_data['current_index']
    })

@app.route('/api/progress')
def get_progress():
    """获取标注进度"""
    pairs_data = load_pairs()
    results_data = load_results()

    total = len(pairs_data['pairs'])
    labeled = results_data['current_index']

    return jsonify({
        "labeled": labeled,
        "total": total,
        "percentage": round(labeled / total * 100, 1) if total > 0 else 0
    })

@app.route('/api/prev', methods=['POST'])
def go_prev():
    """回退到上一对"""
    results_data = load_results()

    if results_data['current_index'] > 0:
        # 移除最后一个标注结果
        if results_data['results']:
            results_data['results'].pop()
        results_data['current_index'] -= 1
        save_results(results_data)

    return jsonify({"success": True})

@app.route('/api/skip', methods=['POST'])
def skip_pair():
    """跳过当前对"""
    results_data = load_results()
    pairs_data = load_pairs()

    if results_data['current_index'] < len(pairs_data['pairs']):
        results_data['current_index'] += 1
        save_results(results_data)

    return jsonify({"success": True})

@app.route('/api/export')
def export_results():
    """导出标注结果"""
    results_data = load_results()
    return jsonify(results_data)

if __name__ == '__main__':
    app.run(debug=True, port=5000)
```

---

## 第三步：实现前端页面

### HTML 模板

```
我：请实现 index.html 页面模板。

AI：好的，这是页面模板：
```

```html
<!-- templates/index.html -->
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>图片标注系统</title>
    <link rel="stylesheet" href="/static/css/style.css">
</head>
<body>
    <div class="container">
        <!-- 标题和进度 -->
        <header>
            <h1>图片标注系统</h1>
            <div class="progress-bar">
                <div class="progress-fill" id="progressFill"></div>
            </div>
            <p class="progress-text" id="progressText">加载中...</p>
        </header>

        <!-- 图片展示区 -->
        <main class="image-container" id="imageContainer">
            <div class="image-wrapper">
                <h2>图片 A</h2>
                <img id="imageA" src="" alt="图片A">
            </div>
            <div class="image-wrapper">
                <h2>图片 B</h2>
                <img id="imageB" src="" alt="图片B">
            </div>
        </main>

        <!-- 完成提示 -->
        <div class="finished-message" id="finishedMessage" style="display: none;">
            <h2>🎉 标注完成！</h2>
            <p>所有图片对已标注完成</p>
            <button onclick="exportResults()">导出结果</button>
        </div>

        <!-- 标注按钮 -->
        <div class="button-group" id="buttonGroup">
            <button class="btn btn-a" onclick="submitLabel('a')">
                <span class="key">1</span> A 更好
            </button>
            <button class="btn btn-same" onclick="submitLabel('same')">
                <span class="key">2</span> 差不多
            </button>
            <button class="btn btn-b" onclick="submitLabel('b')">
                <span class="key">3</span> B 更好
            </button>
        </div>

        <!-- 导航按钮 -->
        <div class="nav-group">
            <button class="btn-nav" onclick="goPrev()">← 上一对</button>
            <button class="btn-nav" onclick="skipPair()">跳过 →</button>
        </div>

        <!-- 快捷键提示 -->
        <footer>
            <p>快捷键: 1=A好 | 2=差不多 | 3=B好 | ←=上一对 | →=跳过</p>
        </footer>
    </div>

    <script src="/static/js/main.js"></script>
</body>
</html>
```

### JavaScript 逻辑

```javascript
// static/js/main.js

let currentPairId = null;

// 页面加载时获取第一对图片
document.addEventListener('DOMContentLoaded', () => {
    loadCurrentPair();
    updateProgress();
});

// 键盘快捷键
document.addEventListener('keydown', (e) => {
    switch(e.key) {
        case '1':
            submitLabel('a');
            break;
        case '2':
            submitLabel('same');
            break;
        case '3':
            submitLabel('b');
            break;
        case 'ArrowLeft':
            goPrev();
            break;
        case 'ArrowRight':
            skipPair();
            break;
    }
});

async function loadCurrentPair() {
    try {
        const response = await fetch('/api/pair');
        const data = await response.json();

        if (data.finished) {
            showFinished();
            return;
        }

        currentPairId = data.pair_id;
        document.getElementById('imageA').src = data.image_a;
        document.getElementById('imageB').src = data.image_b;

        // 显示图片容器，隐藏完成消息
        document.getElementById('imageContainer').style.display = 'flex';
        document.getElementById('buttonGroup').style.display = 'flex';
        document.getElementById('finishedMessage').style.display = 'none';

    } catch (error) {
        console.error('加载图片失败:', error);
    }
}

async function submitLabel(result) {
    if (!currentPairId) return;

    try {
        await fetch('/api/label', {
            method: 'POST',
            headers: {'Content-Type': 'application/json'},
            body: JSON.stringify({
                pair_id: currentPairId,
                result: result
            })
        });

        updateProgress();
        loadCurrentPair();

    } catch (error) {
        console.error('提交失败:', error);
    }
}

async function goPrev() {
    try {
        await fetch('/api/prev', {method: 'POST'});
        updateProgress();
        loadCurrentPair();
    } catch (error) {
        console.error('回退失败:', error);
    }
}

async function skipPair() {
    try {
        await fetch('/api/skip', {method: 'POST'});
        updateProgress();
        loadCurrentPair();
    } catch (error) {
        console.error('跳过失败:', error);
    }
}

async function updateProgress() {
    try {
        const response = await fetch('/api/progress');
        const data = await response.json();

        document.getElementById('progressText').textContent =
            `进度: ${data.labeled}/${data.total} (${data.percentage}%)`;
        document.getElementById('progressFill').style.width =
            `${data.percentage}%`;

    } catch (error) {
        console.error('更新进度失败:', error);
    }
}

function showFinished() {
    document.getElementById('imageContainer').style.display = 'none';
    document.getElementById('buttonGroup').style.display = 'none';
    document.getElementById('finishedMessage').style.display = 'block';
}

async function exportResults() {
    window.open('/api/export', '_blank');
}
```

---

## 第四步：添加样式

```css
/* static/css/style.css */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    background: #f5f5f5;
    min-height: 100vh;
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px;
}

header {
    text-align: center;
    margin-bottom: 30px;
}

header h1 {
    color: #333;
    margin-bottom: 15px;
}

.progress-bar {
    width: 100%;
    height: 20px;
    background: #ddd;
    border-radius: 10px;
    overflow: hidden;
}

.progress-fill {
    height: 100%;
    background: linear-gradient(90deg, #4CAF50, #8BC34A);
    transition: width 0.3s ease;
}

.progress-text {
    margin-top: 10px;
    color: #666;
}

.image-container {
    display: flex;
    gap: 20px;
    justify-content: center;
    margin-bottom: 30px;
}

.image-wrapper {
    flex: 1;
    max-width: 500px;
    background: white;
    border-radius: 10px;
    padding: 15px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.image-wrapper h2 {
    text-align: center;
    margin-bottom: 10px;
    color: #555;
}

.image-wrapper img {
    width: 100%;
    height: auto;
    border-radius: 5px;
}

.button-group {
    display: flex;
    justify-content: center;
    gap: 20px;
    margin-bottom: 20px;
}

.btn {
    padding: 15px 40px;
    font-size: 18px;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    transition: transform 0.2s, box-shadow 0.2s;
}

.btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 15px rgba(0,0,0,0.2);
}

.btn-a { background: #4CAF50; color: white; }
.btn-b { background: #2196F3; color: white; }
.btn-same { background: #FF9800; color: white; }

.btn .key {
    display: inline-block;
    background: rgba(255,255,255,0.3);
    padding: 2px 8px;
    border-radius: 4px;
    margin-right: 8px;
    font-size: 14px;
}

.nav-group {
    display: flex;
    justify-content: center;
    gap: 20px;
}

.btn-nav {
    padding: 10px 25px;
    background: #eee;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}

.btn-nav:hover {
    background: #ddd;
}

footer {
    text-align: center;
    margin-top: 30px;
    color: #999;
    font-size: 14px;
}

.finished-message {
    text-align: center;
    padding: 50px;
}

.finished-message h2 {
    font-size: 2em;
    margin-bottom: 20px;
}

.finished-message button {
    padding: 15px 30px;
    font-size: 16px;
    background: #4CAF50;
    color: white;
    border: none;
    border-radius: 8px;
    cursor: pointer;
}
```

---

## 第五步：测试和调试

### 创建测试数据

```
我：请创建一些测试数据，包括 pairs.json 和几张测试图片的占位符。

AI：好的，我来创建测试数据：
```

```json
// data/pairs.json
{
  "pairs": [
    {"id": "001", "image_a": "001_a.jpg", "image_b": "001_b.jpg"},
    {"id": "002", "image_a": "002_a.jpg", "image_b": "002_b.jpg"},
    {"id": "003", "image_a": "003_a.jpg", "image_b": "003_b.jpg"}
  ]
}
```

### 遇到的问题

**问题 1：图片加载失败**

```
我：图片显示不出来，控制台报 404 错误。

AI：这是因为图片路径配置问题。让我检查一下...
    [修改 app.py 中的图片路由]
    现在应该可以了。
```

**问题 2：键盘快捷键在输入框中也触发**

```
我：如果页面上有输入框，按 1/2/3 会同时触发标注，怎么办？

AI：好的，我来添加判断，在输入框中不触发快捷键：

    document.addEventListener('keydown', (e) => {
        // 如果焦点在输入框，不处理快捷键
        if (e.target.tagName === 'INPUT' || e.target.tagName === 'TEXTAREA') {
            return;
        }
        // ... 原有逻辑
    });
```

---

## 实现总结

| 阶段 | 耗时 | 说明 |
|:---|:---|:---|
| 项目结构 | 15 分钟 | AI 一次生成 |
| 后端 API | 1.5 小时 | 多次调整 |
| 前端页面 | 1 小时 | 包含样式 |
| 测试调试 | 1.5 小时 | 修复各种问题 |
| 优化完善 | 1 小时 | 细节打磨 |
| **总计** | **5.5 小时** | - |

---

## 本节小结

> **核心观点**
>
> 实现过程比预期顺利，主要时间花在：
> 1. 后端 API 的细节调整
> 2. 前后端联调
> 3. 各种边界情况的处理
>
> AI 生成的代码框架很好，但细节需要人工打磨。

下一节，我们来看看部署和实际使用的情况。

---

[← 上一节：5.2 系统设计](./section-02.md) | [下一节：5.4 部署与使用 →](./section-04.md)
