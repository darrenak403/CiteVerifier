# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo does

CiteVerifier verifies citation titles (mainly Computer Science papers) against DBLP, with optional online/LLM fallback for cases DBLP can't resolve. It ships in two modes: a CLI (`verifier.py`) and a lightweight Web UI/API (`web_app.py`). It depends on a separate sibling service, `DblpService/`, which builds and serves the local DBLP SQLite database that CiteVerifier reads from.

## Architecture

Two independently deployable FastAPI services, intentionally decoupled — they communicate through a **shared SQLite file**, not an HTTP API call at request time:

- **`DblpService/`** (port 8091, host-mapped to 8093 in docker-compose) — downloads `dblp.xml.gz`/`dblp.dtd` from `dblp.org`, parses it, and builds `dblp.sqlite` (with FTS5 virtual tables `title_fts`/`author_fts`) under `DATA_DIR`. Controlled via a web console at `/bootstrap` and JSON APIs (`/api/start`, `/api/stop`, `/api/reset`, `/api/state`, `/api/files`). The build pipeline lives in `DblpService/dblp_builder/pipeline.py` and runs in a background `threading.Thread` managed by `PipelineManager` in `DblpService/app.py`.
- **CiteVerifier root** (port 8092) — `web_app.py` reads `DBLP_DB_PATH` (a `dblp.sqlite` file built by DblpService) directly via `sqlite3`. It never calls DblpService's HTTP API; the two are joined only through the database file (a shared docker volume in `docker-compose.yml`, or a local path when running outside Docker).

**Search path** (`dblp_match.py`): if the DB has `title_fts`, `search_dblp_by_index` is used (FTS5, fast). Otherwise it falls back to `search_dblp_brute_force`, which loads *all* titles into an in-process module-level cache (`_brute_cache` in `web_app.py`) — this cache is never cleared except by restarting the process, so prefer ensuring the DB has FTS5 indexes built.

**CLI verification chain** (`verifier.py`, not used by the web app): `VerificationChain` runs strategies in order — `DblpVerificationStrategy` → `CacheVerificationStrategy` → `APIVerificationStrategy` → `GoogleFallbackStrategy` → `LLMReparseStrategy`. The last two require external API keys and are not wired into `web_app.py`:
  - `GoogleFallbackStrategy` calls Google search through the ScrapingDog SERP API (`checker/clients/scrapingdog_client.py`, `checker/clients/google_search_client.py`) — needs `SCRAPINGDOG_API_KEY`.
  - `LLMReparseStrategy` re-parses malformed raw reference strings using Alibaba Cloud DashScope (Qwen `qwen-flash`) via `parser/llm_parser.py` — needs `DASHSCOPE_API_KEY`. Without these env vars, both fallbacks are inert (the code falls back to defaults/placeholders and logs a warning rather than erroring loudly).
  - PDF reference extraction has two parsers: `parser/grobid_parser.py` (GROBID service) and `parser/llm_parser.py` (LLM-based), used by `verifier.py`'s `FileProcessor`.

**Storage layers**: `runtime_store.py` (CiteVerifier-web's own SQLite telemetry: counters, single/batch search events) is separate from `reference_storage_service.py`, `parsed_references_database.py`, and `unified_database.py`, which back the CLI's persistent verification results (`--database` / `scholar_results.db` by default).

**DBLP coverage caveat**: DBLP only indexes Computer Science venues. A "not found" result for a non-CS paper is expected, not necessarily a sign of a fabricated citation.

**Known footgun**: `PipelineManager` in `DblpService/app.py` uses a plain (non-reentrant) `threading.Lock`. Any method that holds `self._lock` must NOT call `self.snapshot()` (which also acquires `self._lock`) from inside the same `with self._lock:` block — doing so deadlocks the calling thread permanently and, since the lock is never released, eventually wedges *every* request that touches pipeline state (`/api/state`, `/api/start`, etc.) until the container is restarted. `stop()`/`reset()` call `snapshot()` after releasing the lock; `start()` must follow the same pattern.

## Running locally

Docker (recommended — builds both services and shares the DBLP data volume):
```bash
docker compose up -d --build
```
Then open `http://localhost:8093/bootstrap` and click Start to build `dblp.sqlite` (downloads the full DBLP dump, can take a while), then use `http://localhost:8092` for the CiteVerifier web UI/API. Use `docker compose stop` (not `down -v`) to preserve the built DBLP volume between sessions.

Without Docker, run each service in its own venv:
```bash
# DblpService
cd DblpService && python -m pip install -r requirements.txt
DATA_DIR=./data uvicorn app:app --host 0.0.0.0 --port 8091

# CiteVerifier web
cd CiteVerifier && python -m pip install -r requirements.txt
DBLP_DB_PATH=../DblpService/data/dblp.sqlite uvicorn web_app:app --host 0.0.0.0 --port 8092
```

CLI usage (`verifier.py`, requires a pre-built `--dblp-db`):
```bash
python verifier.py --title "Attention Is All You Need" --dblp-db dblp.sqlite
python verifier.py --input references.json --dblp-db dblp.sqlite
python verifier.py --sample
```
Other relevant flags: `--dblp-threshold` (match similarity cutoff, default 0.9), `--dblp-max-candidates`, `--disable-dblp`, `--database` (persistent results DB path), `--clear-db`, `--stats-only`.

There is no test suite, linter config, or build tooling in this repo currently.

## Key env vars

- `DBLP_DB_PATH` (CiteVerifier web) — path to the built `dblp.sqlite`.
- `CITEVERIFIER_DATA_DIR` / `CITEVERIFIER_RUNTIME_DB` (CiteVerifier web) — where `runtime_store.py` telemetry is kept.
- `DATA_DIR`, `DB_PATH`, `CORS_ORIGINS`, `DB_BUSY_TIMEOUT_MS` (DblpService).
- `SCRAPINGDOG_API_KEY`, `DASHSCOPE_API_KEY` — only needed for the CLI's online/LLM fallback strategies, not for the web app's DBLP-only search.
