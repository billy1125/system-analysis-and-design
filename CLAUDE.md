# CLAUDE.md

本檔只放 Claude Code 專屬的設定。專案架構、建置與測試指令、撰寫規範與目錄慣例等共用規則寫在 `AGENTS.md`，由下一行載入，不要在本檔重複。

@AGENTS.md

## Claude Code 技能（`.claude/skills/`）

- **一個技能一個資料夾**：技能的所有相依檔案（`references/`、`evals/` 等）一律收在自己的資料夾內，`SKILL.md` 的相對連結也必須指向資料夾內部，確保技能可獨立搬移。
- **授權例外**：移植自外部的技能依其原始授權使用，不適用專案 `README.md` 宣告的 CC BY-NC-SA，也不套用 `AGENTS.md` 的檔名與連結慣例。移植時保留原始 `LICENSE` 於技能資料夾內，`SKILL.md` frontmatter 保留原作者標示。
- **已安裝**：`speak-human-tw`（Raymond Hou，MIT），繁體中文去 AI 味審查與改寫，使用者說「去 AI 味」「說人話」或要求潤稿時觸發。**它強制走兩輪流程**：第一輪只列編號建議清單並停下來等回覆，收到勾選後才動筆或寫檔，不要在確認前直接輸出改寫版或覆蓋檔案。
