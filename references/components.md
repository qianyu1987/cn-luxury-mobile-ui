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

使用规则：`class="wc-card card-hover"` — wc-card 管外观，card-hover 管交互反馈。

## btn-gold — 金色主按钮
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

## tag — 标签三状态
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
