---
name: harden
description: Improve interface resilience through better error handling, i18n support, text overflow handling, and edge case management. Makes interfaces robust and production-ready.
args:
  - name: target
    description: The feature or area to harden (optional)
    required: false
user-invokable: true
---

強化介面，以應對邊緣情況、錯誤、國際化問題與真實使用情境，避免理想化設計在現實中被破壞。

## 評估強化需求

識別弱點與邊緣情況：

1. **以極端輸入測試**：
   - 非常長的文字（名稱、描述、標題）
   - 非常短的文字（空字串、單一字元）
   - 特殊字元（表情符號、從右到左語言、重音符號）
   - 大數字（百萬、十億）
   - 許多項目（1000+ 列表項目、50+ 選項）
   - 無資料（空狀態）

2. **測試錯誤情境**：
   - 網路失敗（離線、緩慢、逾時）
   - API 錯誤（400、401、403、404、500）
   - 驗證錯誤
   - 權限錯誤
   - 速率限制
   - 並行操作

3. **測試國際化**：
   - 翻譯後文字變長（德文通常比英文長約 30%）
   - RTL 語言（阿拉伯語、希伯來語）
   - 字符集（中文、日文、韓文、表情符號）
   - 日期/時間格式
   - 數字格式（1,000 vs 1.000）
   - 貨幣符號

重要：僅能在完美資料下運作的設計不適合上線。要針對現實情況進行強化。

## 強化面向

系統性地提升韌性：

### 文字溢出與換行

**長文本處理**：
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

**Flex / Grid 溢出**：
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

**響應式文字大小**：
- 對流式排版使用 `clamp()`
- 設定最小可讀尺寸（行動裝置建議 14px）
- 測試文字縮放（縮放至 200%）
- 確保容器會隨文字擴展

### 國際化 (i18n)

**文字擴張**：
- 為翻譯預留 30–40% 的空間
- 使用會根據內容自適應的 flexbox/grid
- 以文字最長的語言測試（通常是德文）
- 避免對文字容器使用固定寬度

```jsx
// ❌ Bad: Assumes short English text
<button className="w-24">Submit</button>

// ✅ Good: Adapts to content
<button className="px-4 py-2">Submit</button>
```

**RTL（右到左）支援**：
```css
/* Use logical properties */
margin-inline-start: 1rem; /* Not margin-left */
padding-inline: 1rem; /* Not padding-left/right */
border-inline-end: 1px solid; /* Not border-right */

/* Or use dir attribute */
[dir="rtl"] .arrow { transform: scaleX(-1); }
```

**字符集支援**：
- 在所有環境使用 UTF-8 編碼
- 測試中文/日文/韓文（CJK）字元
- 測試表情符號（表情符號可能佔 2–4 個位元組）
- 處理不同文字系（拉丁、西里爾、阿拉伯等）

**日期/時間格式化**：
```javascript
// ✅ Use Intl API for proper formatting
new Intl.DateTimeFormat('en-US').format(date); // 1/15/2024
new Intl.DateTimeFormat('de-DE').format(date); // 15.1.2024

new Intl.NumberFormat('en-US', { 
  style: 'currency', 
  currency: 'USD' 
}).format(1234.56); // $1,234.56
```

**複數化**：
```javascript
// ❌ Bad: Assumes English pluralization
`${count} item${count !== 1 ? 's' : ''}`

// ✅ Good: Use proper i18n library
t('items', { count }) // Handles complex plural rules
```

### 錯誤處理

**網路錯誤**：
- 顯示清楚的錯誤訊息
- 提供重新嘗試的按鈕
- 解釋發生了什麼事
- 提供離線模式（若適用）
- 處理逾時情況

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
- 在欄位附近顯示內聯錯誤
- 提供清楚、具體的訊息
- 建議可行的修正方式
- 不要不必要地阻止提交
- 在錯誤時保留使用者輸入

**API 錯誤**：
- 適當處理每個狀態碼
  - 400：顯示驗證錯誤
  - 401：重新導向登入
  - 403：顯示權限錯誤
  - 404：顯示找不到的狀態
  - 429：顯示速率限制訊息
  - 500：顯示一般錯誤，提供支援方式

**優雅降級**：
- 核心功能在無 JavaScript 時仍可運作
- 圖像有 alt 文字
- 漸進增強（progressive enhancement）
- 為不支援的功能提供替代方案

### 邊緣情況與邊界條件

**空狀態**：
- 列表沒有項目
- 搜尋結果為空
- 無通知
- 無資料可顯示
- 提供清楚的下一步動作

**載入狀態**：
- 初始載入
- 分頁載入
- 重新整理
- 顯示正在載入的內容（例如「載入您的專案…」）
- 長時間操作提供時間預估

**大型資料集**：
- 分頁或虛擬滾動
- 搜尋/篩選功能
- 效能優化
- 不要一次載入全部 10,000 筆資料

**並行操作**：
- 防止重複提交（載入時停用按鈕）
- 處理競態條件
- 樂觀更新並支援回滾
- 衝突解決機制

**權限狀態**：
- 無檢視權限
- 無編輯權限
- 唯讀模式
- 清楚說明原因

**瀏覽器相容性**：
- 為現代功能提供 polyfills
- 為不支援的 CSS 提供回退方案
- 使用功能檢測（而非瀏覽器檢測）
- 在目標瀏覽器中測試

### 輸入驗證與消毒

**用戶端驗證**：
- 必填欄位
- 格式驗證（電子郵件、電話、URL）
- 長度上限
- 模式匹配
- 自訂驗證規則

**伺服器端驗證（始終如此）**：
- 永遠不要只信任用戶端
- 驗證並消毒所有輸入
- 防範注入攻擊
- 速率限制

**約束處理**：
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

### 無障礙（Accessibility）韌性

**鍵盤導覽**：
- 所有功能可透過鍵盤操作
- 合理的 Tab 鍵順序
- 模態視窗的焦點管理
- 長內容提供跳過連結（skip links）

**螢幕閱讀器支援**：
- 適當的 ARIA 標籤
- 宣告動態變更（live regions）
- 描述性的 alt 文字
- 使用語意化 HTML

**動作敏感度**：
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
- 不要只依賴顏色來傳達資訊
- 提供替代的視覺提示

### 效能韌性

**慢速連線**：
- 漸進式圖像載入
- 骨架屏（skeleton screens）
- 樂觀 UI 更新
- 離線支援（service workers）

**記憶體洩漏**：
- 清理事件監聽器
- 取消訂閱
- 清除計時器/間隔
- 在元件卸載時中止未完成的請求

**節流與去抖**：
```javascript
// Debounce search input
const debouncedSearch = debounce(handleSearch, 300);

// Throttle scroll handler
const throttledScroll = throttle(handleScroll, 100);
```

## 測試策略

**手動測試**：
- 使用極端資料測試（非常長、非常短、空）
- 用不同語言測試
- 測試離線情況
- 模擬慢速連線（限制到 3G）
- 使用螢幕閱讀器測試
- 只用鍵盤操作測試
- 在舊瀏覽器上測試

**自動化測試**：
- 邊緣情況的單元測試
- 錯誤情境的整合測試
- 關鍵流程的端到端測試
- 視覺回歸測試
- 無障礙測試（axe、WAVE）

重要：強化的目標是預期未預期事件。真實使用者會做出你想不到的操作。

切記不要：
- 假設輸入皆完美（驗證一切）
- 忽略國際化（為全球設計）
- 留下通用的錯誤訊息（「發生錯誤」）
- 忘記離線場景
- 單靠用戶端驗證
- 對文字使用固定寬度
- 假設英文長度
- 當一個元件錯誤時封鎖整個介面

## 驗證強化

用邊緣情況徹底測試：

- **長文字**：嘗試 100+ 字元的名稱
- **表情符號**：在所有文字欄位使用表情符號
- **RTL**：使用阿拉伯語或希伯來語測試
- **CJK**：使用中文/日文/韓文測試
- **網路問題**：關閉網際網路，或限制連線
- **大型資料集**：使用 1000+ 項目測試
- **並行操作**：快速連按提交按鈕 10 次
- **錯誤**：強制產生 API 錯誤，測試所有錯誤狀態
- **空狀態**：移除所有資料，測試空狀態

記住：你是在為上線環境的現實情況進行強化，而不是為展示中的完美情境。預期使用者會輸入怪異的資料、在流程中斷線，或以意想不到的方式使用你的產品。把韌性構建到每個元件中。