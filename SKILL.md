---
name: cn-luxury-mobile-ui
description: >
  中国式高端移动端UI设计系统。暗色优先 + 品牌金色 + 玻璃态卡片 + 粒子动效。
  适用场景：(1) 新建移动端Web项目需要高端UI，(2) 改造现有项目提升视觉品质，
  (3) 需要完整的CSS变量/组件/动画设计体系，(4) 需要深色主题+浅色切换方案，
  (5) 需要粒子背景动效组件。关键词：高端UI、移动端、暗色主题、金色设计、
  粒子动效、CSS变量、玻璃态、中国风、奢华感、Vue前端美化。
---

# 中国式高端移动端 UI 设计系统

# 中国式高端移动端UI设计系统

## 快速理解

核心思路六个字：**暗色底、金色魂、玻璃态、动起来**

- 默认暗色（极深底），浅色模式通过 CSS 变量全量切换
- 品牌金色 `#d4a72c` 只用于强调交互/冠军/活态
- 所有卡片用半透明玻璃态（`rgba(255,255,255,0.04)` + `1px` 淡边框）
- 所有交互必有视觉反馈（缩放 + 发光 + 变色）
- 所有列表项自动交错入场（`.stagger`）

## 设计铁律（10条）

1. **零硬编码** — 所有颜色/阴影/圆角走 CSS 变量
2. **深色优先** — `:root` 定义深色，`[data-theme="light"]` 只覆盖颜色不重复属性
3. **玻璃态卡片** — `background: var(--bg-card)` + `1px solid var(--border-color)`
4. **金色稀缺使用** — 每页金色不超过 5 处
5. **动画走 GPU** — 只用 `transform` `opacity` `box-shadow` 做动画
6. **统一圆角** — 8/12/16/24px 四级，消除所有直角
7. **反馈必响应** — 所有可点击元素 `:active { transform: scale(0.96~0.98) }`
8. **触控 ≥44px** — 所有按钮和点击区足够大
9. **光影自然** — 阴影用 `rgba(0,0,0, X)`，左上光照暗示
10. **窄版滚动条** — `3px` 金色细条

## 核心组件（最常用）

```
wc-card          → 所有卡片基类
card-hover       → 卡片悬停 3D 提升 + 金色描边
btn-gold         → 金色主按钮
btn-outline      → 描边次要按钮
tag-live/upcoming/finished → 标签三状态
form-input       → 表单输入
modal-overlay/content → 弹窗
```

完整参考：见 `references/components.md`

## 动画系统

```
stagger          → 列表交错入场（最常用）
text-shimmer     → 金色流光文字（Hero标题）
glow-pulse       → 金色呼吸光晕（排行榜冠军）
num-roll         → 数字弹入（金额/分数）
confetti-box     → 彩带庆祝（领奖台/里程碑）
skeleton-pulse   → 骨架屏加载
```

完整参考：见 `references/animations.md`

## ParticleBg 粒子动效

独立的 Canvas 组件，极轻量，可配置。

```vue
<ParticleBg :count="35" />  <!-- 首页 35 颗 -->
<ParticleBg :count="25" />  <!-- 排行榜/赛程 25 颗 -->
<ParticleBg :count="15" />  <!-- 球队/新闻 15 颗 -->
```

组件代码：见 `assets/ParticleBg.vue`

集成到 Hero：
```html
<div class="hero">
  <ParticleBg :count="35" />
  <div class="hero-bg" />        <!-- 原有渐变背景 -->
  <div class="hero-content">...</div>
</div>
```

## 布局系统

```
Top Header (56px, fixed, 毛玻璃)
Hero Section (径向渐变 + ParticleBg)
Content (padding: 0 16px, 流式 100% 宽度)
Bottom Nav (60px, fixed, 毛玻璃)
```

纯移动端，不设 max-width 居中容器，不设侧边栏/分栏布局。

完整参考：见 `references/layout.md`

## 资源文件

### assets/ — 直接复制

- `assets/style.css` — 完整 CSS 样式表，包含所有变量/组件/动画/布局 (~200行)
- `assets/ParticleBg.vue` — Vue 3 粒子动效组件 (~80行)

### references/ — 按需查阅

- `references/design-tokens.md` — CSS 变量完整定义（含浅色主题覆盖）
- `references/components.md` — 7 个核心组件完整 CSS
- `references/animations.md` — 全部动画 @keyframes + 工具类
- `references/layout.md` — 布局代码 + Section 模板

## 改造流程（给已有项目用）

1. **铺 CSS 地基（半天）** — 复制 `assets/style.css` 到项目中
2. **建 ParticleBg（1小时）** — 复制 `assets/ParticleBg.vue`，改品牌色
3. **套布局（半天）** — 复制 TopHeader + BottomNav，页面用 `.page-content` 流式
4. **逐页改组件（3-4天）** — Hero 加 ParticleBg → 卡片加 wc-card card-hover → 列表加 stagger → 数字加 num-roll
5. **浅色主题（半天）** — 通过 `[data-theme="light"]` 覆盖颜色变量
6. **品牌色定制** — 修改 `:root` 中 `--luxury-gold` 等变量适配你的品牌

## 实战验证

本系统基于 **w.hhtc.top**（世界杯AI预测站）全站7页实际部署验证：
- 首页 14 处 card-hover + 35 颗粒子 + text-shimmer
- 赛程页 145 处 card-hover + stagger
- 排行榜 glow-pulse + confetti-box + num-roll 全套
- 全站 50+ card-hover，6 页粒子动效

> 提交 `e10db6b` — 全站美化完成版
