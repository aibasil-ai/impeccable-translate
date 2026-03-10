# Typography

## Classic Typography Principles

### Vertical Rhythm

你的 `line-height` 應該成為所有垂直間距的基準單位。如果本文字在 `16px` 字體上有 `line-height: 1.5`（＝24px），則間距值應該是 24px 的倍數。這會產生潛意識的和諧感──文字與空白共享數學基礎。

### Modular Scale & Hierarchy

常見錯誤：字級太多且彼此差異太小（14px、15px、16px、18px...）。這會造成階層不清。

使用較少但差異較大的字級。五階字級系統通常足夠：

| 角色 | 典型比例 | 使用情境 |
|------|---------------|----------|
| xs | 0.75rem | 說明文字、法務文字 |
| sm | 0.875rem | 次要介面、元資料 |
| base | 1rem | 正文 |
| lg | 1.25-1.5rem | 小標題、導語文字 |
| xl+ | 2-4rem | 大標題、英雄區文字 |

常見比例：1.25（major third）、1.333（perfect fourth）、1.5（perfect fifth）。選一個並堅持使用。

### Readability & Measure

使用 `ch` 單位來以字元為基準控制行寬（`max-width: 65ch`）。行高（line-height）會隨行長成反比縮放──窄欄位需要較緊的行距，寬欄位則需要更多行距。

不那麼顯而易見的建議：在深色背景上的淺色文字應增加行高。視覺上字重會顯得較輕，因此需要更多呼吸空間。比平常 line-height 再增加 0.05–0.1。

## Font Selection & Pairing

### Choosing Distinctive Fonts

避免使用看不見的預設字體：Inter、Roboto、Open Sans、Lato、Montserrat。這些字體無處不在，會讓你的設計顯得平凡。它們適合文件或工具類產品（不追求個性）——但若想要具特色的設計，請另覓他字。

較好的 Google Fonts 替代選擇：
- 取代 Inter → Instrument Sans、Plus Jakarta Sans、Outfit
- 取代 Roboto → Onest、Figtree、Urbanist
- 取代 Open Sans → Source Sans 3、Nunito Sans、DM Sans
- 想要編輯/高級感 → Fraunces、Newsreader、Lora

系統字體被低估了：`-apple-system, BlinkMacSystemFont, "Segoe UI", system-ui` 看起來原生、載入瞬間且高度可讀。對於性能優先於個性的應用，請考慮使用系統字體。

### Pairing Principles

不那麼顯而易見的真相：通常你不需要第二個字體。選擇一個良好的字體家族並使用多種字重，會比兩個互相競爭的字體產生更乾淨的階層。只有在你需要真實對比（例如：顯示型大標題 + 正文襯線）時才加入第二字體。

配對時，在多個軸上尋求對比：
- 襯線 + 無襯線（結構對比）
- 幾何 + 人文（個性對比）
- 窄體顯示字 + 寬幅正文字（比例對比）

切忌配對相似但不相同的字體（例如兩個幾何無襯線）。這會產生視覺張力而沒有明確階層。

### Web Font Loading

字體延遲載入會導致佈局位移：文字重新排版，使用者看到內容跳動。解法如下：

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

像 [Fontaine](https://github.com/unjs/fontaine) 這類工具可以自動計算這些覆寫參數。

## Modern Web Typography

### Fluid Type

使用 `clamp(min, preferred, max)` 來實作流體字級。中間值（例如 `5vw + 1rem`）控制縮放速率——vw 值越大，縮放越快。加入 rem 偏移以避免在小螢幕時縮到 0。

何時不該使用流體字級：按鈕文字、標籤、介面元素（應保持一致）、非常短的文字，或當你需要精確的斷點控制時。

### OpenType Features

大多數開發者不知道這些功能的存在。用它們來增加細緻度：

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

檢查你的字體支援哪些功能：參考 [Wakamai Fondue](https://wakamaifondue.com/)。

## Typography System Architecture

以語意來命名 token（例如 `--text-body`、`--text-heading`），而非以數值命名（例如 `--font-size-16`）。在你的 token 系統裡包含字體堆疊、字級尺度、字重、行高與字距（letter-spacing）。

## Accessibility Considerations

除了對比度比率（已有良好文件說明）之外，還要考慮：

- 永遠不要禁用縮放：`user-scalable=no` 會破壞可及性。如果你的佈局在 200% 縮放下崩壞，就修正佈局。
- 使用 rem/em 設定字級：這會尊重使用者的瀏覽器設定。正文不要使用 px。
- 正文最小 16px：比這更小會讓眼睛吃力，並在行動裝置上不符合 WCAG。
- 足夠的觸控目標：文字連結需有 padding 或行高，形成至少 44px 的點擊區域。

---

避免：每個專案用超過 2–3 個字族。省略備援字體定義。忽視字體載入效能（FOUT/FOIT）。把裝飾性字體當正文字體使用。