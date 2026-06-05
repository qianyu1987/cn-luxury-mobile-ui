# 动画工具箱 — 中国式高端移动端UI

## 基础入场
```css
@keyframes fade-in     { from { opacity: 0; } to { opacity: 1; } }
@keyframes scale-in    { from { transform: scale(0.9); opacity: 0; } to { transform: scale(1); opacity: 1; } }
@keyframes slide-in-up { from { transform: translateY(30px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }
```

## stagger — 交错入场清单

最常用的动画模式，自动给子元素加递增进场延迟。

```css
.stagger > * { animation: slide-in-up 0.5s cubic-bezier(0.4,0,0.2,1) backwards; }
.stagger > *:nth-child(1) { animation-delay: 0.05s; }
.stagger > *:nth-child(2) { animation-delay: 0.1s; }
.stagger > *:nth-child(3) { animation-delay: 0.15s; }
.stagger > *:nth-child(4) { animation-delay: 0.2s; }
.stagger > *:nth-child(5) { animation-delay: 0.25s; }
.stagger > *:nth-child(6) { animation-delay: 0.3s; }
```

使用方式：
```html
<div class="card-list stagger">
  <div class="wc-card card-hover" v-for="item in items" :key="item.id">
    {{ item.name }}
  </div>
</div>
```

## 特效四件套

### text-shimmer — 金色流光文字
用于 Hero 标题或重要推广语。
```css
.text-shimmer {
  background: linear-gradient(90deg, var(--luxury-gold), var(--luxury-gold-light), var(--luxury-gold));
  background-size: 200% 100%;
  -webkit-background-clip: text; -webkit-text-fill-color: transparent;
  background-clip: text;
  animation: shimmer 3s linear infinite;
}
@keyframes shimmer { 0% { background-position: 200% 0; } 100% { background-position: -200% 0; } }
```

### glow-pulse — 金色呼吸光晕
用于排行榜冠军、活跃状态指示、重要卡片边框。
```css
.glow-pulse { animation: glow-pulse 2s ease-in-out infinite; }
@keyframes glow-pulse {
  0%,100% { box-shadow: 0 0 8px rgba(212,167,44,0.15); }
  50% { box-shadow: 0 0 20px rgba(212,167,44,0.35); }
}
```

### num-roll — 数字弹入
用于金额、分数、排名等数字展示。
```css
.num-roll { display: inline-block; animation: num-roll 0.6s cubic-bezier(0.4,0,0.2,1); }
@keyframes num-roll {
  0% { transform: translateY(20px) scale(0.5); opacity: 0; }
  60% { transform: translateY(-5px) scale(1.1); }
  100% { transform: translateY(0) scale(1); opacity: 1; }
}
```

### confetti-box — 彩带庆祝
用于领奖台、里程碑达成、中奖提示。
```css
.confetti-box { position: relative; overflow: hidden; }
.confetti-box::after {
  content: '🎉✨🏆'; position: absolute; top: -10px; right: -10px;
  font-size: 1.5rem; opacity: 0.3;
  animation: confetti-drift 3s ease-in-out infinite;
}
@keyframes confetti-drift {
  0%,100% { transform: translateY(0) rotate(0deg); }
  50% { transform: translateY(-8px) rotate(15deg); }
}
```

## 辅助动画
```css
@keyframes pulse-live {
  0%,100% { box-shadow: 0 0 0 0 rgba(231,76,60,0.4); }
  50% { box-shadow: 0 0 0 4px rgba(231,76,60,0); }
}
.skeleton-pulse { animation: skeleton-pulse 1.5s ease-in-out infinite; }
@keyframes skeleton-pulse { 0%,100% { opacity: 0.3; } 50% { opacity: 0.6; } }
```
