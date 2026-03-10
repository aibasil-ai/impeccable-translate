# Impeccable

你沒意識到自己需要的詞彙。1 個技能、17 個指令，以及經過策劃的反模式，幫助你達成卓越的前端設計。

> **快速開始：** 前往 [impeccable.style](https://impeccable.style) 下載現成的套件。

## 為什麼選擇 Impeccable？

Anthropic 建立了 [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design)，一個引導 Claude 朝更好 UI 設計的技能。Impeccable 在此基礎上擴充出更深的專業知識與更多控制選項。

所有大型語言模型都從相同的通用範本學習。若不加以指導，你會得到相同且可預期的錯誤：Inter 字體、紫色漸層、卡片套卡片、彩色背景上的灰色文字。

Impeccable 透過以下方式對抗這種偏差：
- **擴展的技能**，附有 7 個領域專屬參考檔案（[查看原始碼](source/skills/frontend-design/)）
- **17 個導引指令**，用於稽核、審查、潤飾、簡化、加入動態效果等
- **策劃的反模式**，明確告訴 AI 不該做什麼

## 包含內容

### 技能：frontend-design

一個完整的設計技能，包含 7 個領域專屬參考（[查看技能](source/skills/frontend-design/SKILL.md)）：

| Reference | Covers |
|-----------|--------|
| [typography](source/skills/frontend-design/reference/typography.md) | 字型系統、字型搭配、模組化尺度、OpenType |
| [color-and-contrast](source/skills/frontend-design/reference/color-and-contrast.md) | OKLCH、染色中性色、深色模式、無障礙性 |
| [spatial-design](source/skills/frontend-design/reference/spatial-design.md) | 間距系統、格線、視覺層次 |
| [motion-design](source/skills/frontend-design/reference/motion-design.md) | 緩動曲線、錯開時間、減少動態偏好 |
| [interaction-design](source/skills/frontend-design/reference/interaction-design.md) | 表單、焦點狀態、載入模式 |
| [responsive-design](source/skills/frontend-design/reference/responsive-design.md) | 以行動為先、流體設計、容器查詢 |
| [ux-writing](source/skills/frontend-design/reference/ux-writing.md) | 按鈕標籤、錯誤訊息、空狀態 |

### 17 個指令

| Command | What it does |
|---------|--------------|
| `/teach-impeccable` | 一次性設定：收集設計上下文，儲存至設定檔 |
| `/audit` | 執行技術品質檢查（助能、效能、響應式） |
| `/critique` | UX 設計審查：層次、清晰度、情感共鳴 |
| `/normalize` | 與設計系統標準對齊 |
| `/polish` | 出貨前的最後潤飾 |
| `/distill` | 精簡到核心要素 |
| `/clarify` | 改善不清楚的 UX 文字 |
| `/optimize` | 效能改進 |
| `/harden` | 錯誤處理、國際化、邊界案例 |
| `/animate` | 新增有目的的動態效果 |
| `/colorize` | 引入策略性色彩 |
| `/bolder` | 放大過於平淡的設計 |
| `/quieter` | 緩和過於強烈的設計 |
| `/delight` | 新增令人愉悅的時刻 |
| `/extract` | 抽出為可重用元件 |
| `/adapt` | 為不同裝置調整 |
| `/onboard` | 設計導引流程 |

### 反模式

此技能包含明確的避免指引：

- 不要使用被濫用的字體（Arial、Inter、系統預設）
- 不要在彩色背景上使用灰色文字
- 不要使用純黑/純灰（總是加點色調）
- 不要把一切包在卡片中或在卡片內套卡片
- 不要使用彈跳/彈性緩動（感覺過時）

## 實際範例

前往 [impeccable.style](https://impeccable.style#casestudies) 查看前後對比案例研究，真實專案如何使用 Impeccable 指令改造。

## 安裝

### 選項 1：從網站下載（建議）

訪問 [impeccable.style](https://impeccable.style)，下載適用你工具的 ZIP，並解壓到你的專案。

### 選項 2：從程式庫複製

**Cursor:**
```bash
cp -r dist/cursor/.cursor your-project/
```

> **注意：** Cursor 技能需要進行設定：
> 1. 在 Cursor 設定 → Beta 中切換到 Nightly 頻道
> 2. 在 Cursor 設定 → Rules 中啟用 Agent Skills
>
> [瞭解更多 Cursor 技能](https://cursor.com/docs/context/skills)

**Claude Code:**
```bash
# Project-specific
cp -r dist/claude-code/.claude your-project/

# Or global (applies to all projects)
cp -r dist/claude-code/.claude/* ~/.claude/
```

**Gemini CLI:**
```bash
cp -r dist/gemini/.gemini your-project/
```

> **注意：** Gemini CLI 技能需要設定：
> 1. 安裝預覽版本：`npm i -g @google/gemini-cli@preview`
> 2. 執行 `/settings` 並啟用「Skills」
> 3. 執行 `/skills list` 以驗證安裝
>
> [瞭解更多 Gemini CLI 技能](https://geminicli.com/docs/cli/skills/)

**Codex CLI:**
```bash
cp -r dist/codex/.codex/* ~/.codex/
```

## 使用方式

安裝後，在你的 AI 搭配環境中使用指令：

```
/audit           # 找出問題
/normalize       # 修正不一致
/polish          # 最後清理
/distill         # 移除複雜性
```

大多數指令接受可選參數以聚焦特定區域：

```
/audit header
/polish checkout-form
```

**注意：** Codex CLI 使用不同語法：`/prompts:audit`、`/prompts:polish` 等。

## 支援工具

- [Cursor](https://cursor.com)
- [Claude Code](https://claude.ai/code)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [Codex CLI](https://github.com/openai/codex)

## 貢獻

請參閱 [DEVELOP.md](DEVELOP.md) 以了解貢獻者指南與建置說明。

## 授權

Apache 2.0。參見 [LICENSE](LICENSE)。

frontend-design 技能建立於 [Anthropic 的原始專案](https://github.com/anthropics/skills/tree/main/skills/frontend-design) 之上。關於歸屬請參見 [NOTICE.md](NOTICE.md)。

---

由 [Paul Bakaus](https://www.paulbakaus.com) 建立