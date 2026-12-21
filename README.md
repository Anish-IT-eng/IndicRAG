# IndicRAG-QA

Evidence-grounded, cross-lingual Retrieval-Augmented Generation (RAG) system for academic regulations and institutional PDFs across **English, Hindi (Devanagari), Romanized Hindi, and code-mixed Hinglish**.
Combines hybrid lexical + multilingual dense retrieval, bounded multi-hop relationship reasoning, local Ollama LLM inference, and page-level citation verification with deterministic abstention.

![IndicRAG-QA Web UI](docs/ui_screenshot_redesigned.png)

---

## Overview

Universities publish attendance rules, grading ordinances, and academic calendars across fragmented PDFs with dense tables and cross-clause exceptions. **IndicRAG-QA** is a local-first FastAPI + vanilla JS RAG application designed around **Bennett University** academic regulations (and arbitrary user-uploaded PDFs such as institutional Self Study Reports or course policies).

> **Corpus Note:** The 7 official Bennett University regulatory PDFs (e.g., *SCSET Academic Rules*, *Notification 307/2022*, *Academic Calendar 2026–27*, *First Ordinance 2016*, *UFM Guidelines 2024*) are excluded from version control (`backend/data/official/*.pdf` in `.gitignore`). To query the official corpus, place institutional PDFs in `backend/data/official/` and ingest them, or upload any PDF directly via the web UI (`POST /uploads`).

---

## System Architecture

```mermaid
flowchart TD
    User["User (Browser SPA at 127.0.0.1:8000)"] -->|"POST /uploads"| Ingest["PDF & Table Ingestion Pipeline\n(PyMuPDF / pypdf + SQLite + Dual Index)"]
    User -->|"POST /query"| Orch["Sequential Retrieval Orchestrator"]
    User -->|"POST /feedback"| Feedback["Conversational Feedback & Repair"]

    subgraph Retrieval ["3-Stage Sequential Retrieval & Reasoning"]
        Orch --> Stage1{"Stage 1: User Uploads\n(Scoped by user_id)"}
        Stage1 -- "Sufficient" --> CECI["CECI Evidence Controller"]
        Stage1 -- "Missing / Partial" --> Stage2["Stage 2: Official Corpus Fallback"]

        Stage2 --> QProc["Multilingual Query Processor\n(Script Detection, Normalization, Date Expansion)"]
        QProc --> MHR["Bounded Multi-Hop Reasoner\n(max 3 hops, max 12 passages)"]
        MHR --> Hybrid["Hybrid Search\n(BM25Okapi + Multilingual MiniLM FAISS/NumPy)"]
        Hybrid --> RRF["Reciprocal Rank Fusion (RRF)"]
        RRF --> Route{"Adaptive Rerank Router"}
        Route -- "English / Latin" --> CrossEnc["CrossEncoder Reranker\n(ms-marco-MiniLM-L-6-v2)"]
        Route -- "Devanagari Hindi (Adaptive)" --> BiEnc["Direct Multilingual Bi-Encoder Ranking"]
        CrossEnc --> Graph["SQLite Relationship Graph\n(Conditions, Exceptions, Supersedes)"]
        BiEnc --> Graph
        Graph --> CECI
        CECI -- "Insufficient / Missing" --> Abstain["Stage 3: Deterministic Abstention\n(UNANSWERABLE)"]
    end

    subgraph Generation ["Grounded Generation & Verification"]
        CECI -- "Sufficient / Conflicting" --> LLM["Local Ollama LLM (qwen2.5:3b)"]
        LLM --> CitVal["Citation & Claim Grounding Validator\n([Source: passage_id, page X])"]
        CitVal --> Resp["Structured JSON Response + UI Citations"]
    end

    Resp --> User
    Abstain --> User
```

---

## Key Features

| Feature | Implementation Summary |
| :--- | :--- |
| **Structure-Aware PDF & Table Ingestion** | Extracts text, page numbers, headings, and coordinate-preserved tables via `PyMuPDF` (with pure-Python `pypdf` fallback), storing parent/child chunks and relationships in SQLite. |
| **3-Stage Sequential Fallback** | Searches user-uploaded PDFs first (Stage 1), falls back to or reconciles with the official corpus when evidence is missing/partial (Stage 2), and abstains cleanly when neither corpus supports an answer (Stage 3). |
| **Cross-Lingual Query Processing** | Detects English, Devanagari Hindi, Romanized Hindi, and code-mixed Hinglish (`langdetect` + Unicode/lexical heuristics), normalizes Unicode/dates/abbreviations, and decomposes multi-part queries. |
| **Hybrid Retrieval + Optional FAISS** | Combines `BM25Okapi` lexical search and 384-dim `paraphrase-multilingual-MiniLM-L12-v2` dense embeddings via RRF. Automatically falls back to vectorized NumPy cosine similarity if FAISS native DLLs are blocked by OS policy. |
| **Bounded Multi-Hop Reasoning** | Traverses typed SQLite regulatory edges (`CONDITION_FOR`, `EXCEPTION_TO`, `SCHEDULE_FOR`, `SUPERSEDES`) capped at **at most 3 hops and 12 evidence passages** to prevent context bloat. |
| **Grounded Generation & Citation Audit** | Prompts local Ollama (`qwen2.5:3b`) strictly from retrieved passages, verifies `[Source: passage_id, page X]` citations against the database, and triggers a bounded retry or abstention if citations are missing. |
| **Standalone Web UI** | Single-page HTML/CSS/JS frontend (`frontend/index.html`) served directly by FastAPI at `/` with PDF upload, collection scoping, interactive chat, and clickable page-level citations. |

---

## Technical Methodology: Cross-Lingual Handling & Security Model

### How Hindi & Hinglish Queries Reach the English CrossEncoder
- **Shared Multilingual Embedding Space:** Dense retrieval uses `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (384 dimensions), which maps English, Devanagari Hindi, Romanized Hindi, and Hinglish into a shared semantic space.
- **Pre-Reranking Normalization:** Before retrieval, [processor.py](backend/app/query/processor.py) applies Unicode NFC normalization, expands common Hinglish/academic abbreviations (`sem` → `semester`, `exam` → `examination`), normalizes natural-language dates into `DD-MM-YYYY`, and scores query complexity to trigger Multi-Query Retrieval (MQR) for code-mixed inputs.
- **English CrossEncoder Trade-off & Adaptive Bypass:** Because `cross-encoder/ms-marco-MiniLM-L-6-v2` is trained on English MS MARCO pairs, it scores Devanagari Hindi queries poorly against English PDFs. The adaptive routing mode (`rerank_strategy="adaptive_e6b"` in [engine.py](backend/app/retrieval/engine.py)) detects Devanagari script and routes those queries directly to multilingual bi-encoder ranking, while retaining the CrossEncoder for English and Latin-script queries.

### Tenant Isolation & Access Control
- **Logical Tenant Scoping (No User Auth):** Uploaded documents are isolated per `user_id` (supplied via form/query parameter or `X-User-Id` header, generated client-side in `localStorage`). Documents uploaded without a `user_id` (`NULL`) are treated as shared across sessions, while user-scoped uploads remain filtered to that `user_id`. This is **logical tenant isolation**, not cryptographic authentication (there is no login/JWT layer).
- **Admin/Eval Protection:** `/evaluation/summary` requires an `X-API-Key` header matching `EVAL_API_KEY`.
- **Local Binding:** [run.py](run.py) binds to `127.0.0.1` by default so the local server is not exposed on LAN interfaces unless explicitly configured.

---

## Technology Stack

- **API & Server:** FastAPI `0.141.1`, Uvicorn `0.52.4`, Pydantic `2.10.3` / `pydantic-settings`
- **Retrieval & Ranking:** `rank-bm25`, `faiss-cpu` (optional) + `numpy` cosine fallback, `sentence-transformers` (`paraphrase-multilingual-MiniLM-L12-v2`, `ms-marco-MiniLM-L-6-v2`)
- **PDF & NLP:** `PyMuPDF==1.24.13`, `pypdf>=6.0.0`, `langdetect`, `nltk`, `scipy`
- **Local LLM:** Ollama (`qwen2.5:3b` active; `gemma:2b` fallback default in `config.py`)
- **Storage & UI:** SQLite (WAL mode) + Vanilla HTML5/CSS3/ES6 JS SPA
- **Testing:** `pytest`, `pytest-asyncio`, `httpx`

---

## Project Directory Structure

```text
IndicRAG-QA/
├── run.py                          # Quick launcher (default: 127.0.0.1:8000)
├── STATUS.md                       # Runtime health & fallback verification ledger
├── .gitignore
├── backend/
│   ├── .env.example                # Environment variable template
│   ├── pyproject.toml              # Pytest configuration
│   ├── requirements.txt            # Pinned Python dependencies
│   ├── app/
│   │   ├── main.py                 # Uvicorn ASGI forwarder
│   │   ├── api/main.py             # FastAPI endpoints & static SPA mount
│   │   ├── core/                   # Settings, SQLite schema, logging
│   │   ├── ingestion/              # PDF/table extractors, chunking, pipeline
│   │   ├── query/                  # Multilingual processor, event resolver, feedback repair
│   │   ├── retrieval/              # BM25/FAISS/NumPy engine, RRF, CECI, multi-hop, orchestrator
│   │   ├── generation/             # Ollama client, prompt builder, citation grounding
│   │   ├── evaluation/             # Metrics, dataset loader, model verifier
│   │   ├── calibration/            # Exploratory threshold calibration
│   │   └── models/schemas.py       # Pydantic request/response & domain models
│   ├── data/
│   │   ├── dataset/                # Evaluation CSV/JSONL benchmarks
│   │   ├── experiments/            # Frozen milestone metrics & manifests (m4–m10)
│   │   ├── official/               # Place official institutional PDFs here (gitignored)
│   │   ├── uploads/                # User-uploaded PDFs (gitignored)
│   │   ├── indexes/                # Saved BM25/FAISS/NumPy indexes (gitignored)
│   │   └── db/                     # SQLite database (gitignored)
│   └── tests/                      # 19 pytest test modules (279 collected tests)
├── frontend/
│   └── index.html                  # Standalone SPA served at /
├── docs/                           # Architecture, evaluation reports, and UI screenshots
└── scripts/                        # Evaluation, corpus ingestion, and audit scripts
```

---

## Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/Anish-IT-eng/IndicRAG-QA-Evidence-Grounded-Cross-Lingual-Question-Answering-for-Indic-and-Code-Mixed-Languages.git
cd IndicRAG-QA-Evidence-Grounded-Cross-Lingual-Question-Answering-for-Indic-and-Code-Mixed-Languages
```

### 2. Install Python Dependencies
Tested on Python 3.13.5 (Anaconda) and Python 3.10+.
```bash
pip install -r backend/requirements.txt
```
*(Note: `PyMuPDF==1.24.13` is pinned for Windows Application Control compatibility; `pypdf` acts as a pure-Python fallback. If `faiss-cpu` native DLLs are blocked by OS policy, the retrieval engine automatically uses its vectorized NumPy fallback.)*

### 3. Configure Ollama & Local LLM
```bash
ollama serve
ollama pull qwen2.5:3b
```

### 4. Configure Environment Variables
Copy the environment template to `.env` in the project root (where `python run.py` loads it):

**Windows (PowerShell / CMD):**
```powershell
copy backend\.env.example .env
```

**Linux / macOS:**
```bash
cp backend/.env.example .env
```

Update `OLLAMA_MODEL=qwen2.5:3b` in `.env` if you are using `qwen2.5:3b` instead of the `gemma:2b` default.

### 5. (Optional) Ingest Official Corpus PDFs
Place institutional PDFs in `backend/data/official/` and run:
```bash
python scripts/ingest_official.py
```

---

## Running the Application

Start both the FastAPI backend and the standalone web UI from the repository root:
```bash
python run.py
```
*(Use `python run.py --port 8080` to change the port; host defaults to `127.0.0.1`.)*

- **Web UI:** [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
- **Swagger API Docs:** [http://127.0.0.1:8000/api/docs](http://127.0.0.1:8000/api/docs)
- **Health Check:** [http://127.0.0.1:8000/api/health](http://127.0.0.1:8000/api/health)

---

## API Reference

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/health`, `/api/health` | Service health, Ollama reachability, and DB/index counts |
| `GET` | `/documents` | List ingested documents (filterable by `source_type` and `user_id`) |
| `POST` | `/uploads` | Upload and index a user PDF (`multipart/form-data`, optional `wait=true`) |
| `GET` | `/documents/{document_id}/status` | Poll ingestion status for an uploaded document |
| `GET` | `/documents/{document_id}/passages` | Inspect extracted passages and page metadata |
| `DELETE` | `/documents/{document_id}` | Cascading delete from SQLite, relationship graph, and indexes |
| `POST` | `/query` | Execute 3-stage sequential RAG QA and return grounded citations |
| `GET` | `/evaluation/summary` | Protected evaluation summary (`X-API-Key` required) |

---

## Evaluation & Measured Results

All metrics below are taken directly from recorded experiment outputs in `backend/data/experiments/`.

### 1. Retrieval Baseline Comparison (`m4_metrics_summary.json`, 13 answerable queries)
| Retriever | Hit@1 | Hit@3 | Hit@5 | MRR | nDCG@5 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| BM25 Only | 30.77% | 61.54% | 69.23% | 0.4808 | 0.5210 |
| Dense Only (`MiniLM-L12-v2`) | 23.08% | 46.15% | 61.54% | 0.3718 | 0.3691 |
| **Hybrid RRF (BM25 + Dense)** | 15.38% | **76.92%** | **92.31%** | 0.4705 | **0.5561** |

### 2. Cross-Lingual End-to-End Audit (`m10_phase_h_metrics.json`, 240 queries: 180 answerable + 60 unanswerable)
Evaluated across 60 intent groups in 4 languages (`en`, `hi`, `hi-Latn`, `en-hi`) using local `qwen2.5:3b` on CPU:

| Metric | Production (`ConfigA_Production`) | Adaptive Hindi Routing (`ConfigB_AdaptiveE6b`) |
| :--- | :---: | :---: |
| **Overall Hit@5 / MRR** | 10.00% / 0.0931 | **11.11% / 0.1083** |
| **Devanagari Hindi Hit@5** | 4.44% (2/45) | **8.89% (4/45)** |
| **English Combined Answer Success** | 62.22% (28/45) | 62.22% (28/45) |
| **Hinglish (`en-hi`) Answer Success** | 37.78% (17/45) | 37.78% (17/45) |
| **Romanized Hindi (`hi-Latn`) Success** | 31.11% (14/45) | 31.11% (14/45) |
| **Devanagari Hindi (`hi`) Success** | 0.00% (0/45) | **4.44% (2/45)** |
| **Correct Abstention Rate (Unanswerable)** | 96.67% (58/60) | 96.67% (58/60) |
| **False Answer Rate on Unanswerable** | 3.33% (2/60) | 3.33% (2/60) |
| **Citation Page Accuracy** | 98.15% (53/54) | **98.25% (56/57)** |
| **Supported Claims (Answered Queries)** | 100% (82/82) | 100% (85/85) |

---

## Testing

Run the backend test suite (`279` tests collected across 19 files in `backend/tests/`):
```bash
pytest backend/tests/ -v
```
Run targeted suites (e.g., API, sequential fallback, or NumPy dense retrieval fallback):
```bash
pytest backend/tests/test_api.py backend/tests/test_dense_retrieval_fallback.py backend/tests/test_sequential_retrieval_fallback.py -v
```

---

## Limitations & Future Work

- **Devanagari Cross-Lingual Recall Gap:** While adaptive bi-encoder routing doubles Devanagari `Hit@5` (4.44% → 8.89%) without regressing Latin-script queries, cross-lingual recall against English-only PDFs remains low and requires query translation or cross-lingual fine-tuning.
- **English-Trained Reranker:** `ms-marco-MiniLM-L-6-v2` is English-only; replacing it with a multilingual cross-encoder (e.g., `BAAI/bge-reranker-v2-m3`) is a natural next step when hardware budget allows.
- **CPU Inference Latency:** Cold local CPU generation with `qwen2.5:3b` averages ~88–90s when invoked; GPU acceleration or smaller quantized models would substantially reduce latency.
- **Authentication:** `user_id` scoping is currently client-supplied; production multi-user deployment should add server-side authentication (JWT/OAuth2).

---

## Documentation

- [System Architecture](docs/FINAL_PROJECT_ARCHITECTURE.md)
- [Implementation Summary](docs/FINAL_IMPLEMENTATION_REPORT.md)
- [Test & Verification Report](docs/FINAL_TEST_REPORT.md)
- [Generic PDF & Retrieval Fix Report](docs/RETRIEVAL_FIX_REPORT.md)
- [Research Report](docs/indicrag_qa_final_research_report.md)
- [Limitations & Future Work](docs/FINAL_LIMITATIONS_AND_FUTURE_WORK.md)

Additional UI previews: [Chat View](docs/ui_screenshot_chat.png) · [Upload Modal](docs/ui_screenshot_upload_modal.png)

---

## Author & License

**Author:** Anish Nadendla  
**License:** Licensed under the [MIT License](LICENSE).
