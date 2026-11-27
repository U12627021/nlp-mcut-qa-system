# 資料前處理報告 (Data Preparation Report)

> 期中評量 · NLP 自然語言處理 115-S1
> 填寫方式：請把所有「（ ）」與 `___` 替換成你自己的內容，並刪除 `>` 開頭的說明文字。

- **學號 / 姓名**：張馨勻
- **專案名稱**：nlp-mcut-qa-system
- **完成的任務**：- [ ] 1-A 頁首頁尾清除　- [ ] 1-B 雙語標題合併　- [ ] 1-C 雙語條文合併

---

## 1. 資料集概覽 (Dataset Overview)

> 數字來源：`01_Data_Ingestion.ipynb` 第 2 節 (掃描 PDF) 與第 5 節 (批次處理) 的輸出。

| 類別 (Cluster) | PDF 數量 | 清洗前 chunk 數 | 清洗後 chunk 數 |
|Academic_Affairs|3|96|64|
|Library_Information|3|248|209|
|Student_Affairs|3|66|54|
| **合計** |9|410|327|

**問題 (2–3 句)：** 清洗後 chunk 數量變少了多少？是哪個任務造成的？有沒有哪個任務**不影響** chunk 數量？為什麼？

清洗後的Chunk數量從410減少到327個，總共減少了83個，約20.2%。
主要原因是任務1-B把相鄰的雙語標題合併，減少了原本被分開切割的 Chunk。
任務1-A主要移除重複的頁首頁尾文字，通常不會影響 Chunk 數量，因為切塊是依照標題邊界，不是文字長度進行。

> 提示：chunk 是用什麼規則切開的？請看 notebook 第 5 節的 `chunking_regex`。

___

## 2. 清洗步驟 (Cleaning Steps)

> **截圖來源：** `data/interim/<類別>/` 中的 `raw_*.md` (清洗前) 與 `cleaned_*.md` (清洗後)，也就是批次處理存下的**真實檔案**。
>
> **[重要] 不可使用 notebook 中的範例。** notebook 任務 1-A、1-B、1-C 的測試文字 (第二十一條、明志科技大學 / Ming Chi University of Technology、第十五條 / Article 15) **不能**作為你的截圖。請在真實檔案中**另找一處**，可以是其他 PDF 的檔案。使用範例的截圖**不給分**。
>
> **截圖方法 (VS Code 比較檢視)：**
> 1. 在檔案總管對 `raw_<檔名>.md` 按右鍵 → **Select for Compare**。
> 2. 對同一份文件的 `cleaned_<檔名>.md` 按右鍵 → **Compare with Selected**。
> 3. 左右並排顯示，紅色 = 刪除，綠色 = 新增或修改。按 `Ctrl + F` 搜尋，找到該任務造成的變更。
> 4. 每個任務截**一張**圖，存到 `reports/figures/`，**檔名必須完全相同** (否則圖片不會顯示)：
>    * 任務 1-A → `1a_compare.png`
>    * 任務 1-B → `1b_compare.png`
>    * 任務 1-C → `1c_compare.png`

### 2.1 任務 1-A：頁首頁尾溢出清除

- 檔名：A232020018_大學部學則.md　搜尋的文字：## 大學部學則
- 截圖 (存為 `reports/figures/1a_compare.png`)：![1-A](reports/figures/1a_compare.png)
- 改變了什麼：在第二十一條附近，原本中英文條文連接在一起，清洗後被拆成不同段落，但「大學部學則」標題仍出現在條文中間，顯示重複頁首可能沒有被正確清除。
- 這對之後的問答檢索有什麼幫助：移除重複頁首可以避免條文被不相關的標題打斷，讓切塊內容更完整，提升問答系統找到正確條文的機會。
- 這個任務有沒有**改錯**的地方 (把不該改的也改了)？若有，寫出檔名與搜尋的文字；若沒有，寫「沒有發現」：沒有發現

### 2.2 任務 1-B：雙語標題合併

- 檔名：A232020018_大學部學則.md　搜尋的文字：第一篇 總則
- 截圖 (存為 `reports/figures/1b_compare.png`)：![1-B](reports/figures/1b_compare.png)
- 改變了什麼：原本同一行的中英文標題「第一篇 總則 / Part 1 General Provisions」，在清洗後被拆成兩個獨立的 Markdown 標題，沒有達到雙語標題合併的預期效果。
- 這對之後的問答檢索有什麼幫助：如果中英文標題能正確合併，就可以讓同一章節的中文與英文資訊保持關聯，減少切塊時被拆成不同段落的情況，有助於跨語言檢索。
- 這個任務有沒有**改錯**的地方 (把不該改的也改了)？若有，寫出檔名與搜尋的文字；若沒有，寫「沒有發現」：有。A232020018_大學部學則.md 中的 第一篇 總則 / Part 1 General Provisions 被拆成兩個標題，可能造成不必要的切塊。

### 2.3 任務 1-C：雙語條文合併

- 檔名：A232020018_大學部學則.md　搜尋的文字：第二條
- 截圖 (存為 `reports/figures/1c_compare.png`)：![1-C](reports/figures/1c_compare.png)
- 改變了什麼：原本第二條的中文內容與英文翻譯連在同一段，清洗後分成中文條文及英文條文兩個段落，讓兩種語言的內容更容易辨識，但沒有維持在同一個段落內。
- 這對之後的問答檢索有什麼幫助：中英文條文若能保留對應關係，可以讓使用者以中文或英文提問時找到同一條規定，避免因為切塊而遺失另一種語言的資訊。
- 這個任務有沒有**改錯**的地方 (把不該改的也改了)？若有，寫出檔名與搜尋的文字；若沒有，寫「沒有發現」：沒有發現

## 3. 評估指標與 AI 解讀查證 (Metrics & Verifying the AI's Interpretation)

### 3.1 指標數據表

> 數字來源：專案根目錄的 `metrics.json`。[1]、[2] 必填；[3]、[4] 選填。
> 「參考值」由老師在課堂上公布 (完成全部任務的結果)。

| 指標 | Raw | Cleaned (你的) | Cleaned (參考值) |
|---|---|---|---|
| [1] 中位數長度 Median Length |205|297|270.5|
| [2] 拓撲錨定率 TAR |1.0|1.0|1.0|
| [3] 深度變異量 SDV (選填) |0.0|0.0|0.0|
| [4] 中位數資訊熵 Entropy (選填) |4.720|5.138|5.062|

> **儀表板截圖：** 你自己的 `01_Data_Ingestion.ipynb` **第 6 節**輸出的 4 拼圖儀表板 (第 8 週執行並保留的輸出)。截圖後存為 `reports/figures/dashboard.png`。第 3.2 節也會用到這張截圖。

![dashboard](reports/figures/dashboard.png)

你的 Cleaned 結果與參考值一致嗎？若一致，寫「一致」；若不一致，找出原因。（1 句）
不完全一致，中位數長度及資訊熵略有差異，可能與文件清洗及切塊結果不同有關，需進一步檢查。

___

### 3.2 AI 的解讀

> 把第 3.1 節的儀表板截圖 (`dashboard.png`) 交給 AI，請它解讀結果。將 AI 的回答**完整貼在這裡**，並註明使用的 AI 工具。

- 使用的 AI 工具：ChatGPT

```text
根據 Data Ingestion Empirical Evaluation 四拼圖儀表板，可以從以下四個面向分析資料清洗前後的差異。

[1] 形態可行性（Morphological Viability）
Cleaned 的中位數長度約為 297 字元，Raw 約為 205 字元，顯示清洗後的 chunk 整體較長。這可能是因為部分不必要的標題或切分點被處理，使原本分散的內容合併。兩組資料都有超過 10,000 字元的離群值，表示仍存在過長的 chunk，後續需要檢查。

[2] 拓撲錨定率（Topological Anchoring Ratio, TAR）
Cleaned 與 Raw 的 TAR 都是 1.0，代表依照目前的指標計算方式，兩組資料的 chunk 都具有可辨識的結構錨點。清洗後並沒有讓這項指標下降，但也不能只憑 TAR = 1.0 就認定所有標題及條文結構都完全正確。

[3] 結構深度比較（Structural Depth）
圖表顯示 chunk 主要集中在 Markdown 第二層標題（##），Raw 約 410 個，Cleaned 約 327 個，清洗後減少 83 個，約 20.2%。這表示清洗流程改變了文件的切塊數量，但不能單憑數量減少就認定品質一定提升，仍需要檢查是否發生不合理的合併或拆分。

[4] 夏農資訊熵（Shannon Information Entropy）
Cleaned 的中位數資訊熵約為 5.138，Raw 約為 4.720，表示清洗後 chunk 的字元分布整體較多樣化。這可能與重複文字減少或內容重新分組有關，但資訊熵較高不一定代表語意品質較好。圖中兩組仍存在低資訊熵離群值，值得進一步檢查是否包含大量重複文字或表格內容。

整體而言，清洗後的 chunk 數量減少、中位數長度增加、資訊熵上升，而 TAR 維持不變。這些結果顯示清洗流程確實改變了資料的結構與分布，但仍有過長 chunk、低資訊熵 chunk，以及可能的標題處理錯誤，因此不能只依賴統計指標判定清洗完全成功。
```

### 3.3 你的查證 (至少兩點)

> 挑 AI 說得最肯定的兩句話，回到你的檔案或程式中找證據：它說的是真的嗎？

**查證 1**
- AI 的說法：清洗後的 chunk 中位數長度從 205 字元增加到 297 字元。
- 我查了什麼 (哪個檔案、哪個 chunk、哪段程式)：專案根目錄的 metrics.json，檢查 Morphology_Median_Length 指標中的 Raw 與 Cleaned 數值。
- 結論：正確 因為Raw = 205.0、Cleaned = 297.0，與 AI 的描述一致。但這只能證明中位數長度增加，不能直接證明所有 chunk 的品質都提升。

**查證 2**
- AI 的說法：清洗後的 chunk 數量從 410 個減少到 327 個，減少 83 個，約 20.2%。
- 我查了什麼：notebooks/01_Data_Ingestion.ipynb 中依照 chunking_regex 分割 Markdown 的統計程式，確認三個資料類別的 Raw 與 Cleaned chunk 數量：Academic_Affairs（96 → 64）、Library_Information（248 → 209）、Student_Affairs（66 → 54）。
- 結論：正確 因為 Raw 總數為 410、Cleaned 總數為 327，差距為 83，減少比例約為 20.24%。不過，chunk 數量減少不一定表示切塊品質改善，仍需要檢查實際內容。

### 3.4 實際證據：你被指定的 chunk

> 執行 `09_midterm_chunks.ipynb`：填入你的學號與老師在課堂上公布的 SEED，按 Run All。
> 每位同學拿到的 chunk 不同。請**連同驗證碼**一起填入。
> 程式只顯示前 400 字元的預覽。請在 VS Code 打開程式列出的**閱讀用檔案** (`data/interim/` 中的 `cleaned_*.md`，與 JSON 內容相同但有正常換行)，按 `Ctrl + G` 輸入程式給的**行號** (或按 `Ctrl + F` 搜尋「搜尋用」文字)，從該行讀到下一個 `## ` 標題為止，就是**完整**的 chunk。

- **SEED**：1106

**(a) 很長的 chunk**
- 資料檔 (JSON)：data/processed/Library_Information/cleaned_A271010023_圖書館管理作業規範_processed.json　位置：第99個 (從 0 開始數)　長度：11497字元　驗證碼：6bc29463
- 閱讀用檔案 (`.md`)：data/interim/Library_Information/cleaned_A271010023_圖書館管理作業規範.md從第1174行開始
- 前 3 行內容：
  ```text
  ## 1. Reader Account Login
- (1) Faculty members and students who are subject to the school-leaving procedure may use their identification cards issued by this School as library passes. Those who do not have the identification cards issued by this School shall use their own identity cards as library passes. Families of faculty and staff may borrow books by using the employee's identification card issued by this School and the family member's own identity card.
- (2) Those with the following identities who apply for borrowing books shall fill out the "Non-Full-Time Faculty Borrowing Service Application Form" during the two periods of February through July and August through January each year when the procedures of borrowing books are available, and have it signed by the relevant division supervisor of the School before applying for borrowing books at the library, as well as using the applicant's identity card as a library pass.
  ```
- 這是什麼樣的文字？為什麼會這麼長？
這段是圖書館管理作業規範中有關讀者帳號登入與借閱資格的英文規定，包含教職員、學生及其他身分讀者的證件使用與申請程序。此 chunk 長達 11,497 字元，可能是因為同一個 Markdown 標題下包含多項條文，而切塊程式未進一步依條款或長度拆分，導致大量內容集中在同一個 chunk。
- 之後做問答檢索時，這麼長的 chunk 可能造成什麼問題？
過長的 chunk 可能包含多個不同主題，使檢索時難以精準定位使用者真正需要的規定，也可能增加向量嵌入與語言模型處理的成本。若超過模型的輸入長度限制，部分內容甚至可能被截斷，影響問答結果的完整性與準確性。

**(b) 資訊熵很低的 chunk**
- 資料檔 (JSON)：data/processed/Library_Information/cleaned_A271010023_圖書館管理作業規範_processed.json位置：第142個 (從 0 開始數)　資訊熵：1.21　驗證碼：a77ef28f
- 閱讀用檔案 (`.md`)：data/interim/Library_Information/cleaned_A271010023_圖書館管理作業規範.md從第1748行開始
- 內容：
  ```text
  ## Attachment 5 / Comparison Table of Unit Recommendation Points in Database

|              |              | Number of Databases Recommended by X Unit - 1 2 | Number of Databases Recommended by X Unit - 3 | Number of Databases Recommended by X Unit - 4 | Number of Databases Recommended by X Unit - 5 | Number of Databases Recommended by X Unit - 6 | Number of Databases Recommended by X Unit - 7 | Number of Databases Recommended by X Unit - 8 | Number of Databases Recommended by X Unit - 9 | Number of Databases Recommended by X Unit - 10 | Number of Databases Recommended by X Unit - 11 | Number of Databases Recommended by X Unit - 12 | Number of Databases Recommended by X Unit | Number of Databases Recommended by X Unit - 13 | Number of Databases Recommended by X Unit - 14 | Number of Databases Recommended by X Unit - 15 |
  ```
- 為什麼它的資訊熵這麼低？它對問答檢索有用嗎？
這個 chunk 包含大量重複的表格欄位名稱，因此資訊熵偏低。它對問答檢索仍有用，但表格過長且重複，可能影響搜尋準確度，建議整理欄位並適當切分。

## 4. 一個尚未解決的問題 (One Remaining Problem)

> 打開 `data/interim/` 中任一個 `cleaned_*.md` (與 `data/processed/` 的 JSON 內容相同，但有正常換行，比較好讀)，找出一個清洗後**仍然有問題**的 chunk。
> 每個 chunk 從一個 `## ` 標題開始，到下一個 `## ` 標題之前結束。
> 例如：只有標題沒有內文、表格亂掉、中英文沒有對齊、還有殘留的頁首頁尾、斷行造成的多餘空白，或是**清洗造成的錯誤** (誤合併、誤刪除)。
> **不可**使用第 3.4 節的兩個 chunk。

- **檔名** (`cleaned_*.md`)：cleaned_A232020018_大學部學則.md　**從第212行開始** (VS Code 左側的行號)　**標題**：## 第一篇 總則 / Part 1 General Provisions
- **我是怎麼找到的** (例如：搜尋了什麼、看了哪個檔案)：在 VS Code 搜尋「第一篇 總則」，檢查清洗後的 Markdown 內容時發現。
- **問題 chunk (貼上部分內容)**：

```text
## 第一篇 總則 / Part 1 General Provisions

<!-- formula-not-decoded -->

- Article 1 The Academic Regulations for Undergraduate Studies
```

- **問題是什麼**：出現 formula-not-decoded，表示部分內容未成功解析。
- **可能的原因** (PDF 本身？Docling 轉換？清洗的正則表示式？切塊規則？)：Docling 轉換 PDF 時，可能將部分文字或格式誤判為公式。
- **具體的修正方法** (例如：一條規則、一個正則表示式的構想、長度上限)：檢查原始 PDF，補回遺失的內容，並移除無用的錯誤標記。
- **對問答檢索的影響**：可能造成資訊遺漏，影響搜尋結果的完整性。

## 5. AI 協作 (AI Collaboration)

- 本次作業的 AI 協作紀錄請見 [`AI_USAGE.md`](AI_USAGE.md) 的「Week 04 / 08」與「Week 09」段落。
- AI 對儀表板的解讀與我的查證，請見 [`DATA_REPORT.md`](DATA_REPORT.md) 第 3.2–3.3 節。
- 一句話：查證後，我發現 AI 的解讀大致符合數據，但不能只看統計結果，還需要檢查實際內容，才能確認資料清洗是否正確。
- 這次使用 AI 最大的收穫或教訓是學會不能完全相信 AI 的判斷。例如 AI 一開始把雙語標題拆開誤認為合併成功，後來透過 VS Code 比較清洗前後的檔案，才發現實際問題。因此我學到 AI 的分析仍需要用原始資料查證。