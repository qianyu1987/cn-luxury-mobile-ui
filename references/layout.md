# 布局系统 — 中国式高端移动端UI

## 整体结构
```
Top Header (56px, fixed, 毛玻璃)
Hero Section (径向渐变 + ParticleBg)
Content (流式, padding: 0 16px)
  - section-hdr + stagger 列表
  - 所有卡片: wc-card + card-hover
Bottom Nav (60px, fixed, 毛玻璃)
```

## TopHeader
```css
.top-header {
  position: fixed; top: 0; left: 0; right: 0; height: 56px;
  background: rgba(5,14,8,0.88); backdrop-filter: blur(20px);
  display: flex; align-items: center; justify-content: space-between;
  padding: 0 16px; z-index: 100;
}
```

## BottomNav
```css
.bottom-nav {
  position: fixed; bottom: 0; left: 0; right: 0; height: 60px;
  background: rgba(5,14,8,0.92); backdrop-filter: blur(20px);
  border-top: 1px solid var(--border-color);
  display: flex; align-items: center; justify-content: space-around;
  z-index: 100;
  padding-bottom: env(safe-area-inset-bottom, 0px);
}
```

## Content 流式区
```css
.page-content {
  width: 100%; max-width: 100%;
  padding: 0 16px;
  padding-top: calc(56px + 12px);
  padding-bottom: calc(60px + 16px);
}
```

## Section 统一模板
```html
<section class="section">
  <div class="section-hdr">
    <span class="sh-icon">🏆</span>
    <h2 class="sh-title">排行榜</h2>
    <router-link class="sh-more" to="/detail">更多 ›</router-link>
  </div>
  <div class="card-list stagger">
    <!-- 子元素自动交错入场 -->
  </div>
</section>
```

## 纯移动端铁律
- 移除 max-width 居中容器
- 移除侧边栏、分栏布局
- 所有触控区域 >= 44px
- 点击必有 :active 反馈 (scale 0.96~0.98)
- 竖向滚动，overscroll-behavior: none
- 不依赖 hover 状态（移动端没有）
