---
name: teach-impeccable
description: 一次性設定，用以收集專案的設計脈絡並將其儲存到你的 AI 設定檔。執行一次以建立持久的設計準則。
user-invokable: true
---

為此專案收集設計脈絡，然後將其持久化以供未來所有工作階段使用。

## Step 1: Explore the Codebase

在提問之前，先徹底掃描專案以發現你能找到的資訊：

- **README and docs**：專案目的、目標使用者、任何既定目標
- **Package.json / config files**：技術棧、相依套件、現有的設計函式庫
- **Existing components**：目前的設計模式、間距、正在使用的排版
- **Brand assets**：Logo、favicon、已定義的色彩數值
- **Design tokens / CSS variables**：現有的色彩調色盤、字型堆疊、間距尺度
- **Any style guides or brand documentation**：任何風格指南或品牌文件

記下你所學到的內容以及仍不清楚的部分。

## Step 2: Ask UX-Focused Questions

停止並呼叫 AskUserQuestionTool 以釐清。只聚焦於你無法從程式碼庫中推斷出的部分：

### Users & Purpose
- 誰會使用這個？他們使用時的情境為何？
- 他們想完成的工作是什麼？
- 介面應該喚起何種情緒？（自信、愉悅、平靜、緊迫感等）

### Brand & Personality
- 用三個字描述品牌個性？
- 有沒有能捕捉正確感覺的參考網站或應用程式？具體是哪些地方吸引你？
- 這個介面應該明確地不要像什麼？有沒有反面參考？

### Aesthetic Preferences
- 對視覺方向有強烈偏好嗎？（極簡、大膽、優雅、俏皮、技術感、有機等）
- 要使用淺色模式、深色模式，或兩者皆有？
- 有哪些顏色必須使用或避免？

### Accessibility & Inclusion
- 有特定的可及性需求嗎？（WCAG 等級、已知使用者需求）
- 是否需要考量減動作、色盲或其他無障礙調整？

若從程式碼庫探索中已能得出答案，則可略過該問題。

## Step 3: Write Design Context

將你的發現與使用者的回答綜合成一個 `## Design Context` 區段：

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

將此區段寫入專案根目錄的 CLAUDE.md。若該檔案已存在，請附加或更新 Design Context 區段。

確認已完成並總結將指導未來所有工作的關鍵設計原則。