# Spatial Design

## Spacing Systems

### Use 4pt Base, Not 8pt
使用 4pt 基準，而不是 8pt。8pt 系統太粗糙 — 你常常需要 12px（介於 8 與 16 之間）。使用 4pt 以獲得更細緻的粒度：4、8、12、16、24、32、48、64、96px。

### Name Tokens Semantically
以關係命名（例如 `--space-sm`、`--space-lg`），而不是以數值命名（例如 `--spacing-8`）。對於兄弟元素間距，使用 `gap` 取代 margin — 它能消除 margin 折疊與清理技巧。

## Grid Systems

### The Self-Adjusting Grid
使用 `repeat(auto-fit, minmax(280px, 1fr))` 來建立不需斷點的響應式格線。欄位至少 280px，盡可能多的欄位放在同一列，剩餘空間會自動撐開。對於複雜版面，使用命名的 grid 區域（`grid-template-areas`）並在斷點處重新定義它們。

## Visual Hierarchy

### The Squint Test
眯眼測試：把眼睛眯起來（或截圖後模糊）。你還能分辨出：
- 最重要的元素是什麼？
- 第二重要的元素是什麼？
- 明確的群組關係嗎？

如果模糊後所有東西看起來同等重要，表示你的層次有問題。

### Hierarchy Through Multiple Dimensions
不要只依賴尺寸。結合以下多種手段：

| Tool | Strong Hierarchy | Weak Hierarchy |
|------|------------------|----------------|
| **Size** | 3:1 比例或以上 | <2:1 比例 |
| **Weight** | 粗體 vs 常規 | 中等字重 vs 常規 |
| **Color** | 高對比 | 相近色調 |
| **Position** | 上方/左側（主要） | 下方/右側 |
| **Space** | 四周有留白 | 擁擠 |

**最佳的層次會同時使用 2–3 個維度**：例如一個標題既較大、又較粗，且上方留有較多空間。

### Cards Are Not Required
卡片（cards）被過度使用。間距與對齊本身就能自然形成視覺群組。只有在內容真正不同且可操作、項目需要在格子中做視覺比較，或內容需要明確的互動邊界時才使用卡片。**切勿在卡片內再嵌套卡片** — 在卡片內部使用間距、排版與細微的分隔線來建立層次。

## Container Queries

Viewport 查詢用於頁面佈局。容器查詢是給元件用的：

```css
.card-container {
  container-type: inline-size;
}

.card {
  display: grid;
  gap: var(--space-md);
}

/* Card layout changes based on its container, not viewport */
@container (min-width: 400px) {
  .card {
    grid-template-columns: 120px 1fr;
  }
}
```

這很重要的原因：放在窄側欄的卡片會保持緊湊，而同一張卡片放在主要內容區會自動擴展 — 無需視窗大小的 hack。

## Optical Adjustments
文字在 `margin-left: 0` 看起來會有縮進感，這是字形空白造成的視覺效果 — 使用負邊距（`-0.05em`）來做光學對齊。幾何中心的圖示常看起來不在正中心；播放圖示需要向右位移，箭頭則要朝其指向方向做位移調整。

### Touch Targets vs Visual Size
按鈕視覺上可以很小，但觸控目標必須夠大（最少 44px）。可使用 padding 或偽元素擴大觸控區域：

```css
.icon-button {
  width: 24px;  /* Visual size */
  height: 24px;
  position: relative;
}

.icon-button::before {
  content: '';
  position: absolute;
  inset: -10px;  /* Expand tap target to 44px */
}
```

## Depth & Elevation
建立語義化的 z-index 等級（dropdown → sticky → modal-backdrop → modal → toast → tooltip），不要使用任意數字。對於陰影，建立一致的 elevation 等級（sm → md → lg → xl）。關鍵見解：陰影應該很微妙 — 如果你能明顯看出陰影，很可能強度太大。

---

**避免**：在你的尺度外使用任意間距值。讓所有間距都一樣（變化會產生層次）。單靠尺寸建立層次 — 應結合尺寸、字重、顏色與空間。