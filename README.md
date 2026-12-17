# NLP 自然語言處理 (115 S1) - 課程專案

本專案為 NLP 課程開發環境與實作練習區。

---

## 開發者資訊 (Developer Info)
* **學號**：[U12627021]
* **姓名**：[張馨勻]

## 硬體與環境狀態 (Environment Setup)
* **PyTorch 執行環境**：[Windows CPU]

---

## 課程任務清單 (Task Checklist)

### Week 2：開發環境與專案架構初始化
請在完成下列任務後，將 `[ ]` 改為 `[x]`：
- [x] 成功建立 GitHub 帳號並 Clone 本專案至本機端。
- [x] 成功建立 `.venv` 虛擬環境，並透過 `.gitignore` 隱藏底層檔案。
- [x] 成功於虛擬環境內安裝通用套件清單 (`requirements.txt`) 與專屬硬體版本的 PyTorch。
- [x] 更新本 README 文件，填寫學號、姓名與 PyTorch 環境狀態。
- [x] 成功使用 Git 完成 `commit` 並 `push` 同步至 GitHub 雲端。


### Week 4 / 8: Data Ingestion & Topology-Aware Chunking
- [x] **環境建置與版控防護**：更新 `.gitignore` 成功阻擋原始 PDF 與暫存 JSON，並保留 `.keep` 目錄結構。
- [x] **資料擷取與合併**：任務 1-A 頁首頁尾清除、1-B 雙語標題合併、1-C 雙語條文合併 (完成者分別打勾)。
  - [x] 1-A
  - [x] 1-B
  - [x] 1-C
- [x] **結構健全度 (Mechanical Sanity)**：
  - [x] 拓撲錨定率
  - [x] 運用「中位數 (Median)」計算文本長度。
- [x] **語意品質 (Semantic Quality)**：
  - [x] (選修) 成功計算 Shannon Information Entropy (夏農資訊熵)，比較 Cleaned 與 Raw 資料的中位數資訊熵。
- [x] **觀測儀表板與報告**：
  - [x] 成功繪製 4 拼圖資料觀測儀表板 (4-Panel Dashboard)。
  - [x] 成功將核心評估指標匯出為根目錄下的 `metrics.json`。



## Week 10：文字檢索實驗

### 第一節：環境準備

本週開始學習文字檢索技術，準備比較 TF-IDF、BM25 與 Dense Retrieval。

第一節完成內容：
- 執行 `10_setup.ipynb`。
- 安裝文字檢索所需的 Python 套件。
- 準備 BGE 中文語意模型。
- 更新 `requirements.txt`。
- 更新 `.gitignore`，排除不需要上傳的模型檔案。

### 本週新增檔案
- `notebooks/10_setup.ipynb`
- `models/bge-small-zh-v1.5/`（僅保留在本地）



### Week 12: Chunking Strategies & Vector Index

- [x] 依結構切塊：完成 rechunk_v2.py
- [x] 固定長度與重疊切塊
- [x] 建立向量索引
- [x] 完成四種策略的檢索評估

| 策略 | hit@3 | hit@5 |
|---|---|---|
| A 第8週 | 0.75 | 0.79 |
| B 固定長度+重疊 | 0.67 | 0.83 |
| C 依條文(無標題) | 0.67 | 0.83 |
| D 依條文+標題 | 0.71 | 0.88 |

- [x] 完成自訂問題兩題
- [x] 完成三題反思
- [x] 完成800字切塊比較實驗


### Week 13: LLM API Check

- [x] 完成 Groq API Key 申請
- [x] 安裝 openai 與 python-dotenv
- [x] 完成 .env 與 .gitignore 安全設定
- [x] 完成語言模型 API 連線測試
- [x] 完成兩題校規問答測試
- [x] 完成實驗反思
- [x] 產出 week13_api_check.json

實驗結果：兩題問答中一題正確、一題錯誤，正確率為 50%，顯示導入 RAG 的必要性。

### Week 14: RAG Pipeline

- [x] 載入第12週向量索引
- [x] TODO 1：完成檢索 Retrieve
- [x] TODO 2：完成組合提示 Augment
- [x] TODO 3：完成 RAG 問答流程
- [x] 完成11題自動測試
- [x] TODO 4：完成三題自訂問題
- [x] 完成親自查證與三題反思
- [x] 產出 week14_rag_results.json

### 實驗結果

| 評估項目 | 結果 |
|---|---|
| 校規問答正確率 | 5/8 (62.5%) |
| 檢索命中率 | 6/8 (75%) |
| 正確拒答率 | 3/3 (100%) |
| 整體成功率 | 8/11 (72.7%) |
| 自訂題目成功率 | 2/3 (66.7%) |

本週完成 RAG 校規問答系統，透過檢索校規條文與語言模型生成回答，降低模型產生錯誤資訊的風險，並分析檢索與生成階段的錯誤原因。
