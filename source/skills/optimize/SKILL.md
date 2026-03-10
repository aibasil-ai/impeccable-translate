---
name: optimize
description: Improve interface performance across loading speed, rendering, animations, images, and bundle size. Makes experiences faster and smoother.
args:
  - name: target
    description: The feature or area to optimize (optional)
    required: false
user-invokable: true
---

識別並修正效能問題，打造更快速、更流暢的使用者體驗。

## 評估效能問題

了解目前效能狀況並找出問題：

1. **衡量當前狀態**：
   - **Core Web Vitals**：LCP、FID/INP、CLS 分數
   - **載入時間**：可互動時間（Time to Interactive）、首次內容繪製（First Contentful Paint）
   - **封包大小**：JavaScript、CSS、影像大小
   - **執行時效能**：畫面幀率、記憶體使用、CPU 使用情況
   - **網路**：請求數量、有效載荷大小、waterfall（瀑布圖）

2. **找出瓶頸**：
   - 哪裡變慢？（初次載入？互動？動畫？）
   - 是什麼造成的？（大型影像？昂貴的 JavaScript？版面重排/回流？）
   - 程度如何？（可感知？令人厭煩？有阻塞性？）
   - 受影響的族群？（所有使用者？只有行動裝置？慢速連線？）

**關鍵**：先測量再優化。太早優化會浪費時間。優化真正重要的部分。

## 優化策略

建立系統化的改善計畫：

### 載入效能

**優化影像**：
- 使用現代格式（WebP、AVIF）
- 適當的尺寸（不要為 300px 顯示載入 3000px 影像）
- 對摺疊下方（below-the-fold）的影像使用延遲載入
- 響應式影像（`srcset`、`picture` 元素）
- 壓縮影像（80–85% 品質通常肉眼無差異）
- 使用 CDN 加速傳遞

```html
<img 
  src="hero.webp"
  srcset="hero-400.webp 400w, hero-800.webp 800w, hero-1200.webp 1200w"
  sizes="(max-width: 400px) 400px, (max-width: 800px) 800px, 1200px"
  loading="lazy"
  alt="Hero image"
/>
```

**減少 JavaScript 捆綁大小**：
- 代碼分割（基於路由、基於元件）
- Tree shaking（移除未使用程式碼）
- 移除未使用的相依套件
- 對非關鍵程式碼延遲載入
- 對大型元件使用動態 import

```javascript
// Lazy load heavy component
const HeavyChart = lazy(() => import('./HeavyChart'));
```

**優化 CSS**：
- 移除未使用的 CSS
- 將關鍵 CSS 內嵌，其餘非同步載入
- 減少 CSS 檔案數量
- 對獨立區塊使用 CSS containment

**優化字體**：
- 使用 `font-display: swap` 或 `optional`
- 子集化字體（只保留所需字元）
- preload 關鍵字體
- 在適當時使用系統字體
- 限制載入的字重數量

```css
@font-face {
  font-family: 'CustomFont';
  src: url('/fonts/custom.woff2') format('woff2');
  font-display: swap; /* Show fallback immediately */
  unicode-range: U+0020-007F; /* Basic Latin only */
}
```

**優化載入策略**：
- 優先載入關鍵資源（非關鍵資源用 async/defer）
- 預載（preload）關鍵資產
- 預取（prefetch）可能下一頁會用到的資源
- 使用 Service Worker 做離線與快取
- 使用 HTTP/2 或 HTTP/3 以支援多工傳輸

### 渲染效能

**避免版面重排/回流（Layout Thrashing）**：
```javascript
// ❌ Bad: Alternating reads and writes (causes reflows)
elements.forEach(el => {
  const height = el.offsetHeight; // Read (forces layout)
  el.style.height = height * 2; // Write
});

// ✅ Good: Batch reads, then batch writes
const heights = elements.map(el => el.offsetHeight); // All reads
elements.forEach((el, i) => {
  el.style.height = heights[i] * 2; // All writes
});
```

**優化渲染**：
- 對獨立區域使用 CSS `contain` 屬性
- 減少 DOM 深度（結構越扁平越快）
- 減少 DOM 元素數量
- 對長列表使用 `content-visibility: auto`
- 對極長列表使用虛擬滾動（react-window、react-virtualized）

**減少繪製與合成開銷**：
- 對動畫使用 `transform` 與 `opacity`（由 GPU 加速）
- 避免動畫版面屬性（width、height、top、left）
- 針對已知昂貴的操作謹慎使用 `will-change`
- 減少重繪區域（區域越小越快）

### 動畫效能

**GPU 加速**：
```css
/* ✅ GPU-accelerated (fast) */
.animated {
  transform: translateX(100px);
  opacity: 0.5;
}

/* ❌ CPU-bound (slow) */
.animated {
  left: 100px;
  width: 300px;
}
```

**達成平滑 60fps**：
- 目標每幀 16ms（60fps）
- 對 JS 動畫使用 `requestAnimationFrame`
- 對 scroll handlers 使用 debounce/throttle
- 儘量使用 CSS 動畫
- 避免動畫期間執行長時間的 JavaScript

**Intersection Observer**：
```javascript
// Efficiently detect when elements enter viewport
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      // Element is visible, lazy load or animate
    }
  });
});
```

### React / 框架相關優化

**React 專用**：
- 對昂貴元件使用 `memo()`
- 對昂貴計算使用 `useMemo()` 与 `useCallback()`
- 對長列表做虛擬化
- 路由做代碼分割
- 避免在 render 中建立 inline 函式
- 使用 React DevTools Profiler 進行分析

**框架無關**：
- 儘量減少重渲染
- 對昂貴操作做 debounce
- 對計算結果做快取（memoize）
- 延遲載入路由與元件

### 網路優化

**減少請求數量**：
- 合併小檔案
- 使用 SVG sprite 統一圖示
- 內嵌小型關鍵資產
- 移除未使用的第三方腳本

**優化 API**：
- 使用分頁（不要一次載入全部資料）
- GraphQL 僅請求所需欄位
- 啟用回應壓縮（gzip、brotli）
- 設定 HTTP 快取標頭
- 靜態資產使用 CDN

**為慢速連線優化**：
- 根據連線狀態調整載入（navigator.connection）
- 樂觀 UI 更新（optimistic UI）
- 請求優先排序
- 漸進增強（progressive enhancement）

## Core Web Vitals 優化

### 最大內容繪製（LCP < 2.5s）
- 優化主要 hero 影像
- 內嵌關鍵 CSS
- 預載關鍵資源
- 使用 CDN
- 伺服器端渲染（SSR）

### 首次輸入延遲（FID < 100ms）/ INP (< 200ms)
- 將長任務拆開
- 延遲非關鍵 JavaScript
- 對重度計算使用 Web Worker
- 減少 JavaScript 執行時間

### 累積版面移動（CLS < 0.1）
- 為影像與影片設定尺寸
- 不要在既有內容上方插入內容
- 使用 CSS `aspect-ratio` 屬性
- 為廣告/嵌入內容保留空間
- 避免會造成版面位移的動畫

```css
/* Reserve space for image */
.image-container {
  aspect-ratio: 16 / 9;
}
```

## 效能監控

**可使用工具**：
- Chrome DevTools（Lighthouse、Performance 面板）
- WebPageTest
- Core Web Vitals（Chrome UX Report）
- 捆綁分析工具（webpack-bundle-analyzer）
- 效能監控（Sentry、DataDog、New Relic）

**關鍵指標**：
- LCP、FID/INP、CLS（Core Web Vitals）
- Time to Interactive（TTI）
- First Contentful Paint（FCP）
- Total Blocking Time（TBT）
- 捆綁大小
- 請求數量

**重要**：在真實裝置與真實網路條件下進行測量。桌面 Chrome 加上快速網路並不具代表性。

**切勿**：
- 在沒有衡量的情況下優化（避免過早優化）
- 為了效能犧牲無障礙（accessibility）
- 在優化過程中破壞功能
- 在所有地方濫用 `will-change`（會建立新圖層、增加記憶體使用）
- 對摺疊以上（above-fold）的內容做延遲載入
- 只優化微觀效能而忽略主要瓶頸（先針對最大的瓶頸優化）
- 忘記行動裝置效能（通常裝置較弱、連線較慢）

## 驗證改善成效

測試優化是否有效：

- **前後指標比較**：比較 Lighthouse 分數
- **真實使用者監控（RUM）**：追蹤真實使用者的改善
- **不同裝置測試**：在低階 Android 測試，不只旗艦 iPhone
- **慢速網路測試**：模擬 3G，測試使用者體驗
- **避免回歸**：確保功能仍然可用
- **使用者感受**：是否「感覺」更快？

記住：效能就是一項功能。快速的體驗讓產品感受更即時、更精緻、更專業。系統化優化、嚴格衡量並優先考量使用者可感知的效能。