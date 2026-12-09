# DIC5 — Proposed Scheme with Advanced Core Techniques
**Final Project**: AI SOC Analyst Agent 2.0（延續 DIC4 IEEE Conference Draft）  
**繳交項目 2**：Success Path 定位、Potential Techniques & Article Summary Table、Intro / Related Work / Proposed Scheme（Overleaf IEEEtran LaTeX + 資訊圖表）

---

## 1. Identify Which Success Path for AI Techniques（Top 10 DL Success Paths, 1986–2027）

依課堂 Prompt（`List top 10 DL success path and their important techniques up to date`）與演進時間軸補齊完整 **P1–P10**，並進行雙向定位：

| Path | Success Path 名稱 | 歷史演進脈絡（1986–2025） | 2026–2027 前沿方向 | 與本專題（AI SOC Analyst Agent 2.0）關聯 |
| :--- | :--- | :--- | :--- | :--- |
| **P1** | Network Architecture | MLP (1986) → LeNet (1998) → AlexNet (2012) → VGG (2014) → ResNet (2015) → ViT (2020) → KAN (2024) | KAN, MoE, Hybrid Architecture | 輔助特徵編碼與表格/結構化模型基座 |
| **P2** | Sequential Modeling | RNN (1990) → LSTM (1997) → GRU (2014) → Attention (2014) → Transformer (2017) → S4 (2021) → Mamba-2 (2024) | Selective SSM, Hybrid SSM | 時序日誌與長序列事件流處理 |
| **P3** | Training Optimization | Backprop (1986) → SGD Momentum → Adam (2014) → BatchNorm (2015) → AdamW (2017) → Lion (2023) → Muon (2024) | Adaptive Optimizer, Low-Precision Training | LightGBM / 深度模型校準與低精度微調 |
| **P4** | Representation Learning | Autoencoder (2006) → Word2Vec (2013) → BERT (2018) → SimCLR (2020) → CLIP (2021) → MAE (2021) → DINOv2 (2023) → DINOv3 (2025) | Self-Supervised Foundation Models | 資安告警與威脅情報語意表徵 |
| **P5** | Generative Learning | VAE (2013) → GAN (2014) → Normalizing Flow (2015) → DDPM (2020) → Flow Matching (2023) | One-Step Generation, Flow-GRPO, dLLM | 合成稀少攻擊樣本（非本階段主軸） |
| **P6** | **Agentic Reasoning & Tool-Use ★** | Rule Expert Systems (1980s) → CoT (2022) → ReAct (2023) → Toolformer (2023) → Test-Time RL Reasoning (2024) | **KG-Constrained Agentic RAG, Budgeted Tool-Use** | **核心路徑（T1 + T3）**：多步 SQL 日誌調查與自主工具排程 |
| **P7** | **Uncertainty Quantification & Trustworthy AI ★** | Softmax Confidence (1990s) → MC Dropout (2016) → Temp. Scaling (2017) → Deep Ensembles (2017) → Split Conformal (2021) → ConU / SAUP (2024–2025) | **Distribution-Free Conformal Sets, Trajectory UQ** | **核心路徑（T2）**：保證有限樣本 TP 漏判風險上界與升級門檻 |
| **P8** | **Graph & Relational Learning ★** | PageRank (1998) → Node2Vec (2014) → GCN (2017) → GAT (2018) → Temporal/Heterogeneous GNN (2020–2023) → GraphRAG (2024–2026) | **Attack-Chain GraphRAG & CTI Knowledge Graphs** | **核心路徑（T1）**：MITRE ATT&CK 多跳攻擊鏈關聯與抗 IOC 輪替 |
| **P9** | **Alignment & Cost-Sensitive RL ★** | Q-Learning (1989) → DQN (2013) → PPO (2017) → RLHF (2022) → DPO (2023) → GRPO / Verifiable-Reward RL (2025) | **Cost-Sensitive Policy & VOI Decision Control** | **核心路徑（T3）**：以 VOI 權衡「漏判代價 vs. 查詢/升級成本」 |
| **P10** | Computational Efficiency & Deployment | Pruning / Quantization (2015) → Distillation (2015) → TinyML (2017) → FlashAttention / LoRA (2022–2023) → Speculative Decoding / FP8 (2024–2026) | Token-Budgeted & Tiered Edge-Cloud Inference | 控制每次告警的 Token 與查詢延遲預算 |

**雙向定位結果**：本專題從 DIC4 的傳統「GBDT + 扁平向量 RAG + 貪婪 ReAct」推進至 **2026–2027 前沿**，精準鎖定 **P6（Agentic Reasoning）、P7（Conformal UQ）、P8（GraphRAG）**（輔以 P9 成本敏感決策）。

---

## 2. Potential AI Techniques & Top 3 Convergence（T1–T3）

### 2.1 整合命題與核心假設
- **Research Topic**: *AI SOC Analyst Agent 2.0: Kill-Chain GraphRAG, Conformal Uncertainty Quantification, and Active Information Acquisition for Incident Triage*
- **The original proposal (DIC4) already incorporates**: LightGBM + SHAP 表格分級（GUIDE）、Bounded ReAct LLM 規劃器與 DuckDB/SQL 日誌工具（ExCyTIn-Bench）、Chroma MITRE ATT&CK / NIST SP 800-61 Rev. 3 RAG，以及啟發式加權融合（`FuseEvidence`）與高風險規則 R1–R5。
- **Central Research Hypothesis**: 將 **攻擊鏈知識圖譜檢索（T1）**、**無分佈假設保形不確定性量化（T2）** 與 **資訊價值驅動的主動資訊獲取（T3）** 整合於 *Assume Breach* 架構中，能在嚴格控制 TP 漏判率上界的同時，大幅降低無效工具呼叫與過度人工升級。

### 2.2 最終收斂：Top 3 核心研究技術（T1–T3）

| ID | 核心技術 | 對應 Path | 一句話定位 | 解決的研究問題（DIC4 痛點） | 在系統中的互補角色 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **T1** | **KG-Agentic RAG**（知識圖譜約束代理檢索） | P6 + P8 | *Know What Evidence & TTPs to Link* | 扁平向量 RAG 無法捕捉多跳 ATT&CK 攻擊鏈因果與日誌缺失假設 | 提供結構化攻擊鏈子圖 $\mathcal{K}_t$，導引下一步應該查哪類實體與技術 |
| **T2** | **Distribution-Free Conformal UQ + SAUP**（保形不確定性量化） | P7 | *Know What You Don't Know* | 啟發式權重與離散信心度（0.5/0.7/0.9）缺乏統計覆蓋率保證 | 將 LightGBM 機率與 LLM 多步語意熵轉為具 $1-\alpha$ 保證的預測集合 $C_\alpha(x)$ |
| **T3** | **VOI-Driven Active Information Acquisition**（資訊價值主動獲取） | P6 + P9 | *Know What to Query Next (or Escalate)* | 貪婪 ReAct 浪費大量 Token（~24k/alert）或遇空日誌過早結案 | 僅在預期能縮小 $|C_\alpha(x)|$ 時執行高價值 SQL 查詢；否則主動升級人工複核 |

**研究定位公式與典範轉移**：  
`KG-Agentic RAG (T1: Kill-Chain Evidence) + Conformal UQ (T2: Guaranteed Reliability) + VOI-AIA (T3: Budgeted Action)`  
> **Paradigm Shift**: *From static heuristic alert fusion and uncalibrated LLM triage to distribution-free, kill-chain-grounded, active human-in-the-loop SOC investigation.*

---

## 3. Article Summary Table & SWOT $4\times 5$ Synthesis

*(完整可編譯 LaTeX 版本已寫入 [paper/sections/02_related_work.tex](file:///c:/Users/88693/Desktop/DIC5%20proposed%20scheme%20with%20advanced%20core%20techniques/paper/sections/02_related_work.tex)，此處同步保留清晰對照表供檢閱。)*

### 3.1 Article Summary Table（10 篇已查證文獻，1:1 兼顧 AI 技術與資安領域知識）

| Study | Year | Core Technique (Path) | Domain / Dataset | Key Results | Limitation / Gap | Role in Our Scheme |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Freitas et al. (`arXiv:2407.09017`) | 2024 | GBDT / LightGBM (P1/P3) | MS GUIDE (1M incidents) | 高吞吐告警分級與校準機率 | 無法進行多步驟日誌因果推理 | 基礎 ML 後驗機率 $p$ 與 SHAP |
| CORTEX (`arXiv:2510.00311`) | 2025 | Multi-agent LLM (P6) | Enterprise SOC | 自動化多步驟告警調查 | 每告警 ~24k tokens、無不確定性校準 | 驗證導入 VOI-AIA 預算控制的必要性 |
| Tsegai et al. (`arXiv:2610.10608`) | 2026 | Tool-using ReAct LLM (P6) | SOC Triage Benchmark | 系統化揭露 LLM 調查失敗模式 | 漏判率 $\ge 40.4\%$、缺日誌時過早結案 | 驗證 Assume-Breach 與 Conformal 升級 |
| ROSCA (`ACM WATCH '25`) | 2025 | Graph correlation (P8) | MITRE ATT&CK logs | 可擴展的告警關聯與優先排序 | 缺乏 LLM 語意敘事與不確定性量化 | 啟發攻擊鏈圖譜關聯設計 |
| TechniqueRAG (`ACL '25 Findings`) | 2025 | Vector RAG + LLM (P6) | ATT&CK STIX / CTI | 提升 CTI 技術標註準確率 | 僅做文本標註、扁平切塊無關聯推理 | 由 T1 KG-Agentic RAG 全面升級 |
| Kabra et al. (`arXiv:2608.13050`) | 2026 | GraphRAG (P8 + P6) | CTI / APT28 reports | IOC 全數輪替後仍維持 100% 偵測（Naive RAG 僅 29%） | 缺乏統計風險控制與升級機制 | **T1 核心理論依據** |
| CRAKEN (`arXiv:2505.17107`) | 2025 | Knowledge-based Agent (P6) | NYU CTF / ATT&CK | 多解出 25–30% MITRE ATT&CK 技術 | 缺乏有限樣本覆蓋率保證 | 啟發迭代式知識提示注入 |
| ConU (`EMNLP '24 Findings`) | 2024 | Conformal Prediction (P7) | Black-box LLM NLG | 提供有限樣本正確性覆蓋率保證 | 單輪 NLG 導向、未針對 SOC 不對稱代價 | **T2 保形預測集合理論依據** |
| SAUP (`ACL '25`) | 2025 | Trajectory UQ Prop. (P7) | Multi-step LLM Agents | 多步推理 AUROC 最高提升 20% | 未結合主動資訊查詢選擇 | **T2 多步不確定性傳播依據** |
| Tilbury et al. (`ICS '26`) | 2026 | Human-AI Vigilance (Domain) | SOC field study | 實證過度自動化導致分析師警覺下降 | 屬質性規範研究、缺演算法實作 | 指導 T3 主動人機協同升級機制 |

### 3.2 A2Z $4\times 5$ Comparative Synthesis & SWOT

| Method Family | Kill-Chain Context | Uncertainty Guarantee | Missing-Log Safety | Query / Token Efficiency | Human Escalation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1. Pure GBDT | Low（單筆特徵） | 僅點估計校準 | Weak（缺值補零） | Very High（$<10$ ms） | 靜態機率門檻 |
| 2. Autonomous LLM | Moderate（視窗文本） | 無保證／易過度自信 | Poor（易過早結案） | Low（~24k tokens） | 隨意或無升級 |
| 3. Graph / Vector RAG | High（TTP 圖譜） | 無 | Moderate | Moderate | 僅規則觸發 |
| **4. Ours 2.0 (T1+T2+T3)** | **High (KG-Agentic)** | **Distribution-Free ($1-\alpha$)** | **Assume-Breach Guard** | **Budgeted (VOI-AIA)** | **Conformal + High-Risk** |

---

## 4. Overleaf LaTeX 與資訊圖表交付清單

- **Overleaf IEEEtran LaTeX 原始碼**（可直接上傳 Overleaf 編譯）：
  - [paper/main.tex](file:///c:/Users/88693/Desktop/DIC5%20proposed%20scheme%20with%20advanced%20core%20techniques/paper/main.tex)
  - [paper/sections/01_introduction.tex](file:///c:/Users/88693/Desktop/DIC5%20proposed%20scheme%20with%20advanced%20core%20techniques/paper/sections/01_introduction.tex)（A2Z `G–L`）
  - [paper/sections/02_related_work.tex](file:///c:/Users/88693/Desktop/DIC5%20proposed%20scheme%20with%20advanced%20core%20techniques/paper/sections/02_related_work.tex)（A2Z `M–O` + Article Summary Table + SWOT $4\times 5$）
  - [paper/sections/03_proposed_design.tex](file:///c:/Users/88693/Desktop/DIC5%20proposed%20scheme%20with%20advanced%20core%20techniques/paper/sections/03_proposed_design.tex)（A2Z `PA–PM` + TikZ 架構圖 + Algorithm 1 + 具體範例 + 數學推導）
  - [paper/references.bib](file:///c:/Users/88693/Desktop/DIC5%20proposed%20scheme%20with%20advanced%20core%20techniques/paper/references.bib)
- **資訊圖表（Infographic）**：`infographic/2_dic5_infographic.pdf` & `infographic/2_dic5_infographic.png`
- **正式對話紀錄（繳交項 1）**：`1_dialogue_record.pdf`
