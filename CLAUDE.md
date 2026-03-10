# 針對 Claude 的專案指示

## CSS 建置流程

**重要**：在修改任何 `public/css/` 中的 CSS 檔案（特別是 `workflow.css` 或 `main.css`）後，您必須重新編譯 Tailwind CSS：

```bash
bunx @tailwindcss/cli -i public/css/main.css -o public/css/styles.css
```

CSS 架構：
- `public/css/main.css` - 主要進入點，匯入 Tailwind 及所有其他 CSS 檔案
- `public/css/workflow.css` - Commands 區塊、玻璃終端機、案例研究樣式
- `public/css/styles.css` - **編譯輸出**（請勿直接編輯）

## 開發伺服器

```bash
bun run dev        # Bun dev server at http://localhost:3000
bun run preview    # Build + Cloudflare Pages local preview
```

## 部署

託管於 Cloudflare Pages。靜態資源由 `build/` 提供，API 路由透過 `_redirects` 重寫（JSON）及 Pages Functions（下載）處理。

```bash
bun run deploy     # Build + deploy to Cloudflare Pages
```

## 建構系統

建構系統會將 `source/` 中的 skills 與 commands 編譯為 provider 特定格式，輸出至 `dist/`：

```bash
bun run build      # Build all providers
bun run rebuild    # Clean and rebuild
```

原始檔案使用會依供應商替換的佔位符：
- `{{model}}` - 模型名稱（Claude、Gemini、GPT 等）
- `{{config_file}}` - 設定檔名稱（CLAUDE.md、.cursorrules 等）
- `{{ask_instruction}}` - 如何向使用者提問

## 版本管理

更新版本時，請同時更新以下所有位置以保持一致：

- `package.json` → `version`
- `.claude-plugin/plugin.json` → `version`
- `.claude-plugin/marketplace.json` → `plugins[0].version`
- `public/index.html` → hero 的版本連結文字 + 新的變更日誌條目