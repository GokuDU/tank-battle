# 🎮 坦克大战 (Tank Battle)

一个纯 HTML/CSS/JavaScript 的网页坦克大战游戏，支持双人对战和人机对战模式。

## ✨ 功能特性

- **双人对战** — 两个玩家同屏对战，WASD + 空格 vs 方向键 + Enter
- **人机对战** — 挑战 AI 坦克，AI 会追踪、射击、躲避和收集道具
- **可破坏地形** — 砖墙可被子弹摧毁，钢墙不可破坏
- **道具系统** — 摧毁砖墙有概率掉落道具：
  - ⚡ 加速 — 移动速度提升
  - 🔥 速射 — 射击冷却缩短
  - 🛡️ 护盾 — 抵挡一次伤害
  - ❤️ 回血 — 恢复一点生命
- **粒子特效** — 爆炸、子弹拖尾、道具光晕
- **音效** — Web Audio API 生成的简单音效
- **分数系统** — 实时计分面板

## 🎮 操作方式

### 玩家 1（绿色坦克）
| 按键 | 操作 |
|------|------|
| W A S D | 移动 |
| 空格 | 射击 |

### 玩家 2（蓝色坦克）/ AI（红色坦克）
| 按键 | 操作 |
|------|------|
| ↑ ← ↓ → | 移动 |
| Enter | 射击 |

## 🚀 运行方式

直接用浏览器打开 `index.html` 即可开始游戏。

```bash
# 克隆仓库
git clone https://github.com/YOUR_USERNAME/tank-battle.git
cd tank-battle
# 用浏览器打开
open index.html  # macOS
start index.html # Windows
xdg-open index.html # Linux
```

或者直接访问 GitHub Pages：`https://YOUR_USERNAME.github.io/tank-battle/`

## 🛠️ 技术栈

- HTML5 Canvas 渲染
- 原生 JavaScript（无依赖）
- Web Audio API 音效
- 响应式键盘输入处理

## 📄 License

MIT
