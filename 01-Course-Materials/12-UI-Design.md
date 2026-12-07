# 使用者介面設計

接待員在預約清單按「報到」，系統就把預約資料帶到來訪登記頁。這兩個畫面要讓接待員知道哪些資料已帶入、哪些還要現場核對。若系統用手機號碼查不到訪客資料，就先帶入姓名、公司與手機，再由接待員核對證件並補上身分證字號。

> **前情提要**：本章用[「期末範例報告」](../04-Final-Project-Example-Reports/Final-Phase-Sample-Report.md)的第 7 項影響分析和第 11 項畫面設計。下文的「範例〈11.1〉」等編號指該報告，單寫〈五〉等編號指本章。第 11 項的繳交要求見[「報告內容」](../00-Course-Introduction/Report-Contents.md)〈2.1 書面應包含的內容〉。

> **期末必讀標記**：標題後加註 🔵 期末必讀 的小節，是期末報告直接會用到的內容。判準與成品的樣子見[「期末範例報告」](../04-Final-Project-Example-Reports/Final-Phase-Sample-Report.md)。未標記的小節仍屬課程範圍，只是期末不會直接產出。

## 一、先找哪幾張畫面要畫 🔵 期末必讀

使用者介面（User Interface, UI）是使用者操作系統與看到結果的地方。畫面從影響分析開始找。範例〈7〉列出 7 張新增或修改的畫面，〈11〉依這份清單畫出來。選單多了哪個入口，可以在影響分析中交代。

| 情況 | 範例的畫面 | 在報告裡怎麼放 |
|---|---|---|
| 既有畫面要修改 | UI-02 在廠訪客清單、UI-03 來訪登記頁、UI-05 來訪明細與修改頁、UI-09 帳號管理頁 | 放修改前後對照，沿用既有編號 |
| 增加一張畫面 | UI-10 預約清單、UI-11 我的預約、UI-12 當日訪客總覽 | 畫新畫面，註明新增，編號接在既有畫面之後 |
| 同一張畫面有多項變更 | UI-03 同時新增預約帶入和隨行人員姓名 | 合在同一組前後圖，欄位表標明各項變更，其他段落指回該圖 |

如果找不到畫面屬於哪項變更，回頭查第 7 項。範例的 UI-12 是為了讓管理員查看與匯出當日名單，因此可對回 CR-03-1 和 CR-03-2，也要顯示 CR-03-3 的隨行人員姓名。

## 二、從任務與流程決定畫面上要有什麼 🔵 期末必讀

範例〈6.1〉的活動圖有「有預約」與「現場登記」兩個分支。有預約時，接待員從 UI-10 找到預約，按「報到」才進入 UI-03。系統以預約的手機查訪客，查無資料時才打開新訪客表單。這幾個步驟說明了畫面需要的入口、資料和例外處理。

畫別的變更時也依這個順序。先找哪個角色要完成什麼事，再找從哪張畫面進來、要輸入或選什麼、做完去哪裡。資料字典能告訴你哪些欄位要從系統帶入。畫圖時如果發現按鈕按下去接不到流程，就回頭核對功能需求或活動圖。

## 三、把欄位的出現條件寫清楚 🔵 期末必讀

範例〈11.1〉的 UI-09 帳號管理頁，管理員選「受訪員工」角色後，才會看到「綁定員工」。下拉選單只列在職且尚未綁定帳號的員工。這段短說明讓實作與驗收的人知道欄位何時出現、能選誰。

範例的 UI-11 由登入帳號帶入受訪員工，畫面上就沒有讓使用者另選員工的欄位。受訪員工預約時只填手上的訪客資料，例如姓名、公司、手機。需要核對的證件資料留到櫃台報到時處理。

若畫面有按鈕、權限或顯示條件，圖下用一兩句寫清楚。例如，UI-12 由管理員操作。接待員即使直接開啟網址，也不能進入總覽或匯出，範例用 TC-17 驗證。

## 四、畫出前後差異 🔵 期末必讀

### 4.1 用實際畫面當起點 🔵 期末必讀

線框圖（Wireframe）用文字與方框交代欄位、按鈕和排列。先從既有系統擷取修改前的畫面，再依同一版面畫修改後的線框圖，把改動標出來。範例〈11〉依實際畫面重畫修改前的樣子，修改後用橘色虛線框與星號標示差異。

成品要讓讀者看得到有哪些欄位和按鈕、資料從哪來、按下去會發生什麼事。繪圖工具與評量規定以章首所連的報告內容為準。

### 4.2 讓讀者知道圖上是哪種情況 🔵 期末必讀

範例〈11.1〉的 UI-03 修改後畫的是「從預約報到、訪客手機尚未建檔」的情況，圖上會出現新訪客表單。〈11.2〉的 UI-02 則用同一個日期比較舊清單與新版分區，畫面中的「今天」設定為 2026-11-04。

- UI-03 原本由接待員輸入手機後查找訪客。[修改前的來訪登記頁](../04-Final-Project-Example-Reports/images/visitor-ui-03-register-before.svg)
- UI-03 從預約帶入資料後，接待員可以在同一頁確認，並逐一輸入隨行人員姓名。[修改後的來訪登記頁](../04-Final-Project-Example-Reports/images/visitor-ui-03-register-after.svg)

選一筆能看出差別的資料，註明角色、操作入口和前提。如果同一張圖只展示一種情況，可以在圖下寫其他情況怎麼處理，例如現場登記時不顯示預約提示。

## 五、畫面欄位對回資料字典 🔵 期末必讀

### 5.1 逐欄說明資料從哪來 🔵 期末必讀

把新增或修改的欄位逐一對到第一部分的資料字典、第 10 項的資料變更，或第 9 項的業務規則。以下對照範例〈11.2〉的 UI-05 來訪明細與修改頁。

| 畫面元素 | 對應資料或規則 | 變更 |
|---|---|---|
| 離廠方式 | BR-04。`visits.checkout_reason` 有值時是補登，否則是一般離廠 | CR-02-2 |
| 離廠登記時間 | `visits.checkout_recorded_at` | CR-02-2 |
| 預約 | `visits.appointment_id` | CR-01-2 |
| 隨行人員 | `visits.companions` 與 `visit_companions.name` | CR-03-3 |

「離廠方式」是推導值（Derived Value），意思是畫面按規則從資料算出要顯示的文字。補登時輸入的實際離廠時間是 `visits.check_out_at`，系統當下寫入的登記時間是 `visits.checkout_recorded_at`。兩個欄位回答不同問題，畫在一起時要能分得出來。

### 5.2 對照表要來回查一次 🔵 期末必讀

從畫面往資料查，確認欄位有來源。例如，UI-02 的「今日報到」由報到日期是否為今天判斷。從資料往畫面查，確認標為由使用者輸入的欄位找得到輸入或選擇的位置。由登入帳號或系統時間取得的內容，在對照說明裡直接寫來源。

若同一畫面要顯示新舊資料，兩種都要查。範例 UI-12 對新來訪可以列出隨行姓名，只有舊隨行人數的紀錄則顯示「未記錄姓名」。資料轉換見範例〈14.3〉。匯出格式的寫法見[「系統介面與資料交換設計」](11-System-Interface-and-Data-Exchange.md)〈八〉。

## 六、補充：用使用性原則檢查畫面

[使用性](https://zh.wikipedia.org/wiki/可用性)（Usability）看使用者能不能順利把事情做完。Nielsen 的十項啟發式原則（Heuristics）可以當成逐項檢查的問題。以下用訪客系統的操作說明如何檢查。

| 檢查原則 | 可以問的問題 |
|---|---|
| 看得到系統狀態 | 報到完成後看得出登記成功、發了哪張證嗎 |
| 使用現場用語 | 畫面寫的是「受訪員工」，還是只有工程師認得的欄位名 |
| 能回頭修正 | 事由或車牌填錯時，知道去哪裡改嗎 |
| 用詞和操作一致 | 幾個維護頁的「新增」是否都表示建立資料 |
| 預防錯誤 | 隨行人數能否由姓名筆數計算，並阻擋超過上限的輸入 |
| 選項容易辨識 | 接待員是否看得到仍可發出的訪客證 |
| 支援熟手快速操作 | 回頭訪客能否先用手機找到資料 |
| 只顯示任務所需資訊 | 在廠清單是否有顯示證件號碼的必要 |
| 錯誤訊息指出下一步 | 訪客證已被使用時，畫面是否說明要重新選擇 |
| 找得到操作說明 | 偶爾使用預約功能的員工能否快速找到說明 |

畫面多時，可依角色與任務安排導覽。例：接待員找「來訪登記」來完成報到，管理員找「訪客證管理」維護證件。若把與人資系統同步納入範圍，員工名單變長時，可再比較下拉選單和輸入姓名搜尋哪種找得快。

## 七、補充：原型與現場條件

原型（Prototype）是正式開發前用來確認操作的版本。保真度（Fidelity）指它和成品有多接近。手繪或線框圖可以先討論欄位與按鈕，放入實際內容的靜態畫面可以核對資訊是否齊全，可點擊的原型則可請使用者走一遍任務。原型測試時，記錄卡在哪個步驟、哪個欄位填不出來、是否找得到回去修正的地方。

| 現場條件 | 要檢查的設計 |
|---|---|
| 光線反射或環境吵雜 | 文字有足夠對比，操作結果有清楚的文字訊息 |
| 戴手套、站著操作、設備髒污或雙手常不空 | 按鈕大小、間距、能否單手按下，現有設備是否支援 |
| 沒鍵盤或螢幕較小 | 必填文字和同頁欄位是否能用現有設備完成 |
| 廠內網路不穩 | 送出後能否看出成功或失敗，出錯時如何繼續 |
| 使用者不常操作 | 標籤、按鈕與說明是否足夠清楚 |

觀察條件要以實際使用地點為準。範例的受訪員工從座位使用瀏覽器，接待員則在櫃台操作。兩邊使用頻率不同，操作說明與試走的情境也可以不同。

## 八、學習重點總結

讀完本章後，你應該能夠理解以下核心概念，並將其應用於工業場域的思考與決策：

**用影響分析決定畫面範圍**

更新既有畫面時沿用編號，新增畫面接著編。同一個畫面有多項變更時，讓讀者在同一張圖看得到結果。

**從一項工作走到畫面**

用流程追接待員從哪裡進入、系統帶入什麼、接待員要補什麼。這會決定欄位、按鈕和下一步。

**前後圖要能直接比**

用接近的版面與同一種情境標出變動。讀者才分得出是系統改了，還是範例資料不同。

**說明每一個新欄位的來源**

資料可能由使用者輸入、由系統帶入或依業務規則算出來。有缺值時也要說明畫面怎麼顯示。

**讓實際操作的人試走**

找一位接待員走過預約報到，容易看出他手上有哪些資料、何時能確認成功，以及哪裡會停下來問。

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

*練習時，可打開範例〈11.2〉的 UI-05，挑一個新增的顯示項目，查它的來源、出現條件與對應的變更編號。*
