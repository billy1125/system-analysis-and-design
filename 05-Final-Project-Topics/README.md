# 期末題目

這裡放期末小組報告（系統分析與修改建議）的五個題目。每題是一套工廠正在用的管理系統，加一份修改需求提案書。各組做哪一題，上課當場公開抽籤決定。

要交的 16 項內容與範例報告見[報告內容](../00-Course-Introduction/Report-Contents.md)〈二、期末小組報告〉，抽籤方式見[SAD 課程介紹](../00-Course-Introduction/Course-Introduction.md)〈題目怎麼分配〉。

## 一、這些文件不會給你什麼

**不給既有系統的分析結果，也不給修改後的資料表、畫面與測試案例。**

系統的畫面、程式和資料庫都在，但流程圖、功能需求清單、ERD 和資料字典要你自己從系統整理出來，這是第一部分。修改後長什麼樣，是第二部分。

提案書每項修改需求的最後都有〈待小組決議的問題〉，只列出要決定什麼，**不告訴你該選哪個**。你們選了什麼、為什麼這樣選，就是第二部分〈修改需求整理〉的核心。

## 二、五個題目一覽

| 題目 | 領域 | 既有系統 | 修改需求提案書 | 修改需求 | 情境模擬小遊戲 |
|---|---|---|---|---|---|
| 品質異常回報管理系統 | 品質管理 | [SAD-Quality](Example-Systems/SAD-Quality/README.md) | [修改需求提案書](Change-Proposals/Quality-System-Change-Proposal.md) | CR-01 對策確認與退回 | [《毛邊又回來了》](https://billy1125.github.io/system-analysis-and-design/05-Final-Project-Topics/Example-Systems-Games/quality-game/index.html) |
| 倉庫盤點管理系統 | 物料與倉儲 | [SAD-Inventory](Example-Systems/SAD-Inventory/README.md) | [修改需求提案書](Change-Proposals/Inventory-System-Change-Proposal.md) | CR-01 覆盤與差異核准 | [《帳上說有幾個》](https://billy1125.github.io/system-analysis-and-design/05-Final-Project-Topics/Example-Systems-Games/inventory-game/index.html) |
| 設備保養紀錄管理系統 | 設備維護 | [SAD-Maintenance](Example-Systems/SAD-Maintenance/README.md) | [修改需求提案書](Change-Proposals/Maintenance-System-Change-Proposal.md) | CR-01 年度保養計畫與逾期紀錄 | [《下次保養是哪天》](https://billy1125.github.io/system-analysis-and-design/05-Final-Project-Topics/Example-Systems-Games/maintenance-game/index.html) |
| 員工教育訓練紀錄系統 | 人力資源與工安 | [SAD-Training](Example-Systems/SAD-Training/README.md) | [修改需求提案書](Change-Proposals/Training-System-Change-Proposal.md) | CR-01 應受訓與到期追蹤 | [《誰上過這堂課》](https://billy1125.github.io/system-analysis-and-design/05-Final-Project-Topics/Example-Systems-Games/training-game/index.html) |
| 工單分派管理系統 | 生產管理 | [SAD-Work-Order](Example-Systems/SAD-Work-Order/README.md) | [修改需求提案書](Change-Proposals/Work-Order-System-Change-Proposal.md) | CR-01 分批報工與工時 | [《這張單做到哪》](https://billy1125.github.io/system-analysis-and-design/05-Final-Project-Topics/Example-Systems-Games/workorder-game/index.html) |
| 工廠訪客進出登記系統 **（上課用範例，不列入抽籤）** | 廠區門禁 | [SAD-Visitor](Example-Systems/SAD-Visitor/README.md)（修改後：[SAD-Visitor-Revised](Example-Systems/SAD-Visitor-Revised/README.md)） | [修改需求提案書](Change-Proposals/Visitor-System-Change-Proposal.md) | CR-01 事前來訪預約與受訪員工確認、CR-02 未離廠追蹤、CR-03 當日訪客總覽與匯出 | [《今天誰還在廠》](https://billy1125.github.io/system-analysis-and-design/05-Final-Project-Topics/Example-Systems-Games/visitor-game/index.html) |

五題的領域不同，修改需求也刻意錯開，所以不會有兩組交出結構一樣的報告。

**五題的共同點**：每套最多 5 張資料表、2–3 個角色；畫面用 HTML + CSS + JavaScript，由一支 Node.js 小程式讀寫 SQLite 資料庫檔，在自己的電腦上執行。每題的修改需求都會同時改到流程、資料表和畫面。

表格最後一列的工廠訪客進出登記系統是上課與範例報告用的示範系統，不在五題之中，也不抽籤。範例報告的檔案見[報告內容](../00-Course-Introduction/Report-Contents.md)〈範例報告參考〉。

每套系統都有一款網頁小遊戲，讓你先在工作現場的情境裡走一遍，再去操作系統，玩法見[「期末題目的情境模擬小遊戲」](Example-Systems-Games/README.md)。小遊戲只是參考，內容和系統或提案書不一樣時，以系統和提案書為準。

## 三、怎麼用這些文件

| 步驟 | 做什麼 |
|:--:|---|
| 1 | 抽到題目後，先讀提案書，了解系統現況和工廠想改什麼 |
| 2 | 照系統的 `README.md` 安裝啟動，每種角色都登入操作一遍 |
| 3 | 從系統整理出角色、流程、功能需求和資料，寫第一部分 |
| 4 | 回頭細讀修改需求。提案書會說在系統哪裡看得到「原有系統的缺點」，照著操作，確認你看到的是同一個問題 |
| 5 | 把〈待小組決議的問題〉逐條做出決定，再寫第二部分 |

第 2 步不要跳過。沒操作過就動筆，第一部分會寫成想像中的系統，第二部分的影響分析也會對不上。資料玩壞了就重新下載，方法見各系統 `README.md`〈資料玩壞了怎麼辦〉。

## 四、範例報告與報告格式

期末報告怎麼寫，以工廠訪客進出登記系統示範。這套系統不在五題之中，從題目、系統到寫好的報告都有提供，可以一路對照。

**各組只要交期末書面報告。** 下表的文件都是寫報告時的參考，不必另外繳交。如果願意依修改建議把系統實際改出來，可以自己寫程式，也可以和 AI 協作完成，加分方式見[額外投入加分](../00-Course-Introduction/Bonus-Rules.md)。

| 文件 | 說明 |
|---|---|
| [修改需求提案書](Change-Proposals/Visitor-System-Change-Proposal.md) | 範例的題目，格式和你們那一題的提案書相同 |
| [SAD-Visitor](Example-Systems/SAD-Visitor/README.md) | 範例分析的既有系統，先操作一遍再讀報告 |
| [期末範例報告](../04-Final-Project-Example-Reports/Final-Phase-Sample-Report.md) | 寫好的成品，看每一項要寫什麼、寫到多細 |
| [期末報告範本](../04-Final-Project-Example-Reports/Final-Phase-Report-Template.md) | 五題通用的章節骨架。開始寫報告時複製一份，把 `{}` 換成自己的內容 |
| [系統分析完整報告](../04-Final-Project-Example-Reports/Visitor-System-Full-Analysis.md) | 參考用。同一套系統依期中標準的完整分析，和範例報告第一部分對照，看簡要版省了什麼 |
| [SAD-Visitor-Revised](Example-Systems/SAD-Visitor-Revised/README.md) | 參考用。依範例報告的修改建議改完的系統，是系統修改實作加分的示範 |

照範例和範本寫時，注意三件事：

- **範例處理三項修改需求（CR-01～CR-03），各組只有一項。** 分量不會那麼重，範本也不必分成三個小節。
- **範本〈5.3〉的待決問題表，題目已經列好。** 放在你們那一題提案書的〈五、你要交出什麼〉。
- **範例示範的是結構與詳細程度，不是答案。** 範例〈5.3〉的決議只是示範組的選擇，你們那一題要自己決定並寫出理由。

每份文件的完整說明和對應的繳交項目，見[報告內容](../00-Course-Introduction/Report-Contents.md)〈範例報告參考〉。

## 五、你可以怎麼找答案

讀提案書或操作系統時一定會有看不懂的地方，可以從下面五個方向找答案：

1. **從系統本身找。** 每種單據都從開立做到結案，邊做邊記：哪個角色能做什麼、資料在哪個畫面輸入、在哪個畫面看得到。這份筆記就是第一部分的材料。
2. **找真的表單來看。** 五題在現場都有紙本或 Excel 的做法。用 Google 搜尋「異常處理單 範本」「盤點表 範本」「保養紀錄表 範本」「教育訓練簽到表 範本」「工單 範本」，就能看到很多實際表單。拿來和系統畫面比：少了哪些欄位、多了哪些、每一欄誰填、填給誰看。答不出來的，就是要去問人的地方。
3. **找實習過的人問十分鐘。** 例如實習過的大三、大四學長姐，或修過相關課程的同學。問三個問題就好：這件事現在怎麼做、哪一步最常出錯、最麻煩的是什麼。
4. **把 AI 當工業工程專家來問。** 先交代情境再問做法，例如：「你是有十年經驗的工廠品管工程師。一張品質異常單從開立到結案，通常會經過哪些步驟？哪一步最常卡住？」也可以把〈待小組決議的問題〉丟給它，請它比較各種做法的優缺點。但 **AI 給的是一般工廠的做法，不是這一題的答案**，要拿回來和系統、提案書對照，而且你要說得出為什麼採用。
5. **不要讓 AI 替你規劃修改，自己卻說不出理由。** 先弄懂系統現在怎麼運作、這項修改要解決什麼，才看得出 AI 的規劃哪裡不適用這一題。使用 AI 要揭露，規定見[SAD 課程介紹](../00-Course-Introduction/Course-Introduction.md)〈AI 工具使用揭露〉。

找到答案後，用自己的話把〈待小組決議的問題〉重寫一次。寫不出來，就是還沒懂；寫得出來，〈修改需求整理〉就有一半的材料了。

## 六、如果讀完還是不懂

**看不懂很正常。** 這些題目寫的是你還沒進去過的職場。建議照這個順序處理：

| 順序 | 做什麼 |
|:--:|---|
| 1 | 把不懂的地方寫成具體問題。「我不懂盤點」問不出答案；「盤點時倉庫還在出貨，數字要怎麼算」才問得出來 |
| 2 | 問相關課程的老師或實習過的同學。工管系老師都熟悉這些現場流程 |
| 3 | 直接問老師。先照第 1 步整理好問題，說清楚卡在哪裡，不要只說「老師，我都看不懂」 |
| 4 | 請 AI 幫你整理概念，做法和限制見〈五〉第 4、5 點。**你一定要看懂它給的內容**，口頭報告和個人訪談一問就知道懂不懂 |

**看不懂的部分不要先寫再說。** 系統現況理解錯了，後面的修改建議會跟著全錯，訪談時也一問就被發現。

## 七、有幾件事這五題都不要做

下面這些方向會讓報告變成重新設計、演算法或其他領域的專題，偏離「系統分析與修改建議」。期末只要把流程和資料的修改想清楚、寫清楚；這部分沒做好，其他做再多也不會比較高分。

| 不要做 | 為什麼 |
|---|---|
| 把整個系統重新設計 | 期末是照提案書修改既有系統，提案書沒提到的部分保持原樣 |
| 最佳化排程、需求預測、自動補貨演算法 | 光演算法就會佔掉整份報告，但課程評的是分析與修改建議 |
| 影像辨識、AI 自動判定 | 屬於另一個領域，你也沒辦法在報告裡說明它怎麼運作 |
| 複雜成本分析、財務模型 | 效益評估只要列出指標、修改前的估計值和修改後的目標值 |
| 與 ERP（企業資源規劃系統）、MES（製造執行系統）全面整合 | 系統在本機執行，提案書沒要求的串接都不在範圍內 |
| 接感測器、RFID 讀卡機、PLC（生產設備控制器）等硬體訊號 | 五題都假設資料由人工輸入，要接硬體的都不在範圍內 |

---

*這裡只說明題目，不含繳交規定和評分標準。要交什麼見[報告內容](../00-Course-Introduction/Report-Contents.md)，怎麼給分見[報告評量 Rubrics](../00-Course-Introduction/Rubrics.md)，什麼時候交見[報告規範](../00-Course-Introduction/Report-Rules.md)。*
