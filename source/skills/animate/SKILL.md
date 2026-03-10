---
name: animate
description: Review a feature and enhance it with purposeful animations, micro-interactions, and motion effects that improve usability and delight.
args:
  - name: target
    description: The feature or component to animate (optional)
    required: false
user-invokable: true
---

分析一個功能，並有策略地加入動效與微互動，以提升理解、提供反饋並帶來愉悅感。

## 必須準備

### 情境收集（請先執行）

在沒有必要情境資訊（例如目標使用者 — 非常重要、預期使用情境 — 非常重要、品牌個性/語氣 — 例如玩樂或嚴肅、充滿活力或沉穩，與效能限制）之前，無法做好動效設計。

試著從目前對話或程式碼庫中擷取這些資訊。

1. 如果你無法在現有設計或功能中找到「完全精確」的資訊，而必須從現有資料推論，你必須停止並向使用者 {{ask_instruction}} 確認你所推論的資訊是否正確。
2. 否則，如果你無法完全推論出來或你的信心層級為中等或更低，你必須先向使用者 {{ask_instruction}} 發出釐清問題以完成情境收集。

在得到答案之前不要繼續。亂猜會導致不適當或過度的動效。

### 使用 frontend-design 技能

使用 frontend-design 技能來取得設計原則與反模式。在執行並確認所有 DO 與 DON'T 之前，不要繼續。

---

## 評估動效機會

分析可以透過動態改善體驗的地方：

1. **找出靜態區塊**：
   - **缺乏反饋**：執行動作卻沒有視覺回應（按鈕點擊、表單送出等）
   - **突兀的轉換**：瞬間狀態變更感覺生硬（顯示/隱藏、頁面載入、路由切換）
   - **關係不清**：空間或階層關係不明顯
   - **缺乏愉悅感**：功能性足夠但毫無樂趣
   - **錯失引導機會**：可以用動效引導注意力或解釋行為的機會

2. **理解情境**：
   - 品牌個性是什麼？（玩樂 vs 嚴肅、充滿活力 vs 冷靜）
   - 效能預算為何？（以行動裝置為主？頁面複雜？）
   - 目標使用者為誰？（對動態敏感的使用者？喜歡速度的進階使用者？）
   - 最重要的是什麼？（一個主場景動畫 vs 許多微互動？）

如果程式碼庫中有任何不清楚的地方，請 {{ask_instruction}}

**關鍵**：尊重 `prefers-reduced-motion`。永遠為需要的使用者提供非動態的替代方案。

## 動效策略規劃

建立有目的的動效計畫：

- **主場景（Hero moment）**：哪一個是唯一的代表性動畫？（頁面載入？主視覺區？關鍵互動？）
- **反饋層**：哪些互動需要確認回饋？
- **轉換層**：哪些狀態變更需要被柔化？
- **愉悅層**：在哪裡可以加入驚喜或愉悅感？

重要：一個精心編排的整體體驗勝過四處散落的動畫。專注於高影響力的時刻。

## 實作動效

系統性地於下列類別加入動態：

### 進場動畫（Entrance Animations）
- **頁面載入編排**：元素分階段顯示（延遲 100–150ms），結合淡入與位移
- **主視覺區**：主內容的戲劇性進場（縮放、視差或創意效果）
- **內容揭露**：使用 Intersection Observer 的滾動觸發動畫
- **模態/抽屜進場**：平滑的滑入＋淡入，後景淡出處理，管理焦點

### 微互動（Micro-interactions）
- **按鈕回饋**：
  - 懸停：細微縮放（1.02–1.05）、顏色變化、陰影增強
  - 點擊：快速縮小再回彈（0.95 → 1）、波紋效果
  - 載入：顯示 spinner 或脈動狀態
- **表單互動**：
  - 輸入聚焦：邊框顏色過渡、輕微縮放或發光
  - 驗證：錯誤時搖動，成功時打勾動畫，平滑的顏色轉換
- **切換開關**：平滑滑動＋顏色過渡（200–300ms）
- **複選框/單選按鈕**：打勾動畫、波紋效果
- **喜歡/收藏**：縮放＋旋轉、粒子效果、顏色轉換

### 狀態轉換（State Transitions）
- **顯示/隱藏**：淡入＋位移（非瞬間），合適的時長（200–300ms）
- **展開/收合**：高度過渡並處理 overflow，圖示旋轉
- **載入狀態**：骨架畫面淡入、spinner 動畫、進度條
- **成功/錯誤**：顏色過渡、圖示動畫、輕微縮放脈動
- **啟用/停用**：不透明度過渡，游標變化

### 導航與流程（Navigation & Flow）
- **頁面轉場**：路由間交叉淡入淡出、共用元素轉場
- **分頁切換**：滑動指示器、內容淡入／滑動
- **輪播/滑塊**：平滑 transform、吸附點、慣性
- **滾動效果**：視差分層、帶狀標題狀態變化、滾動進度指示

### 回饋與引導（Feedback & Guidance）
- **懸停提示**：工具提示淡入、游標變化、元素高亮
- **拖放**：浮起效果（陰影＋縮放）、放置區高亮、平滑重新定位
- **複製/貼上**：貼上時短暫高亮閃爍，顯示「已複製」確認
- **焦點流程**：在表單或工作流程中標示焦點路徑

### 愉悅時刻（Delight Moments）
- **空狀態**：插畫的輕微浮動動畫
- **完成操作**：紙屑（confetti）、打勾華麗、成功慶祝
- **彩蛋**：隱藏式互動供使用者發現
- **情境化動畫**：天氣效果、時辰主題、節慶妝點

## 技術實作

為不同動效選擇適當技巧：

### 時間與緩動（Timing & Easing）

持用途的常見時長：
- 100–150ms：即時回饋（按鈕按下、切換）
- 200–300ms：狀態變更（懸停、選單開啟）
- 300–500ms：版面變化（手風琴、模態）
- 500–800ms：進場動畫（頁面載入）

建議緩動曲線（使用這些，而非瀏覽器預設）：
```css
/* Recommended - natural deceleration */
--ease-out-quart: cubic-bezier(0.25, 1, 0.5, 1);    /* Smooth, refined */
--ease-out-quint: cubic-bezier(0.22, 1, 0.36, 1);   /* Slightly snappier */
--ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);     /* Confident, decisive */

/* AVOID - feel dated and tacky */
/* bounce: cubic-bezier(0.34, 1.56, 0.64, 1); */
/* elastic: cubic-bezier(0.68, -0.6, 0.32, 1.6); */
```

離場動畫通常比進場快。建議使用進場時間的約 75%。

### CSS 動畫
```css
/* Prefer for simple, declarative animations */
- transitions for state changes
- @keyframes for complex sequences
- transform + opacity only (GPU-accelerated)
```

### JavaScript 動畫
```javascript
/* Use for complex, interactive animations */
- Web Animations API for programmatic control
- Framer Motion for React
- GSAP for complex sequences
```

### 效能
- **GPU 加速**：使用 `transform` 與 `opacity`，避免觸發版面重排的屬性
- **will-change**：謹慎使用，只在確定為昂貴動畫時加入
- **減少重繪**：最小化 repaint，必要時使用 `contain`
- **監測 FPS**：確保目標裝置能達到 60fps

### 可及性（Accessibility）
```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

永遠不要：
- 使用 bounce 或 elastic 緩動曲線 — 它們感覺過時且會搶走注意力
- 動畫化版面屬性（width、height、top、left）— 改用 transform
- 使用超過 500ms 的時長來當作反饋 — 會讓人覺得延遲
- 讓動畫沒有目的 — 每個動效都需要其理由
- 忽視 `prefers-reduced-motion` — 這是可及性規範
- 動畫全部項目 — 動畫疲勞會讓介面感到疲乏
- 在動畫期間阻塞互動，除非刻意為之

## 驗證品質

對動效進行徹底測試：

- 在目標裝置上達到 60fps，無卡頓
- 感覺自然：緩動曲線不僵硬、效果不機械
- 時間合適：不過快（突兀）也不過慢（遲緩）
- 減少動態功能正常：動畫關閉或簡化時仍能使用
- 不阻礙使用：使用者能在動畫期間或之後互動
- 確實有價值：提高介面的清晰度或愉悅感

記住：動態應該加強理解並提供回饋，而不只是裝飾。帶著目的設計動效，尊重效能限制，並時刻考量可及性。優秀的動效是隱形的——它只會讓一切感覺更合適。