# 系統介面與資料交換設計

總務課的管理員按下「匯出 CSV」，要拿到一份能用 Excel 打開的當日訪客名單。看名單的人要分得出誰是訪客、誰是隨行人員，也要看得懂為什麼有些舊紀錄只寫「未記錄姓名，共 1 人」。這些都要在檔案規格裡寫清楚，測試時才能判斷系統匯出的檔案對不對。

> **前情提要**：本章用[「期末範例報告」](../04-Final-Project-Example-Reports/Final-Phase-Sample-Report.md)的 CR-03-2 說明。下文寫「範例〈11.3〉」是指範例報告的第 11.3 節，只寫〈八〉是指本章第八節。期末的修改方向如果牽涉到匯出或匯入，要交代檔案的欄位與格式，見[「報告內容」](../00-Course-Introduction/Report-Contents.md)〈2.1 書面應包含的內容〉的期末第 11 項。

> **期末必讀標記**：標題後加註 🔵 期末必讀 的小節，是期末報告直接會用到的內容。判準與成品的樣子見[「期末範例報告」](../04-Final-Project-Example-Reports/Final-Phase-Sample-Report.md)。未標記的小節仍屬課程範圍，只是期末不會直接產出。

## 一、先找出哪份資料要交出去 🔵 期末必讀

系統介面（System Interface）是資料要進出系統時，雙方事先講好的規則，例如檔案長什麼樣子、什麼時候交、交給誰。範例報告用編號標示每一項修改，CR-03-2 是第 3 項修改底下的第 2 個細項，內容是讓管理員匯出當日訪客總覽。管理員從畫面 UI-12 下載一個 CSV 檔，這份檔案就是系統交給人的資料。CSV 的全名是逗號分隔值（Comma-Separated Values），它是一種純文字的表格檔，每一欄之間用逗號隔開，可以直接用 Excel 打開。

人資部把員工名單交給管理員，也是一種資料交接。不過範例的做法是管理員收到名單後，自己在系統上一個一個建帳號，系統之間沒有自動傳資料。對照範例〈3.4〉和〈13.1〉就知道，「和人資系統自動同步」這次不在系統要做的範圍內。

## 二、把資料來源和去向寫明 🔵 期末必讀

範例匯出檔的資料來自當日訪客總覽這個畫面。哪些人會出現在總覽上，由範例〈9.3〉的功能需求 FR-25 決定，包括三種：今天預約中或已取消的預約、今天報到或今天離廠的來訪，以及到現在還在廠內的來訪。已經報到的預約只用來訪紀錄列一次，不會重複。匯出檔和畫面用同一份總覽資料，管理員下載的名單才會和眼前看到的一樣。

檔案由管理員保存，主管想看當天的狀況時，可以再匯出一次。範例〈5.3〉的老師附註另外提醒：CSV 裡有姓名、公司和手機，檔案離開系統後仍然是個人資料。如果要規定檔案存在哪裡、誰可以看、保留多久，要另外和工廠確認。

## 三、照範例回答五個問題 🔵 期末必讀

| 問題 | CR-03-2 的答案 | 查範例哪裡 |
|---|---|---|
| 資料從哪裡來 | 當日總覽讀取預約、來訪、訪客、員工、訪客證和隨行人員的資料 | 〈9.3〉、〈16.3〉 |
| 交給誰 | 管理員保存，主管需要時提供 | 〈11.3〉、〈13.3〉 |
| 檔案有哪些欄位 | 依序是狀態、類別、姓名、公司、手機、受訪員工、部門、分機、預計到達時間、報到時間、離廠時間、訪客證 | 〈11.3〉 |
| 什麼時候、由誰匯出 | 管理員下班前按「匯出 CSV」保存，主管臨時需要時也可以匯出 | 〈11.3〉 |
| 失敗時怎麼辦 | 匯出失敗時，先把總覽畫面印出來。如果總覽也打不開，就用來訪紀錄查詢和在廠清單整理名單 | 〈11.3〉、〈15.3〉 |

寫自己的報告時，先依提案書回答這五個問題。寫到「檔案有哪些欄位」時，寫出實際的欄位名稱和順序，測試的人才能一欄一欄核對。

## 四、把檔案欄位對回資料 🔵 期末必讀

匯出檔的每一欄，取得資料的方式不一樣。有些直接從資料庫拿值，有些要到另一張資料表查，有些要照規則算出來。資料表（table）是資料庫裡存同一類資料的表格，下表寫成「資料表.欄位」，例如 `visitors.name` 是訪客資料表裡的姓名欄。範例〈11.3〉的總覽欄位表和 CSV 格式表可以對照著讀。

| 匯出的內容 | 怎麼從資料取得 |
|---|---|
| 狀態 | 依業務規則 BR-08，看預約的日期與狀態，以及來訪的報到、離廠時間來判斷 |
| 類別 | 主要的訪客填「訪客」，隨行人員那一列填「隨行」 |
| 姓名 | 預約那一列取 `appointments.visitor_name`，來訪那一列取 `visitors.name`，隨行那一列取 `visit_companions.name` |
| 受訪員工 | 用預約或來訪紀錄裡的員工編號，到員工資料表找出 `employees.name`，檔案裡顯示姓名 |
| 訪客證 | 從這次來訪連到的訪客證，取出證號，例如 `V-03` |

同一欄的資料來源，可能隨這一列是哪一種而改變。例如有預約而且已經報到的訪客，用來訪紀錄那一列顯示；這一列的預計到達時間取自預約，報到時間則取自來訪。沒有預約、直接到現場登記的訪客，預計到達時間就留空。

## 五、決定一列代表什麼 🔵 期末必讀

範例的 CSV 大多是一個人一列。一位訪客帶了 2 位已經登記姓名的隨行人員，檔案就有 3 列。兩列隨行人員沿用主要訪客的公司、受訪員工和訪客證，姓名欄填各自的名字，手機欄留空。列的順序要和畫面上一樣。

舊的來訪紀錄只記了隨行人數，沒有記姓名，範例〈14.3〉決定轉換時保留人數。依照〈11.3〉，主要訪客仍然占一列，另外再加一列「隨行」，姓名欄填「（未記錄姓名，共 N 人）」。例如舊紀錄記了 2 位隨行人員，這一列就代表 2 個人，算人數時要看括號裡的數字，不能只數列數。

下面以測試案例 TC-14 用到的舊來訪紀錄為例，節錄匯出檔的前 3 欄。第一列是欄位名稱，後面兩列分別是主要訪客和隨行人員。

```csv
"狀態","類別","姓名"
"在廠（非今日報到）","訪客","陳俊宏"
"在廠（非今日報到）","隨行","（未記錄姓名，共 1 人）"
```

## 六、寫清楚檔名和編碼 🔵 期末必讀

範例的檔名是 `當日訪客總覽_YYYYMMDD_HHMM.csv`，YYYYMMDD 是年月日，HHMM 是時分，都用按下匯出的那一刻。例如 2026 年 11 月 4 日 17:45 匯出，檔名就是 `當日訪客總覽_20261104_1745.csv`。

文字編碼（Character Encoding）是把文字轉成電腦存的數字時所用的對照規則。存檔和開檔的程式用的規則不同，中文就會變成看不懂的亂碼。範例規定用 [UTF-8](https://zh.wikipedia.org/wiki/UTF-8)（Unicode Transformation Format, 8-bit）這種編碼，並在檔案最前面加上位元組順序標記（Byte Order Mark, BOM）。BOM 是幾個放在檔案開頭的特殊位元組，用來告訴 Excel 這個檔案是 UTF-8，Excel 才不會用錯規則打開。非功能需求 NFR-08 把「用 Excel 直接打開時中文看得懂」寫成正式要求。

CSV 用半形逗號分隔每一欄。如果資料本身就有半形逗號，例如公司名稱裡的 `, Ltd.`，就要用雙引號把整格包起來，讀取時才不會被切成兩欄。

## 七、拿檔案規格去驗收 🔵 期末必讀

測試案例（Test Case）是一次測試的完整做法，寫明要準備什麼、怎麼操作、應該看到什麼結果。範例〈12.3〉的 TC-14 從總覽下載檔案，用 Excel 打開，檢查檔名、中文、每一列的內容和順序，以及舊隨行資料怎麼顯示。TC-15 確認登記 2 位隨行人員後，匯出檔會多出對應的 2 列。TC-17 確認接待員就算直接輸入網址，也不能查看總覽或匯出。

> **延伸閱讀**：怎麼把檔案規格連回變更、畫面及測試，見[「系統設計規格與追溯」](13-Design-Specification.md)〈三、3.4〉。

## 八、期末第 11 項怎麼寫匯出或匯入 🔵 期末必讀

依照自己的提案書，寫清楚這幾件事：誰操作、檔案交給誰或從哪裡來、欄位順序、每一列代表什麼、檔名、編碼，以及資料缺漏或匯出失敗時怎麼處理。寫完後，拿一筆一般的資料和一筆特殊的資料，照規格各走一遍。例如 CR-03 的特殊資料是「只有隨行人數、沒有姓名的舊來訪紀錄」。

如果提案要求匯入，資料的方向就反過來。要寫清楚檔案的每一欄要存進哪張資料表的哪個欄位，以及遇到重複或格式錯誤的資料時，是整份檔案退回，還是只跳過有錯的那幾列。決定之後，操作說明和測試案例都要照同一套規則寫。

## 九、補充：兩套系統如何交換資料

### 9.1 先找資料在哪裡跨系統

要找出資料在哪裡進出系統，可以查三樣東西：從架構圖（畫出系統由哪些部分組成、和哪些外部系統相連的圖）找外部連線，從活動圖（畫出作業步驟先後順序的流程圖）找什麼時候收送資料，再到資料字典核對每個欄位的來源。

如果把「和人資系統同步員工名單」納入訪客系統，就要多決定兩件事。第一，由哪一邊開始傳：人資系統主動把資料送過來，叫推送（Push）；訪客系統定時去人資系統拿，叫拉取（Pull）。第二，多久傳一次：資料一變動就馬上更新、每天固定傳一批，或是有人按按鈕才傳。

自動交換失敗時，要有人知道出了問題、原本的資料不會不見，而且有人負責補傳。以人資同步為例，可以保留上一次成功取得的名單，在畫面上顯示這份名單是什麼時候取得的，同步失敗時通知資訊單位。另外還要決定，人資系統裡「留職停薪」的員工，在訪客系統算在職還是離職。

### 9.2 檔案、資料庫與 Web 服務

兩套系統交換資料，常見的方式有三種：

| 方式 | 做法 | 要先確認的事 |
|---|---|---|
| 檔案交換 | 一邊輸出檔案，另一邊到講好的位置讀取 | 檔名、格式、什麼時候讀、怎麼知道有新檔案 |
| 資料庫交換 | 透過雙方講好的資料表讀或寫 | 誰可以存取、資料表改版時另一邊怎麼跟著改 |
| [Web 服務](https://zh.wikipedia.org/wiki/Web服务)（Web Service） | 一邊在網路上提供存取的入口，另一邊透過網路來要資料或送資料 | 網路通不通、怎麼確認對方的身分、失敗時回什麼訊息 |

用 Web 服務交換時，資料常寫成 [JSON](https://zh.wikipedia.org/wiki/JSON)（JavaScript Object Notation）格式。JSON 可以在一筆資料裡放一串清單，例如在一筆來訪資料的 `companion_names` 欄位裡放 2 個姓名。CSV 做不到這一點，通常改成用好幾列表示。不管用哪一種格式，雙方都要核對欄位名稱、單位、日期的寫法和時區（例如台灣時間比國際標準時間快 8 小時）。

### 9.3 讀懂 REST API 的基本規格

應用程式介面（Application Programming Interface, API）規定一個程式要怎麼向另一個程式要資料或請它做事。[REST](https://zh.wikipedia.org/wiki/REST)（Representational State Transfer）是設計網路 API 的一種常見寫法：用網址指出要處理哪一筆資料，再用 [HTTP](https://zh.wikipedia.org/wiki/超文本传输协议)（Hypertext Transfer Protocol，瀏覽器和網站之間傳資料的規則）的「方法」表示要做什麼動作。下表用修改後的訪客系統裡，畫面和主機之間的 API 舉例。

| 方法 | 常見用途 | 訪客系統的例子 |
|---|---|---|
| GET | 查資料 | `GET /api/visits/7` 取得第 7 筆來訪的明細 |
| POST | 新增紀錄或執行動作 | `POST /api/visits` 登記一筆來訪 |
| PUT | 更新紀錄 | `PUT /api/visits/7` 修改第 7 筆來訪的明細 |
| DELETE | 刪除紀錄 | 依 NFR-04，來訪紀錄要保留，所以這個系統沒有刪除來訪的功能 |

完整的 API 規格會寫出網址、方法、要送什麼資料、成功和失敗時回傳什麼，以及要先登入、有哪些權限才能用。回傳時會附一個三位數的狀態碼（status code），用來表示結果：`200` 成功、`400` 輸入有誤、`401` 還沒登入、`403` 沒有權限、`404` 找不到資料、`500` 伺服器出錯。期末要交到什麼程度，見章首連結的「報告內容」。

## 十、學習重點總結

讀完本章後，你應該能夠理解以下核心概念，並將其應用於工業場域的思考與決策：

**找得出來源與使用者，才能說清楚交換**

範例的管理員從當日總覽取得資料，下載成檔案自己保存或交給主管。收到員工名單後自己動手建帳號，仍然是人工交接，不是系統之間自動傳資料。

**檔案的欄位可以和資料表長得不同**

資料表裡存的是員工編號，匯出檔可以顯示員工姓名。每個欄位都要找得到來源，或寫出它是怎麼算出來的。

**先決定一列的意思**

有登記姓名的隨行人員，一人占一列。舊資料沒有姓名時，一列可能代表好幾位隨行人員，這一點必須寫清楚。

**把失敗後的做法寫進規格**

範例把兩種狀況分開處理：檔案下載失敗時，改成列印總覽；總覽也打不開時，改用原有的查詢畫面整理名單。

**拿實際檔案驗收**

用測試案例確認檔名、編碼、內容、特殊資料和權限。檔案能下載，只代表完成了其中一步。

> **銜接提示**：匯出按鈕放在當日總覽上。下一章[「使用者介面設計」](12-UI-Design.md)說明怎麼決定要改哪些畫面，以及如何對照畫面欄位和資料。

## 參考文獻

- Bloch, J. (2006). How to design a good API and why it matters. In *Companion to the 21st ACM SIGPLAN symposium on object-oriented programming systems, languages, and applications* (pp. 506–507). ACM. https://doi.org/10.1145/1176617.1176622
- Bray, T. (2017). *The JavaScript Object Notation (JSON) data interchange format* (RFC 8259). Internet Engineering Task Force. https://doi.org/10.17487/RFC8259
- Daigneau, R. (2011). *Service design patterns: Fundamental design solutions for SOAP/WSDL and RESTful web services*. Addison-Wesley.
- Dennis, A., Wixom, B. H., & Roth, R. M. (2018). *Systems analysis and design* (7th ed.). Wiley.
- Erl, T. (2005). *Service-oriented architecture: Concepts, technology, and design*. Prentice Hall.
- Fielding, R. T. (2000). *Architectural styles and the design of network-based software architectures* [Doctoral dissertation, University of California, Irvine]. https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm
- Fielding, R. T., & Reschke, J. (2014). *Hypertext transfer protocol (HTTP/1.1): Semantics and content* (RFC 7231). Internet Engineering Task Force. https://doi.org/10.17487/RFC7231
- Fowler, M. (2002). *Patterns of enterprise application architecture*. Addison-Wesley.
- Hohpe, G., & Woolf, B. (2003). *Enterprise integration patterns: Designing, building, and deploying messaging solutions*. Addison-Wesley.
- International Society of Automation. (2013). *ANSI/ISA-95.00.01-2010 — Enterprise-control system integration*. ISA.
- Kendall, K. E., & Kendall, J. E. (2019). *Systems analysis and design* (10th ed.). Pearson.
- Laudon, K. C., & Laudon, J. P. (2020). *Management information systems: Managing the digital firm* (16th ed.). Pearson.
- Masse, M. (2011). *REST API design rulebook*. O'Reilly Media.
- Newman, S. (2021). *Building microservices: Designing fine-grained systems* (2nd ed.). O'Reilly Media.
- Nygard, M. T. (2018). *Release it! Design and deploy production-ready software* (2nd ed.). Pragmatic Bookshelf.
- Richardson, L., Amundsen, M., & Ruby, S. (2013). *RESTful web APIs*. O'Reilly Media.
- Shafranovich, Y. (2005). *Common format and MIME type for comma-separated values (CSV) files* (RFC 4180). Internet Engineering Task Force. https://doi.org/10.17487/RFC4180
- Sommerville, I. (2016). *Software engineering* (10th ed.). Pearson.
- Tanenbaum, A. S., & van Steen, M. (2017). *Distributed systems: Principles and paradigms* (3rd ed.). Pearson.
- Whitten, J. L., & Bentley, L. D. (2007). *Systems analysis and design methods* (7th ed.). McGraw-Hill.

---

*練習時，可以從範例〈11.3〉挑 3 個欄位，一個一個找出資料來源，再到〈12.3〉找出是哪個測試案例在檢查舊資料。*
