# 中国式高端移动端 UI — CN Luxury Mobile UI

基于 w.hhtc.top 全站实战验证的移动端高端UI设计系统。

## 设计理念

**暗色底、金色魂、玻璃态、动起来**

- 默认暗色极深底，浅色通过 CSS 变量全量切换
- 品牌金色 `#d4a72c` 稀缺使用，强调交互
- 半透明玻璃态卡片 + 粒子动效
- 所有交互必有视觉反馈

## 速用

```bash
# 直接复制 style.css 到你的项目
cp assets/style.css src/styles/

# 复制粒子组件
cp assets/ParticleBg.vue src/components/
```

## 结构

```
├── SKILL.md                    # AI技能定义（给AI读）
├── README.md                   # 给人类读
├── assets/
│   ├── style.css               # 完整CSS（~200行，含变量/组件/动画/布局）
│   └── ParticleBg.vue          # Vue 3粒子动效组件
└── references/
    ├── design-tokens.md        # CSS变量完整定义
    ├── components.md           # 7个核心组件CSS
    ├── animations.md           # 全部动画系统
    └── layout.md               # 布局代码
```

## 核心技术栈

- **CSS 变量驱动** — 零硬编码，主题一键切换
- **4级圆角体系** — 8/12/16/24px
- **6种核心组件** — WC-Card / Card-Hover / Gold Button / Outline Button /Tag / Modal
- **4种特效循环** — text-shimmer / glow-pulse / num-roll / confetti-box
- **Canvas 粒子动效** — 轻量独立组件，可配置数量/颜色/连线距离
- **纯移动端** — Header 56px + Nav 60px + 流式内容区

## 实战数据

在 w.hhtc.top 全站 7 页部署验证：
- 50+ card-hover 覆盖，6 页粒子动效
- 赛程页 145 张卡片 stagger 交错入场
- 排行榜领奖台 confetti-box + glow-pulse

> 如果你用 AI（Claude/GPT/DeepSeek）做前端，把 SKILL.md 喂给它，它就能按这个标准写。
