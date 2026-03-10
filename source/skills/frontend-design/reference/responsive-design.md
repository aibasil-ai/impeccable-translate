# 響應式設計

## 手機優先：正確寫法

從手機的基礎樣式開始，使用 `min-width` 的媒體查詢逐層增加複雜度。採用桌面優先（`max-width`）會導致手機先載入不必要的樣式。

## 斷點：以內容為導向

不要追逐裝置尺寸—讓內容告訴你在哪裡斷點。從窄處開始，延展直到設計出現破綻，然後在那裡加入斷點。通常三個斷點就足夠（640、768、1024px）。使用 `clamp()` 可在不使用斷點的情況下實現流動值。

## 偵測輸入方式，而不只是螢幕大小

**螢幕大小不會告訴你輸入方式。** 有觸控螢幕的筆電、帶鍵盤的平板—使用 pointer 和 hover 的媒體查詢：

```css
/* Fine pointer (mouse, trackpad) */
@media (pointer: fine) {
  .button { padding: 8px 16px; }
}

/* Coarse pointer (touch, stylus) */
@media (pointer: coarse) {
  .button { padding: 12px 20px; }  /* Larger touch target */
}

/* Device supports hover */
@media (hover: hover) {
  .card:hover { transform: translateY(-2px); }
}

/* Device doesn't support hover (touch) */
@media (hover: none) {
  .card { /* No hover state - use active instead */ }
}
```

**重要**：不要倚賴 hover 來實現功能。觸控使用者無法 hover。

## 安全區域：處理瀏海

現代手機有瀏海、圓角和主畫面指示器。使用 `env()`：

```css
body {
  padding-top: env(safe-area-inset-top);
  padding-bottom: env(safe-area-inset-bottom);
  padding-left: env(safe-area-inset-left);
  padding-right: env(safe-area-inset-right);
}

/* With fallback */
.footer {
  padding-bottom: max(1rem, env(safe-area-inset-bottom));
}
```

在你的 meta 標籤中啟用 viewport-fit：
```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
```

## 響應式影像：正確方法

### 使用寬度描述符的 srcset

```html
<img
  src="hero-800.jpg"
  srcset="
    hero-400.jpg 400w,
    hero-800.jpg 800w,
    hero-1200.jpg 1200w
  "
  sizes="(max-width: 768px) 100vw, 50vw"
  alt="Hero image"
>
```

**運作方式**：
- `srcset` 列出可用圖檔及其實際寬度（`w` 描述符）
- `sizes` 告訴瀏覽器該圖像將會顯示多寬
- 瀏覽器會根據視窗寬度與裝置像素比選擇最佳檔案

### 用於視覺導向的 picture 元素

當你需要不同的裁切/構圖（不只是解析度差異）時：

```html
<picture>
  <source media="(min-width: 768px)" srcset="wide.jpg">
  <source media="(max-width: 767px)" srcset="tall.jpg">
  <img src="fallback.jpg" alt="...">
</picture>
```

## 版面適應模式

**導覽**：三個階段—手機採用漢堡選單 + 抽屜、平板採用緊湊的水平排版、桌面則顯示完整含標籤的選單。  
**表格**：在手機上使用 `display: block` 並搭配 `data-label` 屬性將表格轉為卡片。  
**漸進式揭露**：對於可在手機上摺疊的內容，使用 `<details>/<summary>`。

## 測試：不要只相信開發者工具

開發者工具的裝置模擬對版面很有用，但會忽略：

- 真實的觸控互動
- 真實的 CPU/記憶體限制
- 網路延遲模式
- 字體渲染差異
- 瀏覽器工具列/鍵盤出現時的差異

**至少測試**：一支真實的 iPhone、一支真實的 Android，如果相關再加一台平板。便宜的 Android 手機會揭露模擬器永遠看不到的效能問題。

---

**避免**：以桌面優先的設計。以裝置偵測取代功能偵測。分離的行動/桌面程式碼庫。忽略平板與橫向模式。假設所有行動裝置都很強。