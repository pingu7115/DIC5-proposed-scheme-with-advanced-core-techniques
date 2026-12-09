# AI SOC Analyst Agent 2.0 — DIC5: Proposed Scheme with Advanced Core Techniques

> **課程作業**：DIC5 — Proposed Scheme with Advanced Core Techniques  
> **專題延續**：基於 [DIC4 Overleaf Conference Draft](https://github.com/pingu7115/DIC4-overleaf-draft-for-conference-using-MCP-and-openspec)（**AI SOC Analyst Agent**）獨立延伸，不更動原 DIC4 倉庫  
> **核心目標**：以 Top 10 DL Success Paths 定位研究脈絡，收斂 3 項 2025–2027 前沿核心技術（T1–T3），依 **A2Z Outline（`G–L`、`M–O`、`PA–PM`）** 完成 Intro / Related Work / Proposed Scheme、Article Summary Table 與資訊圖表

---

## 交付檔案快速導覽

| 項目 | 說明 | 檔案位置 |
| :--- | :--- | :--- |
| **繳交項 1：完整對話紀錄（PDF）** | 涵蓋課堂規範對齊、P1–P10 與 T1–T3 收斂、真實文獻查證與 5 輪 Overleaf/圖表除錯驗證 | [`1_dialogue_record.pdf`](1_dialogue_record.pdf) |
| **繳交項 2：IEEEtran 論文 PDF** | Overleaf 編譯完成之 5 頁雙欄論文（含 A2Z 結構、Table I/II、Fig. 1/2、Algorithm 1 與 26 篇參考文獻） | [`2_dic5_paper.pdf`](2_dic5_paper.pdf) |
| **獨立資訊圖表（PDF / PNG）** | 1986–2027 Success Path 演進高亮圖 + T1–T3 閉環系統架構 + 典範轉移 | [`2_dic5_infographic.pdf`](2_dic5_infographic.pdf) / [`2_dic5_infographic.png`](2_dic5_infographic.png) |
| **Overleaf 專案上傳包** | 可直接於 Overleaf 使用 *New Project → Upload Project* 編譯之完整壓縮包 | [`paper_overleaf.zip`](paper_overleaf.zip) |
| **DIC5 完整中文／對照報告** | Top 10 DL Success Paths（P1–P10）完整對照表、T1–T3 定位與 Article Summary Table | [`docs/DIC5_Report.md`](docs/DIC5_Report.md) |

---

## 研究定位與 Top 3 核心技術（T1–T3）

在 DIC4 既有基礎（LightGBM + SHAP 告警分級、DuckDB/SQL 日誌工具、Chroma MITRE ATT&CK 向量檢索、規則 R1–R5）之上，本專題鎖定 Deep Learning Success Paths **P6（Agentic Reasoning & Tool-Use）**、**P7（Uncertainty Quantification & Trustworthy AI）** 與 **P8（Graph & Relational Learning）**，收斂以下三項互補核心技術：

| ID | 核心技術 | 對應 Path | 一句話定位 | 解決的 DIC4 結構瓶頸 |
| :--- | :--- | :--- | :--- | :--- |
| **T1** | **KG-Agentic RAG**（知識圖譜約束代理檢索） | P6 + P8 | *Know What Evidence & TTPs to Link* | 取代扁平向量切塊，以 MITRE ATT&CK + 實體知識圖譜捕捉多跳攻擊鏈與缺失遙測假設 |
| **T2** | **Conformal UQ + SAUP**（保形不確定性量化） | P7 | *Know What You Don't Know* | 取代啟發式權重與離散信心度，以分布無關保形預測集合 $C_\alpha(x)$ 控制 TP 漏判風險上界 |
| **T3** | **VOI-Driven AIA**（資訊價值主動獲取） | P6 + P9 | *Know What to Query Next / Escalate* | 取代貪婪 ReAct 工具呼叫，依期望集合縮小量（VOI）排程 SQL 查詢並執行 *Assume Breach* 主動升級 |

**研究定位公式**：  
`KG-Agentic RAG (T1: Kill-Chain Evidence) + Conformal UQ (T2: Guaranteed Reliability) + VOI-AIA (T3: Budgeted Action)`

> **Paradigm Shift**: *From static heuristic alert fusion and uncalibrated LLM triage to distribution-free, kill-chain-grounded, active human-in-the-loop SOC investigation.*

---

## 倉庫目錄結構

```text
.
├── 1_dialogue_record.pdf        # 繳交項 1：完整研究與工程對話紀錄 PDF
├── 2_dic5_paper.pdf             # 繳交項 2：Overleaf 編譯後 5 頁 IEEEtran 論文 PDF
├── 2_dic5_infographic.pdf       # 獨立資訊圖表 PDF
├── 2_dic5_infographic.png       # 高解析度資訊圖表 PNG（2080 × 1423）
├── paper_overleaf.zip           # Overleaf 一鍵上傳編譯包
├── docs/
│   └── DIC5_Report.md           # P1–P10 Success Paths、T1–T3 與文獻摘要表完整報告
├── infographic/
│   ├── 2_dic5_infographic.html  # 資訊圖表 HTML/CSS 原始碼
│   ├── 2_dic5_infographic.pdf
│   └── 2_dic5_infographic.png
└── paper/                       # Overleaf IEEEtran LaTeX 原始碼
    ├── main.tex
    ├── preamble.tex
    ├── authors.tex
    ├── references.bib           # 26 篇已查證 IEEE 參考文獻
    ├── figures/
    │   └── 2_dic5_infographic.png
    └── sections/
        ├── 01_introduction.tex  # A2Z G–L
        ├── 02_related_work.tex  # A2Z M–O + Table I (Article Summary) + Table II (SWOT 4×5)
        └── 03_proposed_design.tex # A2Z PA–PM + TikZ 架構圖 + Algorithm 1 + 公式 (1)–(4)
```

---

## Overleaf 編譯說明

1. 下載根目錄的 [`paper_overleaf.zip`](paper_overleaf.zip)。
2. 登入 Overleaf → **New Project** → **Upload Project** → 上傳 `paper_overleaf.zip`。
3. 確認編譯器為 `pdfLaTeX`（主檔 `main.tex`），點擊 **Recompile** 即可產出與 [`2_dic5_paper.pdf`](2_dic5_paper.pdf) 一致之 5 頁 IEEEtran 論文。
