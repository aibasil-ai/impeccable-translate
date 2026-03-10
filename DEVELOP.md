# 開發者指南

供 Impeccable 貢獻者的文件。

## 架構

此儲存庫使用一種功能豐富的來源格式（feature-rich source format），會轉換成各供應商專屬的格式。我們採用「選項 A」架構：在來源檔案中保留完整的 metadata，並針對支援有限的供應商（例如 Cursor）降級處理，而不是將所有人限制在最低公分母。

### 為何採用此方法？

不同供應商有不同的能力：
- **Cursor**：不支援 frontmatter 或參數
- **Claude Code、Gemini、Codex**：完整支援 metadata 與參數

透過維持豐富的來源檔案，我們在支援完整功能的環境中保留最大功能性，同時仍為所有供應商提供可用（若較簡單）的版本。

## 來源格式

### 指令（`source/commands/*.md`）

```yaml
---
name: command-name
description: What this command does
args:
  - name: argname
    description: Argument description
    required: false
---

Your command prompt here with {{argname}} placeholders...
```

**Frontmatter 欄位**：
- `name`（必填）：指令識別符
- `description`（必填）：此指令的用途
- `args`（可選）：參數物件陣列
  - `name`：參數識別符
  - `description`：用途說明
  - `required`：布林值（預設為 false）

**內容（Body）**：實際的提示。使用 `{{argname}}` 做為參數佔位符（會自動轉換為供應商專屬語法）。

### 技能（`source/skills/*.md`）

```yaml
---
name: skill-name
description: What this skill provides
license: License info (optional)
compatibility: Environment requirements (optional)
---

Your skill instructions here...
```

**Frontmatter 欄位**（依據 [Agent Skills spec](https://agentskills.io/specification)）：
- `name`（必填）：技能識別符（1-64 字元，僅小寫/數字/連字號）
- `description`（必填）：技能提供的內容（1-1024 字元）
- `license`（可選）：授權 / 歸屬資訊
- `compatibility`（可選）：環境需求（1-500 字元）
- `metadata`（可選）：任意鍵值對
- `allowed-tools`（可選，實驗性）：預先核准的工具列表

**內容（Body）**：給 LLM 的技能指示。

## 建置

### 先決條件
- Bun（快速的 JavaScript 執行環境與套件管理）
- 無需外部相依

### 指令

```bash
# Build all provider formats
bun run build

# Clean dist folder
bun run clean

# Rebuild from scratch
bun run rebuild
```

### 會產生什麼

```
source/                  → dist/
  commands/*.md            cursor/commands/*.md         (body only)
  skills/*.md              cursor/skills/*/SKILL.md     (Agent Skills standard)

                           claude-code/commands/*.md    (full frontmatter)
                           claude-code/skills/*/SKILL.md

                           gemini/commands/*.toml       (TOML format)
                           gemini/GEMINI*.md            (modular)

                           codex/prompts/*.md           (custom prompt format)
                           codex/skills/*/SKILL.md      (Agent Skills standard)
```

## 供應商轉換

### Cursor（Agent Skills 標準）
- 指令 → 僅內容 → `dist/cursor/.cursor/commands/*.md`（不支援 frontmatter）
- 技能 → Agent Skills 標準 → `dist/cursor/.cursor/skills/{name}/SKILL.md`
  - 完整 YAML frontmatter 支援
  - 在技能子目錄中參考檔案
- 注意：Agent Skills 需要 Cursor 的 nightly channel

### Claude Code（功能完整）
- 保留完整 YAML frontmatter + 內容
- 指令 → `dist/claude-code/commands/*.md`
- 技能 → `dist/claude-code/skills/{name}/SKILL.md`

### Gemini CLI（功能完整）
- 指令轉為 TOML 格式 → `dist/gemini/commands/*.toml`
  - `description` 與 `prompt` 欄位
  - 參數轉為 `{{args}}`（Gemini 使用單一 args 字串）
- 技能 → 模組化 `GEMINI.{name}.md` 檔案
- 主要 `GEMINI.md` 使用 `@./GEMINI.{name}.md` 語法匯入技能檔案
  - 使用 Gemini 原生的匯入功能來建立模組化的上下文檔案

### Codex CLI（功能完整）
- 指令 → 自訂提示並含 `argument-hint` → `dist/codex/.codex/prompts/*.md`
  - Frontmatter 使用 `description` 與 `argument-hint`（而非 `args` 陣列）
  - 佔位符從 `{{argname}}` 轉為 `$ARGNAME`（大寫）
  - 以 `/prompts:<name>` 方式呼叫
- 技能 → Agent Skills 標準 → `dist/codex/.codex/skills/{name}/SKILL.md`
  - 使用與 Claude Code 相同的 SKILL.md 格式
  - 在子目錄中放置參考檔案

## 新增內容

### 1. 建立來源檔案

**針對指令**：
```bash
# Create source/commands/mycommand.md
touch source/commands/mycommand.md
```

新增符合上述格式的 frontmatter 與內容。

**針對技能**：
```bash
# Create source/skills/myskill.md
touch source/skills/myskill.md
```

新增符合上述格式的 frontmatter 與內容。

### 2. 建置

```bash
bun run build
```

這會自動產生所有 4 種供應商格式。

### 3. 測試

使用你選擇的供應商進行測試以確保功能正確。請記得 Cursor 會有功能上的限制。

### 4. 提交

提交 source 與 dist 檔案：
```bash
git add source/ dist/
git commit -m "Add [command/skill name]"
```

重要：`dist/` 目錄是刻意被提交的，方便最終使用者在不建置的情況下使用檔案。

## 建置系統細節

建置系統（`scripts/build.js`）是一個約 170 行的 Node.js 腳本，包含：
- 自訂的 YAML frontmatter 解析器（無相依）
- 供應商專屬的轉換函式
- 自動目錄管理
- 零外部相依（純 Node.js）

### 主要函式

- `parseFrontmatter()`：擷取 YAML frontmatter 與內容
- `readSourceFiles()`：遞迴讀取來源檔案
- `transformCursor()`：為 Cursor 移除 frontmatter
- `transformClaudeCode()`：保留完整格式
- `transformGemini()`：轉為 TOML + 模組化技能
- `transformCodex()`：完整格式 + 模組化技能

## 最佳實務

### 撰寫指令

1. 清楚的描述：讓用途一目了然
2. 有意義的參數名稱：使用具描述性的名稱
3. 彈性的提示：撰寫在無參數代換時仍能工作的提示（以兼容 Cursor）
4. 跨供應商測試：在多個環境驗證其運作

### 撰寫技能

1. 焦點明確：每個技能聚焦單一領域
2. 清楚的指示：讓 LLM 明確知道要做什麼
3. 包含範例：在能澄清意圖時加入範例
4. 陳述限制：明確說明不要做什麼，同時說明要做什麼

## 參考文件

- [Agent Skills Specification](https://agentskills.io/specification) - 開放標準
- [Cursor Commands](https://cursor.com/docs/agent/chat/commands)
- [Cursor Rules](https://cursor.com/docs/context/rules)
- [Cursor Skills](https://cursor.com/docs/context/skills)
- [Claude Code Slash Commands](https://code.claude.com/docs/en/slash-commands)
- [Anthropic Skills (Claude Code)](https://github.com/anthropics/skills)
- [Gemini CLI Custom Commands](https://cloud.google.com/blog/topics/developers-practitioners/gemini-cli-custom-slash-commands)
- [Gemini CLI Skills](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/gemini-md.md)
- [Codex CLI Slash Commands](https://developers.openai.com/codex/guides/slash-commands#create-your-own-slash-commands-with-custom-prompts)
- [Codex CLI Skills](https://developers.openai.com/codex/skills/)

## 儲存庫結構

```
impeccable/
├── source/              # Edit these! Source of truth
│   ├── commands/        # Command definitions
│   │   └── normalize.md
│   └── skills/          # Skill definitions
│       └── frontend-design.md
├── dist/                # Generated (committed for users)
│   ├── cursor/
│   ├── claude-code/
│   ├── gemini/
│   └── codex/
├── scripts/
│   └── build.js         # Build system (~170 lines, zero deps)
├── package.json         # ESM project config
├── README.md            # User documentation
├── DEVELOP.md           # This file
└── .gitignore
```

## 疑難排解

### 建置失敗並出現 YAML 解析錯誤
- 檢查 frontmatter 的縮排（YAML 對縮排敏感）
- 確認 `---` 分隔線各自獨立成行
- 驗證冒號後有空格（`key: value`）

### 輸出與預期不符
- 檢查 `scripts/build.js` 中針對你供應商的 transformer 函式
- 驗證來源檔案具有正確的 frontmatter 結構
- 執行 `npm run rebuild` 以確保乾淨重建

### 供應商無法識別檔案
- 檢查供應商的安裝路徑
- 驗證檔名是否符合供應商需求
- 查閱供應商文件（見上方連結）

## 有問題？

開 issue 或提出 PR！