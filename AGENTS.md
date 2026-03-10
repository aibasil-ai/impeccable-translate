# Impeccable

你還不知道自己需要的詞彙。1 個 skill、17 個 command，以及為無可挑剔風格精選的反模式。支援 Cursor、Claude Code、Gemini CLI 與 Codex CLI。

## Repository Purpose

維護一個「單一事實來源」（single source of truth）用於以設計為中心的技能與指令，然後自動轉換成各供應者特定的格式。每個供應者具有不同的能力（frontmatter、參數、模組化檔案），因此我們使用一個建置系統來產生適當的輸出。

## Architecture: Option A (Feature-Rich Source)

我們使用一個具有豐富功能的來源格式，並為每個供應者進行轉換：

- **Source files** (`source/`)：包含完整 metadata 的 YAML frontmatter、參數、描述
- **Build system** (`scripts/`)：將 source → 供應者特定格式進行轉換
- **Distribution** (`dist/`)：提交給使用者的輸出檔案（4 個供應者）

### Why Option A?

Cursor 不支援 frontmatter 或參數（最低通用能力）。與其限制所有供應者，我們採用：
1. 在來源檔以完整 metadata 撰寫
2. 為支援的供應者（Claude Code、Gemini、Codex）產生完整功能版本
3. 為 Cursor 產生降級版本（移除 frontmatter，改用附加方式）

## Repository Structure

```
impeccable/
├── source/                      # EDIT THESE! Single source of truth
│   ├── commands/                # Command definitions with frontmatter
│   │   └── normalize.md
│   └── skills/                  # Skill definitions with frontmatter
│       └── frontend-design.md
├── dist/                        # Generated outputs (committed for users)
│   ├── cursor/                  # Commands + Agent Skills
│   │   └── .cursor/
│   │       ├── commands/*.md
│   │       └── skills/*/SKILL.md
│   ├── claude-code/             # Full featured
│   │   └── .claude/
│   │       ├── commands/*.md
│   │       └── skills/*/SKILL.md
│   ├── gemini/                  # TOML commands + modular skills
│   │   ├── .gemini/
│   │   │   └── commands/*.toml
│   │   ├── GEMINI.md
│   │   └── GEMINI.*.md
│   └── codex/                   # Custom prompts + Agent Skills
│       └── .codex/
│           ├── prompts/*.md
│           └── skills/*/SKILL.md
├── api/                         # Vercel Functions (production)
│   ├── skills.js                # GET /api/skills
│   ├── commands.js              # GET /api/commands
│   └── download/
│       ├── [type]/[provider]/[id].js   # Individual downloads
│       └── bundle/[provider].js        # Bundle downloads
├── public/                      # Website for impeccable.style
│   ├── index.html               # Main page
│   ├── css/                     # Modular CSS (9 files)
│   │   ├── main.css             # Entry point with imports
│   │   ├── tokens.css           # Design system
│   │   └── ...                  # Component styles
│   └── app.js                   # Vanilla JS
├── server/                      # Bun server (local dev only)
│   ├── index.js                 # Serves website + API routes
│   └── lib/
│       └── api-handlers.js      # Shared API logic (used by both server & functions)
├── scripts/                     # Build system (Bun)
│   ├── build.js                 # Main orchestrator
│   ├── lib/
│   │   ├── utils.js             # Shared utilities
│   │   ├── zip.js               # ZIP generation
│   │   └── transformers/        # Provider-specific transformers
│   │       ├── cursor.js
│   │       ├── claude-code.js
│   │       ├── gemini.js
│   │       └── codex.js
├── README.md                    # End user documentation
├── DEVELOP.md                   # Contributor documentation
└── package.json                 # Bun scripts
```

## Website (impeccable.style)

**Tech Stack:**
- 原生（Vanilla）JavaScript（無框架）
- 使用 Bun 的打包器的現代 CSS（支援巢狀規則、OKLCH 色彩、@import）
- **本地開發**：使用 Bun server（`server/index.js`）與原生路由
- **生產環境**：使用 Bun runtime 的 Vercel Functions（`/api` 目錄）
- 部署於 Vercel，採用 Bun runtime

**Dual Setup:**
- `/api` 目錄包含生產環境用的單一 Vercel Functions 函式
- `/server` 目錄包含用於本地開發的單體 Bun server
- `/server/lib/api-handlers.js` 包含雙方共用的邏輯
- 零重複：API 函式與開發伺服器匯入相同的處理器

**Design:**
- 編輯風格的精準美學
- Cormorant Garamond（展示字體） + Instrument Sans（內文字體）
- 使用 OKLCH 色彩空間以達到鮮豔且感知上均勻的顏色
- 編輯側邊欄佈局（標題在左、內容在右）
- 模組化 CSS 架構（9 個檔案）

**API Endpoints** (Vercel Functions):
- `/` - 首頁（靜態 HTML）
- `/api/skills` - 回傳所有 skills 的 JSON 列表
- `/api/commands` - 回傳所有 commands 的 JSON 列表
- `/api/download/[type]/[provider]/[id]` - 單一檔案下載
- `/api/download/bundle/[provider]` - ZIP 打包下載

## Source File Format

### Commands (`source/commands/*.md`)

```yaml
---
name: command-name
description: Clear description of what this command does
args:
  - name: argname
    description: Argument description
    required: false
---

Command prompt here. Use {{argname}} placeholders for arguments.
```

### Skills (`source/skills/*.md`)

```yaml
---
name: skill-name
description: Clear description of what this skill provides
license: License info (optional)
---

Skill instructions for the LLM here.
```

## Build System

使用 Bun 來進行快速建置。採用模組化架構：

- **`utils.js`**：共用函式（parseFrontmatter、readSourceFiles、writeFile 等）
- **Transformer pattern**：每個供應者都有一個專注的檔案
- **Registry**：`transformers/index.js` 匯出所有 transformer
- **Main script**：`build.js` 負責協調整個流程（約 50 行）

執行：`bun run build`

## Provider Transformations

### 1. Cursor (Agent Skills Standard)
- **Commands**：只保留主體 → `dist/cursor/.cursor/commands/*.md`（不支援 frontmatter）
- **Skills**：Agent Skills 規範 → `dist/cursor/.cursor/skills/{name}/SKILL.md`
  - 包含完整的 YAML frontmatter（name/description）
  - 技能子目錄中可參考檔案
- **安裝**：將 ZIP 解壓到你的專案根目錄，會建立 `.cursor/` 資料夾
- **注意**：Agent Skills 需使用 Cursor nightly channel

### 2. Claude Code (Full Featured)
- **Commands**：保留完整 YAML frontmatter → `dist/claude-code/.claude/commands/*.md`
- **Skills**：保留完整 YAML frontmatter → `dist/claude-code/.claude/skills/{name}/SKILL.md`
- **保留**：所有 metadata、所有參數
- **格式**：符合 [Anthropic Skills spec](https://github.com/anthropics/skills)
- **安裝**：將 ZIP 解壓到你的專案根目錄，會建立 `.claude/` 資料夾

### 3. Gemini CLI (Full Featured)
- **Commands**：TOML 格式 → `dist/gemini/.gemini/commands/*.toml`
  - 使用 `description` 與 `prompt` 欄位
  - 轉換 `{{argname}}` → `{{args}}`（Gemini 使用單一 args 字串）
- **Skills**：以模組化方式使用 import → `dist/gemini/GEMINI.{name}.md`（根層）
  - 主 `GEMINI.md` 使用 `@./GEMINI.{name}.md` 的 import 語法
  - Gemini 會自動載入被 import 的檔案
- **安裝**：將 ZIP 解壓到你的專案根目錄，會建立 `.gemini/` 資料夾與 skill 檔案

### 4. Codex CLI (Full Featured)
- **Commands**：自訂 prompt 格式 → `dist/codex/.codex/prompts/*.md`
  - frontmatter 使用 `description` 與 `argument-hint`
  - 轉換 `{{argname}}` → `$ARGNAME`（變數改為大寫）
  - 以 `/prompts:<name>` 方式呼叫
- **Skills**：Agent Skills 規範 → `dist/codex/.codex/skills/{name}/SKILL.md`
  - 與 Claude Code 相同的 SKILL.md YAML frontmatter 格式
  - 技能子目錄中可參考檔案
- **安裝**：將 ZIP 解壓到你的專案根目錄，會建立 `.codex/` 資料夾

## Key Design Decisions

### Why commit dist/?
讓終端使用者可以直接複製檔案，而不需要建置工具。

### Why separate transformers?
- 每個供應者的 transformer 約 30–85 行，易於理解
- 可以單獨修改其中一個而不影響其他
- 容易新增供應者

### Why Bun?
- 比 Node.js 快很多（2–4x）
- 一套工具（runtime + 套件管理）就搞定
- 幾乎免設定，原生支援 TypeScript
- 與 Node.js 相容（可搭配現有程式碼）

### Why modular skills for Gemini/Codex?
- 更好的上下文管理（只載入需要的內容）
- 檔案組織更清晰
- Gemini：使用原生的 `@file.md` import 功能
- Codex：使用帶有 AGENTS.md 指南的路由模式

### Why vanilla JS for website?
- 沒有建置複雜性
- Bun 原生處理一切
- 現代語法（ES6+、CSS 巢狀、OKLCH 色彩）
- 快速、精簡、可維護

## Adding New Content

1. 在 `source/commands/` 或 `source/skills/` 中建立來源檔
2. 在 frontmatter 填入 name、description、args（commands）或 license（skills）
3. 撰寫主體（指示 / prompt）
4. 建置：`bun run build`
5. 在你的供應者上測試
6. 同時提交 source 與 dist 檔案

## Important Notes

- **來源為真理**：永遠編輯 `source/`，不要直接編輯 `dist/`
- **跨供應者測試**：變更會影響 4 種不同輸出
- **參數處理**：撰寫能同時支援佔位符與附加方式的 prompt
- **Cursor 限制**：不支援 frontmatter / args，請設計以能優雅降級

## Documentation

- **README.md**：終端使用者指南（安裝、使用、快速開發設定）
- **DEVELOP.md**：貢獻者指南（架構、建置系統、新增內容）
- **This file (AGENTS.md)**：提供給 AI 助手與新開發者的上下文

## Provider Documentation Links

- [Agent Skills Specification](https://agentskills.io/specification) - 開放標準
- [Cursor Commands](https://cursor.com/docs/agent/chat/commands) - Cursor 指令
- [Cursor Rules](https://cursor.com/docs/context/rules) - Cursor 規則
- [Cursor Skills](https://cursor.com/docs/context/skills) - Cursor Skills
- [Claude Code Slash Commands](https://code.claude.com/docs/en/slash-commands) - Claude Code 斜線指令
- [Anthropic Skills](https://github.com/anthropics/skills) - Anthropic Skills
- [Gemini CLI Custom Commands](https://cloud.google.com/blog/topics/developers-practitioners/gemini-cli-custom-slash-commands) - Gemini CLI 自訂指令
- [Gemini CLI GEMINI.md](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/gemini-md.md) - GEMINI.md 規範
- [Codex CLI Slash Commands](https://developers.openai.com/codex/guides/slash-commands) - Codex CLI 斜線指令
- [Codex CLI Skills](https://developers.openai.com/codex/skills/) - Codex CLI Skills