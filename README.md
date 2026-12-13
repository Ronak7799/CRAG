# SafeCRAG: Industrial Safety Chatbot (Vercel Edition)

Automated Corrective Retrieval-Augmented Generation (CRAG) pipeline designed for industrial safety compliance, adapted from the original Streamlit project for serverless deployment on **Vercel**.

## Architecture

- **Frontend (`public/index.html`)**: Static web interface replicating the SafetyAssist CRAG Admin Panel (`.pdf`/`.txt` upload, `Ingest ./docs Folder`, `Clear Database & Docs`) and Chat interface with expandable source citations.
- **API (`api/index.py`)**: FastAPI ASGI serverless backend deployed via Vercel Python runtime (`/api/health`, `/api/docs`, `/api/ingest`, `/api/clear`, `/api/chat`).
- **CRAG Pipeline (`pipeline.py`, `crag_nodes.py`, `vectorstore.py`, `loader.py`)**:
  - **Orchestration**: LangGraph (`retrieve -> evaluate -> rewrite loop -> rerank_and_generate`).
  - **Generation LLM**: Google Gemini (`GEMINI_MODEL`, default `gemini-3.5-flash-lite`).
  - **Evaluation & Query Rewriting**: NVIDIA NIM (`NVIDIA_MODEL`, default `nvidia/nemotron-3.5-lightning-30b-a3b`) with automatic Gemini fallback if an endpoint is degraded.
  - **Reranker**: Lightweight pure-Python Okapi BM25 + vector cosine score fusion (replaces `torch` / `BAAI/bge-reranker-v2-m3` to stay well under Vercel's 250 MB serverless bundle limit).
  - **Embeddings**: Auto-selects Ollama (`nomic-embed-text:latest`) if remotely reachable, or Google Gemini Embeddings (`models/gemini-embedding-001`, 768 dims).
  - **Vector Store**: Connects to **Qdrant Cloud** (`QDRANT_URL` + `QDRANT_API_KEY`) for persistent cloud storage on Vercel, with automatic fallback to `/tmp/qdrant_data` (or local `./qdrant_data`).

## Environment Variables for Vercel

Configure these in **Vercel Project Settings -> Environment Variables** (or using `vercel env add`):

- `GOOGLE_API_KEY` — Google Gemini API key (required for generation and cloud embeddings)
- `NVIDIA_API_KEY` — NVIDIA NIM API key (for relevance grading & query rewriting)
- `QDRANT_URL` — Qdrant Cloud cluster URL (recommended for persistent vector storage on Vercel)
- `QDRANT_API_KEY` — Qdrant Cloud API key
- `QDRANT_COLLECTION` — Qdrant collection name (default: `safety_docs`)
- `GEMINI_MODEL` — default `gemini-3.5-flash-lite`
- `NVIDIA_MODEL` — default `nvidia/nemotron-3.5-lightning-30b-a3b`
- `EMBEDDING_PROVIDER` — `auto` (default), `google`, or `ollama`
- `RELEVANCE_THRESHOLD` — default `0.5`
- `TOP_K_RETRIEVE` — default `15`
- `TOP_K_RERANK` — default `5`

## Deploy to Vercel

1. Navigate to the `CRAG` folder:
   ```bash
   cd CRAG
   ```
2. Deploy with Vercel CLI:
   ```bash
   vercel
   ```
3. Add your environment variables in the Vercel dashboard (or via `vercel env add`), then redeploy to production:
   ```bash
   vercel --prod
   ```
4. Open your deployed URL, click **Ingest ./docs Folder** in the Admin Panel sidebar, and start asking safety questions.

## Local Testing

```bash
uv venv .venv
uv pip install --python .venv/Scripts/python.exe -r requirements.txt
.venv/Scripts/uvicorn.exe api.index:app --host localhost --port 8000
```
Open `http://localhost:8000` in your browser.
