# ai-campaign-usecase-be-service — "Campaign Bundler" backend

Repo folder: `ai-campaign-usecase-be-service/` (git root). Code lives in the nested folder
`om-attributics-aicampaignusecasebeservice/` (Jenkins builds from the outer root). All paths below are
relative to that nested folder unless stated. Package name: `bajaj-campaign-bundler-use-case-be`.
Branch/last commits seen: `096e9e1 new chnages for segments`, `e694fc5 new chnages for netcore`.

---

## 1. What it does and why it exists

This is the Express/TypeScript API behind the marketer UI (`ai-campaign-usecase-fe-service`). In the
pipeline it sits **after** the RL engine (`ai-campaign-bandits-service`) and **before** the messaging
vendors:

```
usecase-fe ──HTTP──► usecase-be (this) ──► Redshift schema `inference` (almost everything)
                         ▲      │
 bandits POST /api/segments     ├─► S3  s3://<bucket>/Netcore_segments/<date>/<campaign>.csv  (read later by ai-campaign-browser)
                                ├─► Karix  (SMS JSON API, RCM scheduleMessage for WhatsApp/RCS, rcsgui template APIs)
                                └─► Netcore WhatsApp template API (template sync only)
```

Responsibilities:

- **Use case setup** (a "use case" = a marketing objective with product hierarchy, conversion metric,
  cost-of-acquisition (COA), budget/schedule, audience SQL, and channels/categories/themes). Stored in
  `inference.use_case_config` and child tables. "Launching" a use case snapshots its audience into
  `inference.use_case_audiance` — this is the eligible audience the bandits engine scores.
- **Governance config** the RL engine reads directly from Redshift: channel consent
  (`inference.channel_consent_selection`), frequency caps (`inference.frequency_cap`), RCS limits,
  audience limits; and the **RL action space** (`inference.rl_master_action_space`), kept in sync with
  the themes table.
- **Segment building ("bundling")**: after the bandits engine writes decisions to
  `inference.rl_decision_log`, it calls `POST /api/segments`. This service groups the day's decisions
  into one segment per vendor/channel/category/theme (`inference.decision_segment` +
  `decision_segment_user`), gives each a campaign name, and uploads a CSV per segment to S3.
- **Templates**: syncs vendor templates (Karix WhatsApp/RCS, Netcore WhatsApp, SMS via CSV upload) into
  `inference.template_master`; lets marketers tag templates with themes; assigns a template (plus
  variable mapping) to each segment (`inference.template_assignment`).
- **Launch**: queues a Karix launch for a segment's assignment; an in-process cron job (every minute)
  sends it in 2,500-recipient chunks to Karix with a future schedule time, records per-user send rows
  (`inference.template_assignment_user`) that carry the RL `decision_id` (this is what links outcomes
  back to decisions for feedback).
- **Read views**: campaigns, queues, analytics funnel, exports, master data dropdowns, query-builder
  catalogue.
- **User auth**: sign-up/login/invitations over `inference.user_auth` / `organization*` (no session or
  token — see §4 security notes).

---

## 2. Important folders and files; how to run

| Path | What |
|---|---|
| `src/server.ts` | Starts Express on `Config.PORT`, then calls `startKarixSendJob()` |
| `src/app.ts` | CORS, JSON body (50 MB), `/` and `/health`, mounts all 25 routers under `/api`, error handler |
| `src/config/index.ts` | All config from env with **hard-coded fallback values** (see §6) |
| `src/config/logger.ts` | winston → `logs/use-case-info.log`, `logs/use-case-error.log`, console; all silent when `NODE_ENV=dev` |
| `src/routes/*.routes.ts` | One router per feature (25 files) |
| `src/controllers/*.ts` | Request validation + orchestration; SQL executed directly from controllers (no repository layer) |
| `src/queries/*.ts` | SQL strings / SQL builders (Redshift dialect) |
| `src/service/redshift.ts` | `pg` Pool to Redshift (`query`, `queryOne`, `withTransaction`, `ping`), max 5 conns, 120 s timeouts, SSL w/o cert check |
| `src/service/connectionPG.ts` | `pg` Pool to RDS Postgres "campaign manager" DB — **only used by `/api/health/postgres`** |
| `src/service/s3.ts`, `src/service/segmentCsv.ts` | S3 `PutObject`; segment CSV builder |
| `src/service/campaignName.ts` | IST date/time helpers, campaign-name builder |
| `src/service/karixPost.ts`, `karixChunkedSend.ts`, `karixPayload.ts`, `assignmentUsers.ts`, `templateMaster.ts` | Karix HTTP posting, chunking/TPS pacing, payload building, per-user send records, template_master upsert |
| `src/jobs/karixSendJob.ts` | The only cron job (croner, every minute) |
| `src/lib/currentUser.ts` | Resolves caller from the **unverified** `x-user-id` header |
| `src/middleware/uploadCsv.ts` | multer memory upload, 5 MB, `.csv` (or `.csv/.xlsx` for themes) |
| `src/data/queryBuilderSeed.ts` | ~4,700-line seed of query-builder tables/fields (imported via `/api/query-builder/import`) |
| `src/interface/*.ts` | TS types per feature |
| `src/utility/` | `index.ts` (validation, scrypt password hashing, variable extraction), `csv.ts`, `createdBy.ts`, `queryBuilderInput.ts` |
| `Dockerfile` | 2-stage node:24.18.0-alpine; build `tsc` → `dist/`; runtime sets `NODE_ENV=prod`, `PORT=8080`, `NODE_TLS_REJECT_UNAUTHORIZED=0`, **`KARIX_SEND_JOB=on`**; healthcheck `wget /health` |
| `docker-compose.yml` | Only a local `postgres:latest` on port 5440 (not used by the app's Redshift path) |
| `.env` | Key names: `PORT, NODE_ENV, CORS_ORIGINS, REDSHIFT_HOST/PORT/DB/USER/PASSWORD, NODE_TLS_REJECT_UNAUTHORIZED, AWS_ACCESS_KEY, AWS_SECRET_KEY, AWS_REGION, AWS_BUCKET_NAME`. **Appears to contain real credentials, committed to git** (`git ls-files` lists it). `logs/*.log` are committed too. |
| `README.md` | Empty |

npm scripts (`package.json`): `dev` = `node --watch src/server.ts` (relies on Node 24 native TS
type-stripping; imports use `.ts` extensions), `build` = `npx tsc`, `start` = `node dist/server.js`,
`lint:check`/`lint:fix` (eslint), `format:check`/`format:fix` (prettier), `prepare` = husky
(pre-commit runs `npm run lint:check`). No tests (`test` script just errors).

Run locally (unverified — not executed): Node 24.18.0 (`.nvmrc`), `npm install`, create `.env`, `npm run
dev`. With no `KARIX_SEND_JOB=on` the send job stays off locally (intended safety). Docker: build from
the **outer** repo root (`COPY om-attributics-aicampaignusecasebeservice/...`), listens on 8080.

Notable dependencies: express 5, pg, @aws-sdk/client-s3, croner, multer, xlsx, slugify, node-fetch,
winston. `bcrypt` and `nodemon` are declared but not imported (passwords use Node `scrypt`).
`typescript` is aliased to `npm:@typescript/typescript6` and `@typescript/native` to
`typescript@^7` — unusual; whether `npx tsc` resolves cleanly is unverified.

---

## 3. How the main features flow through the code

### 3.1 Create and configure a use case (UI wizard, steps 1–5)
1. `POST /api/add/use-cases` → `UseCaseController.addNewUseCase` (`src/controllers/useCase.controller.ts:82`)
   → `INSERT_USE_CASE` (`src/queries/useCaseQuery.ts`) into `inference.use_case_config`. Slug =
   slugified name + 8 hex chars; status `pending`.
2. Objective dropdowns: `/api/master/*` → `masterData.controller.ts` → `inference.mst_business`,
   `mst_partnergroup`, `mst_product`, `mst_businesspartnerproductmapping_new`.
   `POST /api/update/use-cases/objective` saves product L1/partner/L2/L3, conversion metric, COA.
3. Budget/schedule: `POST /api/update/use-cases/budget` (`useCase.controller.ts:218`) — transaction
   updating `use_case_config` and replacing `inference.use_case_week` / `use_case_day` rows.
4. Audience: the FE builds rule trees with the **query builder** catalogue
   (`GET /api/query-builder/audience-config` → `queryBuilder.controller.ts:341`, tables
   `inference.qb_source_table`, `qb_field`, `qb_field_option`, `qb_field_operator`, `qb_field_aggregate`)
   and generates SQL. It previews counts via `POST /api/init/query` (`audience.controller.ts` — runs the
   **raw SQL string from the body** on Redshift). `POST /api/update/use-cases/audience`
   (`useCase.controller.ts:323`) stores include/exclude rules and the SQL; `audienceQueryError`
   (`src/utility/index.ts:184`) only checks it starts with SELECT/WITH and has no `;`.
5. Channels: `POST /api/update/use-cases/channels` (`useCase.controller.ts:405`) validates channel →
   vendor → categories (max 3, share %) → themes, then replaces `inference.use_case_channel`,
   `use_case_channel_category`, `use_case_channel_theme`.
6. Launch: **`GET`** `/api/use-cases/launch/:slug` (`useCase.controller.ts:695`; a GET that writes).
   Checks budget, schedule, audience and channels exist (409 listing missing steps), then in one
   transaction deletes and re-inserts the audience snapshot by wrapping the stored SQL in
   `insertUseCaseAudience` (`useCaseQuery.ts:361`, dedup by `context_id`) into
   `inference.use_case_audiance`, and sets status `launched`, `choosed_payload` JSON (channel →
   themes/categories %), `launched_by` from `x-user-id`. Pause/resume: `POST /api/use-cases/pause/:slug`
   (resume = launch again). Other statuses via `POST /api/use-cases/status/:slug`
   (`pending|stopped|draft|archived`); soft delete via `POST /api/use-cases/delete/:id`.
   `POST /api/use-cases/complete-expired` marks past-end-date use cases `completed` (no scheduler
   calls it inside this repo).

### 3.2 Governance and action space (inputs to the RL engine)
- `GET/POST /api/governance/channel-consent` → `governance.controller.ts:127/144` → delete-all +
  insert into `inference.channel_consent_selection` (`governanceQuery.ts:3-33`).
- `GET/POST /api/governance/frequency-capping` → `inference.frequency_cap` (update per row/cap_key).
- `GET/POST /api/governance/rcs-limitation` and `/audiance-limit` → `inference.rcs_limitation`,
  `inference.audiance_limit` (update-then-insert-if-missing, since Redshift has no upsert).
- Themes: `/api/themes`, `/api/add/themes`, `/api/add/themes/import` (csv/xlsx), `/api/update/themes/:id`
  → `theme.controller.ts` → `inference.theme`. Every add/import/update also runs `syncActionSpace`
  (`theme.controller.ts:139`), and `POST /api/themes/sync-action-space` runs it on demand: three SQL
  statements in `src/queries/themeQuery.ts:80-135` that insert missing `CHANNEL_THEME` actions into
  **`inference.rl_master_action_space`**, activate actions whose theme is active, and deactivate
  others on known channels (rows like `NO_SEND` are untouched).
- Channels/categories: `/api/channels`, `/api/channels/:channel/categories`, `/api/add/category`,
  `/api/update/category` → `inference.channel`, `inference.channel_category`.

The bandits repo reads `inference.channel_consent_selection` and `inference.frequency_cap` **directly
from Redshift** (`ai-campaign-bandits-service/.../src/rl_decisioning/inference/guardrails/config_store.py:24-25`);
it does not call this service's governance endpoints over HTTP.

### 3.3 Receive RL decisions → build segments (called by bandits)
`POST /api/segments` → `DecisionsController.createSegments` (`src/controllers/decisions.controller.ts:188`)
- Body `{ use_case_ids: number[] }`. For each id, `buildSegments(id, todayInIst())` (`:45`):
  1. `GET_USE_CASE_FOR_SEGMENTS` — use case must exist and today must be within start/end (else 404/409).
  2. `COUNT_LAUNCHED_SEGMENTS_FOR_DAY` — if any of today's segments has `status='SUCCESS'` (already
     sent to Karix) → 409 "already launched" (bandits treats this as success).
  3. `GROUP_DECISION_SEGMENTS` (`src/queries/decisionsQuery.ts:95`) over today's
     `inference.rl_decision_log` rows (excluding `selected_action_id = 'NO_SEND'`), vendor resolved as
     RL vendor else the use case's configured vendor for that channel.
  4. Transaction: delete today's `decision_segment_user` + `decision_segment` rows, insert one
     `decision_segment` per group with campaign name
     `ATTO_mobileApp_<L1>_<partner>_<L2>_<L3>_<channel>_<Category>_<theme>_<DDMMYYYY>_<HHMMSS>`
     (`src/service/campaignName.ts:50`), then `INSERT_DECISION_SEGMENT_USERS` (`decisionsQuery.ts:155`)
     copies users straight from `rl_decision_log` joined to `inference.sil_customeridentity` (mobile,
     customer_id) and the latest `parent_application_id` in `inference.sil_usertransaction`.
  5. After commit: `uploadSegmentCsv` (`src/service/segmentCsv.ts`) pages users (50k/page, firstname
     from `inference.sil_userprofile`) and writes `Netcore_segments/<decision_date>/<campaign_name>.csv`
     (headers `CUSTID,MOBILE,FIRSTNAME`; CUSTID is the mobile number) to `AWS_BUCKET_NAME`. CSV failures
     don't roll back segments.
- Always HTTP 200 with per-use-case `{useCaseId, status: 201|404|409|500, message, data}`.
- `GET /api/decisions/:use_case_id` pages raw `rl_decision_log` rows for the UI.

### 3.4 Templates → assignment
- Sync: `POST /api/karix/bulk-add/templates` (`karix.Controller.ts:434`) reads active Karix accounts
  from `inference.channel_configuration` / `sender_channel_rate` / `sender` / `channel`
  (`GET_KARIX_SYNC_ACCOUNTS`, `src/queries/karixQuery.ts`), fetches WhatsApp templates per WABA and RCS
  templates per sender from `rcsgui.karix.solutions`, and upserts into `inference.template_master` via
  a staging table (`karix_template_stage`, `src/service/templateMaster.ts`). `GET /api/karix/whatsapp/:wabaid`
  and `/api/karix/rcs/:senderid` fetch one account. `GET /api/netcore/whatsapp` pulls Netcore templates
  and upserts them (`netcore.controller.ts:75`). `POST /api/add/sms` uploads SMS templates from CSV
  (`sms.controller.ts:153`).
- Browse/tag: `/api/templates*`, `/api/v2/templates`, `/api/templates/channel/v2/...`
  (`templates.controller.ts`; v1 reads `inference.message_templates`, v2 reads `template_master`),
  `POST /api/update/templates/:templateId/theme`, `POST /api/templates/theme/upload` (CSV of
  template_name, theme).
- Vendor config: `/api/senders*`, `/api/sender-channel-rates`, `/api/configurations` (upsert/delete
  `inference.channel_configuration`).
- Assign: `POST /api/template-assignments` (`template.assignment.controller.ts:28`) requires
  segment_id, template_id, template_name, channel, vendor, sender_id, plus variables (STATIC value or
  FIELD = `application_id|customer_id` with a default). Replaces the segment's previous assignment in
  `inference.template_assignment` + `template_assignment_variable`; campaign_name/use_case_id/decision_id
  are copied from the segment. Reads: `/api/template-assignments/:slug`, `/api/template-assignments/batches`.
- Campaign views: `/api/campaigns`, `/api/campaigns/:slug` (`campaign.controller.ts`, segments of a use
  case); `POST /api/campaigns/archive-expired` sets a review status to archived.

### 3.5 Launch via Karix (current path: queue + cron job)
1. `POST /api/karix/launch {assignment_id, scheduled_at}` → `KarixLaunchController.launch`
   (`src/controllers/karixLaunch.controller.ts:116`). `scheduled_at` must be ISO with offset and at
   least `KARIX_MIN_SCHEDULE_LEAD_MINUTES` (default 60) ahead. Builds the payload once to validate
   (`prepareKarixPayload`, `src/service/karixPayload.ts`), splits the segment into ceil(users/2500)
   chunks, writes `inference.template_assignment_batch` rows (PENDING) and sets
   `template_assignment.launch_status='QUEUED'` → 202.
2. `src/jobs/karixSendJob.ts` (croner `* * * * *`, `protect` prevents overlap, started in
   `server.ts` only when `KARIX_SEND_JOB=on`): picks PROCESSING launches first, then QUEUED ones due
   within `KARIX_SEND_BEFORE_MINUTES` (default 30) — `SELECT_NEXT_JOB_LAUNCH`
   (`src/queries/karixLaunchQuery.ts:92`); claims with `CLAIM_JOB_LAUNCH`; up to 20 launches/run.
   For each PENDING chunk: reads 2,500 users from `decision_segment_user`, builds messages, posts to
   Karix (`karixPostFor`, `src/service/karixPost.ts`), paces by channel TPS (SMS 3000, WA/RCS 1000),
   on success marks batch SENT and saves one `template_assignment_user` row per recipient (with
   `context_id`, `decision_id`), marks segment `SUCCESS` on first chunk. Ends LAUNCHED / PARTIAL /
   FAILED. Chunks stuck in SENDING are never auto-resent (avoid double messaging). If the scheduled
   time has passed it is pushed 5 minutes ahead (`RESCHEDULE_PENDING_BATCHES`).
3. `GET /api/karix/launch/:assignmentId/status`, `POST .../resend` (re-queue unsent chunks of a
   PARTIAL/FAILED launch), `GET .../preview` (payload for first ≤50 users, read-only).

Older direct path still present: `POST /api/karix/whatsapp/schedule`, `/api/karix/rcs/schedule`,
`/api/karix/sms/schedule` (`karix.Controller.ts:625-632`) take a full FE-built body, chunk and send
synchronously (`sendInChunks`), returning 200/500/502; they refuse (409) assignments owned by the job
(QUEUED/PROCESSING). `POST /api/karix/test/{whatsapp,rcs,sms}` send ≤50 immediate test messages via
Karix `sendMessage` (`testKarixTemplates.controller.ts`).

**Netcore**: this service only syncs Netcore WhatsApp templates and writes the
`Netcore_segments/...csv` files to S3. It does **not** call the Netcore browser service
(`ai-campaign-browser`) — no URL, env var or client for it was found in `src/`. The link is indirect:
the browser service reads CSVs from `s3://<bucket>/Netcore_segments/`
(`ai-campaign-browser/.../segment/s3_input.py:270`, `docs/INTEGRATION.md:171`).

### 3.6 Status, queues, analytics, export
- `GET /api/queues`, `/api/queues/:assignment_id` (`queue.controller.ts`, `queueQuery.ts`) — LAUNCHED
  assignments joined to segment, use case and current template; by-id also lists segment users.
- `GET /api/analytics` (`analytics.controller.ts:67`, `analyticsQuery.ts`) — per segment: published
  (= `template_assignment_user` rows), delivered/clicks/leads/AIP from
  `inference.sil_campaignresponse` where `activity_name` = RL decision_id and `sent_date >= 2026-01-01`
  (furthest funnel step from `reward_event`); plus use case list.
- `GET /api/export/use-cases`, `/export/use-cases/:id/audience`, `/export/campaigns`,
  `/export/campaigns/:segmentId/users` — JSON (FE builds files).

---

## 4. Interfaces

### 4.1 Endpoints exposed (all under `/api` unless noted; no auth middleware on any route)

| Method | Path | Purpose | File (routes → controller) |
|---|---|---|---|
| GET | `/` , `/health` | Welcome / liveness (Docker healthcheck) | `src/app.ts` |
| GET | `/api/health/redshift` | Redshift ping | `redshift.routes.ts` → `redshift.controller.ts` |
| GET | `/api/health/postgres` | RDS Postgres ping + table list | `postgres.routes.ts` → `postgres.controller.ts` |
| GET | `/use-cases`, `/use-cases/:slug`, `/use-cases-id/:slug` | List / detail / id lookup | `useCase.routes.ts` → `useCase.controller.ts` |
| POST | `/add/use-cases` | Create use case | same |
| POST | `/update/use-cases/{objective,budget,audience,channels}` | Wizard steps | same |
| GET | `/use-cases/launch/:slug` | Launch (snapshot audience) — GET with side effects | same `:695` |
| POST | `/use-cases/pause/:slug`, `/use-cases/status/:slug`, `/use-cases/delete/:id`, `/use-cases/complete-expired` | Status changes | same |
| POST | `/init/query` | Run arbitrary SQL from body `newQuery` on Redshift | `audiance.routes.ts` → `audience.controller.ts` |
| GET/POST | `/query-builder`, `/query-builder/tables[/:key]`, `/query-builder/fields[/:key]`, `/query-builder/audience-config`; POST `.../import`, `.../tables`, `.../fields`, `.../:key/update`, `.../:key/status` | Query-builder catalogue CRUD | `queryBuilder.routes.ts` → `queryBuilder.controller.ts` |
| GET | `/master/{businesses,partner-groups,products/l2,products/l3,product-hierarchy,schema}` | Objective dropdowns | `masterData.routes.ts` |
| GET | `/channels`, `/channels/:channel/categories`; POST `/add/category`, `/update/category` | Channels/categories | `channel.routes.ts` |
| GET | `/senders`, `/senders/:sender[/:channel]/configuration`, `/sender-channel-rates` | Vendors | `sender.routes.ts`, `senderChannelRate.routes.ts` |
| GET/POST | `/configurations`, POST `/configurations/delete` | Vendor channel config (WABA ids, sender ids) | `configration.routes.ts` |
| GET/POST | `/themes`, `/add/themes`, `/add/themes/import`, `/update/themes/:id` | Themes | `theme.routes.ts` |
| POST | `/themes/sync-action-space` | Sync `rl_master_action_space` from themes | `theme.routes.ts` → `theme.controller.ts:139` |
| GET/POST | `/governance/{channel-consent,frequency-capping,rcs-limitation,audiance-limit}` | Governance config | `governance.routes.ts` |
| GET | `/templates`, `/v2/templates`, `/templates/:templateId`, `/templates/channel/:vendor/:channel`, `/templates/channel/v2/:vendor/:channel[/:theme \| /sender/:senderid]` | Template browse | `template.routes.ts` |
| POST | `/templates/theme/upload`, `/update/templates/:templateId/theme` | Tag templates with themes | same |
| POST | `/add/sms` | SMS templates from CSV | `sms.routes.ts` |
| GET | `/karix/whatsapp/:wabaid`, `/karix/rcs/:senderid`; POST `/karix/bulk-add/templates` | Karix template sync | `karix.routes.ts` |
| POST | `/karix/{whatsapp,rcs,sms}/schedule` | Direct synchronous schedule (older path) | same |
| POST | `/karix/launch`; GET `/karix/launch/:id/status`, `/karix/launch/:id/preview`; POST `/karix/launch/:id/resend` | Queued launch for the send job | `karixLaunch.routes.ts` |
| POST | `/karix/test/{whatsapp,rcs,sms}` | Test sends | `testKarixTemplates.routes.ts` |
| GET | `/netcore/whatsapp` | Netcore WhatsApp template sync | `netcore.routes.ts` |
| GET | `/decisions/:use_case_id` | Page `rl_decision_log` | `decisions.routes.ts` |
| POST | **`/segments`** | **Called by bandits**: build segments + S3 CSVs | `decisions.routes.ts` → `decisions.controller.ts:188` |
| POST | `/template-assignments`; GET `/template-assignments/batches`, `/template-assignments/:slug` | Template ↔ segment assignment | `templateAssignment.routes.ts` |
| GET | `/campaigns`, `/campaigns/:slug`; POST `/campaigns/archive-expired` | Campaign (segment) views | `campaign.routes.ts` |
| GET | `/queues`, `/queues/:assignment_id` | Launched queues | `queue.routes.ts` |
| GET | `/analytics` | Funnel per segment | `analytics.routes.ts` |
| GET | `/export/use-cases`, `/export/use-cases/:id/audience`, `/export/campaigns`, `/export/campaigns/:segmentId/users` | Export data | `export.routes.ts` |
| POST/GET | `/user-auth/{sign-up,login,me/:user_id,update/:user_id,change-password/:user_id,organization/:org_id/members,invite/:org_id,invitation/:token,invitation/accept}` | Users/orgs/invites | `userAuth.routes.ts` → `useAuth.controller.ts` |

**Endpoints the bandits engine calls (verified against `ai-campaign-bandits-service`):**
- `POST /api/segments` — **exists here**. Bandits (`sqs/bundler_handoff.py:8-49`) sends
  `{"use_case_ids": [...], "decision_date": "YYYY-MM-DD"}` to `CAMPAIGN_BUNDLER_API_URL`, retries per
  use case on 500 / transport errors (`CAMPAIGN_BUNDLER_ATTEMPTS`, `CAMPAIGN_BUNDLER_RETRY_SECONDS`),
  treats 201 and 409 "already launched" as success. **This service ignores `decision_date`** and always
  uses today in IST (`decisions.controller.ts:211`), so a late/backfill call for another date would
  build today's segments (or 404) instead.
- `/api/feedback/transition`, `/api/feedback/mature-pending` — **do not exist in this repo**. They are
  routes **served by the bandits service itself** (FastAPI,
  `ai-campaign-bandits-service/.../src/rl_decisioning/feedback_loop/api/routes.py:25,106`), not calls
  to usecase-be. The repo map's statement that bandits calls `/api/feedback/*` on usecase-be looks wrong.
  Nothing in this repo calls them either.
- `/api/governance/consent` — **does not exist here** (this service has `/api/governance/channel-consent`).
  In bandits it appears only in old audit/docs files (`audit/docker-inference-e2e-2026-09-29/http-api-checks.json`,
  `docs/operations/database-governance.md:122`) as a bandits-side API; current bandits code reads the
  consent table directly from Redshift (`config_store.py:24`).

### 4.2 What it uses

**Redshift (`pg`, host/db from `REDSHIFT_*`), schema `inference`:**

| Table | R/W | Where |
|---|---|---|
| `use_case_config`, `use_case_week`, `use_case_day`, `use_case_channel`, `use_case_channel_category`, `use_case_channel_theme` | R/W | `useCaseQuery.ts` |
| `use_case_audiance` (audience snapshot, read by bandits) | W | `useCaseQuery.ts:361` |
| `rl_decision_log` (written by bandits) | R | `decisionsQuery.ts` |
| `decision_segment`, `decision_segment_user` | R/W | `decisionsQuery.ts`, `karixLaunchQuery.ts`, `queueQuery.ts`, `exportQuery.ts` |
| `template_assignment`, `template_assignment_variable`, `template_assignment_batch`, `template_assignment_user` | R/W | `templateAssignmentQuery.ts`, `karixLaunchQuery.ts`, `service/assignmentUsers.ts` |
| `template_master` (+ temp stage `karix_template_stage`), `message_templates` (legacy, read) | R/W | `karixQuery.ts`, `templateQuery.ts` |
| `theme`, `rl_master_action_space` (read by bandits) | R/W | `themeQuery.ts` |
| `channel_consent_selection`, `frequency_cap`, `rcs_limitation`, `audiance_limit` (read by bandits) | R/W | `governanceQuery.ts` |
| `channel`, `channel_category`, `sender`, `sender_channel_rate`, `channel_configuration` | R/W | `channelQuery.ts`, `senderQuery.ts`, `channelRate.ts` |
| `qb_source_table`, `qb_field`, `qb_field_option`, `qb_field_operator`, `qb_field_aggregate` | R/W | `queryBuilderQuery.ts` |
| `mst_business`, `mst_partnergroup`, `mst_product`, `mst_businesspartnerproductmapping_new` | R | `masterDataQuery.ts` |
| `user_auth`, `organization`, `organization_member`, `organization_invitation` | R/W | `userAuthQuery.ts` |
| `sil_customeridentity`, `sil_usertransaction`, `sil_userprofile`, `sil_campaignresponse`, `gold_customerfeaturestore` | R (ETL outputs) | `decisionsQuery.ts`, `analyticsQuery.ts`, `exportQuery.ts`/query builder |
| any table | R (arbitrary SQL) | `/api/init/query`, and use-case audience SQL |

**RDS Postgres** (`POSTGRES_*`, schema default `dev`): only the health endpoint; no business data.

**S3**: `PutObject` to `AWS_BUCKET_NAME` (default fallback is the prod raw bucket), key
`Netcore_segments/<YYYY-MM-DD>/<campaign_name>.csv` (`src/service/segmentCsv.ts`). Credentials from
`AWS_ACCESS_KEY`/`AWS_SECRET_KEY` (or SDK default chain if empty — but config has fallbacks, see §6).

**External vendors (all URLs hard-coded):**
- Karix SMS: `https://japi.instaalerts.zone/httpapi/JsonReceiver` (`Config.KARIX_SMS`, key `KARIX_SMS_KEY`, DLT entity id in config).
- Karix RCM schedule (WhatsApp/RCS): `https://rcmapi.instaalerts.zone/services/rcm/scheduleMessage` (`src/service/karixPost.ts:13`), test sends to `.../rcm/sendMessage`.
- Karix template APIs: `https://rcsgui.karix.solutions/api/v1.0/template/<wabaId>` and `.../rcstemplate/getTemplatesWithFilter` (`karix.Controller.ts:334,369`).
- Netcore: `https://cpaaswa.netcorecloud.net/api/v3/metainfo/template/list` (`netcore.controller.ts:77`).
- Bearer tokens for Karix WhatsApp/RCS and Netcore are **hard-coded in source** (`karixPost.ts`, `karix.Controller.ts:336,362`, `testKarixTemplates.controller.ts`, `netcore.controller.ts`).

**Env vars read** (`src/config/index.ts`): `PORT, NODE_ENV, CORS_ORIGINS, REDSHIFT_HOST/PORT/DB/USER/PASSWORD,
DEFAULT_ADMIN_EMAIL, DEFAULT_ADMIN_PASSWORD, KARIX_SMS_KEY, KARIX_SEND_JOB, KARIX_MIN_SCHEDULE_LEAD_MINUTES,
KARIX_SEND_BEFORE_MINUTES, POSTGRES_HOST/PORT/DB/SCHEMA/USER/PASSWORD, AWS_ACCESS_KEY, AWS_SECRET_KEY,
AWS_REGION, AWS_BUCKET_NAME`; plus `NODE_TLS_REJECT_UNAUTHORIZED` (set to 0 in Dockerfile and .env).

**Callers:** usecase-fe (`ai-campaign-usecase-fe-service/.../src/http/api.ts`, e.g. `/init/query`
line 350, `/template-assignments` 520, `/karix/launch` 573); bandits (`/api/segments`).

### 4.3 Security / middleware notes
- CORS: `cors({ origin: Config.CORS_ORIGINS, credentials: true })` — env list, fallback includes
  localhost:5173/4173 and two `*.bajajfinserv-direct.in` hosts (http). This is the only middleware
  besides `express.json({limit:'50mb'})`.
- **No authentication/authorization on any route.** Login returns the user profile but no token; the FE
  sends `x-user-id` and `src/lib/currentUser.ts` uses it only for audit (`createdby`, `launched_by`),
  unverified. A built-in admin (`DEFAULT_ADMIN_*`, fallbacks in code) bypasses `user_auth`.
- `/api/init/query` executes any SQL text against prod Redshift; audience SQL is interpolated into an
  INSERT…SELECT at launch.
- Passwords: scrypt with random salt (`src/utility/index.ts:283`). Invitation tokens are returned in the
  API response (no email service; TODO at `useAuth.controller.ts:484`).

---

## 5. What would break without it

- **Bandits scored runs fail their handoff**: `POST /api/segments` would fail; no `decision_segment`
  rows, no campaign names, no `Netcore_segments` CSVs in S3 (so `ai-campaign-browser` has nothing to
  upload to Netcore), no Karix sends.
- **No new eligible audience / config for the RL engine**: `use_case_audiance` snapshots,
  `rl_master_action_space` sync, governance tables (consent, frequency caps, limits) and use case
  config are only maintained through this API (unless edited by hand in Redshift).
- **No Karix campaign delivery**: the send job lives inside this process; QUEUED launches would stay
  queued, and `template_assignment_user` (the `decision_id` ↔ mobile link used for analytics and,
  via `sil_campaignresponse.activity_name`, for outcome attribution) would not be written.
- The whole marketer UI (usecase-fe) and its login stop working; analytics/export pages go blank.

---

## 6. Unclear / unverified items

1. **Hard-coded fallback credentials in `src/config/index.ts`** for Redshift, RDS Postgres, AWS access
   keys, Karix SMS key and default admin, plus hard-coded vendor bearer tokens in controllers/services.
   Because AWS fallbacks are non-empty, the "SDK default chain" branch in `src/service/s3.ts` never runs.
   Whether these are live production secrets was not verified (they look real).
2. `.env` appears to contain real credentials, committed to git; `logs/*.log` are also committed.
3. `decision_date` sent by bandits is ignored (always "today IST"). Whether that is intended
   (bandits says it calls "whatever the date") is unclear; calls after IST midnight would target the
   wrong day.
4. `INSERT_DECISION_SEGMENT_USERS` (`decisionsQuery.ts:155`) joins segments on vendor/channel/category/theme
   and filters `s.use_case_id`/`decision_date`; correct, but performance on large days is unverified.
5. The `/api/feedback/*` and `/api/governance/consent` endpoints the map attributes to this service do
   not exist here; bandits serves feedback itself and reads consent from Redshift. Who (if anyone)
   calls bandits' `/api/feedback/transition` is outside this repo — not found here.
6. Nothing in this repo schedules `POST /api/use-cases/complete-expired` or
   `POST /api/campaigns/archive-expired`; grep of the workspace found no caller (FE or other). They may be
   hit manually or by an external scheduler — unknown.
7. The Karix send job must run on **exactly one** instance (comment in `karixSendJob.ts:66`), but the
   Dockerfile turns it on for every container; ECS desired count / replica settings not checked.
8. RDS Postgres "campaign manager" DB is configured but used only for a health check — purpose/plans unknown.
9. Build toolchain: `typescript` aliased to `@typescript/typescript6` and `@typescript/native` to TS 7;
   `npm run build`/`npm run dev` were not executed.
10. Whether Netcore campaigns are ever launched programmatically: no Netcore send/launch code here and no
    call to `ai-campaign-browser`; Netcore delivery appears to rely on the browser service picking up the
    S3 CSVs (by `s3_uri` or file name passed to it by some other caller — not this service).
11. Legacy table `inference.message_templates` (v1 `/api/templates`) vs `template_master` (v2): which
    the FE still uses was not checked in detail.

---

## Appendix: difference from the older copy `../ai-campaign-backend/ai-campaign-backend`

`diff -rq` of `src/` shows the old copy is the same code base minus the S3 segment-CSV feature:
- Only here: `src/service/s3.ts`, `src/service/segmentCsv.ts`, `src/service/campaignName.ts`
  (campaign-name/IST helpers were inline in the old `decisions.controller.ts`).
- Differ: `src/config/index.ts` (adds `AWS_*` config), `src/controllers/decisions.controller.ts`
  (uploads a CSV per segment after commit and returns `csv` per segment), `src/queries/decisionsQuery.ts`
  (adds `SELECT_SAVED_SEGMENT_CSV_USERS`), `src/utility/csv.ts` (adds `toCsv`).
- `package.json` differs only by `@aws-sdk/client-s3`. All routes are identical.
