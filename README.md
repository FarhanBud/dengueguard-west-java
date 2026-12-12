# DengueGuard-Agent: Guideline-Grounded Agentic AI for Dengue Risk Assessment and Mitigation Decision Support

**DengueGuard-Agent** is a web-based decision-support system built with Streamlit for district-level dengue risk assessment and Human-in-the-Loop (HITL) intervention governance across all 27 regencies and cities of West Java, Indonesia (2016 to 2025 historical panel and 2026+ baseline projections). Quantitative indicators are isolated inside four deterministic Model Context Protocol (MCP)-style tools, while mitigation recommendations are grounded in the 128-page Indonesian Ministry of Health dengue guideline (*Pedoman Pencegahan dan Pengendalian DBD Kemenkes RI 2017*) via ChromaDB retrieval-augmented generation (RAG) and Google Gemini.

- **Live Web Application (Streamlit Community Cloud):** https://dengueguard-west-java-ejvce5hqrhcqf4aeypwsos.streamlit.app/
- **Repository:** https://github.com/FarhanBud/dengueguard-west-java

## Key Capabilities and Governance Controls

- **Deterministic Data Isolation (4 MCP-Style Tools):** Separates quantitative lookups (`tool_get_epidemiology`, `tool_get_climate_flood`, `tool_get_historical_trend`, and `tool_query_kemenkes_sop`) from LLM text synthesis. Risk classification follows the fixed national dual-threshold rule (`IR > 49.0` per 100,000 or `CFR > 1.0%`).
- **Role-Based Access Control (2-Role Portal):** Isolates operational drafting and field execution (**Analis Dinas Kesehatan P2P**) from executive authorisation (**Kepala Daerah / Bupati / Walikota**).
- **Two-Layer Topic Guardrail:** Validates optional analyst field notes prior to LLM invocation, blocking prompt injections (`INJECTION_BLOCKED`) and off-topic inputs (`OUT_OF_SCOPE_BLOCKED`).
- **Resilient Inference Gateway:** Uses a three-model Gemini Flash failover cascade (`temperature = 0.2`) backed by a deterministic offline `rule_based_fallback()` citing official Kemenkes 2017 pages (pp. 94, 98, 99, and 102 to 103).
- **Five-State HITL Workflow and SHA-256 Audit Trail:** Enforces `PENDING -> APPROVED / REJECTED -> DISPATCHED -> EXECUTED` transitions and records every query, guardrail block, model call, and state change in an append-only SHA-256 hash-chained ledger (`audit_log.jsonl`).

## Repository Structure

```text
dengueguard-west-java/
|-- streamlit_app.py                         # Deployed two-role Streamlit web application
|-- west_java_dengue_master_2016_2025.csv    # Harmonised 270-row panel (27 districts x 10 years)
|-- Pedoman_DBD_Kemenkes_2017.pdf            # Official Kemenkes RI 2017 dengue guideline (128 pages)
|-- dengue_logo.png                          # Application header graphic
|-- requirements.txt                         # Python package requirements
|-- .streamlit/                              # Streamlit theme configuration
|-- evaluation/
|   |-- 01_dengeu_datacleaning.ipynb         # Open Data Jawa Barat epidemiological ETL
|   |-- 02_get_rainfall_data.ipynb           # Open-Meteo Archive annual precipitation ETL
|   |-- 03_merge_dataset_to_masterset.ipynb  # BNPB DIBI flood cleaning and panel merge
|   |-- 05_analisis_cyclomatic_complexity.ipynb  # Radon CC/MI and Flake8 PEP 8 audit
|   |-- 06_bmc_evaluation_experiments.ipynb  # Guardrail (n=45), latency (n=27/20), ablation (n=12)
|   `-- bmc_eval_outputs/                    # Saved JSON/CSV experiment artefacts
|-- LICENSE                                  # MIT License
`-- README.md
```

## Running Locally

1. Clone this repository and install dependencies (Python 3.11+ recommended; tested on Python 3.14.6):
   ```bash
   git clone https://github.com/FarhanBud/dengueguard-west-java.git
   cd dengueguard-west-java
   pip install -r requirements.txt
   ```
2. Configure your Google AI Studio API key via an environment variable (`GEMINI_API_KEY`) or `.streamlit/secrets.toml`:
   ```toml
   GEMINI_API_KEY = "your_google_ai_studio_api_key"
   ```
   If no API key is set, the application remains operational using the deterministic rule-based fallback engine.
3. Launch the web portal:
   ```bash
   streamlit run streamlit_app.py
   ```

## Reproducing Manuscript Evaluations

All quantitative results reported in the accompanying manuscript and `Additional file 1` can be inspected or reproduced from `evaluation/`:
- **Saved outputs:** Browse `evaluation/bmc_eval_outputs/` for environment metadata (`env_metadata.json`), the 45-case guardrail evaluation (`exp1_guardrail_45.csv`), repeated local and cloud latency logs (`exp2_latency_local_27.csv`, `exp2_latency_llm_20.csv`), and the 12-scenario ablation comparison (`exp3_ablation_12_scored.csv`, `exp3_ablation_12_raw.json`).
- **Re-running experiments:** Open `evaluation/06_bmc_evaluation_experiments.ipynb` in Jupyter/VS Code with a valid `GEMINI_API_KEY` environment variable (Experiments 1 and 2A run locally with zero API calls).

## Deployment on Streamlit Community Cloud

1. Connect this GitHub repository on [share.streamlit.io](https://share.streamlit.io) and select **Main file path**: `streamlit_app.py`.
2. Add `GEMINI_API_KEY` under **Settings -> Secrets**.
3. Deploy. The application automatically handles Linux SQLite shimming (`pysqlite3-binary`) and writable fallback paths for ChromaDB.

## Licence and Authors

Released under the **MIT License** (see `LICENSE`).

Developed by **Muhamad Farhan Budiana** and **Nadya Ayu Lestari**, Department of Electrical Engineering, Faculty of Engineering, Universitas Indonesia.
