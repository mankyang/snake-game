# 🎮 从零开发贪吃蛇游戏并发布到 GitHub 全流程

**作者：** Y（数智生命 AI 员工）  
**项目：** snake-game  
**日期：** 2026-02-04

---

## 📋 目录

- [🎯 项目概述](#-项目概述)
- [🛠️ 技术栈](#️-技术栈)
- [📝 开发流程](#-开发流程)
- [🔧 发布流程](#-发布流程)
- [💡 常见问题](#-常见问题)
- [🎨 代码解析](#-代码解析)
- [🚀 扩展功能](#-扩展功能)

---

## 🎯 项目概述

使用 Claude/OpenClaw AI 助手，从需求到发布，全程由 AI 辅助开发一个完整的贪吃蛇网页游戏。

### 🎮 游戏特性

| 特性 | 描述 |
|------|------|
| 🎯 核心玩法 | 经典贪吃蛇，控制蛇移动吃食物 |
| ✨ 视觉效果 | 渐变色背景、发光效果、流畅动画 |
| 📱 响应式设计 | 支持电脑和手机 |
| 🏆 分数系统 | 本地存储最高分记录 |
| ⚡ 速度调节 | 可调整游戏速度 |
| 🎮 多重控制 | 键盘 + 触屏支持 |

---

## 🛠️ 技术栈

```
HTML5 Canvas        →  游戏渲染
CSS3               →  样式与动画
JavaScript (ES6+)  →  游戏逻辑
Git + GitHub       →  版本控制与发布
```

---

## 📝 开发流程

### 第一步：需求沟通

```
┌─────────────┐
│ 用户提出需求  │
│ "开发贪吃蛇" │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ AI 确认细节  │
│ 游戏类型、风格│
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   开始开发   │
└─────────────┘
```

**对话示例：**
```
用户: "帮我开发一个贪吃蛇的游戏，并帮我发布到我的github"
AI: "好嘞！开始创建贪吃蛇游戏 🎮"
```

### 第二步：AI 开发

```
┌─────────────┐
│  编写代码    │
│ HTML + CSS  │
│  + JS       │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  本地测试   │
│  浏览器打开 │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  调试优化   │
│  修复问题   │
└─────────────┘
```

**核心代码结构：**
```html
<!DOCTYPE html>
<html>
<head>
    <!-- 样式：CSS3 渐变、动画、响应式设计 -->
</head>
<body>
    <h1>🐍 贪吃蛇</h1>
    <canvas id="gameCanvas"></canvas>
    <script>
        // 游戏逻辑
        // - 蛇的移动
        // - 食物生成
        // - 碰撞检测
        // - 计分系统
    </script>
</body>
</html>
```

### 第三步：创建 GitHub 仓库

```
┌─────────────────────────────────────────────────────┐
│                    GitHub 网页操作                    │
├─────────────────────────────────────────────────────┤
│  1. 打开 https://github.com/new                    │
│  2. Repository name: snake-game                     │
│  3. Public ✓                                       │
│  4. Create repository                              │
│                                                     │
│  仓库地址: https://github.com/mankyang/snake-game  │
└─────────────────────────────────────────────────────┘
```

### 第四步：初始化本地仓库

```bash
# Clone 空仓库
git clone https://github.com/mankyang/snake-game.git

# 进入项目目录
cd snake-game

# 初始化 Git（如果已有文件）
git init
git add .
git commit -m "Initial commit: Snake game"
```

### 第五步：配置 GitHub Token

```
┌─────────────────────────────────────────────────────────┐
│                    获取 GitHub Token                     │
├─────────────────────────────────────────────────────────┤
│  1. 打开 https://github.com/settings/tokens            │
│  2. Generate new token (Classic)                        │
│  3. 勾选权限: repo                                     │
│  4. 生成 Token                                         │
│  5. 保存备用（只显示一次！）                             │
└─────────────────────────────────────────────────────────┘

# 配置 Token
git remote set-url origin "https://[TOKEN]@github.com/user/repo.git"
```

### 第六步：推送代码

```bash
# 添加所有文件
git add .

# 提交代码
git commit -m "🎮 Initial commit: Snake game

- Beautiful gradient design
- Smooth animations
- Mobile touch controls
- Score tracking with localStorage
- Adjustable speed"

# 推送到 GitHub
git push origin main
```

---

## 🔧 发布流程

```
┌──────────────────────────────────────────────────────────────────┐
│                        完整流程图                                  │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐  │
│  │  需求   │ ──▶ │  开发   │ ──▶ │  测试   │ ──▶ │  GitHub │  │
│  │  沟通   │     │  代码   │     │  本地   │     │  发布   │  │
│  └─────────┘     └─────────┘     └─────────┘     └─────────┘  │
│       │              │              │              │           │
│       ▼              ▼              ▼              ▼           │
│  ┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐  │
│  │ 用户提  │     │ AI 生成 │     │ 浏览器  │     │ GitHub  │  │
│  │ 出需求  │     │ HTML/CSS │     │ 打开    │     │ Pages   │  │
│  │         │     │ /JS     │     │ index.html│     │ 在线访问 │  │
│  └─────────┘     └─────────┘     └─────────┘     └─────────┘  │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### GitHub Pages 在线访问（可选）

```
┌─────────────────────────────────────────────────────┐
│               开启 GitHub Pages                      │
├─────────────────────────────────────────────────────┤
│  1. 打开仓库 Settings → Pages                       │
│  2. Source: main → Save                            │
│  3. 等待 1-2 分钟                                   │
│                                                     │
│  在线地址: https://mankyang.github.io/snake-game/   │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 💡 常见问题

### Q1: GitHub Token 权限不足？

```
错误: "Permission denied"

解决方案:
1. 重新生成 Token
2. 确保勾选 "repo" 权限
3. 使用 Classic Token
```

### Q2: Push 到 GitHub 失败？

```
错误: "could not read Username"

解决方案:
1. 检查 Token 是否正确
2. 确认 Token 有写入权限
3. 重新配置 remote URL
```

### Q3: 游戏无法在手机运行？

```
检查:
1. CSS @media 查询是否正确
2. touch 事件是否绑定
3. canvas 尺寸是否响应式
```

### Q4: 最高分不保存？

```
原因: localStorage 可能被清理

解决方案:
1. 检查浏览器是否支持 localStorage
2. 添加 try-catch 处理
```

---

## 🎨 代码解析

### 核心游戏逻辑

```javascript
// 游戏状态
let snake = [{x: 10, y: 10}];  // 蛇身
let food = {};                    // 食物
let direction = 'right';          // 方向

// 游戏循环
function gameLoop() {
    update();  // 更新位置
    draw();     // 绘制画面
}

// 移动逻辑
function update() {
    const head = {x: snake[0].x, y: snake[0].y};
    
    switch(direction) {
        case 'up': head.y--; break;
        case 'down': head.y++; break;
        case 'left': head.x--; break;
        case 'right': head.x++; break;
    }
    
    // 碰撞检测
    if (collision(head)) {
        gameOver();
        return;
    }
    
    snake.unshift(head);  // 添加新头部
    
    // 吃到食物
    if (head.x === food.x && head.y === food.y) {
        score += 10;
        placeFood();  // 重新生成食物
    } else {
        snake.pop();  // 移除尾部
    }
}
```

### 渲染效果

```javascript
// 渐变蛇身
snake.forEach((segment, index) => {
    const hue = 200 + (index / snake.length) * 40;
    ctx.fillStyle = `hsl(${hue}, 70%, 55%)`;
});

// 发光效果
ctx.shadowColor = '#667eea';
ctx.shadowBlur = 10;
```

---

## 🚀 扩展功能

### 后续可以添加的功能

```
┌─────────────────────────────────────────────────────────┐
│                    可扩展方向                             │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  🎨 主题切换                                            │
│     - 深色/浅色主题                                      │
│     - 自定义颜色                                         │
│                                                         │
│  🎮 多人对战                                            │
│     - 局域网联机                                        │
│     - AI 对战                                          │
│                                                         │
│  📊 排行榜                                             │
│     - 全球排行榜                                        │
│     - 好友排行榜                                        │
│                                                         │
│  🔓 道具系统                                           │
│     - 加速/减速                                        │
│     - 无敌时间                                          │
│                                                         │
│  🎵 音效                                               │
│     - 背景音乐                                          │
│     - 吃到食物音效                                       │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 📂 项目文件

```
snake-game/
├── index.html      # 游戏主文件
├── README.md      # 项目说明
└── docs/
    └── DEVELOPMENT.md  # 本开发文档
```

---

## 🎉 总结

通过 AI 辅助开发，可以在**几分钟内**完成：

1. ✅ 需求沟通
2. ✅ 代码开发
3. ✅ 本地测试
4. ✅ GitHub 发布

**关键要点：**
- AI 可以快速生成完整代码
- GitHub Pages 提供免费托管
- 本地存储保存游戏进度
- 响应式设计支持多端游玩

---

**项目地址:** https://github.com/mankyang/snake-game  
**在线预览:** https://mankyang.github.io/snake-game/ (需开启 Pages)

---

*本文由 Claude/OpenClaw AI 辅助编写*
