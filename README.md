<div align="center">

# ⚖️ 工程違約金風險評估工具

**整合 824 件工程違約金判決 AI 標註、現場模型訓練與 RAG 相似案例檢索的 Streamlit 風險評估工具**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-%3E%3D1.36-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-%3E%3D1.3-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![pandas](https://img.shields.io/badge/pandas-%3E%3D2.0-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![RAG](https://img.shields.io/badge/Retrieval-RAG_Top--5-6E40C9)](#功能亮點)

</div>

> [!NOTE]
> 模型輸出僅呈現風險評估與回測結果；回測以 AI 標註資料進行，個案判讀請以裁判原文與專業法律意見為準。

---

## ✨ 功能亮點

本工具以 **824 件工程違約金判決** 的 AI 標註資料集為基礎，在單一 Streamlit 介面中整合案件檢索、互動式現場建模、模型指標對比與 RAG 相似判決參考：

| 功能模組 | 說明 |
| :--- | :--- |
| 🔍 **824 件判決搜尋與篩選** | 支援關鍵字搜尋、年度／資料切分篩選，並內建 **2025 測試集** 與 **2026 最新年度展示** 快捷鍵 |
| ⚡ **現場訓練模型** | 點擊左側側欄「現場訓練模型」即可即時從標註 CSV 萃取特徵、切分資料並訓練 **Logistic / Ridge / Lasso**，結果暫存於當次 Streamlit session |
| 📈 **逐案風險預測** | 訓練完成後逐案呈現 **酌減機率**、**預測准許比例** 與 **預測酌減率** |
| 🧪 **模型表現比較** | 同頁比較 **Ridge**、**Lasso** 與 **mean baseline** 在准許比例預測上的回測表現 |
| 📚 **重要特徵與 RAG 相似案例** | 顯示影響判斷的重要模型特徵，並針對個案檢索 **前 5 件 RAG 相似案例** 供佐證參考 |
| 💾 **結果匯出** | 支援將目前篩選後的案件分析結果匯出下載為 JSON |

---

## 🚀 快速開始

於專案根目錄執行：

```powershell
# 1. 安裝相依套件
python -m pip install -r requirements.txt

# 2. 啟動 Streamlit 應用
streamlit run streamlit_app.py
```

開啟瀏覽器前往 `http://localhost:8501`。若 `8501` 埠口已被占用，可指定其他埠口：

```powershell
streamlit run streamlit_app.py --server.port 8518
```

### 操作方式

1. 開啟後可於左側側欄搜尋案件、切換年度／切分條件，或使用 2025 測試／2026 最新年度快捷鍵。
2. 點擊側欄「**現場訓練模型**」，系統會自動讀取 `06_交付物/ai_rag_annotation_expanded_824/annotation_workbook_ai_assumed.csv`，完成特徵建立與 Logistic / Ridge / Lasso 訓練。
3. 檢視單案風險預測、模型比較、重要特徵與前 5 件 RAG 相似案例，必要時下載篩選結果 JSON。

---

## 🏗️ 專案目錄與資料管線概覽

```text
liquidated-damages-risk-tool/
├── streamlit_app.py                  # Streamlit 主應用程式（搜尋、現場訓練、模型比較、RAG 檢索）
├── requirements.txt                  # Python 依賴（streamlit>=1.36, pandas>=2.0, scikit-learn>=1.3）
├── 00_項目總覽.md                     # 專案研究背景與架構總覽
├── 01_需求/                          # 需求摘要文件
├── 02_輸入資料/                       # 2021–2026 判決總表 CSV 與研究建議
├── 04_執行稿/                         # 判決下載、金額擷取、RAG 標註、模型訓練與驗證腳本
│   ├── validate_streamlit_app.py     # Streamlit 應用與資料完整性驗證腳本
│   ├── build_ai_rag_annotation_pack.py
│   ├── build_rag_model_explanation_pack.py
│   └── run_reduction_ratio_model_sklearn.py
├── 05_測試與驗證/                     # 驗證輸出與回測結果
│   ├── streamlit_app_validation.json
│   └── streamlit_app_validation.md
├── 06_交付物/                         # 標註資料包、分類／比例模型成果與簡報文件
│   └── ai_rag_annotation_expanded_824/
│       └── annotation_workbook_ai_assumed.csv
├── 07_日誌/                          # 執行與分析紀錄
└── docs/                             # 設計規格文件
```

---

## 🧪 驗證與測試

執行專案內建的 Streamlit 驗證腳本，檢查語法編譯、相依套件、824 件案件資料完整性、現場訓練流程、相似案例與特徵貢獻表：

```powershell
python 04_執行稿/validate_streamlit_app.py
```

驗證結果會輸出至：

- [`05_測試與驗證/streamlit_app_validation.json`](05_測試與驗證/streamlit_app_validation.json)
- [`05_測試與驗證/streamlit_app_validation.md`](05_測試與驗證/streamlit_app_validation.md)

---

## 👤 作者

作者 **Sean** — 作品集：[https://yoya9933.page](https://yoya9933.page)
