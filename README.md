<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-banner-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-banner-light.png" />
  <img alt="Muhammad Ridwan Arrayyan — AI Engineer · Machine Learning &amp; Data" src="./assets/hero-banner-dark.png" width="100%" />
</picture>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/status-pulse-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/status-pulse-light.svg" />
  <img alt="Final-year Informatics at Telkom University — Open to AI Engineer and Data Roles" src="./assets/status-pulse-dark.svg" width="100%" />
</picture>

</div>

---

### About

I am **Muhammad Ridwan Arrayyan**, a final-year Informatics student at **Telkom University** (Indonesia) pursuing a career in **AI Engineering** and **Data**.

My work centers on taking machine learning from exploration to disciplined evaluation and real-world software—fine-tuning Indonesian transformer models (**IndoBERT**), running walk-forward time-series forecasting with **PyTorch LSTM**, processing large-scale text datasets with **Apache Spark (PySpark)**, and building data-driven geospatial services with **PostGIS**.

---

### Focus Areas

| NLP &amp; Deep Learning | Big Data &amp; Analytics | Data-Driven Systems |
| :--- | :--- | :--- |
| Transformer fine-tuning (IndoBERT), sentiment modeling, and PyTorch time-series forecasting with rigorous statistical validation. | Distributed data processing with PySpark, Parquet checkpointing, feature engineering (TF-IDF, VADER), and MLlib evaluation. | Production-oriented backends and spatial pipelines combining FastAPI, PostGIS, real-time ingestion, and Docker. |

<div align="center">
  <img src="./assets/divider-wave.svg" width="100%" alt="" />
</div>

### Selected Projects

#### 01. [TLKM Stock Price Forecasting — IndoBERT + LSTM](https://github.com/ridwanaryn/tugas_akhir)
`Final Thesis` · `PyTorch` · `Hugging Face` · `IndoBERT` · `LSTM` · `SciPy`

Multi-modal forecasting pipeline predicting next-day `TLKM` closing prices by combining historical OHLCV data, causal **RSI-14**, and financial Twitter sentiment classified with a fine-tuned **`indobenchmark/indobert-base-p1`** model.
- Fine-tuned IndoBERT achieved **80.98% accuracy** and **0.7946 macro-F1** on the test set (*Bullish* `0.8545`, *Bearish* `0.7898`, *Neutral* `0.7394`).
- Evaluated LSTM scenarios using walk-forward validation (30-run random search, 10 seeds `42`–`51`) alongside **Diebold–Mariano** and binomial directional accuracy tests against a naive persistence baseline.

#### 02. [IndoStruct-SLM — QLoRA Structured Extraction & GGUF Benchmark](https://github.com/ridwanaryn/qlora-structured-extraction)
`LLM Fine-Tuning` · `PyTorch` · `QLoRA` · `Qwen2.5-3B` · `llama.cpp` · `FastAPI`

Domain-specific Small Language Model pipeline turning noisy Indonesian F&B/SMB customer chats (slang, typos, mid-message self-corrections, and prompt injections) into strictly validated **Pydantic v2 JSON**—built from a pure-PyTorch `LoRALinear` implementation through **4-bit NF4 QLoRA** (`-100` completion-only masking) to quantized **GGUF** serving.
- Quantized fine-tuned `Qwen2.5-3B` (**`Q4_K_M`, 1.80 GB**) achieved **100% schema validity**, **1.000 intent macro-F1**, **0.995 item F1**, **90.0% slot exact match**, **0% hallucinations**, and **100% adversarial pass rate** on `test_gold`—outperforming a 4.6× larger 14B 4-bit teacher (`43.5%` slot EM) at **8.9× higher throughput** (`64.58 tok/s`) and **5× lower VRAM** (`2.32 GB`).
- Benchmarked 8 model, quantization, and **GBNF** grammar variants deterministically, and packaged a production **FastAPI + CUDA `llama-cpp-python`** service with **`uv`** and Docker targeting consumer 6 GB GPUs.

#### 03. [Distributed Consumer Complaint Sentiment Pipeline](https://github.com/ridwanaryn/TugasBesarBigDATA)
`Big Data` · `Apache Spark` · `PySpark` · `MLlib` · `Parquet` · `TF-IDF`

Scalable analytics and NLP workflow over the CFPB **Consumer Complaint Database**, built with distributed Spark DataFrames instead of single-node in-memory processing.
- Engineered Spark optimizations with `repartition()`, `persist()`, and Parquet checkpointing to accelerate iterative runs.
- Combined **VADER** sentiment labeling, **TF-IDF** feature extraction, and Spark MLlib classification comparing **Logistic Regression** and **Random Forest**.

#### 04. [GEOFENCE-ALERT — Real-Time Hazard Radius System](https://github.com/ridwanaryn/GEOFENCE-ALERT)
`Systems & Data` · `PostGIS` · `TypeScript` · `Next.js 15` · `Flutter` · `Docker`

Location-based automatic hazard warning platform turning passive **MAGMA Indonesia** and **BMKG TEWS** geological feeds into proactive geofenced alerts and a live GIS command center.
- Demonstrates end-to-end data-driven engineering beyond notebooks: spatial indexing in **PostGIS**, real-time **Fastify + Socket.IO** event delivery, **Next.js 15 + Leaflet** web GIS, and mobile client integration.

<div align="center">
  <img src="./assets/divider-wave.svg" width="100%" alt="" />
</div>

### Tech Stack

**AI &amp; Machine Learning**

![Python](https://img.shields.io/badge/Python-18181B?style=flat-square&logo=python&logoColor=FFFFFF)
![PyTorch](https://img.shields.io/badge/PyTorch-18181B?style=flat-square&logo=pytorch&logoColor=FFFFFF)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-18181B?style=flat-square&logo=huggingface&logoColor=FFFFFF)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-18181B?style=flat-square&logo=scikitlearn&logoColor=FFFFFF)
![SciPy](https://img.shields.io/badge/SciPy-18181B?style=flat-square&logo=scipy&logoColor=FFFFFF)
![NumPy](https://img.shields.io/badge/NumPy-18181B?style=flat-square&logo=numpy&logoColor=FFFFFF)
![Pandas](https://img.shields.io/badge/Pandas-18181B?style=flat-square&logo=pandas&logoColor=FFFFFF)
![Jupyter](https://img.shields.io/badge/Jupyter-18181B?style=flat-square&logo=jupyter&logoColor=FFFFFF)

**Data &amp; Big Data**

![Apache Spark](https://img.shields.io/badge/Apache%20Spark-18181B?style=flat-square&logo=apachespark&logoColor=FFFFFF)
![Apache Parquet](https://img.shields.io/badge/Parquet%20%2F%20PyArrow-18181B?style=flat-square&logo=apache&logoColor=FFFFFF)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL%20%2F%20PostGIS-18181B?style=flat-square&logo=postgresql&logoColor=FFFFFF)
![SQL](https://img.shields.io/badge/SQL-18181B?style=flat-square&logo=databricks&logoColor=FFFFFF)
![Matplotlib](https://img.shields.io/badge/Matplotlib%20%2F%20Seaborn-18181B?style=flat-square&logo=plotly&logoColor=FFFFFF)

**Engineering &amp; Systems**

![FastAPI](https://img.shields.io/badge/FastAPI-18181B?style=flat-square&logo=fastapi&logoColor=FFFFFF)
![TypeScript](https://img.shields.io/badge/TypeScript-18181B?style=flat-square&logo=typescript&logoColor=FFFFFF)
![Next.js](https://img.shields.io/badge/Next.js-18181B?style=flat-square&logo=nextdotjs&logoColor=FFFFFF)
![Flutter](https://img.shields.io/badge/Flutter-18181B?style=flat-square&logo=flutter&logoColor=FFFFFF)
![Docker](https://img.shields.io/badge/Docker-18181B?style=flat-square&logo=docker&logoColor=FFFFFF)
![Git](https://img.shields.io/badge/Git-18181B?style=flat-square&logo=git&logoColor=FFFFFF)
![uv](https://img.shields.io/badge/uv-18181B?style=flat-square&logo=astral&logoColor=FFFFFF)

<div align="center">
  <img src="./assets/divider-wave.svg" width="100%" alt="" />
</div>

### GitHub Overview

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=ridwanaryn&background=00000000&border=30363D&stroke=30363D&ring=F0F6FC&fire=F0F6FC&currStreakNum=F0F6FC&sideNums=F0F6FC&currStreakLabel=C9D1D9&sideLabels=8B949E&dates=8B949E" />
  <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=ridwanaryn&background=00000000&border=D0D7DE&stroke=D0D7DE&ring=111111&fire=111111&currStreakNum=111111&sideNums=111111&currStreakLabel=111111&sideLabels=57606A&dates=57606A" />
  <img height="165" alt="ridwanaryn GitHub streak and contributions" src="https://streak-stats.demolab.com/?user=ridwanaryn&background=00000000&border=30363D&stroke=30363D&ring=F0F6FC&fire=F0F6FC&currStreakNum=F0F6FC&sideNums=F0F6FC&currStreakLabel=C9D1D9&sideLabels=8B949E&dates=8B949E" />
</picture>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=ridwanaryn&theme=github_dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=ridwanaryn&theme=github" />
  <img height="165" alt="ridwanaryn GitHub stats" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=ridwanaryn&theme=github_dark" />
</picture>
&nbsp;
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=ridwanaryn&theme=github_dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=ridwanaryn&theme=github" />
  <img height="165" alt="ridwanaryn top languages" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=ridwanaryn&theme=github_dark" />
</picture>

</div>

---

### Connect

Open to **AI Engineer**, **ML Engineer**, and **Data** opportunities, research collaborations, and engineering conversations.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ridwanaryn-111111?style=flat-square&logo=linkedin&logoColor=FFFFFF)](https://id.linkedin.com/in/ridwanaryn)
[![GitHub](https://img.shields.io/badge/GitHub-ridwanaryn-111111?style=flat-square&logo=github&logoColor=FFFFFF)](https://github.com/ridwanaryn)
