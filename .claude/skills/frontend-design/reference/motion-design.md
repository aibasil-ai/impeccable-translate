# 動態設計

## 持續時間：100/300/500 規則

時間比緩動更重要。以下這些持續時間對大部分 UI 來說感覺正好：

| Duration | Use Case | Examples |
|----------|----------|----------|
| **100-150ms** | 即時回饋 | 按鈕按下、切換、顏色變更 |
| **200-300ms** | 狀態變更 | 選單開啟、工具提示、滑鼠懸停狀態 |
| **300-500ms** | 版面變更 | 手風琴、模態視窗、抽屜 |
| **500-800ms** | 進場動畫 | 頁面載入、主視覺揭露 |

**離場動畫比進場更快**—使用約進場持續時間的 ~75%。

## 緩動（Easing）：選擇正確的曲線

**不要使用 `ease`。** 它是個妥協，通常不是最佳選擇。改用：

| Curve | Use For | CSS |
|-------|---------|-----|
| **ease-out** | 進場元素 | `cubic-bezier(0.16, 1, 0.3, 1)` |
| **ease-in** | 離場元素 | `cubic-bezier(0.7, 0, 0.84, 0)` |
| **ease-in-out** | 狀態切換（去 → 回） | `cubic-bezier(0.65, 0, 0.35, 1)` |

**對於微互動，使用指數類曲線**—它們感覺自然，因為模擬了真實物理（摩擦、減速）：

```css
/* Quart out - smooth, refined (recommended default) */
--ease-out-quart: cubic-bezier(0.25, 1, 0.5, 1);

/* Quint out - slightly more dramatic */
--ease-out-quint: cubic-bezier(0.22, 1, 0.36, 1);

/* Expo out - snappy, confident */
--ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
```

**避免彈跳與彈性曲線。** 它們在 2015 年流行過，但現在看起來俗氣又業餘。真實物體停止時不會反彈——它們會平滑減速。超出（overshoot）效果會把注意力拉到動畫本身，而不是內容。

## 唯一應該動畫化的兩個屬性

僅限 **transform** 與 **opacity**——其他屬性會觸發版面重算。對於高度動畫（如手風琴），使用 `grid-template-rows: 0fr → 1fr` 代替直接動畫化 `height`。

## 階梯式動畫

使用 CSS 自訂屬性來清理階梯設定：`animation-delay: calc(var(--i, 0) * 50ms)`，並在每個項目上加上 `style="--i: 0"`。**限制總階梯時間**—10 個項目以 50ms 為單位 = 總共 500ms。若項目很多，請減少每項延遲或限制階梯項目數。

## 減少動作（Reduced Motion）

這不是可選項。前庭功能障礙影響大約 40 歲以上成人的 ~35%。

```css
/* Define animations normally */
.card {
  animation: slide-up 500ms ease-out;
}

/* Provide alternative for reduced motion */
@media (prefers-reduced-motion: reduce) {
  .card {
    animation: fade-in 200ms ease-out;  /* Crossfade instead of motion */
  }
}

/* Or disable entirely */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

**需要保留的項目**：功能性動畫例如進度條、載入旋轉器（放慢速度）與焦點指示器應該仍可運作——只是不要有空間位移。

## 感知效能

**沒有人在意你的網站實際有多快——只在意感覺有多快。** 感知可以和實際效能一樣有效。

**80ms 門檻**：我們的大腦會緩衝感官輸入約 80ms 以同步感知。任何低於 80ms 的互動都會感覺瞬間且同時發生。這是微互動的目標。

**主動時間 vs 被動時間**：被動等待（盯著載入圈）會感覺比主動參與更長。把被動轉為主動的策略：

- 預先啟動：在載入時立即開始過渡（例如 iOS 應用的縮放、骨架 UI）。使用者會感覺工作正在進行。
- 提前完成顯示：逐步顯示內容—不要等到所有東西都準備好。影片緩衝、漸進影像、串流 HTML。
- 樂觀式 UI（Optimistic UI）：立即更新介面，並優雅處理失敗。Instagram 的按讚在離線時也會更新介面—UI 立刻反應，稍後同步。用於風險低的操作；避免用於付款或破壞性操作。

**緩動會影響感知時長**：Ease-in（向完成加速）使任務感覺較短，因為 peak-end 效果會加重最後時刻的印象。Ease-out 對進場感覺令人滿意，但在任務結束時使用 ease-in 會壓縮感知時間。

**注意**：反應過快可能降低感知價值。使用者可能不信任對複雜操作（搜尋、分析）瞬間給出結果。有時短暫延遲反而表示「真的有在做工作」。

## 性能

不要提前使用 `will-change`——只有在動畫即將發生時才用（`:hover`、`.animating`）。對於捲動觸發的動畫，使用 Intersection Observer 取代 scroll 事件；動畫執行完畢後取消觀察。建立動態（motion）代幣以維持一致性（持續時間、緩動、常用過渡）。

---

**避免**：為所有東西做動畫（動畫疲勞是真實存在的）。用 >500ms 作為 UI 回饋。忽略 `prefers-reduced-motion`。用動畫掩蓋緩慢的載入。