# CLAUDE.md

## Project: Docs Q&A RAG
Answer questions over a small doc set (20–50 Markdown/HTML pages), with citations,
and refuse when the docs don't contain the answer.

### Build ladder (do in order, don't skip ahead)
After each step is done, put a ✅ next to it so a new chat session knows where to continue.

0. ✅ Script: question in → LLM answer out (raw API call)
1. ✅ Ingest: load docs → chunk → embed → store in Chroma
   - `uv run python -m app.ingest`: 40 guides → 2475 chunks in `vat_guides`; re-run is idempotent (count stays 2475).
2. Retrieve top-k chunks → answer with citations → refuse if no evidence
3. Eval: ~30 test questions with expected source docs; measure hit rate / recall@k; compare chunk sizes
4. FastAPI endpoint + simple Streamlit UI
5. Docker + deploy (swap Chroma to pgvector here) + README (architecture diagram, eval results, trade-offs, limitations)
6. Later: Langfuse tracing, guardrails, GitHub Actions CI running the eval, one agent tool

If I try to jump ahead (e.g., agents before evals work), push back.

## Stack and constraints
- Python 3.12, `uv` for virtual env and dependencies (`uv add <pkg>`; `pyproject.toml` + `uv.lock` are the source of truth)
- LLM: call the provider SDK directly (OpenAI or Anthropic). **No LangChain/LlamaIndex in v1.**
- Vector store: Chroma (local, persistent) for steps 1–4; plain pgvector at step 5
- API: FastAPI + Pydantic. UI: Streamlit
- Tests: pytest. Mock LLM calls in unit tests; never hit the real API in tests by default
- Secrets in `.env` (never committed)
- Keep it simple: no Celery, multi-agent setups, or unnecessary services in this project

## Code standards
- `app/` layout, small focused modules (`ingest.py`, `retrieve.py`, `generate.py`, `evaluate.py`, `api.py`)
- Type hints and Pydantic models for anything crossing a boundary (API, LLM structured output)
- `logging`, not `print`; log token usage and latency per LLM call
- Config (chunk size, top-k, model name) in one settings module, not hardcoded
- Every function with logic gets a test

## Commands
- Create venv: `uv venv && source .venv/bin/activate`
- Add a dependency: `uv add <package>`
- Add a dev-only dependency: `uv add --dev <package>`
- Install (after clone): `uv sync`
- Run tests: `uv run pytest`
- Run API: `uv run uvicorn app.api:app --reload`
- Run eval: `uv run python -m app.evaluate`
