# RAG Document Q&A

[![CI](https://github.com/theraghavraman/rag-document-qa-production/actions/workflows/ci.yml/badge.svg)](https://github.com/theraghavraman/rag-document-qa-production/actions/workflows/ci.yml)

You upload documents, ask questions about them, and get answers that cite the passages they came from. If the model can't point to a source, the API refuses to answer rather than let it make something up.

It's set up as a multi-tenant SaaS app, not a notebook demo. It has workspaces, roles, API keys, background ingestion, versioned documents, usage limits and Stripe billing.

**Stack:** FastAPI, LangChain, FAISS, PostgreSQL, Redis, Celery, S3 (MinIO locally), Stripe.

## What's been tested

I ran the Docker Compose demo end to end on 15 November 2026, on an M-series Mac with Colima and local models in LM Studio. Sign-up, upload, ingestion, indexing, hybrid search, cited answers, and refusing an off-topic question all worked.

**Not tested yet:** the hosted OpenAI and Anthropic APIs, Stripe, the email sign-up flow, a real S3 bucket, the Kubernetes files and load testing. Treat it as a working demo, not something to deploy as is.

## How it works

1. An upload is checked (size, file type, optional ClamAV scan), stored in S3, and queued.
2. A Celery worker parses it (PDF, DOCX, TXT or Markdown, with Tesseract OCR for scans), chunks it, embeds it, and writes a FAISS index for that version of the document.
3. A question runs dense search and BM25. The two result lists are merged with reciprocal rank fusion, optionally reranked, and the best chunks are sent to the model.
4. The model has to cite chunks as `[S1]`, `[S2]` and so on. If it cites nothing valid, the API returns `grounded: false` and refuses to answer.

```json
{
  "answer": "The sample permits returns within 30 days [S1].",
  "grounded": true,
  "citations_valid": true,
  "sources": [{ "source_id": "S1", "filename": "policy.md", "snippet": "Unused items may be returned within 30 days." }]
}
```

`citations_valid` only means the citations point at real sources. It doesn't check that every claim actually follows from them.

Every query is scoped to a tenant, and so are documents, keys, usage and audit logs. Roles are owner, admin, member and viewer.

## Running it

```bash
cp .env.example .env     # set OPENAI_API_KEY, or see below for local models
docker compose up --build -d
```

- App: http://localhost:8000/app
- API docs: http://localhost:8000/docs
- Mailpit (catches the sign-up emails): http://localhost:8025

Sign up in the app and click the link that arrives in Mailpit. Or create an owner from the command line:

```bash
docker compose exec api python -m app.cli bootstrap --tenant acme --name "Acme" --email admin@acme.example
```

The demo's MinIO, Postgres and Redis containers have no encryption. Don't expose them.

### With local models

Point `OPENAI_BASE_URL` at LM Studio or Ollama, and both chat and embeddings will use it:

```bash
LLM_PROVIDER=openai
OPENAI_API_KEY=lm-studio
OPENAI_BASE_URL=http://host.docker.internal:1234/v1     # Ollama: :11434/v1
OPENAI_CHAT_MODEL=llama-3.2-3b-instruct
OPENAI_EMBEDDING_MODEL=text-embedding-nomic-embed-text-v1.5
```

Llama 3.2 3B worked. A 1.5B coder model didn't answer from the excerpts. If you change the embedding model later, you'll need to upload the documents again.

## Main API routes

| | |
| --- | --- |
| `POST /v1/auth/login` | sign in |
| `POST /v1/documents` | upload |
| `GET /v1/documents` | list documents and their status |
| `POST /v1/documents/{id}/versions` | upload a new version |
| `POST /v1/qa/query` | ask a question |
| `POST /v1/auth/keys` | create an API key (admins only) |
| `GET /v1/workspace/usage` | usage against your plan's limits |

The full list is at `/docs`.

## Tests

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -q
alembic upgrade head && alembic check
```

The model, S3, Redis and Stripe are mocked in the tests. `scripts/evaluate.py` runs a small golden set of questions, and `scripts/loadtest.py` runs a Locust load test.

## If you want to deploy it

Read [docs/PRODUCTION_CHECKLIST.md](docs/PRODUCTION_CHECKLIST.md) first. You'll need managed Postgres with backups, Redis with TLS, a private S3 bucket, ClamAV, SMTP, and Stripe if you want billing. Run the migration job before you roll out a new image, and run only one Celery beat. With `APP_ENV=production`, the app refuses to start on insecure settings.

A few limits:

- Each document gets its own FAISS shard, and one query searches at most 50 documents. A big corpus would need a different index setup.
- OCR is plain Tesseract, so complex tables and handwriting won't come out well.
- Your documents and questions are sent to whichever LLM provider you configure.

MIT.
