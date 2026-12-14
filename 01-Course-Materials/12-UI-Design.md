# 使用者介面設計

接待員在預約清單上按「報到」，系統就把這筆預約的資料帶到來訪登記頁。這兩個畫面要讓接待員看得出哪些資料系統已經幫忙填好、哪些還要當場核對。如果系統用手機號碼找不到這位訪客的資料，就先把預約裡的姓名、公司和手機填進新訪客表單，再由接待員看過證件，補上身分證字號。

> **前情提要**：本章用[「期末範例報告」](../04-Final-Project-Example-Reports/Final-Phase-Sample-Report.md)的第 7 項影響分析和第 11 項畫面設計。下文寫「範例〈11.1〉」是指範例報告的第 11.1 節，只寫〈五〉是指本章第五節。第 11 項的繳交要求見[「報告內容」](../00-Course-Introduction/Report-Contents.md)〈2.1 書面應包含的內容〉。

> **期末必讀標記**：標題後加註 🔵 期末必讀 的小節，是期末報告直接會用到的內容。判準與成品的樣子見[「期末範例報告」](../04-Final-Project-Example-Reports/Final-Phase-Sample-Report.md)。未標記的小節仍屬課程範圍，只是期末不會直接產出。

## 一、先找哪幾張畫面要畫 🔵 期末必讀

使用者介面（User Interface, UI）是使用者操作系統、看到結果的地方，也就是一張張的畫面。要畫哪些畫面，從影響分析開始找。影響分析是報告第 7 項，列出每項修改會動到系統的哪些部分。範例〈7〉列出 7 張要新增或修改的畫面，〈11〉就照這份清單一張一張畫出來。選單上多了哪個入口，也可以寫在影響分析裡。

範例報告的畫面編號用 UI 開頭，修改編號用 CR 開頭，例如 CR-03-1 是第 3 項修改底下的第 1 個細項。畫面依情況分三種放法：

| 情況 | 範例的畫面 | 在報告裡怎麼放 |
|---|---|---|
| 原有的畫面要修改 | UI-02 在廠訪客清單、UI-03 來訪登記頁、UI-05 來訪明細與修改頁、UI-09 帳號管理頁 | 放修改前、修改後兩張圖對照，沿用原本的編號 |
| 多一張新畫面 | UI-10 預約清單、UI-11 我的預約、UI-12 當日訪客總覽 | 畫新畫面並註明是新增的，編號接在原有畫面後面 |
| 同一張畫面有好幾項修改 | UI-03 同時多了「從預約帶入資料」和「填寫隨行人員姓名」 | 合在同一組前後圖裡，在欄位表標出每個改動屬於哪一項修改，其他段落提到時指回這張圖 |

如果看不出某張畫面是為了哪項修改，就回頭查第 7 項。例如範例的 UI-12 是為了讓管理員查看並匯出當天的訪客名單，所以對得回 CR-03-1（查看總覽）和 CR-03-2（匯出），畫面上也要顯示 CR-03-3 新增的隨行人員姓名。

## 二、從任務與流程決定畫面上要有什麼 🔵 期末必讀

範例〈6.1〉的活動圖（畫出作業步驟先後順序的流程圖）分成「有預約」和「現場登記」兩條路。有預約時，接待員先在 UI-10 預約清單找到這筆預約，按「報到」後才進入 UI-03 登記頁。系統用預約留下的手機號碼找訪客資料，找不到時才打開新訪客表單。從這幾個步驟就看得出畫面需要什麼：一個進入的按鈕、要帶入的資料，以及找不到資料時怎麼辦。

畫其他修改的畫面時，也照這個順序想。先想是哪個角色要完成什麼事，再想這個角色從哪張畫面進來、要輸入或選什麼、做完後去哪裡。哪些欄位要由系統自動帶入，可以查資料字典，也就是列出每個欄位名稱、意思和可以填哪些值的表。畫圖時如果發現某個按鈕按下去，流程上接不到下一步，就回頭核對功能需求或活動圖。

## 三、把欄位的出現條件寫清楚 🔵 期末必讀

有些欄位不是一直都在畫面上。範例〈11.1〉的 UI-09 帳號管理頁，管理員把角色選成「受訪員工」後，才會出現「綁定員工」這個欄位。它的下拉選單只列出還在職、而且還沒綁定帳號的員工。圖下這一小段說明，讓寫程式和驗收的人知道這個欄位什麼時候出現、可以選誰。

範例的 UI-11 我的預約，受訪員工是誰由登入的帳號決定，所以畫面上沒有讓使用者另外選員工的欄位。受訪員工預約時，只填自己手上有的訪客資料，例如姓名、公司和手機。身分證字號這類要看證件才能核對的資料，留到訪客到櫃台報到時再填。

畫面上如果有只給某些人用的按鈕、限制誰能進來，或只在某些情況才顯示的內容，就在圖下用一兩句寫清楚。例如 UI-12 只有管理員能用，接待員就算直接輸入網址，也不能打開總覽或匯出，範例用測試案例 TC-17 確認這件事。

## 四、畫出前後差異 🔵 期末必讀

### 4.1 用實際畫面當起點 🔵 期末必讀

線框圖（Wireframe）是用文字和方框畫出畫面上有哪些欄位、按鈕，以及它們怎麼排列的草圖，不講究顏色和美觀。做法是先從現在的系統截下修改前的畫面，再照同樣的版面畫出修改後的線框圖，把改動的地方標出來。範例〈11〉照實際畫面重畫修改前的樣子，修改後的圖用橘色虛線框和星號標出不一樣的地方。

畫好的圖要讓讀者看得出三件事：有哪些欄位和按鈕、資料從哪裡來、按下按鈕會發生什麼事。用什麼工具畫、怎麼評分，以章首連結的「報告內容」為準。

### 4.2 讓讀者知道圖上是哪種情況 🔵 期末必讀

同一張畫面在不同情況下長得不一樣，圖上要說清楚畫的是哪一種。範例〈11.1〉修改後的 UI-03 畫的是「從預約報到，而且訪客的手機還沒建檔」的情況，所以圖上出現新訪客表單。〈11.2〉的 UI-02 則用同一天的資料比較舊清單和分區後的新清單，圖上的「今天」設定為 2026-11-04。

- 修改前，UI-03 由接待員輸入手機號碼，再找出訪客資料。[修改前的來訪登記頁](../04-Final-Project-Example-Reports/images/visitor-ui-03-register-before.svg)
- 修改後，UI-03 從預約帶入資料，接待員在同一頁確認，並一個一個輸入隨行人員姓名。[修改後的來訪登記頁](../04-Final-Project-Example-Reports/images/visitor-ui-03-register-after.svg)

畫圖時選一筆看得出差別的資料，並註明是哪個角色在用、從哪裡進來、前提是什麼。如果一張圖只畫一種情況，就在圖下寫其他情況會怎樣，例如現場登記時不會顯示預約的提示。

## 五、畫面欄位對回資料字典 🔵 期末必讀

### 5.1 逐欄說明資料從哪來 🔵 期末必讀

新增或修改的每個欄位，都要說明它的資料從哪裡來，可能是第一部分的資料字典、第 10 項的資料變更，或第 9 項的業務規則（工廠作業必須遵守的規定，編號用 BR 開頭）。下表是範例〈11.2〉UI-05 來訪明細與修改頁的對照。對應資料一欄寫成「資料表.欄位」，例如 `visits.checkout_reason` 是 `visits`（來訪）資料表裡的補登原因欄位。

| 畫面上顯示的項目 | 對應的資料或規則 | 屬於哪項修改 |
|---|---|---|
| 離廠方式 | BR-04：`visits.checkout_reason` 有值時是補登，否則是一般離廠 | CR-02-2 |
| 離廠登記時間 | `visits.checkout_recorded_at` | CR-02-2 |
| 預約 | `visits.appointment_id` | CR-01-2 |
| 隨行人員 | `visits.companions` 與 `visit_companions.name` | CR-03-3 |

「離廠方式」是推導值（Derived Value），意思是資料庫沒有直接存這幾個字，而是畫面依規則從其他資料算出要顯示什麼。另外要注意兩個時間的差別：補登時輸入的「實際離廠時間」存在 `visits.check_out_at`，系統在按下送出當下自動記的「登記時間」存在 `visits.checkout_recorded_at`。例如 11 月 4 日補登陳俊宏 11 月 2 日 17:30 離廠，前者是 11/2 17:30，後者是 11/4 按下送出的時間。兩個欄位回答不同的問題，放在同一個畫面上時，要讓人分得出來。

### 5.2 對照表要來回查一次 🔵 期末必讀

對照表寫完，要從兩個方向各查一次。從畫面往資料查，確認每個顯示的項目都有來源，例如 UI-02 的「今日報到」是看報到日期是不是今天來判斷。從資料往畫面查，確認每個註明「由使用者輸入」的欄位，畫面上都找得到輸入或選擇的地方。由登入帳號或系統時間自動取得的內容，就在對照說明裡直接寫出來源。

如果同一個畫面要同時顯示新、舊資料，兩種都要查。例如舊的來訪紀錄只記了隨行人數，沒有記姓名。範例的 UI-12 對新的來訪可以列出隨行人員姓名，對只有人數的舊紀錄則顯示「未記錄姓名」。舊資料怎麼轉換見範例〈14.3〉；匯出檔的格式怎麼寫見[「系統介面與資料交換設計」](11-System-Interface-and-Data-Exchange.md)〈八〉。

## 六、補充：用使用性原則檢查畫面

[使用性](https://zh.wikipedia.org/wiki/可用性)（Usability）是指使用者能不能順利把事情做完。使用性研究者 Jakob Nielsen 提出十項啟發式原則（Heuristics），也就是十條憑經驗整理出來的檢查要點，可以當成一題一題的檢查問題。下表用訪客系統的操作舉例。

| 檢查原則 | 可以問的問題 |
|---|---|
| 看得到系統狀態 | 報到完成後，看得出登記成功、發了哪張訪客證嗎 |
| 使用現場用語 | 畫面寫的是「受訪員工」，還是只有工程師看得懂的欄位名稱 |
| 能回頭修正 | 事由或車牌填錯時，知道去哪裡改嗎 |
| 用詞和操作一致 | 幾個維護頁上的「新增」，是不是都表示建立一筆資料 |
| 預防錯誤 | 隨行人數能不能直接用填了幾個姓名來算，並擋下超過上限的輸入 |
| 選項容易辨識 | 接待員看得到哪些訪客證還能發出去嗎 |
| 支援熟手快速操作 | 來過的訪客，能不能先用手機號碼找出資料 |
| 只顯示任務需要的資訊 | 在廠清單真的需要顯示身分證字號嗎 |
| 錯誤訊息指出下一步 | 訪客證已經被別人用掉時，畫面有沒有說要重新選一張 |
| 找得到操作說明 | 偶爾才用預約功能的員工，能不能很快找到說明 |

畫面多時，可以依角色和要做的事安排選單。例如接待員找「來訪登記」完成報到，管理員找「訪客證管理」維護訪客證。如果日後把「和人資系統同步員工名單」納入範圍，員工變多時，可以再比較用下拉選單挑和輸入姓名搜尋，哪一種找得比較快。

## 七、補充：原型與現場條件

原型（Prototype）是正式寫程式之前，先做出來確認操作方式的版本。保真度（Fidelity）是指原型和最後成品有多像。保真度由低到高有三種：手繪圖或線框圖，適合先討論要有哪些欄位和按鈕；放進真實內容的靜態畫面，適合核對資訊夠不夠；可以點的原型，適合請使用者實際走一遍工作。用原型測試時，記下使用者卡在哪一步、哪個欄位填不出來、找不找得到回頭修改的地方。

| 現場條件 | 要檢查的設計 |
|---|---|
| 光線反光或環境吵雜 | 文字和背景的顏色差得夠多，操作結果有清楚的文字訊息 |
| 戴手套、站著操作、設備髒污或雙手常常不空 | 按鈕大小、按鈕之間的距離、能不能用一隻手按，現有設備支不支援 |
| 沒有鍵盤或螢幕比較小 | 必填的文字和同一頁的欄位，用現有設備填得完嗎 |
| 廠內網路不穩 | 送出後看得出成功還是失敗嗎，出錯時要怎麼繼續 |
| 使用者不常操作 | 欄位名稱、按鈕和說明夠清楚嗎 |

要觀察哪些條件，以實際使用的地點為準。範例的受訪員工是在自己座位上用瀏覽器操作，接待員則在櫃台操作。兩邊使用的次數不一樣，操作說明和試用的情境也可以不一樣。

## 八、學習重點總結

讀完本章後，你應該能夠理解以下核心概念，並將其應用於工業場域的思考與決策：

**用影響分析決定畫面範圍**

原有的畫面修改後沿用原編號，新畫面接著往後編。同一張畫面有好幾項修改時，放在同一張圖裡，讓讀者一次看到結果。

**從一項工作走到畫面**

照著流程追一遍：接待員從哪裡進來、系統幫忙帶入什麼、接待員還要補什麼。這些答案決定了畫面上的欄位、按鈕和下一步。

**前後圖要能直接比**

修改前後用相近的版面和同一種情況，標出改動的地方。讀者才分得出差別是系統改了，還是只是範例資料不同。

**說明每一個新欄位的來源**

欄位的資料可能由使用者輸入、由系統帶入，或依業務規則算出來。資料缺少時畫面要怎麼顯示，也要寫出來。

**讓實際操作的人試用**

找一位接待員實際走一遍從預約報到，容易看出接待員手上有哪些資料、什麼時候能確定成功，以及哪裡會停下來問人。

> **銜接提示**：畫面與資料對上後，最後用[「系統設計規格與追溯」](13-Design-Specification.md)的測試案例與追溯表，確認每項變更都有驗收方法。

## 參考文獻

- Buxton, B. (2007). *Sketching user experiences: Getting the design right and the right design*. Morgan Kaufmann.
- Cooper, A., Reimann, R., Cronin, D., & Noessel, C. (2014). *About face: The essentials of interaction design* (4th ed.). Wiley.
- Garrett, J. J. (2010). *The elements of user experience: User-centered design for the web and beyond* (2nd ed.). New Riders.
- Gould, J. D., & Lewis, C. (1985). Designing for usability: Key principles and what designers think. *Communications of the ACM*, *28*(3), 300–311. https://doi.org/10.1145/3166.3170
- Johnson, J. (2020). *Designing with the mind in mind: Simple guide to understanding user interface design guidelines* (3rd ed.). Morgan Kaufmann.
- Krug, S. (2014). *Don't make me think, revisited: A common sense approach to web usability* (3rd ed.). New Riders.
- Nielsen, J. (1993). *Usability engineering*. Academic Press.
- Nielsen, J. (1994). Enhancing the explanatory power of usability heuristics. In *Proceedings of the SIGCHI conference on human factors in computing systems* (pp. 152–158). ACM. https://doi.org/10.1145/191666.191729
- Nielsen, J., & Molich, R. (1990). Heuristic evaluation of user interfaces. In *Proceedings of the SIGCHI conference on human factors in computing systems* (pp. 249–256). ACM. https://doi.org/10.1145/97243.97281
- Norman, D. A. (2013). *The design of everyday things* (Rev. ed.). Basic Books.
- Rogers, Y., Sharp, H., & Preece, J. (2023). *Interaction design: Beyond human-computer interaction* (6th ed.). Wiley.
- Rubin, J., & Chisnell, D. (2008). *Handbook of usability testing: How to plan, design, and conduct effective tests* (2nd ed.). Wiley.
- Shneiderman, B., Plaisant, C., Cohen, M., Jacobs, S., Elmqvist, N., & Diakopoulos, N. (2016). *Designing the user interface: Strategies for effective human-computer interaction* (6th ed.). Pearson.
- Snyder, C. (2003). *Paper prototyping: The fast and easy way to design and refine user interfaces*. Morgan Kaufmann.
- Sommerville, I. (2016). *Software engineering* (10th ed.). Pearson.
- Tidwell, J., Brewer, C., & Valencia, A. (2020). *Designing interfaces: Patterns for effective interaction design* (3rd ed.). O'Reilly Media.
- Tullis, T., & Albert, B. (2013). *Measuring the user experience: Collecting, analyzing, and presenting usability metrics* (2nd ed.). Morgan Kaufmann.
- Wickens, C. D., Gordon, S. E., & Liu, Y. (2004). *An introduction to human factors engineering* (2nd ed.). Pearson.
- Wilson, C. (2013). *Credible checklists and quality questionnaires: A user-centered design method*. Morgan Kaufmann.
- Wroblewski, L. (2008). *Web form design: Filling in the blanks*. Rosenfeld Media.

---

*練習時，可以打開範例〈11.2〉的 UI-05，挑一個新增的顯示項目，查出它的資料來源、什麼時候會出現，以及屬於哪一項修改。*
