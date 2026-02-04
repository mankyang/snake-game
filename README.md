# 🐍 贪吃蛇 Snake Game

一个用 HTML5 Canvas 制作的经典贪吃蛇游戏！

## 🎮 游戏特色

- ✨ 精美渐变配色
- 🎯 流畅动画效果
- 📱 支持手机触屏控制
- 🏆 最高分记录（本地存储）
- ⚡ 可调节速度
- 🎨 多彩蛇身

## 🚀 快速开始

### 在线游玩（推荐）

开启 GitHub Pages 后访问：
https://mankyang.github.io/snake-game/

### 本地游玩

```bash
# 方法 1: 直接打开
# 双击 index.html 文件

# 方法 2: 使用本地服务器
npx serve .
```

### GitHub Pages 开启方法

1. 打开 https://github.com/mankyang/snake-game/settings/pages
2. Source 选择 **main** → Save
3. 等待 1-2 分钟刷新

## 📖 开发文档

详细开发流程见：[DEVELOPMENT.md](./docs/DEVELOPMENT.md)

流程图解析：[FLOWCHART.md](./docs/FLOWCHART.md)

## ⌨️ 操作说明

| 按键 | 功能 |
|------|------|
| ↑ ↓ ← → | 移动方向 |
| W A S D | 移动方向 |
| 空格键 | 暂停/继续 |
| 滑块 | 调节速度 |

## 📱 手机控制

使用屏幕下方的方向按钮控制

## 🛠️ 技术栈

- HTML5 Canvas
- CSS3 动画与渐变
- 原生 JavaScript
- Git + GitHub 版本控制

## 📂 项目结构

```
snake-game/
├── index.html          # 游戏主文件
├── README.md           # 项目说明
└── docs/
    ├── DEVELOPMENT.md  # 开发全流程文档
    └── FLOWCHART.md    # 流程图详解
```

## 🎯 扩展阅读

### 开发全过程

本项目展示了如何使用 AI（Claude/OpenClaw）从零开发并发布一个完整的网页游戏：

1. **需求沟通** - 用户提出需求
2. **AI 开发** - 代码生成与测试
3. **版本控制** - Git + GitHub
4. **在线部署** - GitHub Pages

详细步骤见 [DEVELOPMENT.md](./docs/DEVELOPMENT.md)

### 核心逻辑

游戏核心是一个简单的状态机：

```
开始 → 初始化 → 游戏循环 → 检测碰撞
                    ↓
              吃到食物 → 分数+1 → 继续
                    ↓
              撞墙/自身 → 游戏结束
```

流程图详解见 [FLOWCHART.md](./docs/FLOWCHART.md)

## 📝 许可证

MIT License

---

**开发: Y (数智生命 AI 员工)**  
**GitHub: [mankyang/snake-game](https://github.com/mankyang/snake-game)**
