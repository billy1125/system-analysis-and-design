# 系統介面與資料交換設計

總務課管理員按下「匯出 CSV」，要拿到一份可以用 Excel 開啟的當日訪客名單。看名單的人要分辨訪客和隨行人員，也要看得懂為什麼舊紀錄只有「未記錄姓名，共 1 人」。這些都要在檔案規格寫清楚，測試時才能判斷系統匯出的結果是否正確。

> **前情提要**：本章用[「期末範例報告」](../04-Final-Project-Example-Reports/Final-Phase-Sample-Report.md)的 CR-03-2 說明。下文的「範例〈11.3〉」等編號指該報告，單寫〈八〉等編號指本章。期末在修改方向涉及匯出或匯入時，要交代檔案欄位與格式。見[「報告內容」](../00-Course-Introduction/Report-Contents.md)〈2.1 書面應包含的內容〉的期末第 11 項。

> **期末必讀標記**：標題後加註 🔵 期末必讀 的小節，是期末報告直接會用到的內容。判準與成品的樣子見[「期末範例報告」](../04-Final-Project-Example-Reports/Final-Phase-Sample-Report.md)。未標記的小節仍屬課程範圍，只是期末不會直接產出。

## 一、先找出哪份資料要交出去 🔵 期末必讀

系統介面（System Interface）是資料如何跨過系統邊界的約定。範例〈11.3〉的當日總覽由系統產生，管理員從 UI-12 下載逗號分隔值（Comma-Separated Values, CSV）檔。CSV 是一種純文字表格，通常用逗號分開每欄。這份檔案是從系統交給人的資料。

人資部提供員工名單也是交接，但範例的做法是管理員收到名單後手動建帳號。對照範例〈3.4〉和〈13.1〉，就知道「與人資系統同步」仍在本次系統範圍之外。

## 二、把資料來源和去向寫明 🔵 期末必讀

範例的來源是當日訪客總覽。哪些人會出現在總覽，由範例〈9.3〉的 FR-25 決定，包括今日預約中或已取消的預約、今日報到或離廠的來訪，以及仍在廠的來訪。已經報到的預約以來訪紀錄列出一次。輸出內容與畫面使用同一份總覽，才能避免管理員下載的名單和眼前看到的不同。

檔案由管理員留存，主管要看當日狀況時可以再匯出。範例〈5.3〉的老師附註另外提醒，CSV 有姓名、公司與手機，檔案離開系統後仍是個人資料。若設計需要規定存放位置、可看的人與保留期限，要另向工廠確認。

## 三、照範例回答五個問題 🔵 期末必讀

| 問題 | CR-03-2 的答案 | 查範例哪裡 |
|---|---|---|
| 資料從哪來 | 當日總覽讀取預約、來訪、訪客、員工、訪客證與隨行人員資料 | 〈9.3〉、〈16.3〉 |
| 交給誰 | 管理員留存，主管需要時提供 | 〈11.3〉、〈13.3〉 |
| 檔案有哪些欄位 | 依序列出狀態、類別、姓名、公司、手機、受訪員工、部門、分機、預計到達時間、報到時間、離廠時間、訪客證 | 〈11.3〉 |
| 何時、由誰匯出 | 管理員下班前按「匯出 CSV」留存，主管臨時需要時也可匯出 | 〈11.3〉 |
| 失敗時怎麼辦 | 匯出失敗先列印總覽。若總覽也出錯，先用來訪紀錄查詢和在廠清單整理名單 | 〈11.3〉、〈15.3〉 |

準備自己的報告時，先用提案書決定這五件事。寫到「有哪些欄位」時，用實際欄名和順序，讓測試的人可以一欄一欄核對。

## 四、把檔案欄位對回資料 🔵 期末必讀

有些欄位是直接取值，有些需要查另一張表，也有些要依規則算出來。範例〈11.3〉的總覽欄位表和 CSV 格式表可以一起讀。

| 匯出內容 | 怎麼從資料取得 |
|---|---|
| 狀態 | 依 BR-08，用預約日期與狀態、來訪的報到與離廠時間判斷 |
| 類別 | 主訪客填「訪客」，隨行列填「隨行」 |
| 姓名 | 預約列取 `appointments.visitor_name`，來訪列取 `visitors.name`，隨行列取 `visit_companions.name` |
| 受訪員工 | 用預約或來訪裡的員工編號找到 `employees.name`，檔案顯示姓名 |
| 訪客證 | 依來訪所連結的訪客證取出證號，例如 `V-03` |

同一欄可能隨列的種類改變來源。例如，有預約且已報到的訪客以來訪列顯示，預計到達時間仍取自預約，報到時間則取自來訪。沒有預約的現場登記，預計到達時間留空。

## 五、決定一列代表什麼 🔵 期末必讀

範例的 CSV 通常一人一列。主訪客帶 2 位已登記姓名的隨行人員，檔案就有 3 列。兩列隨行者沿用主訪客的公司、受訪員工與訪客證等資料，姓名填各自的名字，手機留空。列的順序要和畫面相同。

舊紀錄只有隨行人數時，範例〈14.3〉決定保留人數。依〈11.3〉，主訪客仍有一列，另加一列「隨行」，姓名欄填「（未記錄姓名，共 N 人）」。例如舊紀錄記了 2 位隨行者，這一列代表 2 人，計算人數時要看這個數字。

以 TC-14 使用的舊來訪紀錄為例，下面節錄匯出檔的前 3 欄。第一列是欄名，接下來是主訪客與隨行人員的資料。

```csv
"狀態","類別","姓名"
"在廠（非今日報到）","訪客","陳俊宏"
"在廠（非今日報到）","隨行","（未記錄姓名，共 1 人）"
```

## 六、寫清楚檔名和編碼 🔵 期末必讀

範例檔名為 `當日訪客總覽_YYYYMMDD_HHMM.csv`，日期和時分都是匯出當下的時間。文字編碼（Character Encoding）決定文字如何存進檔案。範例要求 [UTF-8](https://zh.wikipedia.org/wiki/UTF-8)（Unicode Transformation Format, 8-bit），檔首加上位元組順序標記（Byte Order Mark, BOM），幫助 Excel 辨識編碼。NFR-08 把「用 Excel 直接開啟時中文可讀」列成正式需求。

CSV 用半形逗號分欄。如果資料本身包含半形逗號，例如公司名稱中的 `, Ltd.`，須以雙引號包住欄位，讀取時才不會誤切成兩欄。

## 七、拿檔案規格去驗收 🔵 期末必讀

範例〈12.3〉的 TC-14 從總覽下載檔案，在 Excel 檢查檔名、中文、列的內容和順序，以及舊隨行資料的顯示。TC-15 驗證登記 2 位隨行人員後，匯出檔會多出對應的 2 列。TC-17 確認接待員即使直接開啟網址，也不能查看總覽或匯出。

> **延伸閱讀**：怎麼把檔案規格連回變更、畫面及測試，見[「系統設計規格與追溯」](13-Design-Specification.md)〈三、3.4〉。

## 八、期末第 11 項怎麼寫匯出或匯入 🔵 期末必讀

依自己的提案，交代誰操作、檔案給誰或從哪裡來、欄位順序、每列代表什麼、檔名、編碼，以及缺值或失敗怎麼處理。再用一筆主資料和一筆例外資料走過規格。例如，CR-03 的一筆例外資料是「有隨行人數、無姓名的舊來訪紀錄」。

提案若要求匯入，資料方向相反。寫清楚每欄要進哪張表、哪個欄位，遇到重複或格式錯誤時是退回整份檔案，還是只略過錯誤列。決定後，讓操作說明與測試案例使用同一套規則。

## 九、補充：兩套系統如何交換資料

### 9.1 先找資料在哪裡跨系統

從架構圖找外部連線，從活動圖找何時收送資料，再到資料字典核對欄位來源。若把與人資系統同步納入訪客系統，就要多決定誰先發起。人資系統送過來叫推送（Push），訪客系統定時去取叫拉取（Pull）。也要決定是變動時立即更新、每天固定一批，還是有人按按鈕才傳。

遇到自動交換失敗時，要有人知道、原資料能保留，並有人負責補送。以條件式的人資同步為例，可以保留上一次成功取得的名單，在畫面顯示時間，失敗時通知資訊單位。還要決定人資的「留職停薪」對應到訪客系統的哪一種員工狀態。

### 9.2 檔案、資料庫與 Web 服務

| 方式 | 做法 | 要先確認的事 |
|---|---|---|
| 檔案交換 | 一邊輸出檔案，另一邊在約定的位置讀取 | 檔名、格式、讀取時間、怎麼知道有新檔 |
| 資料庫交換 | 透過雙方約定的資料表讀或寫 | 誰能存取、資料表改版時怎麼同步調整 |
| [Web 服務](https://zh.wikipedia.org/wiki/Web服务)（Web Service） | 一邊提供網路介面，另一邊透過網路要求資料或送出資料 | 網路能否連通、如何驗證身分、失敗時怎麼回應 |

[JavaScript 物件表示法](https://zh.wikipedia.org/wiki/JSON)（JavaScript Object Notation, JSON）能在同一份資料裡放清單。例如，在一筆來訪資料的 `companion_names` 放 2 個姓名。CSV 常用多列來表示這樣的關係。交換時還要核對欄位名稱、單位、日期格式與時區。

### 9.3 讀懂 REST API 的基本規格

應用程式介面（Application Programming Interface, API）規定程式怎麼向另一段程式要求服務。[REST](https://zh.wikipedia.org/wiki/REST)（Representational State Transfer）是一種網路介面的設計風格，通常用網址指出要處理的東西，再用 [HTTP](https://zh.wikipedia.org/wiki/超文本传输协议)（Hypertext Transfer Protocol）的方法表示動作。以下用修改後的訪客系統的內部介面作說明。

| 方法 | 常見用途 | 訪客系統例子 |
|---|---|---|
| GET | 查資料 | `GET /api/visits/7` 取得來訪明細 |
| POST | 新增紀錄或執行動作 | `POST /api/visits` 登記來訪 |
| PUT | 更新紀錄 | `PUT /api/visits/7` 修改來訪明細 |
| DELETE | 刪除紀錄 | 本例的來訪紀錄依 NFR-04 保留，因此沒有刪除操作 |

完整規格會寫網址、方法、輸入資料、成功與失敗的回應、身分驗證與權限。狀態碼可以區分 `200` 成功、`400` 輸入有誤、`401` 尚未登入、`403` 無權限、`404` 找不到資料和 `500` 伺服器出錯。期末繳交範圍見章首所連的報告內容。

## 十、學習重點總結

讀完本章後，你應該能夠理解以下核心概念，並將其應用於工業場域的思考與決策：

**找得出來源與使用者，才能說清楚交換**

範例的管理員從當日總覽取資料，用下載的檔案留存或交給主管。收到員工名單再手動建帳號，仍是人工交接。

**檔案的欄位可以和資料表長得不同**

資料表存員工編號，匯出檔可以顯示姓名。每個欄位都要找得到來源或計算規則。

**先決定一列的意思**

有姓名的隨行人員各占一列。舊資料沒有姓名時，一列可能代表多位隨行者，必須明寫。

**把失敗後的做法寫進規格**

範例分開處理下載失敗與總覽無法查看，分別改用列印或既有的查詢畫面。

**拿實際檔案驗收**

用測試案例確認檔名、編碼、內容、例外資料與權限。檔案能下載只代表其中一步完成。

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

*練習時，可從範例〈11.3〉挑 3 個欄位逐一找資料來源，再用〈12.3〉查看哪個案例會檢查舊資料。*
