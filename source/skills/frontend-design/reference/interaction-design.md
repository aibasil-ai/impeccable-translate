# 互動設計

## 八種互動狀態

每個互動元素都需要為這些狀態設計：

| State | When | Visual Treatment |
|-------|------|------------------|
| **Default** | At rest | Base styling |
| **Hover** | Pointer over (not touch) | Subtle lift, color shift |
| **Focus** | Keyboard/programmatic focus | Visible ring (see below) |
| **Active** | Being pressed | Pressed in, darker |
| **Disabled** | Not interactive | Reduced opacity, no pointer |
| **Loading** | Processing | Spinner, skeleton |
| **Error** | Invalid state | Red border, icon, message |
| **Success** | Completed | Green check, confirmation |

常見錯誤：只設計懸停而沒有焦點，或相反。它們是不同的狀態。使用鍵盤的使用者永遠看不到懸停狀態。

## 焦點環：正確做法

切勿在未提供替代方案的情況下使用 `outline: none`。這會違反無障礙原則。改用 `:focus-visible` 只向鍵盤使用者顯示焦點：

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

焦點環設計：
- 高對比（與相鄰顏色至少 3:1）
- 厚度 2-3px
- 與元素有間距（不內縮）
- 在所有互動元素中一致

## 表單設計：不那麼明顯但重要的事項

佔位文字不是標籤——它們在輸入後會消失。始終使用可見的 `<label>` 元素。應在 blur 時驗證，而不是在每次按鍵時（例外：密碼強度）。將錯誤訊息放在欄位下方，並用 `aria-describedby` 連接它們。

## 載入狀態

樂觀更新（Optimistic updates）：立即顯示成功，失敗時回滾。用於低風險操作（按讚、追蹤），不要用於付款或破壞性操作。骨架畫面（skeleton screens）勝過轉圈（spinners）——它們能預覽內容形狀，使用者感覺比通用的轉圈更快。

## 模態視窗：使用 inert 的作法

過去在模態視窗中實現焦點圈困（focus trapping）需要複雜的 JavaScript，現在可以使用 `inert` 屬性：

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

用於提示工具、下拉選單及非模態覆蓋層時，使用原生的 popovers：

```html
<button popovertarget="menu">Open menu</button>
<div id="menu" popover>
  <button>Option 1</button>
  <button>Option 2</button>
</div>
```

優點：點外輕觸即關（light-dismiss），適當的堆疊管理，避免 z-index 衝突，預設就具備可及性。

## 破壞性操作：還原勝於確認

還原（Undo）比確認對話框更好——使用者會機械性地點過確認。從 UI 中立即移除項目，顯示一個可還原的 toast，實際刪除在 toast 到期後執行。僅在真正不可逆（例如刪除帳號）、高成本或批次操作時才使用確認對話框。

## 鍵盤導覽模式

### Roving Tabindex

對於元件群組（分頁、選單項、單選群組），讓一個項目可被 tab 鍵聚焦，其餘項目不可 tab，使用方向鍵在項目間移動：

```html
<div role="tablist">
  <button role="tab" tabindex="0">Tab 1</button>
  <button role="tab" tabindex="-1">Tab 2</button>
  <button role="tab" tabindex="-1">Tab 3</button>
</div>
```

方向鍵在 `tabindex="0"` 的項目間移動。Tab 鍵則會整體跳到下一個元件。

### 跳過連結（Skip Links）

為鍵盤使用者提供跳過連結（例如 <a href="#main-content">跳到主要內容</a>），可讓他們跳過導覽。預設隱藏到畫面外，當獲得焦點時顯示。

## 手勢可發現性

像是滑動刪除等手勢對使用者來說是不可見的。要提示它們的存在：

- 部分顯示：讓刪除按鈕從邊緣露出一角
- 新手教學：首次使用時顯示引導標記
- 替代方案：始終提供可見的後備操作（例如含「刪除」的選單）

不要僅依賴手勢作為唯一的操作方式。

---

避免：移除焦點指示而不提供替代方案。使用佔位文字作為標籤。觸控目標小於 44x44px。通用的錯誤訊息。未提供 ARIA/鍵盤支援的自訂控制項。