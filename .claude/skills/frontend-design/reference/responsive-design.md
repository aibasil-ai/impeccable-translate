# 響應式設計

## 以行動優先：正確撰寫

從行動裝置的基礎樣式開始，使用 `min-width` 媒體查詢來分層增加複雜度。以桌面為先（`max-width`）會導致行動裝置先載入不必要的樣式。

## 斷點：以內容為導向

不要追逐裝置尺寸——讓內容決定何處斷點。從窄版開始，延伸直到版型崩壞，然後在那裡新增斷點。通常三個斷點就足夠（640、768、1024px）。使用 `clamp()` 可在不靠斷點的情況下實現流式值。

## 偵測輸入方式，而不只是螢幕大小

**螢幕大小無法告訴你輸入方式。** 例如有觸控螢幕的筆電、或外接鍵盤的平板——應使用 pointer 與 hover 的媒體查詢：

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

**重要**：不要依賴 hover 來實現功能。觸控使用者無法 hover。

## 安全區域：處理瀏海與安全邊界

現代手機有瀏海、圓角和主頁指示器。使用 `env()`：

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

**在 meta 標籤中啟用 viewport-fit**：
```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
```

## 響應式圖片：正確做法

### 使用寬度描述的 srcset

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

**運作方式：**
- `srcset` 列出可用的圖片及其實際寬度（`w` 描述符）
- `sizes` 告訴瀏覽器圖片將會顯示的寬度
- 瀏覽器會根據視窗寬度和裝置像素比選擇最合適的檔案

### 為視覺導向使用 picture 元素

當你需要不同的裁切或構圖（不只是解析度）時：

```html
<picture>
  <source media="(min-width: 768px)" srcset="wide.jpg">
  <source media="(max-width: 767px)" srcset="tall.jpg">
  <img src="fallback.jpg" alt="...">
</picture>
```

## 版面適應模式

**導覽（Navigation）**：三個階段——在行動版使用漢堡選單 + 抽屜、平板上使用橫向緊湊版、桌面上顯示帶標籤的完整導覽。 **表格（Tables）**：在行動裝置上將表格轉換為卡片，使用 `display: block` 與 `data-label` 屬性。 **漸進式揭露（Progressive disclosure）**：對於可在行動裝置收合的內容，使用 `<details>/<summary>`。

## 測試：不要只相信 DevTools

DevTools 的裝置模擬對排版有幫助，但會忽略：
- 實際的觸控互動
- 真實的 CPU/記憶體限制
- 網路延遲模式
- 字型渲染差異
- 瀏覽器介面/鍵盤顯示差異

**至少測試於**：一支真實 iPhone、一支真實 Android，如有相關再加一台平板。便宜的 Android 手機會暴露模擬器永遠看不到的效能問題。

---

**避免**：以桌面為優先的設計。以裝置偵測取代功能偵測。分離的行動/桌面程式碼庫。忽略平板與橫向。假設所有行動裝置都很強大。