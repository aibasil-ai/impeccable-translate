# 排版（Typography）

## 經典排版原則

### 垂直節奏（Vertical Rhythm）

你的 line-height 應該是所有垂直間距的基準單位。如果正文文字在 `16px` 上設定 `line-height: 1.5`（= 24px），那麼間距值應為 24px 的倍數。這會產生潛在的和諧感——文字與空白共享數學基礎。

### 模組化刻度與層級（Modular Scale & Hierarchy）

常見錯誤：太多互相相近的字級（14px、15px、16px、18px……），會造成層級模糊。

**使用較少的字級並加強對比。** 一個 5 種尺寸的系統能覆蓋大多數需求：

| 角色 | 常見比例 | 使用情境 |
|------|---------------|----------|
| xs | 0.75rem | 說明、法律文字 |
| sm | 0.875rem | 次要 UI、元資料 |
| base | 1rem | 正文 |
| lg | 1.25-1.5rem | 小標題、導語文字 |
| xl+ | 2-4rem | 大標題、Hero 文字 |

常用比例：1.25（major third）、1.333（perfect fourth）、1.5（perfect fifth）。選一個並持續使用。

### 可讀性與行寬（Readability & Measure）

使用 `ch` 單位來基於字元控制行寬（`max-width: 65ch`）。行高會隨行長反向縮放——窄欄需要較緊的 leading，寬欄需要較大的 leading。

**不直觀的提示**：在深色背景上的淺色文字應增加 line-height。感知上的字重會變輕，因此文字需要更多呼吸空間。相較於正常 line-height 增加 0.05–0.1。

## 字型選擇與配對

### 選擇具特色的字型

**避免無感的預設字型**：Inter、Roboto、Open Sans、Lato、Montserrat 到處都是，會讓你的設計感覺平凡。這些字型適合文件或工具（當個性不是重點時）——但若想要獨特的設計，請另覓他字型。

**較佳的 Google Fonts 替代：**
- 取代 Inter → Instrument Sans、Plus Jakarta Sans、Outfit
- 取代 Roboto → Onest、Figtree、Urbanist
- 取代 Open Sans → Source Sans 3、Nunito Sans、DM Sans
- 若要編輯或高級感 → Fraunces、Newsreader、Lora

**系統字型往往被低估**：`-apple-system, BlinkMacSystemFont, "Segoe UI", system-ui` 看起來原生、載入瞬間完成且高度可讀。對於以效能優先的應用可考慮使用。

### 配字原則（Pairing Principles）

**非直觀的真相**：通常你不需要第二種字型。單一個精選字型家族（多重字重）比兩個互相競爭的字型更能建立乾淨的層級。只有在需要真正對比時才引入第二字型（例如：顯示型標題 + 正文襯線）。

配對時在多個軸上製造對比：
- Serif + Sans（結構對比）
- Geometric + Humanist（個性對比）
- Condensed display + Wide body（比例對比）

**切勿配對看似相似但不相同的字型**（例如兩個幾何無襯線）。它們會製造視覺張力，卻沒有清晰的層級。

### 網頁字型載入（Web Font Loading）

版面位移問題：字型載入較晚、文字重新排版，使用者會看到內容跳動。解法如下：

```css
/* 1. Use font-display: swap for visibility */
@font-face {
  font-family: 'CustomFont';
  src: url('font.woff2') format('woff2');
  font-display: swap;
}

/* 2. Match fallback metrics to minimize shift */
@font-face {
  font-family: 'CustomFont-Fallback';
  src: local('Arial');
  size-adjust: 105%;        /* Scale to match x-height */
  ascent-override: 90%;     /* Match ascender height */
  descent-override: 20%;    /* Match descender depth */
  line-gap-override: 10%;   /* Match line spacing */
}

body {
  font-family: 'CustomFont', 'CustomFont-Fallback', sans-serif;
}
```

像 [Fontaine](https://github.com/unjs/fontaine) 這類工具會自動計算這些覆蓋值。

## 現代網頁排版

### 流體字型（Fluid Type）

使用 `clamp(min, preferred, max)` 來實作流體字型。中間值（例如 `5vw + 1rem`）控制縮放速率——vw 值越大，縮放越快。加上一個 rem 偏移以避免在小螢幕上收縮為 0。

何時不要使用流體字型：按鈕文字、標籤、UI 元素（應保持一致）、非常短的文字，或當你需要精準的斷點控制時。

### OpenType 功能

多數開發者不知道這些存在。用它們來提升細節：

```css
/* Tabular numbers for data alignment */
.data-table { font-variant-numeric: tabular-nums; }

/* Proper fractions */
.recipe-amount { font-variant-numeric: diagonal-fractions; }

/* Small caps for abbreviations */
abbr { font-variant-caps: all-small-caps; }

/* Disable ligatures in code */
code { font-variant-ligatures: none; }

/* Enable kerning (usually on by default, but be explicit) */
body { font-kerning: normal; }
```

在 [Wakamai Fondue](https://wakamaifondue.com/) 查看你的字型支援哪些功能。

## 排版系統架構（Typography System Architecture）

以語意命名 token（例如 `--text-body`、`--text-heading`），而非以數值命名（例如 `--font-size-16`）。在你的 token 系統中包含字型堆疊、尺寸刻度、字重、行高與字距。

## 可及性考量

超越對比度比率（這已有廣泛文件），還應考慮：

- **永遠不要禁用縮放**：`user-scalable=no` 會破壞可及性。如果你的版面在 200% 縮放下會崩壞，就修正版面。
- **使用 rem/em 來設定字型大小**：這會尊重使用者的瀏覽設定。正文絕不要用 `px`。
- **正文最小 16px**：小於此會造成眼睛疲勞，且在行動裝置上可能不符合 WCAG。
- **足夠的觸控目標**：文字連結需有內距或行高以形成 44px 以上的可點擊目標。

---

**避免**：每個專案超過 2–3 個字型家族。跳過備援字型定義。忽視字型載入效能（FOUT/FOIT）。用裝飾性字型當正文字型。