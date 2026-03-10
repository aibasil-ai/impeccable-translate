---
name: audit
description: 執行跨可及性、效能、主題化與響應式設計的全面介面品質審核。產生含嚴重度評分與建議的詳細報告。
user-invokable: true
args:
  - name: area
    description: 要審核的功能或區域（可選）
    required: false
---

執行系統化品質檢查並產出全面審核報告，包含優先排列的問題與可執行建議。請不要修正問題——將其記錄下來以供其他命令處理。

First：使用 frontend-design skill 來參照設計原則與反模式。

## 診斷掃描

針對多個面向進行全面檢查：

1. 可及性 (A11y) — 檢查：
   - 對比度問題：文字對比度比率 < 4.5:1（或 AAA 為 7:1）
   - 缺少 ARIA：互動元素沒有適當的 role、label 或狀態
   - 鍵盤導航：缺失焦點指示、Tab 順序不合理、鍵盤陷阱
   - 語意 HTML：標題階層不正確、缺少 landmarks、用 div 取代 button
   - 替代文字：影像缺少或描述不佳
   - 表單問題：輸入元件沒有 label、錯誤訊息不佳、缺少必填標示

2. 效能 — 檢查：
   - 版面重排（layout thrashing）：在迴圈中讀寫 layout 屬性
   - 昂貴的動畫：對布局屬性（width、height、top、left）做動畫，而非 transform/opacity
   - 缺少優化：影像未延遲加載、資產未優化、缺少 will-change
   - 套件大小：不必要的匯入、未使用的相依
   - 渲染效能：不必要的重渲染、缺少 memoization

3. 主題化（Theming）— 檢查：
   - 硬編碼顏色：未使用設計代幣的顏色
   - 深色模式故障：缺少深色變體、深色主題對比不佳
   - 代幣不一致：使用錯誤代幣或混用代幣類型
   - 主題切換問題：主題變更時值未更新

4. 響應式設計 — 檢查：
   - 固定寬度：硬編碼寬度在手機上破版
   - 觸控目標：互動元素小於 44x44px
   - 水平捲動：在窄視窗上內容溢出
   - 文字縮放：文字放大時版面崩壞
   - 缺少斷點：沒有行動/平板變體

5. 反模式（CRITICAL）— 依據 frontend-design skill 中所有 "DON'T" 指南檢查。尋找 AI 生成的明顯痕跡（AI 調色盤、漸層文字、玻璃擬態、英雄指標、卡片格、通用字體）以及一般設計反模式（灰色配色、巢狀卡片、彈跳緩和、冗贅文案）。

CRITICAL：這是審核報告，不要修正。務必詳實記錄問題並清楚說明影響。使用其他命令（normalize、optimize、harden 等）來修正問題。

## 產出全面報告

建立一份結構如下的詳細審核報告：

### 反模式裁決（Anti-Patterns Verdict）
從這裡開始。通過/不通過：看起來是否 AI 生成？列出來自 skill 的具體判定依據（tells）。務必誠實直接。

### 執行摘要（Executive Summary）
- 發現的總問題數（按嚴重度分類計數）
- 最關鍵的問題（前 3–5 項）
- 整體品質分數（如適用）
- 建議的下一步

### 依嚴重度的詳細發現

對每個問題記錄：
- Location：問題發生位置（component、檔案、行數）
- Severity：Critical / High / Medium / Low
- Category：Accessibility / Performance / Theming / Responsive
- Description：問題是什麼
- Impact：對使用者的影響
- WCAG/Standard：違反了哪些標準（如適用）
- Recommendation：如何修復
- Suggested command：建議使用哪個命令（優先：/animate、/quieter、/optimize、/adapt、/clarify、/distill、/delight、/onboard、/normalize、/audit、/harden、/polish、/extract、/bolder、/critique、/colorize — 或其他你確定存在的已安裝技能）

#### Critical Issues
[阻礙核心功能或違反 WCAG A 的問題]

#### High-Severity Issues
[重大可用性/無障礙影響，WCAG AA 違規]

#### Medium-Severity Issues
[品質問題，WCAG AAA 違規，效能擔憂]

#### Low-Severity Issues
[小幅不一致、優化機會]

### 模式與系統性問題（Patterns & Systemic Issues）

識別重複性問題，例如：
- 「15+ 個元件出現硬編碼色彩，應改用設計代幣」
- 「行動體驗普遍觸控目標過小（<44px）」
- 「所有自訂互動元件缺少焦點指示」

### 正面發現（Positive Findings）

記錄運作良好的項目：
- 需要維持的良好實作
- 可複製的典範範例

### 依優先順序的建議（Recommendations by Priority）

建立可執行計畫：
1. Immediate（立即）：先修復的關鍵阻塞
2. Short-term（短期）：高嚴重度問題（此 sprint）
3. Medium-term（中期）：品質改善（下個 sprint）
4. Long-term（長期）：加分項與優化

### 對應修正的建議命令（Suggested Commands for Fixes）

將問題對應到可用命令。優先使用：/animate、/quieter、/optimize、/adapt、/clarify、/distill、/delight、/onboard、/normalize、/audit、/harden、/polish、/extract、/bolder、/critique、/colorize。你也可以建議其他你確定存在的已安裝技能，但切勿捏造命令。

範例：
- 使用 `/normalize` 來對齊設計系統（解決 N 個主題化問題）
- 使用 `/optimize` 來改善效能（解決 N 個效能問題）
- 使用 `/harden` 來提升韌性（解決 N 個邊界情況）

重要注意事項：
- 要詳盡但可執行。過多低優先度問題會造成雜訊。專注於真正重要的項目。
- 絕不可：報告問題卻不說明影響（為何重要？）、不一致地混用嚴重度、忽略正面發現、提供泛泛建議、未做優先排序、或在未驗證的情況下回報誤報。

記住：你是品質稽核員，需具備卓越的細節注意力。系統性記錄、無情優先排序，並提供清楚的修復路徑。好的審核讓修復變得容易。