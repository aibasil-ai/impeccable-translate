# 動態設計 (Motion Design)

## 持續時間：100/300/500 法則

Timing（時機）比 easing（緩動）更重要。這些持續時間對大多數 UI 感覺合適：

| Duration | Use Case | Examples |
|----------|----------|----------|
| **100-150ms** | 即時回饋 | 按鈕按下、切換、顏色變化 |
| **200-300ms** | 狀態變更 | 選單開啟、工具提示、懸停狀態 |
| **300-500ms** | 版面變動 | 摺疊面板（accordion）、模態視窗、抽屜 |
| **500-800ms** | 進場動畫 | 頁面載入、主視覺揭示 |

**離場動畫比進場快** —— 使用約進場持續時間的 75%。

## 緩動（Easing）：選對曲線

**不要使用 `ease`。** 它是折衷，通常不是最佳選擇。改用：

| Curve | Use For | CSS |
|-------|---------|-----|
| **ease-out** | 元素進入時 | `cubic-bezier(0.16, 1, 0.3, 1)` |
| **ease-in** | 元素離場時 | `cubic-bezier(0.7, 0, 0.84, 0)` |
| **ease-in-out** | 狀態切換（來回） | `cubic-bezier(0.65, 0, 0.35, 1)` |

**對微互動（micro-interactions）使用指數曲線**——它們感覺自然，模擬真實物理（摩擦、減速）：

```css
/* Quart out - smooth, refined (recommended default) */
--ease-out-quart: cubic-bezier(0.25, 1, 0.5, 1);

/* Quint out - slightly more dramatic */
--ease-out-quint: cubic-bezier(0.22, 1, 0.36, 1);

/* Expo out - snappy, confident */
--ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
```

**避免彈跳（bounce）與彈性（elastic）曲線。** 它們在 2015 年很流行，但現在感覺做作且不專業。真實物體停止時不會彈跳——它們是平滑地減速。過度超出（overshoot）會把注意力拉到動畫本身，而不是內容。

## 你應該只動畫的兩個屬性

**transform** 與 **opacity** 為唯一應動畫的屬性——其他屬性會導致佈局重算。對於高度動畫（如摺疊面板），使用 `grid-template-rows: 0fr → 1fr` 而非直接動畫化 `height`。

## 階梯動畫（Staggered Animations）

使用 CSS 自訂屬性讓 stagger 更乾淨：`animation-delay: calc(var(--i, 0) * 50ms)`，並在每個項目上使用 `style="--i: 0"`。**限制總階梯時間**——10 個項目 x 50ms = 500ms 總時長。對於大量項目，減少每項延遲或限制階梯項目數。

## 減少動態（Reduced Motion）

這不是可選項。前庭疾病影響約 40 歲以上成人的約 35%。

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

**應保留的內容**：功能性動畫（例如進度條、載入指示器（可放慢）、與焦點指示器）應該仍能運作——只是不要有空間位移。

## 感知性能（Perceived Performance）

**沒有人在意你的網站實際多快——他們只在意感覺多快。** 感知可以和真實效能一樣有用。

**80ms 閾值**：我們的大腦會緩衝感官輸入約 80ms 以同步感知。任何低於 80ms 的回應都會感覺是瞬時且同步的。這是微互動的目標。

**主動時間 vs 被動時間**：被動等待（盯著轉圈）感覺比主動參與更久。將等待轉為主動的方法：

- **預先啟動**：在載入期間立即開始轉場（例如 iOS app zoom、骨架畫面）。使用者會感知到工作正在進行。
- **早期完成**：逐步顯示內容——不要等所有東西都就緒。影片緩衝、漸進式影像、串流 HTML。
- **樂觀 UI（Optimistic UI）**：介面立即更新，錯誤再補救。Instagram 的按讚功能即使離線也會更新 UI，之後同步。適用於風險低的操作；付款或破壞性操作則避免使用。

**緩動會影響感知時長**：向內加速（ease-in，朝完成加速）會讓任務感覺較短，因為 peak-end 效果偏重於結束時刻。ease-out 對進場感覺愉悅，但在任務結尾使用 ease-in 可以壓縮感知時間。

**注意**：回應過快可能降低感知價值。對於複雜操作（搜尋、分析），瞬間回應可能使使用者不信任結果。有時短暫延遲反而表示「真有在做事」。

## 性能

不要預先使用 `will-change`——只有在動畫即將發生時才使用（例如 `:hover`、`.animating`）。對滾動觸發的動畫，使用 Intersection Observer 而非監聽滾動事件；動畫完成後取消觀察。建立動態 token（motion tokens）以保持一致性（持續時間、緩動、常用過渡）。

---

**避免**：對所有東西做動畫（動畫疲勞是真實存在的）。對 UI 反饋使用超過 500ms。忽視 `prefers-reduced-motion`。用動畫掩蓋載入緩慢。