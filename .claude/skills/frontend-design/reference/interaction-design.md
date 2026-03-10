# 互動設計

## 八種互動狀態

每個互動元素都需要設計這些狀態：

| State | When | Visual Treatment |
|-------|------|------------------|
| **Default** | At rest | 基本樣式 |
| **Hover** | Pointer over (not touch) | 輕微浮起、色彩變化 |
| **Focus** | Keyboard/programmatic focus | 可見焦點環（見下） |
| **Active** | Being pressed | 按下狀態，顏色更深 |
| **Disabled** | Not interactive | 降低不透明度，無指標手勢 |
| **Loading** | Processing | 轉圈或骨架畫面 |
| **Error** | Invalid state | 紅色邊框、圖示、錯誤訊息 |
| **Success** | Completed | 綠色勾選、確認提示 |

**常見失誤**：只設計 hover 而沒有設計 focus，或反過來。兩者不同，鍵盤使用者不會看到 hover 狀態。

## 焦點環：正確做法

**不要在沒有替代方案下使用 `outline: none`。** 這會違反可及性。改用 `:focus-visible`，只在鍵盤使用者時顯示焦點：

```css
/* Hide focus ring for mouse/touch */
button:focus {
  outline: none;
}

/* Show focus ring for keyboard */
button:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}
```

**焦點環設計要點**：
- 高對比（至少與相鄰顏色達到 3:1）
- 粗度 2–3px
- 與元素有間距（不要畫在元素內側）
- 在所有互動元素上保持一致

## 表單設計：不那麼明顯的要點

**Placeholder 不是標籤**——輸入後會消失。務必使用可見的 `<label>` 元素。**在失去焦點（blur）時驗證**，而不是每次鍵入都驗證（例外：密碼強度）。將錯誤訊息放在欄位下方，並使用 `aria-describedby` 連結它們。

## 載入狀態

**樂觀更新（Optimistic updates）**：先顯示成功，失敗時再回滾。適用於低風險操作（按讚、追蹤），不適用於付款或破壞性操作。**骨架畫面勝過單純的轉圈**——骨架可以預覽內容結構，感覺比通用轉圈更快。

## 模態視窗：使用 inert 方法

以往要在模態中禁用背景焦點需要複雜的 JavaScript，現在可使用 `inert` 屬性：

```html
<!-- When modal is open -->
<main inert>
  <!-- Content behind modal can't be focused or clicked -->
</main>
<dialog open>
  <h2>Modal Title</h2>
  <!-- Focus stays inside modal -->
</dialog>
```

或使用原生的 `<dialog>` 元素：

```javascript
const dialog = document.querySelector('dialog');
dialog.showModal();  // Opens with focus trap, closes on Escape
```

## Popover API

對於提示工具（tooltip）、下拉選單和非模態的浮層，使用原生 popovers：

```html
<button popovertarget="menu">Open menu</button>
<div id="menu" popover>
  <button>Option 1</button>
  <button>Option 2</button>
</div>
```

**好處**：點擊外側即可輕鬆關閉（light-dismiss）、正確的堆疊順序、不需為 z-index 鬥爭，且預設就具備可及性。

## 破壞性操作：復原優於確認

**復原（Undo）比確認對話窗更好**——使用者常會習慣性地快速點確認。將內容立即從 UI 移除，顯示可復原的 toast，只有在 toast 逾時後才真正刪除。僅對真正不可逆、成本高或批次操作使用確認對話框（例如刪除帳號）。

## 鍵盤導覽模式

### 游移（Roving）Tabindex

對於元件群（分頁、選單項目、單選群組），只有一個項目可被 tab 到，使用方向鍵在群組內移動：

```html
<div role="tablist">
  <button role="tab" tabindex="0">Tab 1</button>
  <button role="tab" tabindex="-1">Tab 2</button>
  <button role="tab" tabindex="-1">Tab 3</button>
</div>
```

方向鍵會在項目間移動 `tabindex="0"`，Tab 鍵會跳到下一個整個元件。

### 跳過連結（Skip Links）

提供跳過連結（`<a href="#main-content">Skip to main content</a>`）供鍵盤使用者跳過導覽。隱藏於畫面外，但在獲得焦點時顯示。

## 手勢發現性

像滑動刪除等手勢是看不見的。需提示其存在：

- 部分揭示：讓刪除按鈕從邊緣露出一角
- 新手導覽：第一次使用時顯示提示標記
- 替代方式：永遠提供可見的備援（例如包含「刪除」的選單）

不要把手勢當成唯一的操作方式。

---

**避免**：移除焦點指示而沒有替代方案、把 placeholder 當成標籤、觸控目標小於 44x44px、通用的錯誤訊息、沒有 ARIA/鍵盤支援的自訂控制項。