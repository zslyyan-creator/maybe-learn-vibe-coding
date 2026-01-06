# 4.3 实现过程

> *"纸上得来终觉浅，绝知此事要躬行。"*

---

## 第一步：创建项目结构

首先，我让 AI 创建基础的项目结构：

```
我：请创建婚礼请柬项目的基础结构，包括：
    - index.html
    - style.css
    - script.js
    - images 文件夹

AI：好的，我来创建项目结构。

    [创建 index.html]
    [创建 style.css]
    [创建 script.js]
    [创建 images/]

    项目结构已创建完成：
    wedding/
    ├── index.html
    ├── style.css
    ├── script.js
    └── images/

    现在我们可以开始填充内容了。
```

---

## 第二步：实现基础 HTML 结构

```
我：请实现 index.html 的基础结构，包含：
    1. 顶部标题区域
    2. 新人信息区域（预留照片位置）
    3. 婚礼信息区域
    4. 地图区域
    5. 倒计时区域

    先不要写样式，只要结构。

AI：好的，这是基础的 HTML 结构：
```

AI 生成的 HTML：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>婚礼请柬 - 新郎 & 新娘</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <!-- 顶部标题 -->
    <header class="header">
        <h1>婚礼请柬</h1>
        <p class="subtitle">诚邀您参加我们的婚礼</p>
    </header>

    <!-- 新人信息 -->
    <section class="couple-section">
        <div class="couple-photo">
            <img src="images/couple.jpg" alt="新人合照">
        </div>
        <div class="couple-names">
            <span class="groom">新郎名</span>
            <span class="heart">❤️</span>
            <span class="bride">新娘名</span>
        </div>
    </section>

    <!-- 婚礼信息 -->
    <section class="wedding-info">
        <div class="info-item">
            <span class="icon">📅</span>
            <span class="label">日期</span>
            <span class="value">2024年11月18日 星期一</span>
        </div>
        <div class="info-item">
            <span class="icon">⏰</span>
            <span class="label">时间</span>
            <span class="value">上午 11:18</span>
        </div>
        <div class="info-item">
            <span class="icon">📍</span>
            <span class="label">地点</span>
            <span class="value">XX大酒店 3楼宴会厅</span>
        </div>
        <div class="info-item">
            <span class="icon">🏠</span>
            <span class="label">地址</span>
            <span class="value">XX市XX区XX路XX号</span>
        </div>
    </section>

    <!-- 地图区域 -->
    <section class="map-section">
        <h2>位置导航</h2>
        <a href="https://maps.google.com/?q=酒店地址" target="_blank">
            <img src="images/map.png" alt="酒店位置地图" class="map-image">
            <p class="map-hint">点击查看详细地图</p>
        </a>
    </section>

    <!-- 倒计时 -->
    <section class="countdown-section">
        <h2>距离婚礼还有</h2>
        <div class="countdown" id="countdown">
            <div class="countdown-item">
                <span class="number" id="days">00</span>
                <span class="unit">天</span>
            </div>
            <div class="countdown-item">
                <span class="number" id="hours">00</span>
                <span class="unit">时</span>
            </div>
            <div class="countdown-item">
                <span class="number" id="minutes">00</span>
                <span class="unit">分</span>
            </div>
            <div class="countdown-item">
                <span class="number" id="seconds">00</span>
                <span class="unit">秒</span>
            </div>
        </div>
    </section>

    <!-- 页脚 -->
    <footer class="footer">
        <p>期待您的光临 💕</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
```

我检查了一下，结构很清晰，符合预期。

---

## 第三步：添加样式

```
我：现在请添加 CSS 样式，要求：
    1. 整体风格温馨浪漫，使用粉色系
    2. 响应式设计，手机优先
    3. 照片区域是圆形
    4. 倒计时数字要醒目
    5. 添加一些简单的动画效果

AI：好的，我来设计样式：
```

AI 生成的 CSS（部分）：

```css
/* 基础样式 */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'PingFang SC', 'Microsoft YaHei', sans-serif;
    background: linear-gradient(135deg, #fff5f5 0%, #ffeef8 100%);
    min-height: 100vh;
    color: #333;
}

/* 顶部标题 */
.header {
    text-align: center;
    padding: 40px 20px;
    background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 100%);
    color: white;
}

.header h1 {
    font-size: 2.5rem;
    margin-bottom: 10px;
    text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
}

/* 新人照片 - 圆形 */
.couple-photo {
    width: 200px;
    height: 200px;
    margin: 0 auto 20px;
    border-radius: 50%;
    overflow: hidden;
    border: 5px solid #ff9a9e;
    box-shadow: 0 10px 30px rgba(255,154,158,0.3);
}

.couple-photo img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

/* 新人姓名 */
.couple-names {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 15px;
    font-size: 1.8rem;
    font-weight: bold;
}

.heart {
    animation: heartbeat 1.5s ease-in-out infinite;
}

@keyframes heartbeat {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.2); }
}

/* 倒计时 */
.countdown {
    display: flex;
    justify-content: center;
    gap: 15px;
}

.countdown-item {
    background: white;
    padding: 15px 20px;
    border-radius: 10px;
    box-shadow: 0 5px 15px rgba(0,0,0,0.1);
    text-align: center;
}

.countdown-item .number {
    display: block;
    font-size: 2.5rem;
    font-weight: bold;
    color: #ff6b6b;
}

/* 响应式设计 */
@media (max-width: 480px) {
    .header h1 {
        font-size: 1.8rem;
    }

    .couple-photo {
        width: 150px;
        height: 150px;
    }

    .countdown-item .number {
        font-size: 1.8rem;
    }
}
```

---

## 第四步：实现倒计时功能

```
我：请实现倒计时的 JavaScript 功能。
    婚礼时间是 2024年11月18日 11:18。

AI：好的，这是倒计时的实现：
```

```javascript
// script.js

// 婚礼时间
const weddingDate = new Date('2024-11-18T11:18:00');

function updateCountdown() {
    const now = new Date();
    const diff = weddingDate - now;

    // 如果婚礼已经开始
    if (diff <= 0) {
        document.getElementById('days').textContent = '00';
        document.getElementById('hours').textContent = '00';
        document.getElementById('minutes').textContent = '00';
        document.getElementById('seconds').textContent = '00';
        return;
    }

    // 计算天、时、分、秒
    const days = Math.floor(diff / (1000 * 60 * 60 * 24));
    const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
    const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
    const seconds = Math.floor((diff % (1000 * 60)) / 1000);

    // 更新显示（补零）
    document.getElementById('days').textContent = String(days).padStart(2, '0');
    document.getElementById('hours').textContent = String(hours).padStart(2, '0');
    document.getElementById('minutes').textContent = String(minutes).padStart(2, '0');
    document.getElementById('seconds').textContent = String(seconds).padStart(2, '0');
}

// 页面加载时立即更新一次
updateCountdown();

// 每秒更新一次
setInterval(updateCountdown, 1000);
```

---

## 第五步：调试和优化

在浏览器中打开页面后，我发现了几个问题：

### 问题 1：照片没有显示

```
我：照片没有显示，显示的是 alt 文本。

AI：这是因为还没有放入实际的图片文件。请将新人合照命名为
    couple.jpg 放入 images 文件夹。

    如果图片格式不是 jpg，需要修改 HTML 中的文件名。
```

### 问题 2：手机上字体太小

```
我：在手机上看，婚礼信息的字体有点小，不太容易看清。

AI：好的，我来调整响应式样式：

    [修改 style.css]

    增加了手机端的字体大小，现在应该更清晰了。
```

### 问题 3：想要添加渐入动画

```
我：页面加载时，能不能让各个区域依次渐入显示？

AI：可以的，我来添加渐入动画：

    [修改 style.css，添加动画]
    [修改 script.js，添加动画触发逻辑]

    现在页面加载时，各区域会依次淡入显示。
```

---

## 实现过程总结

整个实现过程大约*：

| 阶段 | 耗时 | 说明 |
|:---|:---|:---|
| 创建结构 | 10 分钟 | AI 一次生成 |
| HTML 实现 | 15 分钟 | AI 生成 + 我检查 |
| CSS 样式 | 40 分钟 | 多次调整 |
| JavaScript | 15 分钟 | AI 一次生成 |
| 调试优化 | 50 分钟 | 发现问题 → 反馈 → 修改 |
| 最终调整 | 20 分钟 | 细节打磨 |

### 与 AI 的对话轮次

- 总对话轮次：约 25 轮
- 主要是样式调整和问题修复
- AI 的代码质量整体不错，大部分可以直接用

---

## 关键提示词记录

以下是一些效果比较好的提示词：

### 创建结构时

```
请创建婚礼请柬项目的基础结构，包括：
- index.html
- style.css
- script.js
- images 文件夹
```

### 实现样式时

```
现在请添加 CSS 样式，要求：
1. 整体风格温馨浪漫，使用粉色系
2. 响应式设计，手机优先
3. 照片区域是圆形
4. 倒计时数字要醒目
5. 添加一些简单的动画效果
```

### 修复问题时

```
在手机上看，婚礼信息的字体有点小，不太容易看清。
请调整响应式样式，让手机端的字体更大一些。
```

---

## 本节小结

> **核心观点**
>
> 实现过程比预期顺利。AI 生成的代码质量不错，大部分可以直接使用。主要的时间花在了样式调整和细节优化上。关键是要：
> 1. 分步骤进行，不要一次性提出所有需求
> 2. 及时检查结果，发现问题立即反馈
> 3. 保持耐心，多次迭代是正常的

下一节，我们来看看最终的成果。

---

[← 上一节：4.2 需求分析](./section-02.md) | [下一节：4.4 成果展示 →](./section-04.md)
