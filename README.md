# 張凱傑 | Kai-Chieh Chang

**國立中正大學資訊工程碩士｜Python · NLP 模型微調與評估｜初階 AI 軟體工程職務求職中**

**M.S. in Computer Science and Information Engineering | Python · NLP model fine-tuning & evaluation | Seeking entry-level AI software roles**

碩士研究讓我從資料整理、模型比較到實驗分析，走過一套完整的機器學習研究流程。我希望把這些經驗應用在 AI 服務整合、模型部署、推論服務與效能驗證。

My graduate research covered data preparation, model comparison, and experimental evaluation. I'm interested in applying that experience to AI service integration, model deployment, inference services, and performance validation.

## 精選研究 | Featured research

### [CVE-to-MITRE ATT&CK Mapping with SecureBERT](https://github.com/AJie913/cve-to-attack-securebert)

**+9.79 個百分點 / percentage points** — SecureBERT test Weighted F1: **39.43% → 49.22%**（single seed 42；不是 accuracy / not accuracy）

以資安文本為題材的監督式 NLP 多標籤分類研究；以既有 CVE2ATT&CK 研究與程式為起點，與指導教授討論改進方向後，設計實驗、調整程式、執行模型比較及分析結果。

Supervised multi-label NLP research using cybersecurity-domain text. Starting from prior CVE2ATT&CK research and code, I discussed improvement directions with my advisor, designed experiments, adapted the code, compared models and analyzed outcomes.

| 研究工作 / Work | 方法與成果 / Evidence |
|---|---|
| 資料處理 / Data | Python、pandas；依 CVE-ID 去重與檢查跨集合重疊，最後 1,089 / 255 / 317 筆 train / validation / test、31 labels。 / Deduplicated by CVE-ID and checked split overlap. |
| 模型微調 / Modeling | PyTorch、Hugging Face Transformers；比較 SciBERT、SecBERT、SecureBERT；逐步評估 Focal Loss、MLP head 與訓練策略。 / Compared three encoders and incremental changes. |
| 評估 / Evaluation | 依 validation Micro-F1 選 checkpoint，在 test 評估；SecureBERT 49.22%、SciBERT 44.43%、SecBERT 43.12%（Weighted F1，相同研究協定），另分析 precision–recall trade-off。 / Validation-based checkpoint selection and test comparison. |

[研究總覽與限制 / Research overview and limitations](https://github.com/AJie913/cve-to-attack-securebert) · [保存的 SecureBERT 消融結果 / Saved ablation results](https://github.com/AJie913/cve-to-attack-securebert/blob/c6e7825938593916abc97fd4348e7f02abcba637/notebooks/securebert/results_analysis.ipynb)

保存的實驗輸出 / Saved experiment outputs: [SecureBERT Baseline](https://github.com/AJie913/cve-to-attack-securebert/blob/c6e7825938593916abc97fd4348e7f02abcba637/notebooks/securebert/baseline.ipynb) · [SecureBERT Mechanism 03](https://github.com/AJie913/cve-to-attack-securebert/blob/c6e7825938593916abc97fd4348e7f02abcba637/notebooks/securebert/exp03_training_strategy.ipynb) · [SciBERT Mechanism 03](https://github.com/AJie913/cve-to-attack-securebert/blob/c6e7825938593916abc97fd4348e7f02abcba637/notebooks/scibert/exp03_training_strategy.ipynb) · [SecBERT Mechanism 03](https://github.com/AJie913/cve-to-attack-securebert/blob/c6e7825938593916abc97fd4348e7f02abcba637/notebooks/secbert/exp03_training_strategy.ipynb)

## 技術與經驗 | Technical experience

- **Programming & data:** Python, pandas, dataset preparation, overlap checks
- **Machine learning & NLP:** PyTorch, Hugging Face Transformers, multi-label classification, model fine-tuning and evaluation
- **Earlier research prototypes:** LLM / RAG exploration with LangChain, Chroma and cross-encoder reranking（早期研究原型，非正式部署成果 / research prototypes, not production deployments）

## 其他團隊專案 | Other team projects

- **主動式資安防禦 / Active Cyber Defense：** 規劃文件架構、整合開發成員內容與修訂，完成兩份正式交付的系統規格與系統設計文件。 / Structured and consolidated two formally delivered system specification and design documents.
- **SolarPower 車載能源管理平台 / SolarPower In-Vehicle Energy Management Platform：** 參與接線與組裝、與團隊討論供電切換程式修改；作品晉級 2024 行動通訊實務競賽分組決賽。 / Contributed to wiring, assembly and power-switching code discussions; the team's project reached its category finals in the 2024 Mobile Communications Practice Competition.
