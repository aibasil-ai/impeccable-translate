---
name: teach-impeccable
description: One-time setup that gathers design context for your project and saves it to your AI config file. Run once to establish persistent design guidelines.
user-invokable: true
---

收集此專案的設計背景，然後將其持久化以用於未來所有會話。

## 步驟 1：探索程式碼庫

在提問之前，先徹底掃描專案以發現你能掌握的資訊：

- **README 和文件**：專案目的、目標受眾、任何已陳述的目標
- **Package.json / 設定檔**：技術堆疊、相依性、現有設計函式庫
- **現有元件**：目前的設計模式、間距、使用中的排版
- **品牌資產**：Logo、favicon、已定義的色彩值
- **設計代幣 / CSS 變數**：現有色彩調色板、字體堆疊、間距刻度
- **任何風格指南或品牌文件**

記錄你已學到的東西以及仍不清楚的部分。

## 步驟 2：提出以 UX 為重點的問題

{{ask_instruction}} 僅詢問你無法從程式碼庫推斷出的內容：

### 使用者與目的
- 誰會使用這個？他們在使用時的情境是什麼？
- 他們想完成的工作是什麼？
- 介面應帶給使用者何種情緒？（信心、愉悅、平靜、緊迫感等）

### 品牌與個性
- 用三個字描述品牌個性？
- 有哪些參考網站或應用程式能捕捉到正確的感覺？具體是哪些元素？
- 明確不應該像什麼？有沒有反面參考？

### 美學偏好
- 對視覺方向有沒有強烈偏好？（極簡、大膽、優雅、俏皮、科技感、有機等）
- 要支援淺色模式、深色模式或兩者？
- 有哪些顏色必須使用或避免？

### 可及性與包容性
- 有沒有特定可及性要求？（WCAG 等級、已知使用者需求）
- 是否需考量減少動態、色盲或其他輔助措施？

如果從程式碼庫探索已清楚回答的問題，可跳過那些問題。

## 步驟 3：撰寫設計背景

將你的發現與使用者的回答彙整成一個 `## Design Context` 區段：

```markdown
## Design Context

### Users
[Who they are, their context, the job to be done]

### Brand Personality
[Voice, tone, 3-word personality, emotional goals]

### Aesthetic Direction
[Visual tone, references, anti-references, theme]

### Design Principles
[3-5 principles derived from the conversation that should guide all design decisions]
```

將此區段寫入專案根目錄的 {{config_file}}。如果該檔案已存在，請附加或更新 Design Context 區段。

確認完成並總結現在將指導所有未來工作的關鍵設計原則。