# AGENTS.md

本檔是給所有 AI 程式助理共用的專案規則，包括專案架構、建置與測試指令、撰寫規範與目錄慣例。只適用於 Claude Code 的設定寫在 `CLAUDE.md`。

## 專案概述

元智大學「系統分析與設計」（課號 IE226）的課程教材儲存庫，修課對象為工業工程與管理系學生，所有內容以 **繁體中文（台灣用語）** 撰寫。

教材與課程文件都是 Markdown，沒有 build 步驟，驗證方式是人工檢視：正文在 GitHub 或 Markdown 預覽工具中看排版，投影片（`.slides.md`）用 VS Code 的 Marp for VS Code 擴充套件預覽。範例系統與小遊戲是可執行的程式，指令見〈建置與執行〉與〈驗證〉。

**檔案常在對話之外被直接修改**，動手前先確認 `git status`，不要假設脈絡裡的檔案內容是最新的。

## 資料夾架構

| 資料夾 | 說明 |
|---|---|
| `00-Course-Introduction/` | 課程規範與參考文件，採描述性英文檔名 |
| `01-Course-Materials/` | 教材正文，檔名格式 `編號-主題.md`，兩位數編號即授課順序。`old-versions/` 是 2026-11-17 改寫前的舊版教材，只供對照，不要修改，也不要從正文連過去 |
| `02-Midterm-Project-Example-Reports/` | 期中的範例報告與說明（`Analysis-Phase-*.md`），只放這兩份 |
| `03-Midterm-Project-Example-Systems/` | 期中的校園情境系統六套，加一份 `README.md` 當索引。**`SAD-Equipment`（器材借用）、`SAD-Events`（活動報名）、`SAD-Meal-Order`（校園訂餐）、`SAD-Dormitory-Repair`（宿舍報修）與 `SAD-Library`（圖書借閱）是各組抽籤分配的分析題目；`SAD-Forum`（討論區）是範例報告的示範對象，不列入抽籤**——這條界線與期末「示範題目不在五題之中」是同一個道理。都是 Flask + SQLite 的完整可執行系統，功能程式在 `blueprints/`，畫面在 `templates/` 與 `static/`，測試在 `tests/`，各自附 `README.md`、`CLAUDE.md` 與 `document/` 系統文件。`database.db` 是課程用的種子資料，一併進版控。**這個資料夾採 MIT 授權**（`LICENSE` 置於資料夾內），不適用專案 `README.md` 宣告的 CC BY-NC-SA |
| `04-Final-Project-Example-Reports/` | 期末的範例報告：`Final-Phase-Sample-Report.md`，加上 `Visitor-System-Full-Analysis.md`（同一套示範系統依期中九項寫的完整分析，供對照第一部分省略了什麼）與 `Final-Phase-Report-Template.md`（五題通用的章節骨架，每節只有一段引言與欄位佔位，不放任何題目的內容；各題的待決問題表放在各自提案書的〈五、你要交出什麼〉） |
| `05-Final-Project-Topics/` | 期末題目：既有的工廠管理系統五套（`SAD-Quality` 品質異常回報、`SAD-Inventory` 倉庫盤點、`SAD-Maintenance` 設備保養、`SAD-Training` 員工教育訓練、`SAD-Work-Order` 工單分派），每題一個可執行系統（收在 `Example-Systems/SAD-<名稱>/`，HTML + CSS + JS 畫面放在 `public/`、Node.js 小程式讀寫 SQLite，本機端執行，每套最多 5 張表、2–3 個角色）與一份修改需求提案書（收在 `Change-Proposals/`，寫老師的修改方向，該題的名詞解釋放在最後一節），加一份 `README.md` 當索引；`Example-Systems-Games/` 是對應各系統的六款網頁小遊戲（純靜態頁面），屬參考教材，內容和系統或提案書對不上時以系統與提案書為準；`System-Specs/` 是開發用的系統規格書，不進版控。`SAD-Visitor`（工廠訪客進出登記，現行版）是期末示範系統，不列入抽籤；`SAD-Visitor-Revised` 是它依修改方向改完的版本，示範系統修改實作加分。`database.db` 是種子資料，一併進版控，學生玩壞就重新下載。**是題目說明不是參考答案**：不給既有系統的分析結果，也不給修改後的資料表、畫面與測試案例 |
| `reference/` | 長期保留的範本與撰寫規範，是全專案的格式基準，會隨慣例調整而更新 |
| `.claude/skills/` | Claude Code 技能，一個技能一個資料夾，規則見 `CLAUDE.md` |

圖片跟著引用它的文章走，放在該文章所屬資料夾的 `images/` 底下（路徑與檔名規則見 `reference/chapter-writing-guide.md`〈五〉）。根目錄只放 `README.md`、`AGENTS.md` 與 `CLAUDE.md`，其餘文件一律收進所屬的章節資料夾。

## 建置與執行

指令都在個別系統或遊戲的資料夾內執行，細節看該資料夾的 `README.md`。

| 對象 | 指令 |
|---|---|
| 期中系統（Flask + SQLite） | `docker compose up -d --build` 建置並啟動。本機 Python 開發時，在虛擬環境執行 `pip install -r requirements.txt`，再用 `python app.py` 啟動 |
| 期末系統（Node.js + SQLite） | 需要 Node.js 22.13 以上，執行 `node server.js` |
| 小遊戲 | 用 Chrome 或 Edge 開啟該遊戲的 `index.html` |

期中與期末系統的預設網址都是 `http://localhost:8080`。

## 程式碼風格

沿用附近程式碼的慣例，Python 通常縮排 4 格，JavaScript 通常 2 格。測試時不要動到進版控的種子資料庫 `database.db`。

## 驗證

| 改了什麼 | 怎麼驗證 |
|---|---|
| 期中系統 | 在該系統資料夾執行 `pytest`。測試檔名用 `test_*.py`、測試函式用 `test_*`，沿用既有的 pytest-flask fixture |
| 期末系統 | 實際操作一遍改到的流程 |
| 小遊戲 | 在該遊戲資料夾執行 `node tools/rules.test.js` 檢查規則；`node tools/ui.test.js` 與 `node tools/ui-cr.test.js` 用無頭 Chrome 跑完整流程，找不到 Chrome 時用環境變數 `CHROME` 指定執行檔路徑 |
| Markdown 文件 | 預覽連結與圖表，投影片用 Marp 預覽；改到日期或評分規則時，對照〈文件清單〉的相關文件 |

## 文件清單

`00-Course-Introduction/` 的課程文件是同一套規則的不同切面。每份文件在自己的範圍內是事實來源，**其他文件一律引用而不重述**。`README.md` 把它們分成三類：`Course-Introduction.md`（含投影片）、`Course-Schedule.md` 與 `Group-Rules.md` 是「基本規範」，`Report-Contents.md`（含投影片）、`Report-Rules.md`、`Rubrics.md`、`Grading-Rules.md`、`Bonus-Rules.md` 是「期中期末報告說明」，其餘是「參考文件」。

| 檔案 | 角色 | 密切關係 |
|---|---|---|
| `Course-Introduction.md` | **課程設定的事實來源**：基本資訊、配分、產出清單 | 產出清單由 `Report-Contents.md` 展開、由 `Rubrics.md` 評分；配分要同步到 `Course-Introduction.slides.md` |
| `Course-Schedule.md` | **18 週進度與日期的事實來源** | 日期要同步到 `Course-Introduction.slides.md`；期限日期須與 `Report-Rules.md` 一致 |
| `Report-Rules.md` | **繳交規則的事實來源** | 遇到分數一律指向 `Grading-Rules.md`；期限日期須與 `Course-Schedule.md` 一致 |
| `Grading-Rules.md` | **所有分數與扣分規定的事實來源** | **不要把分數散回其他文件** |
| `Group-Rules.md` | 組隊、分工紀錄與組員變動 | 扣分指向 `Grading-Rules.md`、繳交方式指向 `Report-Rules.md` |
| `Rubrics.md` | 四個評分項目的評量規準，只處理「內容分數」；每套 Rubric 的各面向配分加總必須為 100 | 評量面向必須對得上 `Course-Introduction.md` 的產出清單與 `Report-Contents.md` 的內容清單，不評課程沒教也沒要求的東西 |
| `Report-Contents.md` | 各項報告要交出什麼內容。**列出的項目都是必做**，章節名稱可自訂；本身不含任何扣分規定 | 產出清單本身以 `Course-Introduction.md` 為準，這份是把它展開；評分標準指向 `Rubrics.md`。**不要把內容清單複製回 `Rubrics.md` 或 `Report-Rules.md`** |
| `Bonus-Rules.md` | **唯一的加分機制**，上限 3 分加在學期成績上 | 加分額度與 `Grading-Rules.md` 公式中的 $B_i$ 一致；只有系統修改實作一項，認定以期末小組報告為基準 |
| `Question-Bank.md` | 口頭報告與個人訪談的提問方向，**是方向不是考古題** | 訪談的出題來源以 `Report-Contents.md`〈四〉為準 |
| `Course-Rules-Quiz.md` | 自我檢核用的是非題，不計分不繳交 | 前面各份規範的衍生物，只複述不新增規則；解答須標明出處文件與章節 |
| `Course-Introduction.slides.md` | 第一週上課用的 Marp 投影片，只放會扣分或錯過補不回來的規則 | 完整條文一律以規範文件為準 |

**改動任一條規則、扣分數字或日期後，逐一比對其餘文件的交叉引用是否同步。** 專案沒有任何自動化流程能攔截這類不一致，只能靠人工檢查。

### 其他會牽動多個檔案的動作

| 你做了什麼 | 還要一併更新 |
|---|---|
| 新增或更名課程規範文件 | `README.md`〈📚 這裡有哪些文件〉底下的〈基本規範〉〈期中期末報告說明〉〈參考文件〉三張表格之一，以及本檔〈文件連結慣例〉的連結標題對照表 |
| 新增或更名範例報告 | 期中改 `03-Midterm-Project-Example-Systems/README.md`〈一〉的文件表，期末改 `00-Course-Introduction/Report-Contents.md`〈二〉的〈範例報告參考〉。`README.md` 只放〈期中與期末報告〉一張導引表，指向這兩份索引 |
| 新增、更名或移除期中範例系統 | `03-Midterm-Project-Example-Systems/README.md`〈三〉的系統一覽，以及本檔〈資料夾架構〉表中 `03-Midterm-Project-Example-Systems/` 那一列的系統清單 |
| 新增、更名或抽換期末題目 | `05-Final-Project-Topics/README.md`〈二〉的五題一覽與本檔〈資料夾架構〉表中 `05-Final-Project-Topics/` 那一列的系統清單；題目的系統資料夾與 `Change-Proposals/` 的修改需求提案書要一併新增或抽換 |
| 收錄外部來源圖片 | `README.md`〈📄 授權與使用聲明〉的授權例外表，註明來源、作者與授權條款（依 `reference/chapter-writing-guide.md`〈六〉） |
| 移植外部技能到 `.claude/skills/` | 同上授權例外表，並將原始 `LICENSE` 保留在技能資料夾內 |
| 改動範例報告說明或範例報告（`02-Midterm-Project-Example-Reports/` 與 `04-Final-Project-Example-Reports/`） | 回頭核對 `01-Course-Materials/` 對應階段的必讀標記（分析階段對 `🔴 期中必讀`，期末的系統分析與修改建議階段對 `🔵 期末必讀`）是否仍然成立——標記的判準就是這些文件，它們改了標記不會自己跟著改 |

## 撰寫規範

格式規範全部收在 `reference/`。**動筆前先讀完對應的規範文件，再複製骨架檔開始寫**：正文看 `chapter-writing-guide.md` 與 `chapter-template.md`，投影片看 `slides-design-template.md` 與 `slides-template.slides.md`。`personal-voice.md` 是語氣與筆法的蒸餾，不必每次動筆前讀，收尾潤稿或收到指示時再用。`ai-disclosure-template.md` 是 AI 協作揭露的骨架與底線，任何面向讀者的公開文件要加揭露段落時照它寫；本專案的實例在 `README.md`〈🤖 這份教材是怎麼做出來的〉。

兩邊若有衝突，**格式規則以 `reference/` 為準，課程設定以本檔為準**。

規範文件中以 `{}` 標示、指定由本檔決定的項目，本課程的設定如下：

| 設定項 | 本課程的值 |
|---|---|
| 章節標題副標 | 不加副標，直接寫 `# {章節標題}` |
| 讀者程度 | 工業工程與管理系大學部學生，大一修過基本程式設計，具語法層次的撰寫能力，**但未修過資料結構、資料庫系統與軟體工程，尚未建立完整的系統開發概念**（需求怎麼形成、規格怎麼寫、模組怎麼切、系統怎麼交付與驗收）；資訊技術名詞一律視為需要解釋 |
| 範例取材領域 | 製造業與工業工程場域（生產排程、品管、物料與訂單流程、工廠資訊系統等），情境優先取材自學生實習或未來職場會遇到的系統 |
| 學習重點總結的固定引言 | 「讀完本章後，你應該能夠理解以下核心概念，並將其應用於工業場域的思考與決策：」 |
| 參考文獻取材 | 系統分析與設計領域的經典教科書（如 Dennis、Kendall、Pressman、Sommerville、Yourdon）與原典或里程碑論文（如 Royce 1970、Chen 1976、UML 與敏捷方法的原始文獻），各章約 20 筆以上 |
| 必讀標記 | 兩組：`🔴 期中必讀` 與 `🔵 期末必讀`，接在小節標題之後（格式見 `reference/chapter-writing-guide.md`〈七、7.1〉），同一行並列時期中在前、期末在後。**判準是該小節的產出或方法，在該階段的範例文件中被明確要求或實際示範**——期中看 `02-Midterm-Project-Example-Reports/` 的 `Analysis-Phase-Deliverables.md` 與 `Analysis-Phase-Sample-Report.md`，期末看 `04-Final-Project-Example-Reports/` 的 `Final-Phase-Sample-Report.md`；概念相關但這些文件沒有真的用到的一律不標，列為可選項目的（狀態機圖、CRUD 矩陣等）也不標 |
| 必讀標記的章首說明 | 放在章首導言最後一則 blockquote 之後，依該章帶哪幾組標記三擇一。**三種措辭全專案一致，已寫進 `reference/chapter-template.md` 的骨架，直接貼上，不要自己重寫。** |
| 終點章與銜接順序 | 授課順序即檔名編號順序。**`13-Design-Specification.md` 是全書終點章**，不加 `> **銜接提示**`；其餘各章末尾都要有銜接提示指向下一號章節 |

`Analysis-Phase-Deliverables.md`（在 `02-Midterm-Project-Example-Reports/`）是範例報告說明，不是教材正文：說明講「要交什麼」，教材講「怎麼做」。同一主題在兩邊都出現時，概念說明留在教材，繳交欄位與最低標準留在說明，彼此以連結互指。它配一份 `Analysis-Phase-Sample-Report.md`，是照說明寫完的成品，只放內容不放解說。期末沒有範例報告說明，只有 `Final-Phase-Sample-Report.md` 一份成品，要交什麼以 `Report-Contents.md`〈二〉為準。

**範例報告兩個階段用不同的示範系統，改動時不要把它們統一：** 期中的範例報告與說明（`Analysis-Phase-*.md`）用課堂範例系統 `sad-forum`（原始碼在 `03-Midterm-Project-Example-Systems/SAD-Forum/`），因為分析要對照既有系統的原始碼才驗證得出有沒有看懂；期末的範例報告（`Final-Phase-Sample-Report.md`）用**工廠訪客進出登記系統**，因為期末題目全在工廠，校園系統示範不出法規對資料的限制與現場環境條件。**期末階段的文件不得再出現論壇系統的內容。**

**教材正文只用工廠訪客進出登記系統一套範例**，不用論壇系統，也不另編假設的系統，依章節分成修改前與修改後兩個版本：

| 章節 | 範例文件 | 系統 |
|---|---|---|
| 第 1–7 章 | `04-Final-Project-Example-Reports/Visitor-System-Full-Analysis.md` | 修改前的 `05-Final-Project-Topics/Example-Systems/SAD-Visitor/` |
| 第 8–13 章 | `04-Final-Project-Example-Reports/Final-Phase-Sample-Report.md` | 修改後的 `05-Final-Project-Topics/Example-Systems/SAD-Visitor-Revised/` |

第 1–7 章不放修改後的內容（變更需求、預約、修改後的資料表與畫面），期末專屬的方法集中在 `09-Change-Specification.md`。需要系統沒有的情境時，以同一套系統的條件式延伸簡短帶過（例如「如果要把與人資系統同步納入系統」），依據是範例文件裡列為界外或改善建議的項目。必讀標記的判準不受影響，仍依上方〈必讀標記〉一列所列的範例文件。

**期末的示範系統刻意不在 `05-Final-Project-Topics/` 的五題之中**，學生才抄得到結構、抄不到答案。這條界線在改題目或改範例時都要維持：五題換了要確認訪客系統仍然不重疊，範例換了要確認新題目也不在五題裡。

## 本專案自訂慣例

- **命名**：教材章節檔名如 `09-Change-Specification.md`，Marp 投影片用 `.slides.md` 副檔名。
- **文字撰寫風格**：簡潔清晰易理解，能用 1 句話說明就不要用 5 句話，條列的內容如果敘述太多，可改用表格呈現。作者的語氣與筆法蒸餾在 `reference/personal-voice.md`，**收到「用 `reference/personal-voice.md` 調整文章」這類指示時**再讀它的〈速查〉。
- **不重複說明別的文件已有的內容**：一句話帶過，然後用連結指過去。連結怎麼寫見 `reference/chapter-writing-guide.md`〈十一〉，權威章節的取捨見〈十二〉，兩節都適用於全專案的 Markdown 文件而不只教材。
- **資料夾架構慣例**：資料夾狀況不寫進 `README.md`。

## 文件連結慣例

**文件連結預設以被連文件的大標題當連結文字**，只有下列文件另行指定，以本表為準：

| 檔案 | 連結標題 | 為什麼不用大標題 |
|---|---|---|
| `Course-Introduction.md` | SAD 課程介紹 | 大標題含課程全名，太長 |
| `Course-Introduction.slides.md` | 課程介紹投影片 | Marp 投影片沒有 `#` 大標 |
| `Report-Contents.slides.md` | 報告內容投影片 | 同上 |
| `Rubrics.md` | 報告評量 Rubrics | 大標題的「規準（Rubrics）」重複 |
| `Course-Rules-Quiz.md` | 課程規範理解測驗 | 省略大標題的「（自我檢核）」 |
| `Analysis-Phase-Sample-Report.md` | 系統分析範例報告 | 大標題含範例系統名稱，會看起來像是在講那套系統而非示範文件 |
| `Final-Phase-Sample-Report.md` | 期末範例報告 | 同上 |
| `Visitor-System-Full-Analysis.md` | 系統分析完整報告 | 同上；「完整」用來和期末範例報告第一部分的簡要版區分 |
| `README.md` | SAD 課程教材 | 大標題只有課程名，看不出是什麼文件 |

新增文件時，只有在大標題不適合直接當連結文字時才登記到上表。

## Commit 與 Pull Request

Commit 主旨用簡短的英文祈使句，例如 `Fix visitor game door.`。PR 說明寫出影響到的教材或流程，以及做過哪些檢查；有相關 issue 就附連結，畫面有變動時附截圖。
