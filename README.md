# AI Campaign Automation: How the Whole System Works

A guide to the Bajaj (BFDL) × Attributics **AI Campaign Automation** project: what it is for, how the
17 repositories fit together, and what happens step by step every day.

> **How this was built:** from reading the code in all repos on their PROD branch (trainer: `main`),
> as of 24 Dec 2026. Batch 1 repos (bandits, use-case BE/FE) were read in depth; the rest from their
> entry points, configs, queues and main modules. Things that could not be confirmed are marked
> **(unverified)**. Deeper per-repo notes sit next to this file (see [§12](#12-more-detail)).

---

## Contents
1. [The idea in one minute](#1-the-idea-in-one-minute)
2. [Words you will see everywhere](#2-words-you-will-see-everywhere)
3. [Architecture at a glance](#3-architecture-at-a-glance)
4. [What each repo is for](#4-what-each-repo-is-for)
5. [The daily workflow, step by step](#5-the-daily-workflow-step-by-step)
6. [How the parts talk to each other](#6-how-the-parts-talk-to-each-other)
7. [The data: key Redshift tables](#7-the-data-key-redshift-tables)
8. [The side systems](#8-the-side-systems)
9. [Infrastructure and tech stack](#9-infrastructure-and-tech-stack)
10. [Where to start reading the code](#10-where-to-start-reading-the-code)
11. [Known risks and open questions](#11-known-risks-and-open-questions)
12. [More detail](#12-more-detail)

---

## 1. The idea in one minute

Bajaj sends millions of marketing messages (SMS, RCS, WhatsApp) to customers about loans and offers.
Normally a marketer decides "send message X on channel Y to everyone in list Z". This project replaces
that guess with a **learning system** that decides, **for each customer, every day**:

> *Should we contact this customer today, on which channel, and with which message theme?*

It does this in a loop:

```
   understand each customer ──► pick the best message ──► send it ──► see what happened ──► learn
            ▲                                                                                 │
            └─────────────────────────────────────────────────────────────────────────────────┘
```

- **Understand:** raw Bajaj data (website/app activity, past campaign responses, loan applications,
  offers) is cleaned and turned into a compact numeric "summary" of each customer (192 numbers) by a
  deep-learning model.
- **Pick:** a reinforcement-learning engine (a *contextual bandit*) scores every allowed
  channel × theme option for each eligible customer and chooses one, within the marketer's budget and
  compliance rules.
- **Send:** the campaign backend packages the choices into campaigns and sends them through Karix
  (and prepares Netcore campaigns).
- **Learn:** a few days later the results (opened, clicked, applied, loan progressed) are joined
  back to each decision, and the engine retrains nightly so tomorrow's choices are better.

The marketer stays in control: they define **what is allowed** (audience, channels, templates,
budget, dates, governance); the AI decides **who gets what** within those limits.

---

## 2. Words you will see everywhere

| Term | Meaning |
|---|---|
| **Use case** | One campaign programme defined by a marketer, e.g. "personal-loan cross-sell to existing customers". Has an audience, allowed channels/themes, budget, dates. Stored in `inference.use_case_config`. |
| **Audience** | The SQL query (built in the UI's query builder) that selects who is eligible for a use case. Snapshotted into `inference.use_case_audiance` at launch. |
| **Action / action space** | The menu of options the AI can choose from: channel × creative theme. Stored in `inference.rl_master_action_space`. |
| **Theme** | The creative angle of a message (e.g. urgency, benefit, offer). Templates are tagged with themes. |
| **Template** | The actual message text/layout, registered with the vendor (Karix/Netcore). |
| **Governance** | Rules that stop contact: channel consent, frequency caps (max messages per D15/D45 window), cooldown after an AIP event. |
| **AIP** | A stage in the loan-application funnel; customers who recently reached it are cooled down. *(Likely "Approval In Principle"; the code uses the abbreviation only.)* |
| **Silver / Gold** | Data-lake layers. **Silver** = cleaned copies of raw Bajaj tables (`sil_*`). **Gold** = combined, analysis-ready data (`gold_events`, customer feature store). |
| **Context vector** | The 192-number summary of a customer, produced daily by the XLNet/transformer model. Stored in `inference.user_state_context`. |
| **XLNet** | The sequence model (transformer) that reads a customer's event history and produces the context vector + funnel predictions. Also the name of the queue/job that runs it. |
| **RL / bandit / VW** | Reinforcement learning. Specifically a *contextual bandit* using **Vowpal Wabbit (VW)**: for each customer + option it predicts the value, picks mostly the best, sometimes explores. |
| **Decision** | One row of "customer X gets channel Y + theme Z today" in `inference.rl_decision_log`. |
| **Segment** | A group of decisions with the same use case + channel + theme, which becomes one campaign. |
| **Campaign Bundler** | The name used in code for the campaign backend (`usecase-be`) that turns decisions into campaigns and sends them. |
| **Reward / feedback** | The measured outcome of a decision (open, click, application, …) that the engine learns from. |
| **Champion / promotion** | The current live model; a newly trained model must pass a "gate" to replace it. |
| **PROD / NP\*MUM** | Git branches: PROD = production; NPDMUM/NPQMUM/NPUMUM = non-prod (dev/QA/UAT) environments. |

---

## 3. Architecture at a glance

The system has five layers. Everything shares one AWS **Redshift** warehouse (schema `inference`),
**S3** for files, and **SQS** queues to trigger each stage.

```
┌────────────────────────────────────────────────────────────────────────────────────────────────┐
│ 1. PEOPLE / UIs                                                                                │
│   Marketers ──► usecase-fe (Campaign UI)     Data/ML team ──► rl-model-config-fe (RL Insights) │
│                 content-studio-fe (creatives)                  analytics-ui (ask in English)   │
│                                                                grafana (pipeline health)       │
└──────────────┬──────────────────────────────────────────────────────────┬──────────────────────┘
               │ HTTP                                                     │ HTTP
┌──────────────▼──────────────────────────────┐  ┌────────────────────────▼───────────────────────┐
│ 2. APPLICATION BACKENDS                     │  │ 5. INSIGHT BACKENDS                            │
│   usecase-be  "Campaign Bundler"            │  │   rl-model-config-be (read-only RL evidence)   │
│   content-studio-be (AI creative API)       │  │   analytics-agent (question → SQL → answer)    │
└──────┬───────────────▲──────────────┬───────┘  └────────────────────────────────────────────────┘
       │ writes config │ POST          │ sends
       │ (Redshift)    │ /api/segments │
┌──────▼───────────────┴───┐          ▼
│ 4. DECISION ENGINE       │   ┌────────────────────────┐
│   bandits-service (VW)   │   │ CHANNELS               │
│   decide + learn nightly │   │  Karix (SMS/RCS/WA)    │
└──────▲───────────────────┘   │  Netcore via browser   │
       │ RL_START (SQS)        └────────────────────────┘
┌──────┴──────────────────────────────────────────────────────────────────────┐
│ 3. DATA & ML PIPELINE                                                       │
│   etl-service: raw ─► Silver ─► Gold ─► Parquet (S3)                         │
│        │ XLNET_START (SQS)                                                  │
│   ctx-inference (GPU): Parquet ─► 192-dim context vectors ─► Redshift       │
│   trainer + MLflow: trains/registers the context models                     │
└─────────────────────────────────────────────────────────────────────────────┘
                     All layers read/write  ►  Redshift `inference` schema + S3
```

---

## 4. What each repo is for

Folder names are inside `C:\BFDL-Attributics\ai-campaign-automation\`. Most `om-attributics-*` repos
keep their code one level deeper, in a folder of the same name (Jenkins builds from the outer root).

### Core loop (the product)

| Repo folder | Role in one sentence | Built with |
|---|---|---|
| `ai-campaign-usecase-fe-service` | **The marketer's screen.** Create use cases (5-step wizard), build audiences, manage templates/themes/governance, approve, schedule and launch campaigns, view analytics. | React, TypeScript, Vite, Tailwind/shadcn, TanStack Query |
| `ai-campaign-usecase-be-service` | **The Campaign Bundler.** API behind that screen; stores everything in Redshift; turns daily AI decisions into segments/campaigns, uploads customer lists to S3, sends via Karix in paced chunks. | Node 24, Express 5, TypeScript, `pg`, AWS S3 SDK, croner |
| `ai-campaign-bandits-service` | **The decision engine (the "brain").** Daily: filter eligible customers, score every channel × theme with Vowpal Wabbit, pick within budget, write decisions, hand off. Nightly: learn from outcomes. | Python 3.11, Vowpal Wabbit, pandas/pyarrow, redshift-connector, FastAPI, boto3 |

### Data & ML pipeline (feeds the brain)

| Repo folder | Role in one sentence | Built with |
|---|---|---|
| `ai-campaign-etl-service` | **Data preparation.** Copies raw Bajaj tables into Silver, builds Gold events and the customer feature store, exports Parquet to S3, then triggers the next stages. Also archives old rows weekly. | Python 3.9, psycopg2, pandas, pyarrow, boto3 |
| `ai-campaign-ctx-inference` | **Customer understanding (GPU).** Reads the Parquet event history, runs the XLNet/transformer model, writes each customer's 192-number context vector + funnel predictions, then triggers the RL engine. Can also run training/promotion jobs. | Python, NVIDIA Merlin PyTorch, DuckDB, LightGBM, MLflow |
| `ai-campaign-trainer` | **Model workshop.** Builds training datasets/labels and trains the context models (V5.x), hosts the **MLflow** server/registry that ctx-inference loads models from; also holds an older V4.4 inference worker. | Python, PyTorch/NVTabular, DuckDB, MLflow, FastAPI |
| `ai-campaign-grafana` | **Pipeline health monitor.** Dashboards and 11 hourly alerts over ETL → XLNet → RL → handoff, read straight from Redshift. | Grafana 12, Python dashboard/alert generators |

### Insight tools (understanding the results)

| Repo folder | Role in one sentence | Built with |
|---|---|---|
| `ai-campaign-rl-model-config-be-service` | **RL Insights API.** Read-only view of what the engine did (runs, decisions, performance, conversions, evaluation) + audited "quarantine" actions and a manual "start run" button. | Python 3.12, FastAPI, psycopg2 |
| `ai-campaign-rl-model-config-fe-service` | **RL Insights / Learning Analytics UI** for that API (overview, runs, performance, conversions, evaluation, learning, quarantine, ask-analytics). | React, TypeScript, Vite, nginx |
| `ai-campaign-analytics-agent-service` | **Ask-in-English analytics.** An LLM agent turns a question into SQL, runs it on Redshift and explains the answer (`POST /ask`). | Python, FastAPI, OpenAI, sqlglot |
| `ai-campaign-analytics-ui-service` | Tiny **Streamlit chat page** for the analytics agent (one file). | Python, Streamlit |

### Content & channel execution

| Repo folder | Role in one sentence | Built with |
|---|---|---|
| `campaign-content-studio-be-service` | **AI creative studio API.** Brand knowledge, briefs, occasions, creative generation/"reimagine", media search, template formats for Karix/WhatsApp etc. Vendor-published: **don't commit here**. | Python, FastAPI, Postgres + pgvector, S3, Bedrock/Gemini |
| `campaign-content-studio-fe-service` | The **creative studio UI** (editor, property panels, exports). | React (JS), Vite, Tailwind |
| `ai-campaign-browser` | **Netcore robot.** Netcore has no suitable API, so this service drives the Netcore website in a real browser to create contact lists and SMS/WhatsApp/RCS campaigns, **always stopping at Preview** (never sends). Has an AI fallback and a "healing" agent for when the website changes. | Python, FastAPI, Playwright, Stagehand, OpenAI, Postgres |

### Legacy copies (keep for reference only)

| Repo folder | What it is |
|---|---|
| `ai-campaign-ctx` | Older version of ctx-inference (same history, last change 6 Nov). |
| `ai-campaign-backend` | Older Campaign Bundler; identical routes to usecase-be but without the S3 segment-CSV feature. |
| `ai-campaign-automation` (workspace root) | Copy of usecase-fe; only the Dockerfile differs (points at an older backend host). |

---

## 5. The daily workflow, step by step

### Step 0: Setup (done by a marketer, once per use case)

In **usecase-fe**, the marketer walks the 5-step wizard (`/use-case/new/<step>/:slug`):

1. **Objective:** product hierarchy (business → product), the conversion metric to optimise, cost of
   acquisition (COA).
2. **Budget & Schedule:** budget and run dates.
3. **Audience:** build a query with the visual query builder (or type SQL); the UI sends it to
   `POST /api/init/query` to preview counts. Audience limits from governance apply here.
4. **Channels & Content:** pick allowed channels (SMS / RCS / WhatsApp) and the templates/themes for
   each. Themes feed the **action space** (`inference.rl_master_action_space`) that the AI may choose from.
5. **Review & Launch:** check everything and launch. Launch snapshots the audience into
   `inference.use_case_audiance` and activates the use case (`use_case_config`, `use_case_day`).

Global rules (channel consent, frequency capping, RCS limits, audience limits) are set separately
on the **Governance** pages and apply to all use cases.

After this, the marketer does nothing daily until approval/launch of the generated campaigns.

### The automated daily chain

```
 (trigger)        ETL                 GPU model               RL engine                 Campaign Bundler        Channels
    │              │                      │                        │                           │                    │
 ①  │─STARTETL───►│                      │                        │                           │                    │
    │  process-   │ raw ─► Silver ─► Gold │                        │                           │                    │
    │  execution  │ ─► Parquet to S3      │                        │                           │                    │
 ②  │             │──XLNET_START────────►│                        │                           │                    │
    │             │──ETL_COMPLETED (feedback queue)──────────────►│ (outcomes ready for learning)│                    │
 ③  │             │                      │ vectors ─► Redshift    │                           │                    │
    │             │                      │──RL_START─────────────►│                           │                    │
 ④  │             │                      │                        │ prepare ─► score ─►       │                    │
    │             │                      │                        │ allocate ─► rl_decision_log                    │
 ⑤  │             │                      │                        │──POST /api/segments──────►│                    │
    │             │                      │                        │                           │ group into segments│
    │             │                      │                        │                           │ CSV ─► S3          │
 ⑥  │             │                      │                        │          marketer approves & launches (UI)     │
    │             │                      │                        │                           │──send job (Karix)─►│
 ⑦  │   …days later: responses arrive in Bajaj raw data ─► ETL attaches rewards to decisions                      │
 ⑧  │             │                      │                        │ nightly learn ─► gate ─► new champion model    │
```

**① ETL runs (etl-service).** A `STARTETL` message on SQS `…campaign-manager-process-execution`
starts `components/sqs_consumer.py` → `components/main.py`, which for each pending date runs:

- **Silver** (`components/silver/main.py`): copies Bajaj raw tables (schema `dev`) into cleaned
  `inference.sil_*` tables:

  | Raw source | Silver target |
  |---|---|
  | `adobe_hit_data_summary` (website/app clicks) | `sil_adobeevents` |
  | `campaign_response_summary_new` (sent/open/click) | `sil_campaignresponse` |
  | `user_profile_new` | `sil_userprofile` |
  | `user_transaction_summary_new` (applications/loans) | `sil_usertransaction` |
  | `offer_master_new` | `sil_useroffer` |
  | `application_rejection_data_new` | `sil_applrejection` |

  plus identity mapping (`sil_customeridentity`, `sil_guestidentity`) and campaign aggregates.
- **Gold** (`components/gold/main.py`): merges the three activity streams into one customer event
  stream `gold_events`, builds the customer feature store (`gold_customerfeaturestore` + history),
  daily features and campaign-engagement features.
- **Export:** writes daily event/training **Parquet** to S3 (`s3://bfsi-prod-attributics-ai-raw/…`).
- **Notify:** `gold/notification/sqs_xlnet_notification.py` sends `XLNET_START`;
  `sqs_rl_notification.py` sends `ETL_COMPLETED` to the RL feedback queue.

**② – ③ Customer understanding (ctx-inference, GPU).** `inference_service/app/sqs_worker.py` picks up
the XLNET job, resolves the production model from **MLflow** (trained by the trainer repo), scores every
customer's event sequence in batches (DuckDB reads Parquet, CUDA scores), and writes:

- a **192-dimension context vector** per customer → `inference.user_state_context`;
- funnel predictions (likelihood of reaching loan-funnel stages).

Then `rl_notifier.py` publishes `RL_START` on `…campaign-manager-RL-execution`.

**④ Decision (bandits-service).** The deployed container runs `workflow` mode
(`sqs/workflow_worker.py --role all`), three cooperating processes:

- **completion** listens for `RL_START` (and manual `RUN_USE_CASE`);
- **feedback** listens for `ETL_COMPLETED`;
- **decision** waits until ETL, feedback and XLNet are all done for the same date
  (tracked in `inference.rl_pipeline_run`), then runs `daily_batch.run(phase="all")`.

For **each active use case**:

1. **Prepare** (`inference/prepare_stage.py`): load the saved audience → remove customers who fail
   **governance** (no consent, frequency cap hit, AIP cooldown) → attach the 192-dim vector, Gold
   profile and engagement features → stage rows in `inference.rl_inference_stage`.
2. **Score** (`inference/pipeline.py`): Vowpal Wabbit scores **every allowed channel × theme** for
   every customer (in parallel chunks).
3. **Allocate:** a budget allocator decides who actually gets contacted and with what: mostly the
   model's best choice, a small **exploration** share (epsilon/random) so the engine keeps learning,
   all within the use case's daily budget.
4. **Write:** one bulk COPY into `inference.rl_decision_log` (+ `rl_decision_artifact`), plus an S3
   archive of the run.

**⑤ Handoff (bandits → usecase-be).** The engine calls `POST /api/segments` on the Campaign Bundler
(`CAMPAIGN_BUNDLER_API_URL`). The Bundler (`src/controllers/decisions.controller.ts`) groups today's
decisions by use case + channel + theme into `inference.decision_segment` /
`decision_segment_user`, names each campaign, and uploads each customer list as CSV to S3
(`Netcore_segments/<date>/<campaign>.csv`).

**⑥ Approve, launch and send (usecase-fe → usecase-be → Karix).** In the UI's campaigns flow
(configure → approve → queue → schedule → launch-progress) the marketer reviews segments and
launches (`POST /api/karix/launch`, at least 60 min ahead). The **send job**
(`src/jobs/karixSendJob.ts`, every minute when `KARIX_SEND_JOB=on`) sends in chunks of 2,500, paced
per channel, and writes one `inference.template_assignment_user` row per recipient **with its
`decision_id`**. That link is what lets results be traced back to the AI's decision.
For **Netcore**, the S3 CSVs are the input the **browser** service uses to build contact lists and
campaigns up to Preview *(how a Netcore job is triggered in prod is unverified; see §11)*.

**⑦ Outcomes.** Customer responses (opens, clicks, applications, funnel progress) arrive in Bajaj's
raw tables, flow through the next ETL run, and are attached as **rewards** to the original rows in
`rl_decision_log`. A decision becomes "mature" once its attribution window has closed.

**⑧ Learning (bandits-service, nightly).** The feedback process trains one shared VW model on mature
decisions, evaluates it (`inference.rl_model_evaluation`), and passes it through a **promotion gate**.
A passing model is uploaded to S3 (`…/rl-decisioning-engine/online_models`) and marked `CURRENT` in
`inference.rl_model_registry`; tomorrow's step ④ uses it.
*Note: until `RL_GATE_BLOCK_FROM` (2027-04-30) gate failures are only logged and the model still goes live.*

**Throughout: monitoring.** Grafana checks each night's stages (ETL done? vectors written? decisions
made? handed off?) and alerts via a webhook if any stage is late or empty.

### Separately: improving the customer-understanding model (not daily)

```
trainer: build labelled datasets from Gold/Silver (did the customer reach funnel stage X within N days?)
   ─► train V5.x transformer ─► evaluate ─► register in MLflow (staging)
ctx-inference (trainer mode): TRAIN / PROMOTE_AND_BACKFILL jobs ─► promote to production alias
   ─► back-fill history so all dates use the same model ─► daily inference picks it up
```

---

## 6. How the parts talk to each other

### SQS queues (the pipeline "relay batons")

Queue names are `bfsi-prd/prod-queue-ai-…` in `ap-south-1`.

| Queue | Sent by | Read by | Message | Meaning |
|---|---|---|---|---|
| `campaign-manager-process-execution` | *(not in these repos: external scheduler, unverified)* | etl-service | `STARTETL` | Run today's ETL |
| `etl-archival-execution` | *(unverified)* | etl-service | `ARCHIVE` | Archive old Redshift rows to S3 |
| `campaign-manager-XLNET-execution` | etl-service | ctx-inference | `XLNET_START` | Parquet ready, compute context vectors |
| `campaign-manager-RL-execution` | ctx-inference; rl-model-config-be (manual) | bandits-service | `RL_START`, `RUN_USE_CASE` | Vectors ready / run one use case |
| `rl-feedback-execution` | etl-service | bandits-service | `ETL_COMPLETED` | New outcome data ready to learn from |

### HTTP calls between repos

| Caller | Callee | Endpoint(s) | Purpose |
|---|---|---|---|
| usecase-fe | usecase-be | ~75 routes under `/api/*` | Everything the marketer does |
| bandits-service | usecase-be | `POST /api/segments` | Hand off today's decisions |
| rl-model-config-fe | rl-model-config-be | `/api/insights/*` | RL insights screens |
| rl-model-config-be | analytics-agent | `POST /ask` (via `/api/insights/ask`) | "Ask analytics" |
| analytics-ui | analytics-agent | `POST /ask` | Chat questions |
| content-studio-fe | content-studio-be | `/api/v1/*` | Creative studio |
| *(Campaign Bundler, per design)* | browser | `POST /make_segment`, `/make_campaign_<channel>`, `GET /jobs/{id}` | Netcore automation; **no caller found in usecase-be code yet** |

### Shared tables are the other big "interface"

Many repos never call each other; they **share Redshift tables**. For example, bandits reads the
use-case config, audience, action space and consent tables that usecase-be writes, directly from
Redshift. Changing a table's columns can silently break another repo. See §7.

---

## 7. The data: key Redshift tables

All in schema `inference` unless noted.

| Table(s) | Written by | Read by | What it holds |
|---|---|---|---|
| raw `dev.*` (`adobe_hit_data_summary`, `campaign_response_summary_new`, `user_profile_new`, …) | Bajaj systems | etl | Source data |
| `sil_*` | etl | etl, trainer | Cleaned Silver copies |
| `gold_events`, `gold_customerfeaturestore(+history)`, daily/engagement features | etl | ctx-inference, trainer, bandits, grafana | Unified customer events & features |
| `user_state_context` | ctx-inference | bandits | 192-dim context vector per customer per date |
| `use_case_config`, `use_case_day`, `use_case_audiance`, `use_case_channel` | usecase-be | bandits, rl-model-config-be | What each use case allows |
| `rl_master_action_space`, `theme`, `template_master` | usecase-be | bandits | Channel × theme menu and templates |
| `channel_consent_selection`, `frequency_cap` | usecase-be | bandits | Governance rules |
| `rl_pipeline_run` | bandits | bandits, grafana | Per-date join of ETL/feedback/XLNet readiness |
| `rl_inference_stage` | bandits | bandits | Temporary prepared rows |
| `rl_decision_log`, `rl_decision_artifact` | bandits (rewards added via ETL/feedback) | usecase-be, rl-model-config-be, grafana, analytics | **The decisions**: who gets what, and later how it went |
| `rl_model_registry`, `rl_model_evaluation`, `rl_learning_ledger` | bandits | bandits, rl-model-config-be | Model versions and evaluation |
| `decision_segment`, `decision_segment_user` | usecase-be | usecase-be (UI) | Decisions grouped into campaigns |
| `template_assignment`, `template_assignment_user` | usecase-be | usecase-be, bandits (maturity join) | What was actually sent, per customer, linked to `decision_id` |

**S3** (`bfsi-prod-attributics-ai-raw` and others): ETL Parquet exports, context-vector outputs and
manifests, RL run archives and model checkpoints, Netcore segment CSVs, ETL archives.
**Postgres/RDS**: MLflow backend + MLOps control tables (trainer/ctx-inference), Content Studio DB,
browser job store.

---

## 8. The side systems

- **RL Insights (rl-model-config-be + fe):** a read-only window into the engine: run history,
  per-use-case performance, conversions, model evaluation, daily tables, learning status. Two write
  actions, both audited: **quarantine** (flag/settle suspicious data so it is not learned from) and
  **start run** (sends `RUN_USE_CASE`). Has its own login.
- **Analytics agent + UI:** type a question ("How many WhatsApp sends converted last week?"); an
  OpenAI-based agent (`components/agent/…`: analytics, decision and unified agents) writes SQL
  (checked with sqlglot), runs it on Redshift and answers. Used from the Streamlit page and from RL
  Insights' "ask analytics" tab.
- **Content Studio (be + fe):** an AI workspace for producing message creatives: brand knowledge,
  briefs, occasions calendar, generate/reimagine creatives, media library with semantic search,
  export in vendor template formats. Separate product with its own DB and auth; delivered by
  Attributics as releases. *(Note: the "Content Studio" card in usecase-fe links to the app's own
  `/templates` page, not to this product.)*
- **Netcore browser service:** for Netcore, which is driven through its website. A job API
  (`/make_segment`, `/make_campaign_sms|whatsapp|rcs`) queues work; one worker runs a recorded
  Playwright script through Login → Setup → Audience → Content → Schedule → **Preview** and stops.
  If the website changed, an AI agent fallback and a "healing" job try to repair the script.
  It never publishes or sends.
- **Grafana:** dashboards + alerts for the nightly chain. Alert limits live in `alerts/alerts.yaml`;
  dashboards are generated by `tools/build_dashboards.py` (never edit generated files by hand).

---

## 9. Infrastructure and tech stack

- **Cloud:** AWS `ap-south-1`: Redshift (main warehouse), S3, SQS, RDS Postgres, Secrets Manager,
  ECS/EC2 (GPU instances for ctx-inference; some services auto-stop when idle).
- **Build/deploy:** every repo has a Dockerfile; Jenkins builds from the outer repo root and injects
  service config. Service hostnames follow `om<repo-name-without-dashes>.bajajfinserv-direct.in`.
- **Branches:** `PROD` (production) and `NPDMUM` / `NPQMUM` / `NPUMUM` (non-prod); trainer uses `main`.
- **Languages:**
  - Python: ETL, ML, RL, insights, agents, Content Studio BE, browser.
  - TypeScript/Node: Campaign Bundler BE + FE, RL Insights FE.
  - React (JS): Content Studio FE.
- **ML:** PyTorch / NVIDIA Merlin + NVTabular (context model), MLflow (registry), Vowpal Wabbit
  (bandit), LightGBM (some features), OpenAI / Bedrock / Gemini (agents and creatives).

---

## 10. Where to start reading the code

| Repo | Start here |
|---|---|
| usecase-fe | `src/routes/index.tsx` (all pages), `src/http/api.ts` (every backend call), `src/http/client.ts` |
| usecase-be | `src/app.ts` (routers), `src/routes/*.routes.ts` → `src/controllers/` → `src/queries/`; `src/controllers/decisions.controller.ts` (handoff); `src/jobs/karixSendJob.ts` (sending) |
| bandits | `README.md`, then `src/rl_decisioning/sqs/workflow_worker.py` → `sqs/workflow.py` → `inference/daily_batch.py` → `prepare_stage.py` → `pipeline.py`; learning in `feedback_loop/` |
| etl | `components/sqs_consumer.py` → `components/main.py` → `silver/main.py`, `gold/main.py`; table names in `utils/config/config.inference.yaml`; `etl.md` for the Gold Events history |
| ctx-inference | `README.md`, `scripts/container_entrypoint.py` (modes), `inference_service/app/sqs_worker.py` → `pipeline.py` → `batch_scorer.py` → `redshift_loader.py` → `rl_notifier.py` |
| trainer | `src/v5/` (dataset, labels, model), `configs/v5_pipeline.yaml`, `mlflow_server/` |
| rl-model-config-be/fe | backend `insights_api` app routes `/api/insights/*`; frontend `src/features/*` |
| analytics-agent | `components/service/api.py` → `components/agent/` |
| browser | `README.md` §2, `service/api.py`, `service/worker.py`, `engines/script/` |
| grafana | `README.md`, `tools/build_dashboards.py`, `alerts/alerts.yaml` |
| content-studio-be | `app/main.py`, `app/api/`, `migrations/` |

---

## 11. Known risks and open questions

**Risks found in the code (worth raising with the team):**
- **usecase-be has no authentication.** All `/api/*` routes are open; identity is an unchecked
  `x-user-id` header. `POST /api/init/query` runs arbitrary SQL from the request against prod Redshift.
- **Secrets in git:** committed `.env` files, hard-coded fallback credentials in
  `usecase-be src/config/index.ts`, vendor tokens in controllers, and a Karix key in the frontend
  bundle (`src/lib/karix-test.ts`).
- **Date mismatch:** bandits sends a `decision_date` but usecase-be always uses today (IST), so
  re-runs/backfills of a past day would build the wrong day's segments.
- **Model gate not enforcing** until 2027-04-30 (`RL_GATE_BLOCK_FROM`).
- **Send job** must run on exactly one instance (code comment) but every container enables it.

**Open questions (not answerable from the code):**
- What sends `STARTETL` (ETL trigger) and `ARCHIVE` each day? Probably an external scheduler.
- How Netcore campaigns are triggered in production: usecase-be does not call the browser service.
- Which inference path is live: ctx-inference V5 bundles (most likely) vs trainer's V4.4 worker?
- Are the legacy repos (`ai-campaign-ctx`, `ai-campaign-backend`, root frontend) still deployed?
- Exact daily timings (IST windows) and ECS task layout were not visible in the repos.

---

## 12. More detail

| Note | Contents |
|---|---|
| [00-map.md](00-map.md) | Quick-scan map of all repos, queues and deep-dive batches |
| [ai-campaign-bandits-service.md](ai-campaign-bandits-service.md) | Deep dive: RL engine, daily flow, learning, tables, env vars |
| [ai-campaign-usecase-be-service.md](ai-campaign-usecase-be-service.md) | Deep dive: every endpoint, send job, Karix/Netcore, S3 |
| [ai-campaign-usecase-fe-service.md](ai-campaign-usecase-fe-service.md) | Deep dive: pages, user journeys, UI → API mapping |

Batches 2–4 (ETL/ML pipeline, insights, content & channels) can be deep-dived the same way to fill in
the parts marked *(unverified)* above.
