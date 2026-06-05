# CSS Design Tokens — 中国式高端移动端UI变量体系

## 品牌色变量

```css
--luxury-gold: #d4a72c;          /* 主强调色 — 冠军金 */
--luxury-gold-light: #f0c75e;    /* 亮金 */
--luxury-gold-dark: #b8860b;     /* 暗金 */
--luxury-gold-dim: rgba(212,167,44,0.15);  /* 金色半透明 */
--luxury-red: #dc2626;           /* 中国红 — 喜庆/危险 */
--luxury-deep-red: #8b0000;
```

## 自定义颜色方向

如果你不是做足球产品，可以改成：

**彩票/金融风格：**
```css
--luxury-gold: #d4a72c;          /* 金 */
--luxury-red: #c41e3a;           /* 中国红 */
--bg-primary: #0a0a1a;
```

**电商/轻奢：**
```css
--luxury-gold: #c9a96e;          /* 香槟金 */
--bg-primary: #0d0d0d;
```

## 背景系统
```css
--bg-primary: #050e08;           /* 页面主底 */
--bg-secondary: #0a1a10;         /* 区域底 */
--bg-card: rgba(255,255,255,0.04);    /* 卡片 */
--bg-card-hover: rgba(255,255,255,0.08);
--bg-surface: rgba(10,26,16,0.95);    /* 浮层 */
--bg-overlay: rgba(0,0,0,0.7);        /* 遮罩 */
```

## 文字
```css
--text-primary: #f0f0e8;
--text-secondary: rgba(240,240,232,0.65);
--text-muted: rgba(240,240,232,0.35);
```

## 边框 / 圆角 / 阴影
```css
--border-color: rgba(255,255,255,0.06);
--border-gold: rgba(212,167,44,0.25);
--radius-sm: 8px;  --radius-md: 12px;
--radius-lg: 16px; --radius-xl: 24px;
--shadow-sm: 0 2px 8px rgba(0,0,0,0.2);
--shadow-md: 0 4px 16px rgba(0,0,0,0.3);
--shadow-lg: 0 8px 32px rgba(0,0,0,0.4);
--shadow-gold: 0 0 30px rgba(212,167,44,0.2);
```

## 浅色主题覆盖

```css
[data-theme="light"] {
  --bg-primary: #fafafa;
  --bg-card: rgba(255,255,255,0.95);
  --text-primary: #1a1a2e;
  --border-color: rgba(0,0,0,0.08);
  --shadow-sm: 0 2px 8px rgba(0,0,0,0.06);
  color-scheme: light;
}
```

## 全局纹理
```css
body::before {
  content: ''; position: fixed; inset: 0; pointer-events: none; z-index: 0;
  background:
    radial-gradient(ellipse at 50% 0%, rgba(26,138,63,0.08) 0%, transparent 60%),
    radial-gradient(ellipse at 80% 100%, rgba(212,167,44,0.05) 0%, transparent 50%);
}
```
DESIGNOF
echo "design-tokens.md ✅"

cat > "$SKILL_DIR/references/components.md" << 'COMPEOF'
# 组件模式 — 中国式高端移动端UI

所有组件走 CSS 变量，零硬编码，直接复制使用。

## wc-card — 卡片基类
```css
.wc-card {
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-md);
  padding: 1rem;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative; overflow: hidden;
}
.wc-card::before {
  content: ''; position: absolute; top: 0; left: 0; right: 0; height: 1px;
  background: linear-gradient(90deg, transparent, rgba(212,167,44,0.3), transparent);
  opacity: 0; transition: opacity 0.3s;
}
```

## card-hover — 卡片交互
```css
.card-hover {
  transition: transform 0.35s cubic-bezier(0.4,0,0.2,1),
              box-shadow 0.35s ease, border-color 0.35s ease;
}
.card-hover:active {
  transform: translateY(-4px) scale(1.01);
  box-shadow: var(--shadow-lg), 0 0 40px rgba(212,167,44,0.15);
  border-color: var(--border-gold);
}
```

使用规则：`class="wc-card card-hover"`

## btn-gold — 金主按钮
```css
.btn-gold {
  display: inline-flex; align-items: center; gap: 0.3rem;
  background: linear-gradient(135deg, var(--luxury-gold), #b8860b);
  color: #fff; border-radius: var(--radius-sm);
  padding: 0.6rem 1.5rem; font-weight: 700;
  box-shadow: var(--shadow-gold); transition: all 0.25s;
}
.btn-gold:active { transform: scale(0.96); opacity: 0.9; }
```

## btn-outline — 次要按钮
```css
.btn-outline {
  display: inline-flex; align-items: center; padding: 0.5rem 1rem;
  border: 1px solid var(--border-color);
  color: var(--text-secondary); font-weight: 600;
  border-radius: var(--radius-sm); transition: all 0.25s;
}
.btn-outline:active { background: var(--bg-card); border-color: var(--border-gold); }
```

## tag 三状态
```css
.tag { display: inline-flex; align-items: center; padding: 0.15rem 0.5rem; border-radius: 4px; font-size: 0.72rem; font-weight: 700; }
.tag-live     { background: #e74c3c; color: #fff; animation: pulse-live 1.5s infinite; }
.tag-upcoming { background: var(--luxury-gold-dim); color: var(--luxury-gold); border: 1px solid rgba(212,167,44,0.2); }
.tag-finished { background: rgba(255,255,255,0.06); color: var(--text-secondary); }
```

## form-input — 输入框
```css
.form-input {
  width: 100%; padding: 0.65rem 0.8rem;
  background: rgba(255,255,255,0.04);
  border: 1px solid rgba(255,255,255,0.08);
  border-radius: var(--radius-sm); color: var(--text-primary);
  font-size: 0.95rem; transition: all 0.25s;
}
.form-input:focus {
  outline: none; border-color: var(--luxury-gold);
  box-shadow: 0 0 0 3px rgba(212,167,44,0.1);
}
```

## modal — 弹窗
```css
.modal-overlay {
  position: fixed; inset: 0; z-index: 9999;
  background: var(--bg-overlay); backdrop-filter: blur(12px);
  display: flex; align-items: center; justify-content: center;
  animation: fade-in 0.25s;
}
.modal-content {
  width: 90%; max-width: 360px;
  background: var(--bg-surface);
  border: 1px solid var(--border-gold);
  border-radius: var(--radius-lg); padding: 1.5rem;
  animation: scale-in 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: var(--shadow-lg);
}
```
COMPEOF
echo "components.md ✅"

cat > "$SKILL_DIR/references/animations.md" << 'ANIMEOF'
# 动画工具箱 — 中国式高端移动端UI

## 基础入场
```css
@keyframes fade-in     { from { opacity: 0; } to { opacity: 1; } }
@keyframes scale-in    { from { transform: scale(0.9); opacity: 0; } to { transform: scale(1); opacity: 1; } }
@keyframes slide-in-up { from { transform: translateY(30px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }
```

## stagger — 交错入场清单（最常用）
```css
.stagger > * { animation: slide-in-up 0.5s cubic-bezier(0.4,0,0.2,1) backwards; }
.stagger > *:nth-child(1) { animation-delay: 0.05s; }
.stagger > *:nth-child(2) { animation-delay: 0.1s; }
.stagger > *:nth-child(3) { animation-delay: 0.15s; }
.stagger > *:nth-child(4) { animation-delay: 0.2s; }
.stagger > *:nth-child(5) { animation-delay: 0.25s; }
.stagger > *:nth-child(6) { animation-delay: 0.3s; }
```

用法：
```html
<div class="card-list stagger">
  <div class="wc-card card-hover" v-for="item in list">...</div>
</div>
```

## 特效四件套

### text-shimmer — 金色流光文字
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
```css
.glow-pulse { animation: glow-pulse 2s ease-in-out infinite; }
@keyframes glow-pulse {
  0%,100% { box-shadow: 0 0 8px rgba(212,167,44,0.15); }
  50% { box-shadow: 0 0 20px rgba(212,167,44,0.35); }
}
```

### num-roll — 数字弹入
```css
.num-roll { display: inline-block; animation: num-roll 0.6s cubic-bezier(0.4,0,0.2,1); }
@keyframes num-roll {
  0% { transform: translateY(20px) scale(0.5); opacity: 0; }
  60% { transform: translateY(-5px) scale(1.1); }
  100% { transform: translateY(0) scale(1); opacity: 1; }
}
```

### confetti-box — 彩带庆祝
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
ANIMEOF
echo "animations.md ✅"