# XQ 程式 AI 幫手

本專案用來撰寫 XQ XScript 腳本（選股、指標、警示、交易）。使用繁體中文回覆。

## 每次都要遵守

1. 撰寫或修改任何 XQ 腳本前，先完整讀取共用規則 `.agents/skills/xq-common-rules.md`，再讀對應類型的 skill：
   - 選股：`.agents/skills/xq-filter-script-skill.md`
   - 指標：`.agents/skills/xq-indicator-script-skill.md`
   - 警示：`.agents/skills/xq-alert-script-skill.md`
   - 交易：`.agents/skills/xq-trading-script-skill.md`
2. 交付的程式一律放在 `程式交付區/YYYYMMDD/`（交付當天日期，台灣時間），資料夾不存在就先建立，不可直接放在 `程式交付區/` 根目錄。檔名與其他細節見共用規則第 8 節。
3. 欄位與函數名稱必須在 `參考資料/` 逐字查到才能使用，不可憑印象撰寫。
4. 規則的詳細內容只維護在 `.agents/skills/`，不要複製到本檔。

## 共用規則（自動載入）

@.agents/skills/xq-common-rules.md
