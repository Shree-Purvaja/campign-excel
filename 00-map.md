# 00 — Repo map (quick scan)

Scope of this scan: READMEs, dependency files (`package.json`, `pyproject.toml`, `requirements.txt`),
config/env **key names only** (no secret values copied), Dockerfile entry points, SQS queue names and
hostnames referenced in code. Nothing has been read in depth yet — treat "connects to" as *evidence seen*,
to be confirmed in the per-batch deep dives.

Workspace root: `C:\BFDL-Attributics\ai-campaign-automation` (the root folder is itself a repo: the
original frontend). All repos are on **PROD**, except `ai-campaign-trainer` (on **main**).
Most `om-attributics-*` repos keep their code in a nested folder of the same name
(`<folder>/om-attributics-…/`), because Jenkins builds from the outer root.

---

## The big picture

```
                 Bajaj source data (Adobe events, campaign responses, transactions) in Redshift
                                              │
   SQS: …-process-execution ─────────────►  [etl-service]  Silver → Gold tables, customer features, Parquet → S3
                                              │  SQS: …-XLNET-execution  (type XLNET_START)
                                              ▼
                              [ctx-inference]  GPU: XLNet/transformer → 192-dim user context vectors → Redshift
                              (models from [trainer] via MLflow)
                                              │  SQS: …-RL-execution  (type RL_START)
                                              ▼
                              [bandits-service]  Vowpal Wabbit contextual bandit: channel + theme per customer
                                              │  HTTP POST /api/segments, /api/feedback/*  (CAMPAIGN_BUNDLER_API_URL)
                                              ▼
   [usecase-fe] ◄──HTTP──► [usecase-be]  "Campaign Bundler": use cases, segments, templates, governance,
                                              │  launches via Karix (SMS/RCS/WhatsApp) and Netcore
                                              ▼
                              [browser]  drives the Netcore website (Playwright/Stagehand) up to Preview only
                                              │
                                outcomes ──► SQS: …-rl-feedback-execution ──► [bandits-service] learns

  Side apps:   [rl-model-config-fe] ◄─► [rl-model-config-be]  read-only "RL Insights" over Redshift
               [analytics-ui] (Streamlit) ─► [analytics-agent]  text-to-SQL analytics over Redshift (OpenAI)
               [grafana]  dashboards + alerts for ETL → XLNet → RL → handoff
               [content-studio-fe] ◄─► [content-studio-be]  AI creative/template studio (vendor-published)
```

Shared infrastructure seen everywhere: **AWS Redshift** (main data store), **S3**, **SQS** (ap-south-1),
Postgres/RDS (MLOps control tables, MLflow, Content Studio, browser service state).

---

## Per-repo summary

| # | Folder | Purpose (one line) | Tech stack | Seems to connect to |
|---|---|---|---|---|
| 1 | `ai-campaign-bandits-service` | RL decisioning engine: picks channel + creative theme per eligible customer per use case, learns from feedback | Python 3.11, Vowpal Wabbit (`--cb_adf`), FastAPI/uvicorn/gunicorn, pandas/pyarrow, redshift-connector, boto3, sqlglot | Consumes SQS `RL-execution` (`RL_START`) + `rl-feedback-execution`; reads context vectors from Redshift (ctx-inference); calls usecase-be (`CAMPAIGN_BUNDLER_API_URL`: `/api/segments`, `/api/feedback/*`, `/api/governance/consent`); writes `inference.rl_decision_log` (read by rl-model-config-be, usecase-be, grafana) |
| 2 | `ai-campaign-usecase-be-service` | "Campaign Bundler" API: use cases, segments, query builder, templates, themes, governance, queues, auth, campaign launch | Node 24, Express, TypeScript, `pg` (Redshift), AWS S3 SDK, croner (cron jobs), multer, xlsx, winston | Serves usecase-fe; receives segments/feedback calls from bandits; reads `rl_decision_log`; sends via Karix (`instaalerts.zone`, `rcsgui.karix`) and Netcore WhatsApp API; S3 for segment CSVs |
| 3 | `ai-campaign-usecase-fe-service` | Marketer UI for the Campaign Bundler (use cases, campaigns, query builder, templates, mobile preview) | React + TypeScript + Vite, Tailwind/shadcn, TanStack Query/Table, axios, recharts; `server.mjs` (Node) serves the build | usecase-be (`VITE_BACKEND_API_URL`); has a "Content Studio" link |
| 4 | `ai-campaign-etl-service` | Bajaj data ETL: Silver → Gold events, customer feature store, daily features, training/event Parquet; weekly Redshift→S3 archive | Python 3.9, psycopg2, pandas, pyarrow, boto3, structlog, PyYAML, LightGBM | Consumes SQS `process-execution` and `etl-archival-execution`; publishes `XLNET_START` to `XLNET-execution` (→ ctx-inference); writes Gold tables read by bandits/grafana |
| 5 | `ai-campaign-ctx-inference` | GPU "unified user context" runtime: daily XLNet/transformer inference → 192-dim vectors in Redshift, plus training/promotion jobs | Python, NVIDIA Merlin PyTorch 23.08 image, DuckDB, LightGBM, mlflow-skinny, boto3, psycopg2 | Consumes `XLNET-execution`; publishes `RL_START` to `RL-execution` (→ bandits); loads models from MLflow (trainer); MLOps Postgres control tables |
| 6 | `ai-campaign-trainer` | Model training for the funnel/context models + MLflow server + an older V4.4 batch-inference worker | Python, FastAPI, DuckDB, MLflow, PyYAML; NVTabular/TorchScript (inference_service) | MLflow registry consumed by ctx-inference; also has SQS XLNET/RL code (older path); Redshift, RDS Postgres |
| 7 | `ai-campaign-rl-model-config-be-service` | `rl-backend` / `insights_api`: authenticated read-only API over RL evidence in Redshift, with audited quarantine actions | Python 3.12, FastAPI, uvicorn, psycopg2, boto3 (Secrets Manager) | Serves rl-model-config-fe (`/api/insights`); reads bandits' lifecycle/decision tables; can send `RL_START`/`RUN_USE_CASE` to `RL-execution`; proxies to analytics-agent ("ask analytics") |
| 8 | `ai-campaign-rl-model-config-fe-service` | `rl-frontend`: "Learning Analytics" UI for RL insights | React + TypeScript + Vite, TanStack Query, motion; nginx runtime; Vitest + Playwright | rl-model-config-be (`VITE_INSIGHTS_API_BASE`) |
| 9 | `ai-campaign-analytics-agent-service` | Natural-language analytics agent: question → SQL over Redshift → answer | Python 3.9, FastAPI, OpenAI, sqlglot, psycopg2, Streamlit, structlog | Called by analytics-ui and rl-model-config-be/fe; reads Redshift; config mounted at runtime (`config.inference.yaml`) |
| 10 | `ai-campaign-analytics-ui-service` | Thin Streamlit chat UI for the analytics agent (one file: `streamlit_app.py`) | Python 3.9, Streamlit, requests | analytics-agent |
| 11 | `ai-campaign-browser` | "Netcore service": creates Netcore CEP contact lists and SMS/WhatsApp/RCS campaigns by driving the Netcore website, stops at Preview (never sends) | Python 3.11, FastAPI, Playwright, Stagehand/Browserbase, OpenAI (AI agent + "healing" agent), psycopg (Postgres), boto3 | HTTP API for the Campaign Bundler (usecase-be) per its README (call site not yet found in usecase-be code); segment CSVs from S3; Netcore web UI |
| 12 | `ai-campaign-grafana` | Grafana 12 dashboards + 11 hourly alerts for the ETL → XLNet → RL → handoff pipeline | Grafana 12.2, Python generators/checkers, docker-compose (Postgres stand-in locally) | Reads Redshift tables written by etl, ctx-inference, bandits; alerts to `notificationsservice` webhook |
| 13 | `campaign-content-studio-be-service` | Content Studio API + AI agents (briefs, occasions, media search, template rendering; multi-LLM) | Python 3.10, FastAPI, asyncpg + pgvector (Postgres), S3, Bedrock/Gemini/LangSmith, JWT auth | content-studio-fe; Karix/Infobip/WhatsApp template formats. README: published by Attributics per release, **don't commit here** |
| 14 | `campaign-content-studio-fe-service` | Content Studio UI ("attonomous-studio"): creative editor/studio | React (JS) + Vite, Tailwind, framer-motion, html-to-image, jszip; `server.mjs` | content-studio-be (`VITE_BACKEND_URL_ROOT`) |
| 15 | `ai-campaign-ctx` | **Older** standalone user-context inference runtime (same original repo as ctx-inference, last commit 6 Nov) | Python, Merlin PyTorch image, boto3/s3fs, psycopg2 | Same queues as ctx-inference (`XLNET-execution` → `RL-execution`) |
| 16 | `ai-campaign-backend` | **Older** Campaign Bundler backend (same package name as usecase-be; lacks S3/segment CSV/campaign-name services) | Node, Express, TS, `pg` | Same as usecase-be (older) |
| 17 | `ai-campaign-automation` (root) | **Duplicate** of usecase-fe (identical except `Dockerfile`) | React + TS + Vite | Points at usecase-be and an `…aicampaignbackendservice` host |

### Message flow (from SQS names and message types)

| Queue (suffix of `bfsi-prd/prod-queue-ai-…`) | Producer(s) seen | Consumer(s) seen | Message types |
|---|---|---|---|
| `campaign-manager-process-execution` | not found in these repos (external scheduler?) | etl-service | — |
| `etl-archival-execution` | not found | etl-service (archive) | — |
| `campaign-manager-XLNET-execution` | etl-service | ctx-inference (ctx, trainer older) | `XLNET_START` |
| `campaign-manager-RL-execution` | ctx-inference, rl-model-config-be | bandits-service | `RL_START`, `RUN_USE_CASE` |
| `rl-feedback-execution` | not confirmed | bandits-service | feedback |

---

## Batches for the deep dive (most central first)

**Batch 1: Decision core (the product's heart)**
1. `ai-campaign-bandits-service`: the RL engine; everything upstream feeds it, everything downstream acts on it
2. `ai-campaign-usecase-be-service`: Campaign Bundler API; defines use cases/action space, receives decisions, launches
3. `ai-campaign-usecase-fe-service`: how marketers configure and launch

**Batch 2: Data & model pipeline (what feeds the engine)**
4. `ai-campaign-etl-service`: Silver/Gold data and features
5. `ai-campaign-ctx-inference`: user context vectors (XLNet) and trigger for RL
6. `ai-campaign-trainer`: model training + MLflow
7. `ai-campaign-grafana`: monitors exactly this pipeline, so a good cross-check of the tables

**Batch 3: Insights & analytics (reading the results)**
8. `ai-campaign-rl-model-config-be-service`: RL Insights API
9. `ai-campaign-rl-model-config-fe-service`: RL Insights UI
10. `ai-campaign-analytics-agent-service`: NL → SQL agent
11. `ai-campaign-analytics-ui-service`: Streamlit front for it

**Batch 4: Channel execution & content**
12. `ai-campaign-browser`: Netcore browser automation
13. `campaign-content-studio-be-service`: creative generation API
14. `campaign-content-studio-fe-service`: creative studio UI

**Batch 5: Legacy / duplicates (diff-only, low priority)**
15. `ai-campaign-ctx`: compare against ctx-inference
16. `ai-campaign-backend`: compare against usecase-be
17. `ai-campaign-automation` (root): compare against usecase-fe (only `Dockerfile` differs)

---

## Open questions to resolve in the deep dives
- Who publishes to `process-execution` (the ETL trigger) and `rl-feedback-execution`? Not found in these repos.
- Does usecase-be actually call the browser (Netcore) service yet, or is it only planned? Only direct Netcore API calls were seen.
- Trainer vs ctx-inference: which inference path is live in prod? (trainer's `inference_service` is "V4.4"; ctx-inference has V5 bundles.)
- Are `ai-campaign-ctx` and `ai-campaign-backend` still deployed anywhere, or fully superseded?
- Several repos commit `.env` / `deploy/production/.env` files. Check whether they hold real secrets (not opened in this scan).
