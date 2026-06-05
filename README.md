<p align="center">
  <img src="https://img.shields.io/badge/Vue-3.x-42b883?logo=vue.js" alt="Vue">
  <img src="https://img.shields.io/badge/CSS-Variables-1572b6?logo=css3" alt="CSS">
  <img src="https://img.shields.io/badge/7-pages%20verified-success" alt="7 pages">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="license">
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen" alt="PRs">
</p>

<h1 align="center">🇨🇳 中国式高端移动端 UI</h1>
<p align="center"><strong>Dark-first · Glassmorphism · Particle Canvas · Gold Accent</strong></p>
<p align="center">暗色优先 · 金色品牌 · 玻璃态 · 粒子动效 · 零硬编码</p>

---

## ✨ 设计理念 Design Philosophy

> **暗色底、金色魂、玻璃态、动起来**
>
> Dark base · Gold soul · Glass skin · Motion alive

| 原则 | 说明 |
|------|------|
| 🎨 **CSS 变量驱动** | 零硬编码颜色/阴影/圆角，浅色主题一键切换 |
| 💎 **金色稀缺使用** | `#d4a72c` 仅用于强调交互，每页 ≤5 处 |
| 🪟 **玻璃态卡片** | 半透明底 + 1px 淡边框，层次自然 |
| ✨ **粒子动效** | Canvas 绘制金色浮动粒子 + 连线，轻量独立组件 |
| 🎬 **交互必反馈** | `scale(0.96)` + 发光 + 变色，三联动 |
| 📱 **纯移动端** | 100% 宽流式布局，触控 ≥44px |

---

## 🚀 3 分钟上手

```bash
# 1. 复制 CSS 到你的项目
cp assets/style.css src/styles/

# 2. 复制粒子组件
cp assets/ParticleBg.vue src/components/

# 3. 在 main.ts 引入
import './styles/style.css'
```

```vue
<!-- 4. 开始使用 -->
<div class="page-content">
  <ParticleBg :count="35" />
  
  <div class="card-list stagger">
    <div class="wc-card card-hover" v-for="item in items" :key="item.id">
      <h3>{{ item.title }}</h3>
    </div>
  </div>
</div>
```

---

## 🧩 组件清单

| 组件 | 类名 | 用途 |
|------|------|------|
| 卡片基类 | `.wc-card` | 所有内容容器 |
| 悬停提升 | `.card-hover` | 3D lift + 金色描边 |
| 金色按钮 | `.btn-gold` | 主操作 |
| 描边按钮 | `.btn-outline` | 次要操作 |
| 标签 | `.tag-live` `.tag-upcoming` `.tag-finished` | 状态标记 |
| 表单 | `.form-input` | 输入框 |
| 弹窗 | `.modal-overlay` `.modal-content` | 全屏模态 |
| 粒子背景 | `<ParticleBg />` | Canvas 动效 |

---

## 🎬 动画系统

| 动画 | 类名 | 效果 |
|------|------|------|
| 🌊 列表交错 | `.stagger` | 子元素递增进场 |
| ✨ 金色流光 | `.text-shimmer` | Hero 标题 |
| 💫 呼吸光晕 | `.glow-pulse` | 排行榜冠军 |
| 🔢 数字弹入 | `.num-roll` | 金额/分数 |
| 🎉 彩带庆祝 | `.confetti-box` | 领奖台 |
| 💀 骨架屏 | `.skeleton-pulse` | 加载状态 |

---

## 🏆 实战验证

在 **[w.hhtc.top](https://w.hhtc.top)** 世界杯 AI 预测站全站 7 页部署：

- 📱 **首页** — 35 粒子 · 14 卡片 · text-shimmer
- 📅 **赛程页** — 145 卡片 · stagger · 10 联赛切换
- 🏅 **排行榜** — confetti-box · glow-pulse · num-roll
- 👤 **个人中心** — 金色高亮 · 粒子背景
- ⚽ **球队详情** — 五维雷达图 · 玻璃态
- 📰 **新闻详情** — 毛玻璃头部 · 富文本
- 📖 **玩法指南** — 8 模块 · 金色高亮

> ✅ 50+ 处 card-hover · 6 页粒子动效 · 4 页 num-roll · 全站零硬编码

---

## 🤖 AI 技能模式

把 `SKILL.md` 喂给 Claude / GPT / DeepSeek，AI 即按此标准产出前端代码。

```bash
# 作为 OpenClaw Skill 安装
skillhub install cn-luxury-mobile-ui
```

---

## 📂 项目结构

```
├── SKILL.md                    ← AI 技能定义
├── README.md                   ← 你正在看的
├── assets/
│   ├── style.css               ← 完整 CSS (~200行)
│   └── ParticleBg.vue          ← Vue 3 粒子组件 (~80行)
└── references/
    ├── design-tokens.md        ← CSS 变量定义
    ├── components.md           ← 核心组件 CSS
    ├── animations.md           ← 动画 @keyframes
    └── layout.md               ← 布局系统
```

---

## 📄 License

MIT © [qianyu1987](https://github.com/qianyu1987)

---

<p align="center">
  <sub>Built with ❤️ from real production code at w.hhtc.top</sub>
</p>
