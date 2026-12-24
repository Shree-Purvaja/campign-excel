# ai-campaign-bandits-service: RL decisioning engine

Repo: `ai-campaign-bandits-service/` (branch PROD). The code is in the nested folder
`om-attributics-aicampaignbanditsservice/`, because Jenkins builds from the outer root. In this note,
paths are relative to that nested folder unless they start with `../`.
Python package: `rl-decisioning-engine` 0.1.0 (`pyproject.toml`). Packages: `src/rl_decisioning` and `sqs`.

This note comes from reading the code. Where a README or doc says something different, the code
wins and the conflict is listed in section 6. Nothing was installed or run.

---

## 1. What it does and why it exists

Each day, for every **launched use case** (campaign) set up in the Campaign Bundler (usecase-be),
the engine picks one of these for each eligible customer in the use case's saved audience:
- a **channel + creative theme** (an "action" from the master action space), or
- **NO_SEND**.

It stays within the use case's daily budget. Then it tells the Bundler to build send segments
from those decisions.

The parts:
- **Model.** One shared Vowpal Wabbit contextual-bandit model (`--cb_adf --cb_type dr`, with
  quadratic interactions `-q ua -q ca -q fa`; see `src/rl_decisioning/inference/direct_vw.py:30`).
  It is called the "Campaign Decision Model". The current generation key is `campaign-decision-g4`
  (`src/rl_decisioning/shared/storage/model_registry_contract.py:16`). VW gives a cost (a reward
  estimate) for every eligible action.
- **Features.** The model sees:
  - the customer's 192-dim XLNet context vector, written by ctx-inference;
  - Gold customer properties;
  - engagement features (contacts, open and click rates, fatigue).
- **Selection.** A pure-numpy **batch allocator** decides who gets what
  (`src/rl_decisioning/inference/allocation.py`). It works in three steps:
  1. **Model share.** Each customer gets the action with the best
     `reward - λ·cost·(1+β·sends_7d)`. λ is found by binary search so that spend fits the
     model budget.
  2. **Epsilon swap.**
  3. **Random share.**

  Every send carries the probability it was chosen with, so the learner can weight it later.
- **Learning.** The data team's ETL writes finalized rewards into `inference.rl_decision_log`.
  Once a decision's attribution window has closed and the Bundler has actually launched it, the
  row is "matured". A nightly learner then:
  - updates the shared model from those rows;
  - gates the update (warm-up, holdout, DR estimate, distribution shift);
  - publishes it to S3 and to `inference.rl_model_registry`.

  The next day's decisions use that model.
- **Cold start.** With no registered model, the engine runs in "fresh_exploration" mode: epsilon
  = 1 and random_fraction = 1 (`src/rl_decisioning/inference/pipeline.py:620-627`).

It exists so channel/theme choice is learned per customer from outcomes, instead of set by hand.
It also applies consent, frequency caps, the AIP cooldown and budget rules before anything is sent.

---

## 2. Important folders and files, and how to run

### Layout (nested folder)

| Path | What it is |
|---|---|
| `pyproject.toml` | Dependencies (vowpalwabbit==9.11.2, fastapi, gunicorn, pandas, pyarrow, redshift-connector, boto3, sqlglot==30.0.3, psycopg2-binary, sqlalchemy) and console scripts |
| `Dockerfile` | python:3.11-slim. Build from the **outer** folder: `docker build -f om-attributics-aicampaignbanditsservice/Dockerfile .`. Default `CMD ["workflow"]`. Sets `SQS_LISTENER_ACTIVE=true`, `RL_DECISIONING_ENV_FILE=/opt/program/deploy/prod.env` and `REDSHIFT_SECRET_ID`. Health check `GET :8080/health`. Line 2 is reserved for Jenkins' injected `ADD service.conf` |
| `containers/decision-api/entrypoint.sh` | Loads the env file without overriding ECS env vars. If `REDSHIFT_PASSWORD` is not set, it reads the Redshift login from Secrets Manager (`REDSHIFT_SECRET_ID`). Then it dispatches a subcommand (see below). Pipeline commands refuse to run unless `LIFECYCLE_STORE_BACKEND` is redshift-like (`phase1_redshift` in prod) |
| `deploy/prod.env` | Non-secret production settings baked into the image (key names in §4). No credentials |
| `.env.example` | Local template listing every env key |
| `service.conf` (both levels) | Jenkins config: `environment=prd`, `region=ap-south-1` |
| `../.gitlab-ci.yml` | **Tests only** (`pytest om-attributics-aicampaignbanditsservice/tests`). Build and deploy happen in the Jenkins job `Python-Pipeline-ai-campaign-bandits` |
| `sqs/` | Queue workers. `workflow_worker.py` + `workflow.py` (current coordinator), `workflow_store.py` (`inference.rl_pipeline_run`), `workflow_contracts.py` (event validation), `workflow_vectors.py` (RL_START → vector snapshot), `workflow_handoff.py` + `bundler_handoff.py` (POST `/api/segments`), `manual_run.py` (RUN_USE_CASE), `workflow_decision_recovery.py`, `listener.py` (older single-queue worker, `rl-queue`) |
| `src/rl_decisioning/inference/` | Daily decisioning: `daily_batch.py` (per-use-case driver), `prepare_stage.py` (prepare → READY staging), `prepare_inputs.py` + `prepare_chunks.py` (audience → guardrails → features → staging COPY), `pipeline.py` (score READY staging → allocate → persist → archive), `score_chunks.py` / `score_run.py` (parallel VW scoring), `allocation.py` / `allocation_runtime.py` (budget allocator), `category_split.py` (utility/marketing message category), `decision_store.py` (COPY into the decision log and artifact tables), `model_policy.py` (which model to load), `direct_vw.py` (fresh policy, `daily_run_id`), `staging/store.py` (`inference.rl_inference_stage`), `guardrails/` (consent, AIP cooldown, frequency caps, suppression), `enrichment/` (vectors, Gold profile, engagement), `saved_audience.py`, `action_contract.py`, `api/serve.py` (FastAPI) |
| `src/rl_decisioning/feedback_loop/` | Learning: `daily.py` (`learn_daily_shared`, maturity SQL), `run.py` (fixed-cohort and recovery runner), `nightly.py` (`learn_night`: export → learn → gate → publish → commit), `gate.py` (promotion checks), `reader.py` (ready-row query and validation), `redshift_ledger.py`, `quarantine.py`, `queue_status.py`, `sil_labels.py` (TEMPORARY manual labeller), `api/routes.py` (feedback HTTP endpoints) |
| `src/rl_decisioning/shared/` | `config.py` (reward and cost maths, table names), `storage/online_registry.py` (S3 + registry), `storage/model_registry_contract.py`, `use_cases/registry_source.py` (reads use cases from usecase-be's Redshift tables), `use_cases/discovery.py` (which are due), `feedback_contracts/campaign_execution.py` (send-record join), `model/predictor.py` and `vw_formatter.py`, `alerts.py` (email alerts) |
| `src/rl_decisioning/training/` | Offline historical warm-start training and evaluation (`train.py`, `evaluate.py`, `validate_model.py`). `persist_candidate.py` is **retired**. `install_checkpoint.py` is a legacy manual install path |
| `scripts/operations/` | Ops tools (`configure_ecs_worker.py`, `deploy_ecs_worker_image.py`, `recover_workflow_handoff.py`, `migrate_*`, `update_manual_rewards.py`, `verify_parallel_workflow.py`) and `migrations/*.sql` (DDL for `rl_pipeline_run`, `rl_model_registry`, `rl_model_evaluation`, decision-log columns) |
| `docs/` | Large documentation set (`docs/system/01..12`, `docs/operations/*`, ADR 0001). `audit/` holds dated validation evidence. Neither is application code |
| `tests/` | 184 `test_*.py` files (pytest, `pythonpath = ["src", "."]`) |

### Console scripts (`pyproject.toml [project.scripts]`)

| Script | Target | Purpose |
|---|---|---|
| `rl-daily` | `inference.scheduling.daily:main` | Takes a local `fcntl` lock, then runs `daily_batch` as a subprocess with `--require-active-use-case`. Default `--phase prepare` |
| `rl-infer-daily` | `inference.daily_batch:main` | For each due use case, runs `prepare_stage` and/or `pipeline` as subprocesses (`--phase prepare/score/all`). Without a workflow contract, it first runs `learn_daily_shared()` |
| `rl-prepare-stage` | `inference.prepare_stage:main` | Prepares one use case/date up to READY staging |
| `rl-infer` | `inference.pipeline:main` | Scores READY staging for one use case/date and publishes the decisions |
| `rl-queue` | `sqs.listener:main` | Older single-queue SQS worker (RL_START). Not the image default |
| `rl-feedback-learn` | `feedback_loop.run:main` | Runs the nightly learner directly |
| `rl-feedback-status` / `rl-feedback-mature` | `feedback_loop.queue_status:main` | Read-only count of matured rewards. Despite its name, `rl-feedback-mature` does **not** mature anything (its own docstring says so) |
| `rl-feedback-quarantine` | `feedback_loop.quarantine:main` | Release or drop rows that a rejected model learned |
| `rl-train` / `rl-evaluate` | `training.train:main` / `training.evaluate:main` | Offline historical warm start and evaluation from `sil_campaignresponse` + `user_context_state_history` + `gold_customerfeaturestorehistory` |

### Entrypoint subcommands (`containers/decision-api/entrypoint.sh`)

| Subcommand | Runs |
|---|---|
| `serve` | gunicorn+uvicorn `rl_decisioning.inference.api.serve:app` on `:8080` |
| `prepare-stage`, `score-stage`, `daily`, `learn-daily`, `feedback-daily` | The matching module |
| `queue` | `sqs.listener` (legacy) |
| `feedback-queue` / `completion-queue` / `decision-worker` | `sqs.workflow_worker --role feedback/completion/decision` |
| `workflow` (**image default**) | `sqs.workflow_worker --role all`: three child processes in one container (`sqs/workflow_worker.py:226 run_all`). Health ports: decision on 8080, feedback on 8081, completion on 8082. If any child exits, the whole task exits |
| `help` | Prints the list |
| anything else | Executed verbatim |

### How to run (from the README and code; **not verified**, nothing was executed)

```sh
pip install -e ".[dev]"            # from the nested folder
pytest                              # testpaths=tests
python -m rl_decisioning.inference.prepare_stage --use-case-id <ID> --date YYYY-MM-DD
python -m rl_decisioning.inference.pipeline      --use-case-id <ID> --date YYYY-MM-DD
python -m rl_decisioning.inference.daily_batch --phase all --date YYYY-MM-DD [--use-case-id <ID>]
python -m sqs.workflow_worker --role all        # needs SQS_QUEUE_URL + FEEDBACK_SQS_QUEUE_URL
```

Production runs need Redshift, S3 and `REDSHIFT_COPY_IAM_ROLE`. Offline checks use
`--validation-mode --no-redshift --no-upload` or `--dry-run`.

Several modules import `fcntl` (`scheduling/daily.py`, `feedback_loop/run.py`, `sqs/manual_run.py`),
so these commands are **Linux-only**. They will not run natively on Windows.

---

## 3. How the main features flow through the code

### 3.1 Production trigger: the three-role workflow (image default)

`sqs/workflow_worker.py` runs the transport layer. `sqs/workflow.py WorkflowCoordinator`
(built by `build_runtime_coordinator`, `sqs/workflow.py:592`) owns the state. One row per
`source_date` is kept in Redshift `inference.rl_pipeline_run`, with a JSON state blob
(`sqs/workflow_store.py:46`; DDL in `scripts/operations/migrations/20261029_parallel_workflow.sql`).

1. **Feedback role.** Polls `FEEDBACK_SQS_QUEUE_URL` (`…-ai-rl-feedback-execution`), one message
   at a time, with a visibility heartbeat (`poll_queue`, `sqs/workflow_worker.py:110`).
   - Expects `event_type=ETL_COMPLETED`, validated in `sqs/workflow_contracts.py validate_event`.
   - `WorkflowCoordinator.handle_feedback` (`sqs/workflow.py:100`) does the following:
     1. It sets `decision_date` to the **IST date the message arrived**
        (`same_day_decisions=True`), not the ETL's own `decision_date`.
     2. It stores the event.
     3. It claims the feedback branch and runs `learn_daily_shared(event)`
        (`src/rl_decisioning/feedback_loop/daily.py:116`). That call runs the fixed-cohort learner
        in `feedback_loop/run.py run()` (see 3.4).
     4. The result, including the **selected model**, is stored.
     5. If there is no compatible model and no rows, the branch is marked `BLOCKED` instead.
   - The SQS message is deleted only after the coordinator returns a durable result.
2. **Completion role.** Polls `SQS_QUEUE_URL` (`…-campaign-manager-RL-execution`).
   `handle_completion` (`sqs/workflow.py:164`) accepts three message types:
   - `RL_START` from ctx-inference. Stored by `accept_xlnet_notification`
     (`sqs/workflow_store.py:199`). It is later turned into a warehouse vector snapshot by
     `warehouse_completion` (`sqs/workflow_vectors.py:238`). That function pins the newest
     `source_date` in `inference.user_state_context` on or before the message's date. Only
     `source_date` is used; `inference_id` and `output_manifest_uri` are ignored.
   - `XLNET_READY`, a strict manifest-based form. Supported, but no producer was seen.
   - `RUN_USE_CASE` from the rl-model-config dashboard ("Run decisions now").
     `sqs/manual_run.py start_detached` starts a detached `daily_batch --phase all` for one
     use case and date, then calls `create_segments`.
3. **Join.** `_maybe_ready` (`sqs/workflow.py:226`) checks that ETL, feedback and XLNet are all
   `COMPLETE`. If so, it freezes a **decision contract**: `etl_run_id`, `source_date`,
   `decision_date`, `selected_model`, `vector_snapshot`, `due_use_case_ids` (from
   `manual_run.due_without_hand_runs`) and the archive URIs. It validates the timing (the vectors
   must not be published after the end of the decision day) and marks the row `READY`.
   Validation failures mark it `BLOCKED`.
4. **Decision role.** Polls durable jobs every `RL_WORKFLOW_POLL_SECONDS` (default 30). It does
   **not** read SQS. `run_decision_once` (`sqs/workflow.py:387`):
   1. reconciles pending rows;
   2. claims a `READY` row;
   3. calls `RuntimeDecisionRunner.__call__` (`sqs/workflow.py:545`). That writes the contract to
      a file and calls `daily_batch.run(phase="all", push_redshift=True, upload=True,
      workflow_contract=...)`.
   4. On success, saves a completion receipt to
      `s3://$INFERENCE_ARCHIVE_BUCKET/$INFERENCE_ARCHIVE_PREFIX/_workflow_results/<sha>.json`
      (`sqs/workflow.py:466`).
5. **Handoff.** `run_handoff_once` → `sqs/workflow_handoff.py run_handoff` →
   `sqs/bundler_handoff.py create_segments`. This sends one POST to `/api/segments` for all use
   cases that made more than 0 decisions.
   - A future `decision_date` stays `WAITING` and is retried later.
   - Each use case's outcome is persisted, and failures are retried.
   - If some use cases fail inference, `_handoff_completed` still sends segments for the ones
     that succeeded.

`SQS_LISTENER_ACTIVE=false` pauses polling but keeps the health endpoint up
(`sqs/workflow_worker.py:117`).

### 3.2 Per use case: `daily_batch.run` (`src/rl_decisioning/inference/daily_batch.py:146`)

1. **Scope.** The frozen `due_use_case_ids`, or `active_use_case_ids(as_of=date)`
   (`shared/use_cases/discovery.py`). Use cases are read from usecase-be's Redshift tables
   `inference.use_case_config`, `inference.use_case_day` and `inference.use_case_audiance`
   (`shared/use_cases/registry_source.py:235`).
   - "Active" means `use_case_step_completed AND status='launched'`, today is inside
     start_date..end_date, and the weekday is allowed (all 7 days in the code).
   - Channels and themes come from the `choosed_payload` JSON.
   - The daily budget comes from `overall_budget` and the `use_case_day` amounts.
2. **Feedback first.** Only without a workflow contract: `learn_daily_shared()`.
3. For each use case it runs, as subprocesses, `python -m rl_decisioning.inference.prepare_stage`
   and then `python -m rl_decisioning.inference.pipeline`.
   - `run_id = daily_run_id(use_case, date)` (`inference/direct_vw.py:71`).
   - Each child writes `stage_report.json` / `run_report.json`, which is checked
     (`daily_batch.py:220-241`).
   - On failure, a `failure_report.json` is uploaded next to the archive.

### 3.3 Prepare → score → allocate → persist

**Prepare** (`inference/prepare_stage.py:39 _prepare`):
- `pipeline._initialize_run` (`pipeline.py:347`) loads the use case and checks readiness,
  active window and weekday, and that the saved audience is ready
  (`inference/saved_audience.py validate_saved_audience_ready`). It builds `archive_base_uri =
  <inference_s3_prefix>/<uc>/<date>/<run_id>`. The prefix default is hard-coded in
  `shared/use_cases/contract.py:84`.
- Idempotency: if a completed archive exists, it returns `ALREADY_SCORED`. If READY staging
  and a prepared report exist, it reuses them.
- `load_use_case_actions` (`inference/action_contract.py`) maps the selected channels and themes
  to `inference.rl_master_action_space` action IDs.
- `resolve_policy` (`inference/model_policy.py:26`) picks the model:
  - the workflow's pinned `selected_model`;
  - otherwise the `CURRENT` row in `inference.rl_model_registry`;
  - otherwise fresh exploration. It refuses if the learning ledger has CHECKPOINTED rows but no
    published model.
- `prepare_and_stage_inputs` (`inference/prepare_inputs.py:105`):
  1. Requires `audience_sql`. Verifies the workflow's vector snapshot rows.
  2. Reads saved audience members from `use_case_audiance`. Marketer SQL is **not** re-run.
  3. Splits the audience into chunks (`RL_PREPARE_CHUNK_ROWS`) across `RL_PREPARE_WORKERS`
     processes (`prepare_chunks.py`). Per chunk:
     - **guardrails**, `guardrails/eligibility.py`:
       - AIP cooldown (`aip_cooldown.py`, `RL_AIP_COOLDOWN_DAYS`);
       - channel consent (`channel_consent.py`, Gold flags, blocked values from
         `inference.channel_consent_selection`);
       - frequency caps (`frequency_caps.py`, Gold counts versus `inference.frequency_cap`);
       - suppression;
     - **features**:
       - 192-dim latest vector from `inference.user_state_context`
         (`enrichment/context_vectors.py`);
       - Gold profile (`enrichment/profile_reader.py`);
       - engagement (`enrichment/engagement.py`).
  4. Writes `eligibility_outcomes.parquet`. Publishes a `PREPARING` report to S3, then COPYs the
     rows into `inference.rl_inference_stage` (`staging/store.py`). The report becomes `READY`.
     An empty audience gives `NO_AUDIENCE_USERS`; no eligible customers gives
     `NO_ELIGIBLE_USERS`.

**Score** (`inference/pipeline.py:501 _run_inference`):
1. Loads READY staging and the frozen provenance (policy plus master actions).
2. `_allocation_settings` (`allocation_runtime.py:85`) works out:
   - the day's budget: weekly percentage block ÷ days in the block;
   - the cold start: `RL_COLD_START_DAYS`, or a restart from `RL_COLD_START_FROM`;
   - epsilon and random-share decay.
3. `category_plan` (`pipeline.py:646`) sets the utility/marketing split per channel, with prices
   and shared themes from `inference.template_master`.
4. Parallel VW scoring: `ChunkRunner` + `score_chunk` (`score_chunks.py:190`), then
   `collect_scores` (`pipeline.py:657`).
5. `allocate(...)` (`pipeline.py:667`). It aborts if realized spend is over the daily budget.
   Then `assign_categories` (`pipeline.py:678`).
6. Builds decision rows (`build_chunk`, `decision_rows.RunFacts`). Each row records
   `feedback_days = RL_ATTRIBUTION_WINDOW_DAYS`.
7. `copy_decisions` (`pipeline.py:759`, `decision_store.py:496`) COPYs, in one transaction, from
   S3 manifests into **`inference.rl_decision_log`** and **`inference.rl_decision_artifact`**,
   using `REDSHIFT_COPY_IAM_ROLE`.
8. Uploads the archives (`artifacts.py`: decisions parquet/csv, raw VW examples, index). Publishes
   `run_report.json` (`pipeline.py:792`). `mark_scored` (`pipeline.py:798`) deletes the consumed
   staging rows.

### 3.4 Feedback and learning

- **Labels.** The data team's ETL writes `reward`, `reward_event` (and related fields) into
  `inference.rl_decision_log`. Confirmed: `../ai-campaign-etl-service` references
  `rl_decision_log` in `components/silver/events/campaign_response_pipeline.py`. The temporary
  `feedback_loop/sil_labels.py` path is manual-only since 2026-12-02.
- **Maturity.** `_mature_closed_windows` (`feedback_loop/daily.py:65`) sets
  `feedback_status='MATURED'` when all of these hold:
  - the label is present;
  - `rl_decision_artifact.feedback_window_end` has passed;
  - a matching **launched send** exists.

  The send record is built by `send_record_relation`
  (`shared/feedback_contracts/campaign_execution.py`). It joins usecase-be's
  `inference.template_assignment_user` and `inference.decision_segment` back to the decision on
  context, use case, day, channel, theme and category, and requires a Karix `batchid`.
  The no-contract daily path calls this sweep. The fixed-cohort path selects previously MATURED
  rows instead.
- **Learning.** `feedback_loop/run.py run()` → `nightly.learn_night` (`nightly.py:607`):
  1. **Starting model.** Restored from the registry and S3 into `ONLINE_CHECKPOINT_DIR`.
  2. **Export.** Ready rows are UNLOADed to `s3://…/online_models/_night_exports/<key>/<uuid>/`;
     the export is always deleted afterwards (`nightly.py:181-199`).
  3. **Hold out and learn.** Test rows are held out, the rest is learned with cost = −reward
     (`RL_COST_CENTRED=1`, ADR 0001; `shared/config.py:116`). Rewards outside `[0, 1+k]` are
     poisoned and alerted.
  4. **Gate.** `gate.evaluate` (`feedback_loop/gate.py:336`) checks progressive loss, a DR
     estimate per 100, distribution shift and minimum test rows. The checks are skipped during
     `RL_GATE_WARMUP_DAYS`. Before `RL_GATE_BLOCK_FROM`, failures are only logged. From that
     date, a failed model is `REJECTED` and its rows are `QUARANTINED`.
  5. **Publish.** `_publish` (`nightly.py:1213`) → `OnlineModelRegistry.register_release`
     (`shared/storage/online_registry.py:372`). It uploads the checkpoint to
     `ONLINE_MODEL_S3_PREFIX`, inserts a `CURRENT` row and archives the previous `CURRENT`.
     The evaluation goes to `inference.rl_model_evaluation`; per-row fates go to
     `inference.rl_learning_ledger`.
- **Feedback HTTP endpoints exposed by this service** (`feedback_loop/api/routes.py`, mounted in
  `inference/api/serve.py:143`; only when running `serve`):
  - `POST /api/feedback/transition`
  - `POST /api/feedback/mature-pending`
  - `POST /internal/v1/rewards/{decision_id}`
  - `/internal/v1/executions` returns 410 (retired)

### 3.5 Training and promotion

- **Online promotion** is the gated nightly publish above. "CURRENT" means "selected serving
  release", not "proven better" (`online_registry.py` docstring).
- **Offline training** (`rl-train`, `training/train.py`) builds an observational warm start from
  history. Its own docstrings say these rows are not eligible for OPE or production promotion.
  `persist_candidate.py` is retired: it fails before any upload. `install_checkpoint.py` is a
  manual path gated by `APPROVE_MODEL_INSTALL=yes` for local `MODEL_PATH` files. The online
  path does not use it.

### 3.6 Legacy worker (`sqs/listener.py`, `rl-queue`)

The older path. It consumes `RL_START` on one queue and optionally runs feedback
(`SQS_RUN_FEEDBACK`, `false` in prod.env). It runs each active use case through `daily_batch`,
then calls `create_segments`. Future-date segment calls are queued in a local file,
`SQS_SEGMENTS_DUE_FILE`. Kept, but not the image default.

---

## 4. Interfaces

### Queues (region ap-south-1)

| Queue (prod.env key) | Direction | Message | Producer, as checked |
|---|---|---|---|
| `SQS_QUEUE_URL` = `bfsi-prd-queue-ai-campaign-manager-RL-execution` | consume (completion role) | `{"type":"RL_START","event_id","inference_id","output_manifest_uri","source_date"}`, sent as a bare JSON body. `{"payload":{...}}` wrapping is also accepted | ctx-inference `inference_service/app/rl_notifier.py send_rl_start`: **matches** |
| same queue | consume | `{"payload":{"type":"RUN_USE_CASE","use_case_id","decision_date","requested_by"}}` | rl-model-config-be `runs.py:154`: **matches** |
| same queue | consume | `event_type=XLNET_READY` with a `vector_snapshot` manifest | no producer found |
| `FEEDBACK_SQS_QUEUE_URL` = `bfsi-prod-queue-ai-rl-feedback-execution` | consume (feedback role) | `{"event_type":"ETL_COMPLETED","etl_run_id":"ETL-YYYYMMDD-001","source_date","decision_date","etl_completed_at"}`. `etl_completed_at` has no timezone and is read as IST | etl-service `components/gold/notification/sqs_rl_notification.py:89`: **matches** |

The service publishes **no** SQS messages. Optional SNS (`XLNET_EVENT_SNS_TOPIC_ARN`) exists only
in the legacy listener.

### HTTP calls it makes

- `POST {CAMPAIGN_BUNDLER_API_URL}/api/segments` with body
  `{"use_case_ids":[int...],"decision_date":"YYYY-MM-DD"}` (`sqs/bundler_handoff.py:85`).
  - Timeout is (10, 300) s. Retries are `CAMPAIGN_BUNDLER_ATTEMPTS` (3) at
    `CAMPAIGN_BUNDLER_RETRY_SECONDS` (60) apart.
  - Success means a per-use-case result of 201, or 409 with "already launched".
  - Confirmed in usecase-be: `src/routes/decisions.routes.ts:7` → `DecisionsController.createSegments`,
    mounted under `/api` (`src/app.ts:77`). It groups that day's `inference.rl_decision_log` rows
    into `decision_segment` and `decision_segment_user`.
- Email alerts: `POST http://notificationsservice.bajajfinserv-direct.in/v1/notifications`
  (template AICMRLALERT) when `ALERT_EMAIL_TO` is set (`shared/alerts.py:13`).
- **Not found in code**: any call to `/api/feedback/*` or `/api/governance/consent` on the
  Bundler. See section 6.

### HTTP it exposes (only under `serve`; `inference/api/serve.py`)

`GET /ping`, `/`, `/health`, `/health/control-plane`, `POST /invocations` (action-score preview,
no sending), `/internal/v1/use-cases/sync|register` (these say the config is owned by the
backend), `GET /internal/v1/lifecycle/dashboard`, `GET /internal/v1/decisions`, plus the
feedback routes in 3.4.

The deployed `workflow` mode only serves a minimal `/health` from `sqs/listener.py
start_health_server`.

### Redshift (schema `inference`; `REDSHIFT_SOURCE_SCHEMA` and `REDSHIFT_LIFECYCLE_SCHEMA` both default to `inference`)

**Writes / owns**

| Table | Where |
|---|---|
| `rl_decision_log` (canonical, enforced by `shared/redshift_contract.py`) | Written by `decision_store.copy_decisions`. Maturity and learning columns are updated by `feedback_loop/daily.py` and `nightly.py`. Read by usecase-be, rl-model-config-be and grafana |
| `rl_decision_artifact` | `decision_store.py:791`, read by feedback |
| `rl_inference_stage` | `inference/staging/store.py:18` |
| `rl_pipeline_run` | `sqs/workflow_store.py` |
| `rl_model_registry`, `rl_model_evaluation` | `shared/storage/model_registry_contract.py` |
| `rl_learning_ledger` | `shared/config.py:134` |
| `rl_master_action_space` | Read at inference; created by `scripts/operations/create_master_action_space.py` |

**Reads (owned by others)**

| Table | Owner and where |
|---|---|
| `user_state_context` | ctx-inference; `enrichment/context_vectors.py`, `sqs/workflow_vectors.py:28` |
| `gold_customerfeaturestore` | etl; profile, consent and frequency |
| `sil_campaignresponse`, `sil_customeridentity`, `sil_usertransaction` | etl; mostly training |
| `gold_customerfeaturestorehistory`, `user_context_state_history` | Training only |
| `use_case_config`, `use_case_day`, `use_case_audiance`, `channel_consent_selection`, `frequency_cap`, `template_master`, `template_assignment_user`, `decision_segment` | usecase-be |
| `rl_creative_theme_mapping2`, `message_templates` | Training theme resolution |

### S3 (bucket `bfsi-prod-attributics-ai-raw`)

| Path | Contents and where it is built |
|---|---|
| `…/bajaj-ai-dev/rl-decisioning-engine/inference/<uc>/<date>/<run_id>/` | Preparation report, `prepared_eligibility.parquet`, `input.parquet`, decision archives, `run_report.json`, `failure_report.json`. Temporary `_stage/`, `_parts/` and `_copy/` prefixes. Built in `pipeline.py:466`, `artifacts.py`, `prepared_run.py` |
| `…/rl-decisioning-engine/inference/_workflow_results/<contract-sha>.json` | Workflow completion receipts (`sqs/workflow.py:466`) |
| `…/rl-decisioning-engine/online_models/…` | Model checkpoints and metadata (default in `online_registry.py:150`, override `ONLINE_MODEL_S3_PREFIX`). `_night_exports/` is temporary |

Local disk: `ONLINE_CHECKPOINT_DIR` (prod `runtime/model/live`, retention 10),
`RL_WORKFLOW_OUTPUT_DIR` (`runtime/workflows`), `SQS_LOG_DIR` (day-wise log file).

### Environment variables (names only)

| Area | Keys |
|---|---|
| Runtime and env | `APP_ENV`, `ENV`, `AWS_REGION`, `AWS_DEFAULT_REGION`, `RL_DECISIONING_ENV_FILE`, `RL_APP_ROOT` |
| Redshift | `REDSHIFT_HOST/PORT/DBNAME/USER/PASSWORD` (or `REDSHIFT_SECRET_ID`), `REDSHIFT_SSLMODE`, `REDSHIFT_CONNECT_TIMEOUT`, `REDSHIFT_COPY_IAM_ROLE` |
| Lifecycle store | `LIFECYCLE_STORE_BACKEND`, `LIFECYCLE_DB_PATH`, `REDSHIFT_LIFECYCLE_SCHEMA`, `REDSHIFT_LIFECYCLE_TABLE_PREFIX`, `REDSHIFT_DECISION_LOG_TABLE` |
| Source tables | `REDSHIFT_SOURCE_SCHEMA`, `REDSHIFT_USER_PROFILE_HISTORY_TABLE`, `REDSHIFT_CAMPAIGN_ACTION_TABLE`, `REDSHIFT_AIP_DATE_TABLE/COLUMN` |
| Queues and workflow | `SQS_QUEUE_URL`, `FEEDBACK_SQS_QUEUE_URL`, `SQS_LISTENER_ACTIVE`, `SQS_MAX_MESSAGES`, `SQS_WAIT_TIME_SECONDS`, `SQS_VISIBILITY_TIMEOUT`, `SQS_RUN_FEEDBACK`, `SQS_LOG_DIR`, `QUEUE_HEALTH_BIND/PORT`, `RL_WORKFLOW_SCHEMA`, `RL_WORKFLOW_POLL_SECONDS`, `RL_WORKFLOW_OUTPUT_DIR`, `WORKFLOW_ARTIFACT_MAX_BYTES` |
| Bundler | `CAMPAIGN_BUNDLER_API_URL`, `CAMPAIGN_BUNDLER_ATTEMPTS`, `CAMPAIGN_BUNDLER_RETRY_SECONDS` |
| Storage | `INFERENCE_ARCHIVE_BUCKET`, `INFERENCE_ARCHIVE_PREFIX`, `ONLINE_MODEL_S3_PREFIX`, `ONLINE_CHECKPOINT_DIR`, `ONLINE_CHECKPOINT_RETENTION`, `MODEL_REGISTRY_KEY`, `S3_ENDPOINT_URL`, `AWS_CA_BUNDLE` |
| Model and policy | `RL_ATTRIBUTION_WINDOW_DAYS` (code default 30, prod 1), `RL_COLD_START_DAYS`, `RL_COLD_START_FROM`, `RL_VW_LEARNING_RATE`, `RL_COST_CENTRED`, `RL_REWARD_BONUS_K`, `RL_AIP_COOLDOWN_DAYS`, `RL_GATE_WARMUP_DAYS`, `RL_GATE_ALLOW_WARMUP_PROMOTION`, `RL_GATE_BLOCK_FROM`, `RL_MAX_CONTEXT_VECTOR_AGE_DAYS`, `RL_MIN_CONTEXT_VECTOR_COVERAGE`, `RL_CONTEXT_VECTOR_MODEL_IDENTITY`, `RL_ENGAGEMENT_SOURCE_TIMEZONE` |
| Throughput | `RL_PREPARE_CHUNK_ROWS/WORKERS`, `RL_SCORE_CHUNK_ROWS/WORKERS`, `GUNICORN_WORKERS`, `API_BIND` |
| Alerts | `ALERT_EMAIL_TO`, `ALERT_NOTIFICATION_URL/CODE`, `RL_DASHBOARD_URL` |
| Legacy | `MODEL_PATH`, `CHAMPION_MANIFEST_PATH`, `REQUIRE_COMPATIBLE_CHAMPION`, `MODEL_S3_PATH`, `VALIDATE_ACTION_SPACE_REDSHIFT`, `EC2_API_URL`, `USE_CASE_ID`, `ONLINE_USE_CASE_ID`, `XLNET_EVENT_SNS_TOPIC_ARN`, `XLNET_EVENT_OUTPUT_DIR` |

---

## 5. What would break without it

- **No daily decisions.** `inference.rl_decision_log` stops getting rows, so usecase-be's
  `POST /api/segments` returns 404 "No decisions found" and builds no segments. No Karix or
  Netcore campaigns go out for RL-driven use cases.
- **RL_START and ETL_COMPLETED messages pile up** on the RL-execution and rl-feedback queues,
  or go to the DLQ. Nobody else consumes them.
- **No learning.** Rewards written by the ETL are never matured or learned. `rl_model_registry`
  and `rl_model_evaluation` freeze, and the model stops adapting.
- **Downstream pages and alerts lose data.** rl-model-config-be/fe "RL Insights", the "Run
  decisions now" button (RUN_USE_CASE), and grafana's RL/handoff panels and alerts all read
  this service's tables (`rl_decision_log`, `rl_pipeline_run`, `rl_model_registry`).
- **Governance enforcement goes.** Consent, frequency caps and the AIP cooldown are applied
  here, before decisions exist. The Bundler groups whatever is in the decision log.

---

## 6. Unclear / unverified items

1. **The map's interface claim is wrong.** `00-map.md` says this service calls
   `/api/feedback/*` and `/api/governance/consent` on the Bundler. The code shows:
   - **`/api/feedback/*` are endpoints this service exposes** (`feedback_loop/api/routes.py`).
     They are only live under `serve`, which is not the image default. No caller was found in
     usecase-be. Whether anything calls them is **unverified**.
   - **No `/api/governance/consent` call exists.** Consent is read straight from Redshift
     `inference.channel_consent_selection` (`guardrails/config_store.py`). usecase-be has
     `GET /api/governance/channel-consent`, which this service does not use.
2. **`decision_date` is ignored by usecase-be.** `createSegments` builds segments for
   `todayInIst()` and ignores the `decision_date` that `bundler_handoff.py` sends. The handoff
   holds future dates, but a **past-date** recovery or manual run would make the backend build
   today's segments instead. Not tested live.
3. **The ETL's `decision_date` is overridden.** The feedback role uses the IST arrival date of
   the message (`sqs/workflow.py:103-111`). The etl-service sets `decision_date = source_date + 1`.
   These agree for a normal nightly run; edge cases (re-runs, backfills) are unverified.
4. **Stale docs.** The README says "default daily and SQS workflows stop at READY staging"
   and names `campaign-decision-g1`. In the code, the workflow role runs `phase="all"`
   (`sqs/workflow.py:560-563`) and the model key is `campaign-decision-g4`. Other docs under
   `docs/` may be stale in the same way; only the README was compared.
5. **Prod state is unknown.** It is unverified that the DDL in
   `scripts/operations/migrations/` (e.g. `rl_pipeline_run`, the shared registry layout) has
   been applied in prod, and whether the registry is still "legacy" (which would make feedback
   return `MIGRATION_REQUIRED`).
6. **`XLNET_READY` (manifest form) has no producer** in ctx-inference. It looks like an
   unused, future contract.
7. **`rl_budget_ledger`** is defined in `shared/config.py:135` and checked by
   `scripts/operations/validate_redshift_rl_tables.py`, but no runtime code uses it. Its
   purpose is unclear.
8. **The gate is not yet blocking.** Rejection only starts on `RL_GATE_BLOCK_FROM` (prod value
   2027-04-30). Until then, failed candidates still go live and the failures are only logged.
   This is intentional per the prod.env comments; it is worth knowing.
9. **ECS deployment details** (task definition, which subcommand ECS really runs, the ALB health
   path) were not visible. The `workflow` default and `deploy/prod.env` are the only evidence.
   The Dockerfile hard-codes a `REDSHIFT_SECRET_ID` ARN (an identifier, not a secret value).
10. **No command was run**, including tests, `--help` and Docker builds. The run commands come
    from the code and README only.
