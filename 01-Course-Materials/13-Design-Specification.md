# 系統設計規格與追溯

範例的測試資料中，陳俊宏 11 月 2 日進廠後一直沒登記離廠，系統仍把他列為在廠。接待員確認他已離開並補登後，驗收的人要查看清單、來訪明細與訪客證的狀態。這些結果分散在需求、資料、畫面與測試裡，要能沿著同一項變更查得到。

> **前情提要**：本章以[「期末範例報告」](../04-Final-Project-Example-Reports/Final-Phase-Sample-Report.md)〈12〉的測試案例和〈16〉的追溯表為主。下文的「範例〈12.2〉」等編號指該報告，單寫〈四〉等編號指本章。各項要交的內容見[「報告內容」](../00-Course-Introduction/Report-Contents.md)〈2.1 書面應包含的內容〉。

> **期末必讀標記**：標題後加註 🔵 期末必讀 的小節，是期末報告直接會用到的內容。判準與成品的樣子見[「期末範例報告」](../04-Final-Project-Example-Reports/Final-Phase-Sample-Report.md)。未標記的小節仍屬課程範圍，只是期末不會直接產出。

## 一、先看同一項修改在報告裡怎麼接 🔵 期末必讀

系統設計規格（System Design Specification）寫出系統要改成什麼樣子，供實作、驗收和維護的人使用。以範例 CR-02-2 為例，〈5.2〉提出要補登實際離廠時間，〈9.2〉寫下時間檢查與紀錄規則。〈10.2〉和〈11.2〉分別寫資料要存哪裡、在畫面怎麼看。到了〈12.2〉，就能用同一項修改寫出測試案例。

閱讀的人各有任務。開發人員要找到規則與欄位，接待員要知道怎麼做與怎麼驗收，日後維護的人要知道當初為什麼這樣設計。你可以拿這三種問題回頭查，看看報告是否足夠清楚。

## 二、先交代現況，再交代變更 🔵 期末必讀

範例的第一部分有第 1 到 4 項。它把既有系統的角色、流程、功能和資料整理成第二部分可用的對照。例：第一部分的 FR-12 已經有一般離廠。第二部分第 9 項沿用 FR-12 的編號寫修改，把新增的補登離廠另編為 FR-24。

第二部分第 5 到 16 項從修改需求開始，往下寫差異、規格、資料、畫面、驗收和上線準備。最後用第 16 項把每一項變更接回前面的內容。可以比對範例的章節安排，逐項寫法與繳交要求依章首所連的報告內容。

## 三、追溯鏈 🔵 期末必讀

### 3.1 從一項變更一路查到測試 🔵 期末必讀

需求追溯（Requirements Traceability）是從一項變更查到它的流程、資料、畫面與驗收方式，也能從任何一個改動回查它的理由。每個細項各用一列，例如 CR-02-2 一列。範例在「變更」後加「需求」欄，讓讀者可以直接找到修改後的功能需求、非功能需求及業務規則。

### 3.2 讀懂範例的一列 🔵 期末必讀

| 欄位 | 範例〈16.2〉的 CR-02-2 怎麼寫 |
|---|---|
| 變更 | 交班核對未離廠紀錄，補登實際離廠時間與原因，系統記錄補登人 |
| 需求 | FR-12、FR-24、BR-03、BR-04 |
| 流程 | 〈6.2〉離廠與交班核對的補登步驟，〈9.2〉補登離廠的循序圖 |
| 資料 | `visits.check_out_at`、`checkout_recorded_at`、`checkout_reason`、`checkout_by` |
| 畫面 | UI-02 在廠訪客清單、UI-05 來訪明細與修改頁 |
| 驗收 | TC-11 正常補登，TC-12 檢查補登時間不合理或原因空白 |

這一列可往兩個方向讀。從 CR-02-2 往右查，可以確認補登有地方輸入、有欄位保存、有案例驗證。從 UI-05 的「離廠登記時間」往回查，可以找到它是為了保留補登紀錄，也可以找到對應的規格與測試。

### 3.3 欄位不適用時要寫明理由 🔵 期末必讀

範例〈16.1〉的 CR-01-5 把系統搬到廠內伺服器，對應非功能需求 NFR-02。追溯表的流程、資料、畫面欄用「—」，表下說明這一項只改安裝位置。驗收仍有 TC-09，從另一台員工電腦開啟系統並登入。

CR-01-3 要保留現場登記，需求欄就標「FR-05～FR-10（不變）」。這個分支仍要能辦理報到，範例用 TC-07 確認。

### 3.4 匯出檔也是追溯的一部分 🔵 期末必讀

CR-03-2 的資料欄列出當日總覽讀取的 6 張表，畫面欄寫 UI-12 及範例〈11.3〉的 CSV 格式，驗收欄接 TC-14 和 TC-17。意思是要查得到按鈕在哪裡、檔案依什麼格式產生、內容與權限怎麼確認。

> **延伸閱讀**：欄位、檔名、編碼與失敗處理的寫法見[「系統介面與資料交換設計」](11-System-Interface-and-Data-Exchange.md)〈八〉。

## 四、驗收標準與測試案例 🔵 期末必讀

### 4.1 找一項規則，寫出怎麼判斷通過 🔵 期末必讀

[驗收測試](https://zh.wikipedia.org/wiki/验收测试)（Acceptance Testing）由使用者依規格確認系統是否可以接手。先看修改後的需求與業務規則，再寫可以看出對錯的操作。BR-03 要求補登時間晚於報到時間，而且不能晚於補登當下。測試時就要找一筆來訪，輸入不在允許範圍的時間，確認系統會阻止送出。

### 4.2 把測試案例寫到別人做得出來 🔵 期末必讀

下表依範例〈12.2〉的 TC-11 說明各欄怎麼填。

| 欄位 | TC-11 |
|---|---|
| 編號與變更 | TC-11，驗證 CR-02-2 |
| 前置條件 | 示範資料中的陳俊宏在 2026-11-02 報到，尚未登記離廠 |
| 操作步驟 | 對這筆紀錄補登 2026-11-02 17:30 離廠，原因填「受訪人確認當日已離開」 |
| 預期結果 | 在廠清單移除這筆紀錄，明細顯示實際離廠時間、補登人、原因與補登時間，訪客證 V-03 回到可用 |

前置條件要寫到另一個人可以準備同樣的資料與角色。預期結果要寫到能去畫面或紀錄核對。若測試的是權限或錯誤輸入，還要寫下系統怎麼回應，以及原紀錄是否會改動。

### 4.3 分開測成功、邊界和不允許的操作 🔵 期末必讀

範例 TC-11 測成功補登。TC-12 試補登時間早於報到、晚於現在、原因空白，確認系統會顯示訊息且資料不變。其他變更也有相同做法，例如 TC-06 試對同一預約再次報到，TC-16 試輸入 21 位隨行人員，TC-17 試由接待員直接開啟管理員才可用的功能。

每項變更至少要有一個案例。規格如果有上下限、狀態或權限，寫出能確認這些條件的案例。例如，BR-03 寫「晚於報到時間」，要檢查邊界時，可以另外試填與報到完全相同的時間。

### 4.4 寫下哪些結果都對才能上線 🔵 期末必讀

範例〈12〉要求 TC-01 到 TC-17 全數通過，還要再跑一次沒修改的既有功能，確認操作結果和修改前相同。這類檢查叫[回歸測試](https://zh.wikipedia.org/wiki/回归测试)（Regression Testing），用來抓修改造成的其他功能故障。範例再把測試案例用於〈15〉的切換前演練。

## 五、用範例檢查前後是否一致 🔵 期末必讀

### 5.1 用同一個詞表示同一種狀態 🔵 期末必讀

範例的預約狀態有「已預約」「已報到」「已取消」，資料字典各有一個值。BR-01 另外規定，預約日期已過且仍是「已預約」時，畫面顯示「未到」。因此畫面上的「未到」能查回業務規則，不需要再加一個儲存值。把活動圖、畫面、資料字典與業務規則放在一起，就能看出同一個詞是否有相同意思。

### 5.2 確認資料、畫面與測試描述相同情況 🔵 期末必讀

範例〈14.3〉保留舊隨行人數。〈11.3〉規定舊紀錄在總覽與檔案顯示「未記錄姓名」，TC-14 再檢查這個結果。用同一筆舊紀錄核對這三處，比只看欄位名稱更容易找出矛盾。

## 六、把決定和還要等的答案寫開 🔵 期末必讀

範例〈5.3〉用「問題、決議、理由」記錄小組能決定的事。例如，預約可能沒人來，現場來訪也可能沒有預約，因此拆成 `appointments` 與 `visits` 兩張表。這個決定讓未報到的預約不會算進來訪，但報到時要連結兩筆紀錄，還要符合一筆預約最多連結一筆來訪的規則。

範例〈5.4〉的 O-01 要等資訊單位確認能否提供伺服器並負責備份。欄位寫清楚確認對象、期限、如果條件不成立會卡住哪些變更。範例寫在工廠簽核前確認，並指出 CR-01-5 若因此延後，員工登錄預約和從預約報到也要延後。

## 七、補充：讓交接的人找得到原因與版本

有些決定日後難改，例如要不要拆表、要不要把可計算的資料另外存下來。可以把原有的決議再展開，寫出當時的條件、考慮過的方案、理由與代價。選擇加狀態機圖等材料時，也可以在追溯表寫出圖的位置，讓讀者知道它用在哪裡。

共筆時可以在版本紀錄標上日期、修改人和改動內容。需要找某個規則何時改的，先查版本或分工紀錄。繳交的檔案格式、命名與上傳方式見[「報告規範」](../00-Course-Introduction/Report-Rules.md)。

## 八、補充：交件前請一位組員反向查一次

| 起點 | 要查什麼 |
|---|---|
| 第 5 項的一項變更 | 第 16 項能否查到規格、受影響的流程與驗收案例 |
| 第 6 項新增或改變的步驟 | 第 9 項是否有對應規則；若改變作業方式，第 13 項是否有作業安排 |
| 第 10 項新增或改了意思的欄位 | 資料怎麼進入系統、畫面怎麼用，以及第 14 項怎麼處理舊紀錄 |
| 第 11 項的畫面或匯出欄位 | 找不找得到資料字典或推導規則，有沒有對應變更 |
| 第 12 項的一個測試 | 另一位組員能不能準備資料、照步驟做、判斷通過與否 |

請一位沒寫這段的組員用這張表讀一次。若他找不到一條規則或讀不清楚圖上的字，就先補對應位置或改善圖的可讀性。

## 九、學習重點總結

讀完本章後，你應該能夠理解以下核心概念，並將其應用於工業場域的思考與決策：

**先對照現況，再說清楚改了什麼**

範例保留一般離廠的 FR-12，另外新增 FR-24 補登離廠，讀者可以分辨兩條流程。

**每項變更都要接到驗收**

追溯表從變更連到流程、資料、畫面與測試。沒有畫面可對應的伺服器變更，也可以用另一台電腦登入來驗收。

**讓測試的人知道要看哪個結果**

「補登成功」可以拆成清單移除、明細時間正確、訪客證可用等可查的結果。

**讓同一筆資料在各處的意思一致**

用同一筆舊來訪核對資料轉換、畫面與匯出，或用同一個預約狀態查規格和資料字典。

**把原因和待確認事項留給接手的人**

小組能做的設計決定寫下理由。需要工廠回覆的事項寫明誰要確認、何時確認及影響。

## 參考文獻

- Brooks, F. P. (1995). *The mythical man-month: Essays on software engineering* (Anniversary ed.). Addison-Wesley.
- Clements, P., Bachmann, F., Bass, L., Garlan, D., Ivers, J., Little, R., Merson, P., Nord, R., & Stafford, J. (2010). *Documenting software architectures: Views and beyond* (2nd ed.). Addison-Wesley.
- Dennis, A., Wixom, B. H., & Roth, R. M. (2018). *Systems analysis and design* (7th ed.). Wiley.
- Gotel, O. C. Z., & Finkelstein, A. C. W. (1994). An analysis of the requirements traceability problem. In *Proceedings of the IEEE International Conference on Requirements Engineering* (pp. 94–101). IEEE. https://doi.org/10.1109/ICRE.1994.292398
- Hull, E., Jackson, K., & Dick, J. (2017). *Requirements engineering* (4th ed.). Springer. https://doi.org/10.1007/978-3-319-61073-3
- Institute of Electrical and Electronics Engineers. (1998). *IEEE recommended practice for software requirements specifications* (IEEE Std 830-1998). IEEE. https://doi.org/10.1109/IEEESTD.1998.88286
- Institute of Electrical and Electronics Engineers. (2009). *IEEE standard for information technology—Systems design—Software design descriptions* (IEEE Std 1016-2009). IEEE. https://doi.org/10.1109/IEEESTD.2009.5167255
- International Organization for Standardization. (2011). *ISO/IEC/IEEE 42010:2011 — Systems and software engineering: Architecture description*. ISO.
- Kendall, K. E., & Kendall, J. E. (2019). *Systems analysis and design* (10th ed.). Pearson.
- Nuseibeh, B., & Easterbrook, S. (2000). Requirements engineering: A roadmap. In *Proceedings of the Conference on the Future of Software Engineering* (pp. 35–46). ACM. https://doi.org/10.1145/336512.336523
- Parnas, D. L., & Clements, P. C. (1986). A rational design process: How and why to fake it. *IEEE Transactions on Software Engineering*, *SE-12*(2), 251–257. https://doi.org/10.1109/TSE.1986.6312940
- Pressman, R. S., & Maxim, B. R. (2020). *Software engineering: A practitioner's approach* (9th ed.). McGraw-Hill.
- Ramesh, B., & Jarke, M. (2001). Toward reference models for requirements traceability. *IEEE Transactions on Software Engineering*, *27*(1), 58–93. https://doi.org/10.1109/32.895989
- Robertson, S., & Robertson, J. (2012). *Mastering the requirements process: Getting requirements right* (3rd ed.). Addison-Wesley.
- Rüping, A. (2003). *Agile documentation: A pattern guide to producing lightweight documents for software projects*. Wiley.
- Satzinger, J. W., Jackson, R. B., & Burd, S. D. (2016). *Systems analysis and design in a changing world* (7th ed.). Cengage Learning.
- Sommerville, I. (2016). *Software engineering* (10th ed.). Pearson.
- Whitten, J. L., & Bentley, L. D. (2007). *Systems analysis and design methods* (7th ed.). McGraw-Hill.
- Wiegers, K., & Beatty, J. (2013). *Software requirements* (3rd ed.). Microsoft Press.
- Yourdon, E. (1989). *Modern structured analysis*. Yourdon Press.

---

*練習時，可把範例的 CR-02-2 或 CR-03-2 交給另一位組員，請他只用報告找出規格、畫面、資料與測試，並說明會怎麼判斷通過。*
