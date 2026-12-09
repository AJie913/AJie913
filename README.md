# 張凱傑 | Chang Kai Chieh

**資訊工程碩士 · NLP 模型微調與評估 · 尋找 AI 應用與基礎設施相關的初階軟體開發職務**<br>
**M.S. in Computer Science · NLP model fine-tuning and evaluation · Seeking entry-level software roles in AI applications and infrastructure**

國立中正大學資訊工程碩士。碩士研究以 Python 整理研究資料，並以 PyTorch 與 Hugging Face Transformers 微調、評估 NLP 模型。希望參與 AI 服務整合、模型部署、推論服務與效能驗證。

M.S. in Computer Science and Information Engineering from National Chung Cheng University. My research used Python to prepare data and PyTorch with Hugging Face Transformers to fine-tune and evaluate NLP models. I'm interested in AI service integration, model deployment, inference services, and performance validation.

## 精選研究 | Featured research

### [CVE-to-MITRE ATT&CK Mapping with SecureBERT](https://github.com/AJie913/cve-to-attack-securebert)

碩士論文：將 CVE 弱點描述自動映射至 MITRE ATT&CK techniques 的多標籤分類研究。

Master's thesis: multi-label classification that maps CVE descriptions to MITRE ATT&CK techniques.

- **成果 / Result：** SecureBERT 的 test Weighted F1 由 39.43% 提升至 49.22%，並在相同協定下優於 SciBERT 與 SecBERT。 / Improved SecureBERT test Weighted F1 from 39.43% to 49.22%, outperforming SciBERT and SecBERT under the same protocol.
- **資料 / Data：** 以 Python 與 pandas 依 CVE-ID 清除重複與跨集合重疊，建立互斥的訓練、驗證與測試資料。 / Used Python and pandas to remove duplicates and cross-split overlap by CVE-ID, building disjoint training, validation, and test sets.
- **模型 / Modeling：** 以 PyTorch 與 Hugging Face Transformers 比較三種模型，依 validation 選擇 checkpoint，test set 僅用於最終評估。 / Compared three models with PyTorch and Hugging Face Transformers, selecting checkpoints on validation and reserving the test set for final evaluation.

測試結果紀錄 / Saved test results · [SecureBERT Baseline](https://github.com/AJie913/cve-to-attack-securebert/blob/c6e7825938593916abc97fd4348e7f02abcba637/notebooks/securebert/baseline.ipynb) · [SecureBERT Exp03](https://github.com/AJie913/cve-to-attack-securebert/blob/c6e7825938593916abc97fd4348e7f02abcba637/notebooks/securebert/exp03_training_strategy.ipynb) · [SciBERT Exp03](https://github.com/AJie913/cve-to-attack-securebert/blob/c6e7825938593916abc97fd4348e7f02abcba637/notebooks/scibert/exp03_training_strategy.ipynb) · [SecBERT Exp03](https://github.com/AJie913/cve-to-attack-securebert/blob/c6e7825938593916abc97fd4348e7f02abcba637/notebooks/secbert/exp03_training_strategy.ipynb)

**早期 LLM / RAG 探索 | Early LLM / RAG research** — 研究初期也以 LLM 與 RAG 探索同一項映射任務，原型包含 LangChain、Chroma 向量檢索與 cross-encoder 重排序。 / Earlier in the research, I explored LLMs and RAG for the same task, prototyping with LangChain, Chroma vector retrieval, and cross-encoder reranking.

## 其他專案 | Other projects

| 專案 / Project | 我的工作 / My role |
|---|---|
| **主動式資安防禦**<br>Active Cyber Defense | 規劃系統規格與系統設計文件的架構，整合開發成員提供的內容及修訂，完成兩份正式交付的文件。<br>Structured the system specification and system design documents and consolidated developers' contributions and revisions into two formally delivered documents. |
| **SolarPower 車載能源管理平台**<br>SolarPower In-Vehicle Energy Management Platform | 參與接線與組裝，並與團隊討論修改供電切換程式；團隊作品晉級 2024 行動通訊實務競賽分組決賽。<br>Contributed to wiring and assembly and discussed power-switching code changes with the team; the project reached its category finals in the 2024 Mobile Communications Practice Competition. |

## 技能 | Skills

| 領域 / Area | 項目 / Skills |
|---|---|
| 程式與資料 / Programming and data | Python, pandas, CVE-ID deduplication and cross-split overlap checks |
| 機器學習與 NLP / Machine learning and NLP | PyTorch, Hugging Face Transformers, multi-label classification, Transformer fine-tuning, model evaluation |
| 研究原型 / Research prototyping | LLM / RAG（LangChain, Chroma, cross-encoder reranking） |
