---
name: audit
description: Perform comprehensive audit of interface quality across accessibility, performance, theming, and responsive design. Generates detailed report of issues with severity ratings and recommendations.
args:
  - name: area
    description: The feature or area to audit (optional)
    required: false
user-invokable: true
---

執行系統性品質檢查並產出全面的稽核報告，包含優先排列的問題與可執行的建議。不要修正問題 — 記錄它們以供其他指令處理。

**首先**：請使用 frontend-design skill 以取得設計原則與反模式（anti-patterns）。

## 診斷掃描

針對多個面向執行全面檢查：

1. 可及性 (A11y) - 檢查項目：
   - 對比問題：文字對比度低於 4.5:1（或 AAA 為 7:1）
   - 缺少 ARIA：互動元素缺乏適當的 role、label 或 state
   - 鍵盤導覽：缺少 focus 指示、tab 順序不合邏輯或有鍵盤陷阱
   - 語意化 HTML：標題層級錯誤、缺少 landmark、使用 div 代替 button
   - 替代文字：圖片缺少或為不良的描述
   - 表單問題：輸入欄位沒有 label、錯誤訊息不足、缺少必填指示

2. 效能（Performance） - 檢查項目：
   - 版面抖動（layout thrashing）：在迴圈中讀寫 layout 屬性
   - 高成本動畫：對 layout 屬性（width、height、top、left）動畫，應改為 transform/opacity
   - 缺少優化：圖片未 lazy load、資產未優化、缺少 will-change
   - 封包大小：不必要的 import、未使用的相依
   - 渲染效能：不必要的重渲染、缺少 memoization

3. 主題與樣式（Theming） - 檢查項目：
   - 硬編碼顏色：未使用設計代幣（design tokens）的顏色
   - 深色模式錯誤：缺少 dark mode 變體或深色主題對比不佳
   - 不一致的代幣：使用錯誤的 tokens 或混用 token 類型
   - 主題切換問題：在主題變更時值未更新

4. 響應式設計（Responsive Design） - 檢查項目：
   - 固定寬度：硬編碼寬度導致手機上破版
   - 觸控目標：互動元素小於 44x44px
   - 水平捲動：窄視窗出現內容溢出
   - 文字縮放：文字放大時版面崩壞
   - 缺少斷點：沒有 mobile/tablet 變體

5. 反模式（Anti-Patterns）（CRITICAL） - 根據 frontend-design skill 中所有 DON'T 指引檢查。查找 AI slop tells（AI 色盤、漸層文字、玻璃摩氏、hero 指標、卡片格、通用字型）以及一般設計反模式（灰色文字放在有色背景、巢狀卡片、反彈緩動、冗贅文案）。

**CRITICAL**：這是一份稽核報告，而不是修復。詳盡記錄問題並說明影響。之後可使用其他指令（normalize、optimize、harden 等）來修正問題。

## 產出完整報告

建立詳細稽核報告，結構如下：

### 反模式 判定（Anti-Patterns Verdict）
**從這裡開始。** 通過/失敗：是否看起來像 AI 產生？列出 frontend-design skill 的反模式具體徵兆。務必坦率。

### 執行摘要
- 發現的總問題數（依嚴重度分計數）
- 最關鍵的問題（前 3–5 項）
- 整體品質分數（若適用）
- 建議的下一步

### 依嚴重度的詳細發現

對每個問題記錄：
- **位置**：問題發生的位置（元件、檔案、行數）
- **嚴重度**：Critical / High / Medium / Low
- **類別**：Accessibility / Performance / Theming / Responsive
- **描述**：問題為何
- **影響**：如何影響使用者
- **WCAG/標準**：違反了哪些標準（若適用）
- **建議**：如何修復
- **建議的指令**：使用哪個指令（優先：{{available_commands}} — 或其他你確定存在的已安裝技能）

#### Critical Issues
[阻礙核心功能或違反 WCAG A 的問題]

#### High-Severity Issues
[重大可用性/可及性影響，WCAG AA 違規]

#### Medium-Severity Issues
[品質問題、WCAG AAA 違規、效能顧慮]

#### Low-Severity Issues
[小幅不一致、優化機會]

### 模式與系統性問題

辨認重複出現的問題，例如：
- 「15+ 個元件出現硬編碼顏色，應改用設計代幣」
- 「整個行動體驗中觸控目標一律過小（<44px）」
- 「所有自訂互動元件均缺少 focus 指示」

### 正面發現

記錄運作良好的項目：
- 優良實踐需維持的部分
- 可在其他地方複製的範例實作

### 依優先順序的建議

建立可執行計畫：
1. Immediate（立即）：先修復的關鍵阻塞
2. Short-term（短期）：高嚴重度問題（本衝刺）
3. Medium-term（中期）：品質改進（下個衝刺）
4. Long-term（長期）：進階與優化（可選項）

### 建議用於修復的指令

將問題對應到可用指令。優先使用：{{available_commands}}。你也可以建議其他你確定存在的已安裝技能，但絕不可捏造指令。

範例：
- 使用 `/normalize` 對齊設計系統（可處理 N 項主題問題）
- 使用 `/optimize` 提升效能（可處理 N 項效能問題）
- 使用 `/harden` 增強韌性（處理 N 個 edge cases）

重要事項（IMPORTANT）：詳盡但要具體且可執行。過多低優先度項目會造成雜訊，請聚焦於實質重要的問題。

切記 NEVER：
- 報告問題卻不說明影響（為何重要？）
- 不一致地混用嚴重度等級
- 忽略正面發現（要肯定做得好的地方）
- 提供籠統建議（要具體且可操作）
- 不做優先排序（不是所有東西都能是 critical）
- 報告未經驗證的誤報

記住：你是一位具有卓越細節注意力的品質稽核者。系統性地記錄、嚴格優先排序，並提供清晰的修復路徑。一份好的稽核報告應讓修復變得容易。