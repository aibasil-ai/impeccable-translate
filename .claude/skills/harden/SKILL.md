---
name: harden
description: Improve interface resilience through better error handling, i18n support, text overflow handling, and edge case management. Makes interfaces robust and production-ready.
user-invokable: true
args:
  - name: target
    description: The feature or area to harden (optional)
    required: false
---

加強介面以抵抗邊界情況、錯誤、國際化問題，以及會打破理想化設計的真實世界使用情境。

## 評估需要強化的地方

識別弱點與邊界情況：

1. **以極端輸入測試**：
   - 非常長的文字（姓名、描述、標題）
   - 非常短的文字（空值、單一字元）
   - 特殊字元（emoji、RTL 文字、重音符號）
   - 大數字（百萬、十億）
   - 許多項目（1000+ 列表項目、50+ 選項）
   - 無資料（空狀態）

2. **測試錯誤情境**：
   - 網路失敗（離線、緩慢、逾時）
   - API 錯誤（400、401、403、404、500）
   - 驗證錯誤
   - 權限錯誤
   - 速率限制
   - 併發操作

3. **測試國際化（i18n）**：
   - 翻譯後文字變長（德文通常比英文長約 30%）
   - 右到左語言（Arabic、Hebrew）
   - 字元集（中文、日文、韓文、emoji）
   - 日期/時間格式
   - 數字格式（1,000 vs 1.000）
   - 貨幣符號

**重要**：只在完美資料下能運作的設計不適合上線。要對真實環境做防護。

## 強化方向

系統化提升韌性：

### 文字溢位與換行

**長文字處理**:
```css
/* Single line with ellipsis */
.truncate {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

/* Multi-line with clamp */
.line-clamp {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

/* Allow wrapping */
.wrap {
  word-wrap: break-word;
  overflow-wrap: break-word;
  hyphens: auto;
}
```

**Flex/Grid 溢位**:
```css
/* Prevent flex items from overflowing */
.flex-item {
  min-width: 0; /* Allow shrinking below content size */
  overflow: hidden;
}

/* Prevent grid items from overflowing */
.grid-item {
  min-width: 0;
  min-height: 0;
}
```

**回應式文字大小**：
- 使用 `clamp()` 實現流動排版
- 設定可讀的最小尺寸（行動裝置至少 14px）
- 測試文字縮放（放大至 200%）
- 確保容器會隨文字擴展

### 國際化（i18n）

**文字膨脹**：
- 為翻譯預留 30–40% 的空間
- 使用能適應內容的 flexbox/grid
- 用長文字較長的語言測試（通常是德語）
- 避免對文字容器使用固定寬度

```jsx
// ❌ Bad: Assumes short English text
<button className="w-24">Submit</button>

// ✅ Good: Adapts to content
<button className="px-4 py-2">Submit</button>
```

**RTL（由右至左）支援**：
```css
/* Use logical properties */
margin-inline-start: 1rem; /* Not margin-left */
padding-inline: 1rem; /* Not padding-left/right */
border-inline-end: 1px solid; /* Not border-right */

/* Or use dir attribute */
[dir="rtl"] .arrow { transform: scaleX(-1); }
```

**字元集支援**：
- 全程使用 UTF-8 編碼
- 用中文/日文/韓文（CJK）測試
- 測試 emoji（可能佔 2–4 個位元組）
- 處理不同書寫系統（拉丁文、西里爾、阿拉伯等）

**日期/時間格式**：
```javascript
// ✅ Use Intl API for proper formatting
new Intl.DateTimeFormat('en-US').format(date); // 1/15/2024
new Intl.DateTimeFormat('de-DE').format(date); // 15.1.2024

new Intl.NumberFormat('en-US', { 
  style: 'currency', 
  currency: 'USD' 
}).format(1234.56); // $1,234.56
```

**複數形式（pluralization）**：
```javascript
// ❌ Bad: Assumes English pluralization
`${count} item${count !== 1 ? 's' : ''}`

// ✅ Good: Use proper i18n library
t('items', { count }) // Handles complex plural rules
```

### 錯誤處理

**網路錯誤**：
- 顯示清楚的錯誤訊息
- 提供重試按鈕
- 說明發生了什麼
- 提供離線模式（若適用）
- 處理逾時情形

```jsx
// Error states with recovery
{error && (
  <ErrorMessage>
    <p>Failed to load data. {error.message}</p>
    <button onClick={retry}>Try again</button>
  </ErrorMessage>
)}
```

**表單驗證錯誤**：
- 在欄位附近顯示行內錯誤
- 清楚、具體的訊息
- 建議修正方式
- 不要不必要地阻擋送出
- 在錯誤時保留使用者輸入

**API 錯誤**：
- 針對不同狀態碼做適當處理
  - 400：顯示驗證錯誤
  - 401：導向登入
  - 403：顯示權限錯誤
  - 404：顯示找不到項目狀態
  - 429：顯示速率限制訊息
  - 500：顯示一般性錯誤，提供支援管道

**優雅降級（Graceful degradation）**：
- 核心功能在沒有 JavaScript 時仍可部分運作
- 圖像有 alt 文本
- 漸進增強（Progressive enhancement）
- 為不支援的功能提供 fallback

### 邊界情況與極限條件

**空狀態**：
- 列表無項目
- 無搜尋結果
- 無通知
- 無可顯示資料
- 提供明確的下一步操作

**載入狀態**：
- 初始載入
- 分頁載入
- 重新整理
- 顯示正在載入的項目（例如「正在載入您的專案…」）
- 長時間操作時給出時間預估

**大量資料集**：
- 分頁或虛擬滾動
- 搜尋/過濾功能
- 效能優化
- 不要一次載入全部 10,000 筆資料

**併發操作**：
- 避免重複提交（載入時停用按鈕）
- 處理競態條件
- 樂觀更新並支援回滾
- 衝突解決策略

**權限狀態**：
- 無權限檢視
- 無權限編輯
- 唯讀模式
- 清楚說明原因

**瀏覽器相容性**：
- 為現代功能提供 polyfills
- 為不支援的 CSS 提供 fallback
- 使用功能偵測（而非瀏覽器偵測）
- 在目標瀏覽器中測試

### 輸入驗證與淨化

**客戶端驗證**：
- 必填欄位
- 格式驗證（email、電話、URL）
- 長度限制
- 模式匹配
- 自訂驗證規則

**伺服器端驗證**（必做）：
- 不要只信任客戶端
- 驗證並淨化所有輸入
- 防範注入攻擊
- 速率限制

**限制條件處理**：
```html
<!-- Set clear constraints -->
<input 
  type="text"
  maxlength="100"
  pattern="[A-Za-z0-9]+"
  required
  aria-describedby="username-hint"
/>
<small id="username-hint">
  Letters and numbers only, up to 100 characters
</small>
```

### 可及性韌性

**鍵盤導覽**：
- 所有功能可用鍵盤操作
- 合理的 tab 順序
- 模態視窗的焦點管理
- 長內容提供跳過連結（skip links）

**螢幕閱讀器支援**：
- 適當的 ARIA 標籤
- 宣告動態改變（live regions）
- 描述性的 alt 文本
- 使用語意化 HTML

**動畫敏感度（Motion sensitivity）**：
```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

**高對比模式**：
- 在 Windows 高對比模式下測試
- 不要僅靠顏色來傳達資訊
- 提供替代視覺提示

### 效能韌性

**慢速連線**：
- 漸進式圖片載入
- 骨架畫面（skeleton screens）
- 樂觀 UI 更新
- 離線支援（service workers）

**記憶體洩漏**：
- 清理事件監聽器
- 取消訂閱
- 清除計時器/interval
- 元件卸載時中止待處理的請求

**節流與防抖**：
```javascript
// Debounce search input
const debouncedSearch = debounce(handleSearch, 300);

// Throttle scroll handler
const throttledScroll = throttle(handleScroll, 100);
```

## 測試策略

**手動測試**：
- 用極端資料測試（非常長、非常短、空值）
- 以不同語言測試
- 離線測試
- 慢速連線測試（模擬 3G）
- 使用螢幕閱讀器測試
- 僅鍵盤操作測試
- 在舊版瀏覽器測試

**自動化測試**：
- 針對邊界情況的單元測試
- 錯誤情境的整合測試
- 關鍵流程的 E2E 測試
- 視覺回歸測試
- 可及性檢測（axe、WAVE）

**重要**：強化的重點是預期會出現的意外。真實使用者會做出你從未想過的操作。

**絕對不要**：
- 假設輸入皆為完美（驗證一切）
- 忽視國際化（為全球設計）
- 留下模糊的錯誤訊息（如「發生錯誤」）
- 忘記離線情境
- 僅信任客戶端驗證
- 對文字使用固定寬度
- 假設英文文字長度
- 當一個元件出錯就鎖死整個介面

## 驗證強化成果

以邊界情況徹底測試：

- **長文字**：嘗試 100+ 字元的名稱
- **Emoji**：在所有文字欄位使用 emoji
- **RTL**：以阿拉伯語或希伯來語測試
- **CJK**：以中文/日文/韓文測試
- **網路問題**：關閉網路、模擬延遲
- **大量資料**：測試 1000+ 項目
- **併發操作**：快速連按送出 10 次
- **錯誤**：強制 API 回傳錯誤，測試所有錯誤狀態
- **空狀態**：刪除所有資料，測試空狀態

記住：你是在為生產環境加固，而不是為 Demo 的完美場景。預期使用者會輸入怪異資料、中途斷線，並以意想不到的方式使用你的產品。在每個元件內建置韌性。