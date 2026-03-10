---
name: optimize
description: Improve interface performance across loading speed, rendering, animations, images, and bundle size. Makes experiences faster and smoother.
user-invokable: true
args:
  - name: target
    description: The feature or area to optimize (optional)
    required: false
---

識別並修復效能問題，以建立更快速、更順暢的使用者體驗。

## 評估效能問題

了解目前效能並找出問題：

1. **量測現況**：
   - **核心網頁指標（Core Web Vitals）**：LCP、FID/INP、CLS 分數
   - **載入時間**：互動時間（Time to Interactive）、首次內容繪製（First Contentful Paint）
   - **封包大小（Bundle size）**：JavaScript、CSS、影像大小
   - **執行時效能**：畫面幀率、記憶體使用、CPU 使用率
   - **網路**：請求數量、負載大小、瀑布圖

2. **找出瓶頸**：
   - 哪一部分變慢？（初始載入？互動？動畫？）
   - 導致問題的原因是什麼？（大型影像？昂貴的 JavaScript？版面回流/重排？）
   - 情況有多嚴重？（可被感知？惱人？阻塞使用？）
   - 受影響的使用者是誰？（所有使用者？只有行動裝置？慢速連線？）

關鍵：在優化前後進行量測。過早優化會浪費時間。優化真正重要的部分。

## 優化策略

建立系統性的改善計畫：

### 載入效能

**影像優化**：
- 使用現代格式（WebP、AVIF）
- 適當尺寸（不要為 300px 顯示載入 3000px 的影像）
- 對折疊下方（below-the-fold）的影像使用 lazy loading
- 響應式影像（`srcset`、`picture`）
- 壓縮影像（80–85% 品質通常肉眼無感）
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

**縮減 JavaScript 封包**：
- 代碼分割（基於路由、基於元件）
- Tree shaking（移除未使用的程式碼）
- 移除未使用的相依套件
- 對非關鍵程式碼使用 lazy load
- 對大型元件使用動態 import

```javascript
// Lazy load heavy component
const HeavyChart = lazy(() => import('./HeavyChart'));
```

**CSS 優化**：
- 移除未使用的 CSS
- 關鍵 CSS inline，其餘非同步載入
- 精簡 CSS 檔案
- 對獨立區塊使用 CSS `contain`

**字型優化**：
- 使用 `font-display: swap` 或 `optional`
- 子集字型（只保留需要的字元）
- preload 關鍵字型
- 適時使用系統字型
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
- 優先載入關鍵資源（非關鍵資源 async/defer）
- Preload 關鍵資產
- Prefetch 預取可能的下一頁資源
- 使用 Service Worker 做離線與快取
- 使用 HTTP/2 或 HTTP/3 以支援多工傳輸

### 渲染效能

**避免版面回流抖動（Layout Thrashing）**：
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

**渲染優化**：
- 使用 CSS `contain` 屬性隔離獨立區域
- 最小化 DOM 深度（較扁平的結構較快）
- 減少 DOM 大小（更少元素）
- 對長清單使用 `content-visibility: auto`
- 長清單採用虛擬滾動（virtual scrolling）（如 react-window、react-virtualized）

**減少重繪與合成成本**：
- 對動畫使用 `transform` 與 `opacity`（GPU 加速）
- 避免動畫化會影響布局的屬性（width、height、top、left）
- 只在必要時使用 `will-change`
- 減少需要重繪的區域（越小越快）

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

**平滑 60fps**：
- 目標每幀 16ms（60fps）
- 使用 `requestAnimationFrame` 做 JavaScript 動畫
- 對滾動處理器做 debounce/throttle
- 儘可能使用 CSS 動畫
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

### React/框架優化

**React 專屬**：
- 對昂貴元件使用 `memo()`
- 對昂貴計算使用 `useMemo()`、`useCallback()`
- 對長清單做虛擬化
- 路由做代碼分割
- 避免在 render 中建立 inline 函式
- 使用 React DevTools Profiler 進行分析

**框架無關**：
- 最小化重新渲染次數
- 對昂貴操作做 debounce
- 對計算結果做快取/記憶化
- 延遲載入路由與元件

### 網路優化

**減少請求數量**：
- 合併小檔案
- 使用 SVG sprite 做圖示
- 對小型關鍵資產 inline
- 移除未使用的第三方腳本

**API 優化**：
- 使用分頁（不要一次載入所有資料）
- 使用 GraphQL 擷取所需欄位
- 回應壓縮（gzip、brotli）
- 設定 HTTP 快取標頭
- 靜態資產使用 CDN

**為慢速連線優化**：
- 根據連線狀態做漸進式載入（navigator.connection）
- 樂觀式 UI 更新（optimistic UI）
- 請求優先順序化
- 漸進式增強（progressive enhancement）

## 核心網頁指標優化

### 最大內容繪製（Largest Contentful Paint, LCP < 2.5s）
- 優化主視覺（hero）影像
- Inline 關鍵 CSS
- Preload 關鍵資源
- 使用 CDN
- 伺服器端渲染（SSR）

### 首次輸入延遲（First Input Delay, FID < 100ms）/ INP (< 200ms）
- 切割長時間任務
- 延遲非關鍵 JavaScript
- 對重度運算使用 Web Workers
- 降低 JavaScript 執行時間

### 累積版面位移（Cumulative Layout Shift, CLS < 0.1）
- 為影像與影片設定尺寸
- 不要在現有內容上方插入內容
- 使用 CSS `aspect-ratio` 屬性
- 為廣告/嵌入預留空間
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
- 封包分析工具（webpack-bundle-analyzer）
- 效能監控（Sentry、DataDog、New Relic）

**關鍵指標**：
- LCP、FID/INP、CLS（核心網頁指標）
- Time to Interactive（TTI）
- First Contentful Paint（FCP）
- Total Blocking Time（TBT）
- 封包大小
- 請求數量

重要：在真實裝置與真實網路條件下進行量測。桌面 Chrome 在快速連線下不具代表性。

絕對不要：
- 在未量測的情況下優化（過早優化）
- 為了效能犧牲可及性（accessibility）
- 在優化過程中破壞功能
- 在所有地方使用 `will-change`（會建立新圖層並消耗記憶體）
- Lazy load 頁面首屏內容（above-fold content）
- 在忽略重大問題的情況下只優化微優化（優先處理最大瓶頸）
- 忘記行動裝置效能（通常裝置較弱、連線較慢）

## 驗證改進成效

測試優化是否生效：

- **前後指標比較**：比較 Lighthouse 分數
- **真實使用者監控**：追蹤真正使用者的改善情形
- **不同裝置測試**：在低階 Android 測試，而不只是在旗艦 iPhone 上測試
- **慢速連線測試**：模擬 3G 等慢速情境
- **避免回歸**：確保功能仍然正常
- **使用者感受**：使用感覺上是否「更快」？

記住：效能本身就是一項功能。快速的體驗讓介面感覺更回應、更精緻、更專業。系統化地優化、嚴格量測並優先處理使用者可感知的效能。