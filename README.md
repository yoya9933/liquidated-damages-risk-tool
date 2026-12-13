# 工程違約金風險評估工具

以歷史工程違約金案件資料訓練模型，評估個案的酌減機率、預測准許比例與酌減率，並用 RAG 找出相似案例輔助判斷的 Streamlit 工具。

**功能**：824 件案件搜尋與篩選、現場訓練 Logistic/Ridge/Lasso 模型、逐案風險預測、模型比較、重要特徵與前 5 件 RAG 相似案例、結果 JSON 下載。

**技術**：Python · Streamlit · scikit-learn · RAG 相似案例檢索

> ⚠️ **資料性質聲明：本工具的 824 件案件為 AI 假設標註的展示資料，未經人工逐件驗證，不代表真實判決標註結果；模型輸出與回測僅供展示與方法驗證，不是法律意見，也不能作為個案決策依據。正式判斷須回到原判決全文人工查核，並諮詢合格法律專業人士。**

---


## Streamlit 啟動

在本專案根目錄執行：

```powershell
python -m pip install -r requirements.txt
streamlit run streamlit_app.py
```

開啟：

```text
http://localhost:8501
```

若 8501 port 已被占用，可改用：

```powershell
streamlit run streamlit_app.py --server.port 8518
```

## 專案入口

- Streamlit app：`streamlit_app.py`
- Python 依賴：`requirements.txt`
- 現場訓練輸入：案件標註資料（CSV）
- RAG 相似案例輸入：案件標註資料（CSV）
- Streamlit 驗證腳本：驗證腳本

## 現場訓練

Streamlit 開啟後不會自動訓練模型。請在左側側欄按「現場訓練模型」，app 會直接從 `annotation_workbook_ai_assumed.csv` 產生特徵、切分資料、訓練 Logistic / Ridge / Lasso，並把結果暫存在本次 Streamlit session。

## 內容

- 824 件 AI 假設版高相關案件。
- Streamlit 側欄支援搜尋、年度/切分篩選，以及 2025 測試、2026 最新年度展示快捷鍵。
- 按下現場訓練後，每案顯示酌減機率、預測准許比例與預測酌減率。
- 顯示 Ridge、Lasso、mean baseline 的准許比例比較。
- 顯示重要模型特徵與前 5 件 RAG 相似案例。
- 支援下載目前篩選後的案件 JSON。

## 測試

```powershell
python validate_streamlit_app.py
```

驗證結果會輸出到：

- 驗證結果輸出
- 驗證結果輸出

## 限制

824 件案件為 AI 假設標註展示、非人工驗證，模型結果不是法律意見；正式結論須回到原判決全文人工查核。

舊版靜態 HTML/CSS/JS 工具已移除；目前展示入口統一使用根目錄 `streamlit_app.py`。

---

作者 Sean — 作品集 https://yoya9933.page
