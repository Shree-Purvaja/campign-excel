# ai-campaign-usecase-fe-service — "Campaign Bundler" marketer UI

Repo folder: `ai-campaign-usecase-fe-service/` (branch `PROD`, last commit seen `8efcf8e` 2026-12-21 "new chnages in rcs").
Code lives in the nested folder `om-attributics-aicampaignusecasefeservice/`; all paths below are relative to it.
npm package name: `bajaj-campaign-bundler-use-case-fe`. Backend: `..\ai-campaign-usecase-be-service\om-attributics-aicampaignusecasebeservice`
(Express, every router mounted under `/api` in `src/app.ts:62-86`). Backend paths below are relative to that folder.

The README is the stock Vite template; nothing in it is project-specific.

---

## 1. What it does and why it exists

The single-page React app marketers use to drive the Campaign Bundler backend (usecase-be). With it they:

- log in (email + password against usecase-be's own `user-auth` tables) and invite team members;
- create **use cases** in a 5-step wizard: Objective (product hierarchy, conversion metric, COA) → Budget & Schedule
  (weekly/daily budget split) → Audience (a visual SQL query builder over Redshift, include/exclude, live count) →
  Channels & Content (channels, vendors/senders, themes, category share) → Review & Activate (launch);
- manage **templates** (template directory, theme directory, SMS template upload, pulling vendor templates from Karix/Netcore)
  and **themes**;
- work the **campaigns** that the RL pipeline (bandits-service → usecase-be `/api/segments`) creates per use case:
  configure a template + variables per campaign, preview it on a phone mock, send test messages, approve, schedule/launch via
  Karix, and watch launch progress / resend failed chunks;
- set system-wide **governance** (frequency capping, channel consent, RCS limitation, audience limit);
- **settings**: sender/channel configurations, channel categories, members, password, query-builder field catalog;
- **analytics** (funnel/cost charts, recharts) and **export** to Excel (xlsx).

The app itself has no business logic beyond client-side SQL generation for the audience step and Karix test payload
building; everything else is CRUD against usecase-be.

---

## 2. Important folders/files and how to run

| Path | What it is |
|---|---|
| `src/main.tsx` | Mounts `<App/>`, loads fonts + `index.css`. |
| `src/App.tsx` | `QueryClient` (staleTime 60s, refetchOnWindowFocus, retry 1), `RouterProvider`, sonner `<Toaster/>`. |
| `src/routes/index.tsx` | The whole route table (`createBrowserRouter`, line 46). |
| `src/routes/paths.ts` | `ROUTES` constants (line 39), `useCasePath`/`campaignPath` slug helpers, sidebar rail (line 118) and per-section menus (line 179). |
| `src/routes/ProtectedRoute.tsx`, `GuestRoute.tsx` | Auth gates using `useUser()`. `AppLayout.tsx` = sidebar + `<Outlet/>`. |
| `src/http/client.ts` | The single axios instance + interceptors. |
| `src/http/api.ts` | Every backend call (≈75 functions) and most React Query keys. |
| `src/hooks/` | `use-auth.ts` (session), `use-campaign-schedule.ts` (launch), `use-template-test.ts` (test send), `use-audience-query-config.ts` (query-builder config). |
| `src/pages/` | One folder per route (see §3). |
| `src/components/cp-*` | Project components ("cp" prefix); `src/components/ui/*` are shadcn primitives. |
| `src/lib/` | `query-builder.ts` (SQL compiler), `karix-test.ts` (Karix test payloads), `template-preview.ts`, `template-assignment.ts`, `analytics.ts`, `use-case-path.ts`, `bfdl.ts` (design-system class names). |
| `src/data/` | Static fallbacks: `query-builder-config.ts`, `business.ts`, `cities.ts`, `mcf-segments.ts`, etc. |
| `src/interface/`, `src/types/` | API response/payload types. |
| `server.mjs` | Zero-dependency Node prod server (static + SPA fallback + `/api` proxy). |
| `Dockerfile` | 2-stage build (node:24.18.0-alpine). |
| `.env` | Key `VITE_BACKEND_API_URL` only (points at the usecase-be host `…/api/`). Note `.env` is **not** in `.gitignore`, so it is committed. |
| `public/` | Logo/design-system PDFs, Lato fonts, favicon. |

### Run (unverified — nothing was installed or run)

- `npm run dev` (Vite dev server, default port 5173), `npm run build` (`tsc -b && vite build` → `dist/`), `npm run preview`, `npm run lint`.
- Scripts call `node ./node_modules/vite/bin/vite.js` directly (probably to avoid `.bin` shim issues on Windows/Jenkins).
- Env: `VITE_BACKEND_API_URL` (build-time; axios `baseURL`, must include `/api`). No Vite dev proxy in `vite.config.ts`, so in
  dev the browser calls the backend directly and relies on the backend's CORS list (backend `src/config/index.ts:34` defaults
  include `http://localhost:5173` and `:4173` and the FE hostnames).
- Runtime env for `server.mjs`: `PORT` (default 8080), `BACKEND_URL` (target for `/api/*` proxy).
- Vite plugins: React + React Compiler (babel `reactCompilerPreset`) + Tailwind v4. Alias `@` → `src`.

### Docker (`Dockerfile`)

1. Builder: `WORKDIR /om-attributics-aicampaignusecasefeservice`; copies `om-attributics-aicampaignusecasefeservice/package*.json`
   (paths are prefixed because Jenkins builds with the **outer** repo root as context and injects `ADD service.conf /home/config/`
   at line 2), `npm ci --include=dev`, copies source, sets
   `ENV VITE_BACKEND_API_URL=http://omattributicsaicampaignusecasebeservice.bajajfinserv-direct.in/api/` (overrides `.env`), `npm run build`.
2. Runtime: copies only `dist/` and `server.mjs`, `EXPOSE 8080`, `HEALTHCHECK wget http://127.0.0.1:8080/`, `CMD node server.mjs`.

Note the contradiction: the Dockerfile comment says "API calls go same-origin to /api and server.mjs proxies them", but the
value it bakes in is an **absolute** backend URL, so the built bundle calls the backend host directly and the `/api` proxy in
`server.mjs` is not used by the app as built (see §6).

### `server.mjs` at runtime

- `GET/HEAD` for any path: serve the file from `dist/` if it exists (`/assets/*` cached 1 year immutable, everything else
  `no-cache`), otherwise `dist/index.html` (SPA fallback). Path traversal guarded by `startsWith(DIST + sep)`.
- `/api` or `/api/*` (any method): streamed reverse proxy to `BACKEND_URL` + path (minus `/api`), `host` header rewritten,
  502 if `BACKEND_URL` unset or upstream fails. Other methods on non-API paths → 405.
- No dedicated health route; the Docker healthcheck just fetches `/` (index.html).

### Workspace-root copy

`C:\BFDL-Attributics\ai-campaign-automation\ai-campaign-automation` (no `.git` of its own; described in `00-map.md` as "the
original frontend") is a near-identical copy. `diff -rq` (excluding node_modules/.git/dist) reports **only `Dockerfile` differs**.
The differences: every `om-attributics-aicampaignusecasefeservice` path/WORKDIR is `ai-campaign-automation` instead, and the
baked `VITE_BACKEND_API_URL` is `http://omattributicsaicampaignbackendservice.bajajfinserv-direct.in/api/` (a different
backend hostname, "…aicampaignbackendservice", versus "…aicampaignusecasebeservice" here). Everything else is byte-identical.

---

## 3. Feature flows (page → component → hook/API → backend endpoint)

### 3.1 Routing (`src/routes/index.tsx`)

| Route | Page | Purpose |
|---|---|---|
| `/` | redirect → `/login` | |
| `/login` (GuestRoute) | `pages/login` → `components/cp-login` | Email/password login; logged-in users bounce to `from` or `/dashboard`. |
| `/signup` | `pages/signup` | **Stub**: renders the text "SignUpPage". |
| `/accept-invite?token=` | `pages/accept-invite` | Accept an org invitation, set password. |
| `/dashboard` | `pages/dashboard` | Welcome band + module cards. |
| `/analytics` | `pages/analytics` | Funnel/cost analytics. |
| `/use-case` | `pages/use-case` → `cp-use-case-list` | Use case list with status actions. |
| `/use-case/new` → `/use-case/new/objective` | `pages/use-case/new` (layout) | Wizard. `objective` (no slug) is the only step reachable before the use case exists. |
| `/use-case/new/{objective,budget-and-schedule,audience,channels-and-content,review-and-launch}/:slug` | wizard steps | Steps 1-5. |
| `/templates` | `pages/templates` → `cp-template-list` | Template directory. |
| `/templates/themes` | `pages/templates/themes` | Theme directory (CRUD + xlsx import). |
| `/templates/add-sms` | `pages/templates/add-sms` | Upload SMS template file. |
| `/templates/bulk-add` | `pages/templates/bulk-add` | Pull templates from Karix (RCS/WhatsApp) or Netcore (WhatsApp). |
| `/governance` → `/governance/frequency-capping` | `pages/governance` (uses `cp-steps`) | |
| `/governance/{frequency-capping,channel-consent,rcs-limitation,audience-limit}` | governance pages | System-wide rules. |
| `/settings` → `/settings/channel-configurations` | `pages/settings` | |
| `/settings/{channel-configurations,export-data,channel-category,general,members,query-builder}` | settings pages | |
| `/campaigns` → `/campaigns/all-campaigns` | `pages/campaigns` (Outlet) → `all-campaigns` → `cp-campaign-list` | All RL-generated campaigns. |
| `/campaigns/template-configuration[/:slug]` | `template-configuration` (no slug → `cp-select-campaign-redirect`) | Pick template/sender/variables for a campaign. |
| `/campaigns/review-and-approve[/:slug]` | `review-and-approve` (mode "approve") | Approve the configured template. |
| `/campaigns/queue` → `/campaigns/queue/review-and-launch` | `review-and-launch` → `cp-campaign-list` | Approved campaigns waiting to launch. |
| `/campaigns/queue/review-and-launch/:slug` | `review-and-approve` with `mode="launch"` | Review then schedule. |
| `/campaigns/queue/schedule[/:slug]` | `queue-schedule` | Schedule a launch. |
| `/campaigns/launch-progress/:slug` | `launch-progress` | Karix chunk status, resend. |
| `*` | `pages/not-found` | |

Files present but **not routed**: `pages/campaigns/all-queues` (the only user of `cp-queue-list` / `GET /queues`),
`pages/campaigns/review-and-approved` (hard-coded mock creative), `pages/campaigns/review-and-approve/list.tsx`,
`pages/use-case/new/decisions`, `pages/use-case/new/insight` (placeholder cards).

Navigation: `cp-sidebar` shows a rail (`SIDEBAR_RAIL_ITEMS`: Dashboard, Use Case Orchestration, Campaign Configuration,
Templates & Content, Governance, Analytics; Settings in footer) plus a section menu chosen by `basePath`
(`SIDEBAR_MENU`, `src/routes/paths.ts:179`). Wizard links fill in the open use case's slug and are enabled once the
previous step is saved (`cp-sidebar` fetches `getUseCaseData`).

**"Content Studio" link**: the dashboard card `id: "content-studio"` (`src/pages/dashboard/index.tsx:51`) points to
`ROUTES.TEMPLATES` (`/templates`, this app's own Template Directory). It does **not** link to the separate
content-studio-fe/-be repos; there is no reference to those anywhere in `src/`.

### 3.2 Login / session (`src/hooks/use-auth.ts`, `src/http/client.ts`)

- `cp-login` (`src/components/cp-login/index.tsx:31`) → `useLogin()` → `userAuthLogin` → **`POST /user-auth/login`**
  (email trimmed). On success the user's `user_id` is written to `localStorage["auth:user_id"]` and put in the
  `["auth","me"]` query cache.
- There is **no token**. The "session" is just the stored `user_id`. `useUser()` (queryKey `["auth","me"]`, staleTime 5 min,
  no retry) reads it and calls **`GET /user-auth/me/:user_id`**; 401/403/404 clear it (a Zscaler HTML page is *not* treated as
  logged-out).
- A request interceptor (`client.ts:27`) adds header **`x-user-id: <user_id>`** to every call; the backend reads it
  (`src/lib/currentUser.ts`, `useAuth.controller.ts:47`) e.g. to record who launched a use case.
- `withCredentials: true` is set but no cookie-based session is used by the active code path.
- Response interceptor (`client.ts:51`): any HTML response is turned into error code `ERR_PROXY_HTML` with a
  "blocked by a network proxy (e.g. Zscaler)" message. `getApiErrorMessage` reads `errors[0].message` / `message`.
- Logout (`cp-sidebar/index.tsx:83`) → `useLogout` → `GET /sign-out` (**does not exist on the backend**; the `onSettled`
  handler still clears localStorage and all queries, then navigates to `/login`, so logout works client-side regardless).
- `ProtectedRoute` redirects to `/login` with `state.from`; `GuestRoute` redirects logged-in users away from `/login`.
- No role-based UI gating found (`role` is stored but not used to hide pages).
- Invites: Members page → `member-dialog` → `POST /user-auth/invite/:org_id` → builds
  `${origin}/accept-invite?token=…` for the admin to share; `accept-invite` → `GET /user-auth/invitation/:token`, then
  `POST /user-auth/invitation/accept` → `/login`.

### 3.3 Use case list

`pages/use-case` → `cp-use-case-list` (`useQuery USE_CASES_QUERY_KEY` → `GET /use-cases/`) → `cp-user-case-table`
(TanStack Table). Row actions in `cp-user-case-table/status-action.tsx:91-95`:
Launched/Resume → `GET /use-cases/launch/:slug`; Paused → `POST /use-cases/pause/:slug`; other statuses (pending, stopped, draft,
archived) → `POST /use-cases/status/:slug {status}`; Delete → `POST /use-cases/delete/:id` (soft delete). All invalidate
`USE_CASES`. Edit opens the Objective step; "open" uses `getUseCaseOpenPath` (`src/lib/use-case-path.ts`): unfinished drafts
reopen at `current_step`, finished ones at Review & Launch. `cp-list-filters` also uses `getUseCases`/`getChannels` for filter options.

### 3.4 Create/edit use case (wizard, all keyed `["USE_CASE", slug]` → `GET /use-cases/:slug`)

1. **Objective** (`pages/use-case/new/objective`): `GET /master/product-hierarchy` (Product L1 → Partner → L2 → L3).
   New → `POST /add/use-cases`; existing → `POST /update/use-cases/objective`; then navigate to budget. Shows `cp-edit-policy-note`.
2. **Budget & Schedule**: client computes weekly share + per-day amounts → `POST /update/use-cases/budget` (`BudgetPayload`).
3. **Audience** (`pages/use-case/new/audience`): two `cp-query-builder` instances (Include / Exclude).
   Config from `useAudienceQueryConfig` → `GET /query-builder/audience-config?type=include|exclude` (staleTime 0; falls back to
   `src/data/query-builder-config.ts` only when the DB has no fields). Field value dropdowns of type `api` fetch their own URL
   via the shared axios instance (`cp-query-builder/index.tsx:147`, queryKey `["field-values", url]`).
   `src/lib/query-builder.ts` `compileAudience` builds SQL (`Include … AND <entityKey> NOT IN (Exclude…) LIMIT n`), limit =
   the audience limit from `GET /governance/audiance-limit` (default 1000). The **preview SQL with literals inlined** (or a
   hand-typed custom query that must start with SELECT/WITH and contain one statement, `audience/index.tsx:79`) is sent as
   `{newQuery}` to **`POST /init/query`** for the count ("Show Count"), and Next saves
   `{include, exclude, query, audienceCount}` via `POST /update/use-cases/audience`.
4. **Channels & Content**: `GET /channels`, `GET /senders`, `GET /channels/:channel/categories`,
   `GET /templates/channel/v2/:vendors/:channel?category=` (themes available per vendor) → `POST /update/use-cases/channels`
   (`ChannelSelection[]`: channel, vendors, themes, category share %).
5. **Review and Activate**: `cp-review` (+ `filter-summary`) and `cp-use-case-progress` (days elapsed for launched cases);
   Launch → `GET /use-cases/launch/:slug` → back to `/use-case`.

After launch, campaigns are produced by the backend/RL pipeline (not by this UI).

### 3.5 Templates and themes

- Template Directory `cp-template-list` → `GET /v2/templates` (`ALL_TEMPLATES`), sender config `GET /senders/:sender/:channel/configuration`;
  `template-drawer` shows detail; `theme-picker` → `GET /themes` + `POST /update/templates/:templateId/theme`.
- Theme Directory → `GET /themes`, `POST /add/themes`, `POST /update/themes/:id`; `import-themes-button` parses xlsx/csv with
  `xlsx` in the browser and calls `POST /add/themes` once per row (it does **not** use backend `POST /add/themes/import`).
- Add SMS → multipart `POST /add/sms` (`vendor=KARIX,INFOBIP,NETCORE`).
- Bulk Add → choose sender+channel+config, then `GET /karix/rcs/:senderId`, `GET /karix/whatsapp/:wabaId` or
  `GET /netcore/whatsapp`; the backend fetches from the vendor and upserts into its template master
  (`karix.Controller.ts:573` onward calls `upsertTemplateMaster`). The UI just toasts the count.

### 3.6 Campaigns → queue → launch

- All Campaigns: `cp-campaign-list` → `GET /campaigns` (`CAMPAIGNS`), table `cp-campaign-table`.
- Template Configuration `/:slug`: `GET /campaigns/:slug` (`[CAMPAIGN_DETAIL, slug]`), `GET /template-assignments/:slug`,
  `GET /senders/:vendor/:channel/configuration`, `GET /templates/channel/v2/:vendor/:channel/:theme?status=Approved&senderId&category`
  (each path part URL-encoded). Variables via `cp-variable-input`; preview via `cp-mobile-preview` (+ `preview-image`) rendering
  SMS/WhatsApp/RCS on a phone mock using `src/lib/template-preview.ts`. Save → `POST /template-assignments` → Review & Approve.
  Step strip `cp-campaign-steps` (Configure → Review). `scheduleWatsapp` is imported but its mutation is commented out.
- Review & Approve (`review-and-approve`, mode approve/launch): same reads; `refetchInterval` while launch is in flight;
  Approve → `POST /template-assignments` with status `ASSIGNED`; "Approve & launch" opens `cp-schedule-dialog`.
- Test send `cp-test-campaign` → `useTemplateTest` → builds Karix-native payloads client-side (`src/lib/karix-test.ts`, up to 5
  numbers) → `POST /karix/test/{whatsapp|rcs|sms}`.
- Schedule/launch `useCampaignSchedule` → `POST /karix/launch {assignment_id, scheduled_at (UTC ISO)}`; requires ≥60 min lead
  (`MIN_SCHEDULE_LEAD_MINUTES`, mirrors backend `KARIX_MIN_SCHEDULE_LEAD_MINUTES`). Backend answers 202 and its send job
  delivers chunks to Karix; status QUEUED → PROCESSING → LAUNCHED/PARTIAL/FAILED.
- Launch Progress: `GET /karix/launch/:assignmentId/status` (polls every 5 s while in flight); resend unsent chunks
  `POST /karix/launch/:assignmentId/resend {scheduled_at}`.
- Queue: the routed "Review and Launch" queue page reuses `cp-campaign-list` (filters approved/pending-today); `cp-queue-list`
  (`GET /queues`) exists only in the unrouted `all-queues` page.

### 3.7 Governance (`cp-governance-applied-dialog` shown after save: "applied across all use cases")

Frequency capping `GET/POST /governance/frequency-capping`; Channel consent `GET/POST /governance/channel-consent`
(`attribute-select.tsx`); RCS limitation `GET/POST /governance/rcs-limitation` (upsert by name); Audience limit
`GET/POST /governance/audiance-limit` (sic; also consumed by the Audience step).

### 3.8 Settings, analytics, export

- Channel configurations: `GET /configurations`, `POST /configurations`, `POST /configurations/delete`.
- Channel category: `GET /channels`, `POST /add/category`, `POST /update/category`.
- General: `POST /user-auth/update/:id`, `POST /user-auth/change-password/:id`. Members: `GET /user-auth/organization/:org_id/members`.
- Query Builder settings: `GET /query-builder`, `POST /query-builder/import`, `POST /query-builder/{tables,fields}`,
  `POST /query-builder/{tables|fields}/:key/{update|status}`.
- Analytics: `GET /analytics` (`ANALYTICS`); all aggregation done client-side in `src/lib/analytics.ts` (`metrics`, `groupBy`,
  `weekOf`), charts via recharts `LineChart`.
- Export Data: `GET /export/use-cases?from&to`, `GET /export/use-cases/:id/audience?limit&offset`,
  `GET /export/campaigns?from&to`, `GET /export/campaigns/:segmentId/users?limit&offset`; files built in the browser with
  `XLSX.writeFile` (`export-use-cases.ts`, `export-campaigns.ts:103`).

### 3.9 React Query keys

`["auth","me"]`, `USE_CASES`, `["USE_CASE", slug]`, `PRODUCT_HIERARCHY`, `SENDERS`, `["CHANNELS"]`,
`[CHANNEL_CATEGORIES, channel]`, `["TEMPLATES", vendors, channel, categories]`, `THEMES`, `ALL_TEMPLATES`,
`[SENDER_CONFIGURATION, vendor, channel]`, `[TEMPLATES_BY_THEME, vendor, channel, theme, category]`, `CAMPAIGNS`,
`[CAMPAIGN_DETAIL, slug]`, `[TEMPLATE_ASSIGNMENT, slug]`, `[LAUNCH_PROGRESS, assignmentId]`, `QUEUES`, `CHANNEL_CONSENT`,
`FREQUENCY_CAPPING`, `RCS_LIMITATION`, `AUDIENCE_LIMIT`, `CONFIGURATIONS`, `[USE_CASE_EXPORT…]`, `[CAMPAIGN_EXPORT…]`,
`ANALYTICS`, `QUERY_BUILDER_SETTINGS`, `[AUDIENCE_QUERY_CONFIG, type]`, `["field-values", url]`, `["INVITATION", token]`.
No other global state store (no Redux/Zustand); local `useState` + query cache + localStorage user id.

---

## 4. Interfaces

### 4.1 Uses (all via `src/http/api.ts` unless noted; backend files under `src/routes/` of usecase-be, all mounted at `/api`)

| Method | Path | UI feature | Frontend file(s) | Backend route file |
|---|---|---|---|---|
| POST | /user-auth/login | Login | hooks/use-auth.ts | userAuth.routes.ts |
| GET | /user-auth/me/:user_id | Session check | hooks/use-auth.ts | userAuth.routes.ts |
| POST | /user-auth/update/:user_id | General settings | pages/settings/general | userAuth.routes.ts |
| POST | /user-auth/change-password/:user_id | Change password | settings/general/change-password-card.tsx | userAuth.routes.ts |
| GET | /user-auth/organization/:org_id/members | Members | settings/members | userAuth.routes.ts |
| POST | /user-auth/invite/:org_id | Invite | settings/members/member-dialog.tsx | userAuth.routes.ts |
| GET | /user-auth/invitation/:token | Accept invite | pages/accept-invite | userAuth.routes.ts |
| POST | /user-auth/invitation/accept | Accept invite | pages/accept-invite | userAuth.routes.ts |
| GET | /sign-out | Logout | hooks/use-auth.ts | **not found** in backend |
| GET | /master/product-hierarchy | Objective step | use-case/new/objective | masterData.routes.ts |
| GET | /use-cases/ , /use-cases/:slug | List, wizard, sidebar | cp-use-case-list, wizard pages, cp-sidebar | useCase.routes.ts |
| POST | /add/use-cases | Create | objective | useCase.routes.ts |
| POST | /update/use-cases/{objective,budget,audience,channels} | Wizard saves | wizard pages | useCase.routes.ts |
| GET | /use-cases/launch/:slug | Launch/resume | status-action.tsx, review-and-launch | useCase.routes.ts |
| POST | /use-cases/pause/:slug, /use-cases/status/:slug, /use-cases/delete/:id | Status actions | status-action.tsx | useCase.routes.ts |
| POST | /init/query | Audience count | use-case/new/audience | audiance.routes.ts |
| GET | /query-builder/audience-config | Audience builder config | hooks/use-audience-query-config.ts | queryBuilder.routes.ts |
| GET/POST | /query-builder, /query-builder/import, /tables, /fields, /:key/update, /:key/status | QB settings | settings/query-builder | queryBuilder.routes.ts |
| GET | /channels, /channels/:channel/categories | Channels, filters | channels-and-content, cp-list-filters, themes | channel.routes.ts |
| POST | /add/category, /update/category | Channel category | settings/channel-category | channel.routes.ts |
| GET | /senders, /senders/:sender/:channel/configuration | Senders/config | channels-and-content, bulk-add, template-configuration, cp-template-list | sender.routes.ts |
| GET | /templates/channel/v2/:vendor/:channel | Themes per vendor | channels-and-content | template.routes.ts |
| GET | /templates/channel/v2/:vendor/:channel/:theme | Templates for campaign | template-configuration, review-and-approve, queue-schedule | template.routes.ts |
| GET | /v2/templates | Template directory | cp-template-list | template.routes.ts |
| POST | /update/templates/:templateId/theme | Re-theme template | cp-template-list/theme-picker.tsx | template.routes.ts |
| GET/POST | /themes, /add/themes, /update/themes/:id | Theme directory | templates/themes | theme.routes.ts |
| POST | /add/sms (multipart) | Add SMS templates | templates/add-sms | sms.routes.ts |
| GET | /karix/rcs/:senderid, /karix/whatsapp/:wabaid | Bulk add | templates/bulk-add | karix.routes.ts |
| GET | /netcore/whatsapp | Bulk add | templates/bulk-add | netcore.routes.ts |
| GET | /campaigns, /campaigns/:slug | Campaign list/detail | cp-campaign-list, campaign pages | campaign.routes.ts |
| GET/POST | /template-assignments/:slug, /template-assignments | Configure/approve | template-configuration, review-and-approve, queue-schedule, launch-progress | templateAssignment.routes.ts |
| POST | /karix/launch | Schedule launch | hooks/use-campaign-schedule.ts | karixLaunch.routes.ts |
| GET | /karix/launch/:assignmentId/status | Launch progress | campaigns/launch-progress | karixLaunch.routes.ts |
| POST | /karix/launch/:assignmentId/resend | Resend | campaigns/launch-progress | karixLaunch.routes.ts |
| POST | /karix/test/{whatsapp,rcs,sms} | Test send | hooks/use-template-test.ts | testKarixTemplates.routes.ts |
| GET | /queues | Queue list (unrouted page) | cp-queue-list | queue.routes.ts |
| GET/POST | /governance/{frequency-capping,channel-consent,rcs-limitation,audiance-limit} | Governance | governance pages, audience step | governance.routes.ts |
| GET/POST | /configurations, /configurations/delete | Channel configurations | settings/channel-configurations | configration.routes.ts |
| GET | /export/use-cases[/:id/audience], /export/campaigns[/:segmentId/users] | Export | settings/export-data | export.routes.ts |
| GET | /analytics | Analytics | pages/analytics | analytics.routes.ts |
| GET | (field `valueSource.url` from QB config) | QB value dropdowns | cp-query-builder/index.tsx:147 | depends on config data |

Defined in `api.ts` but **unused** by any component: `loginUser` (`POST /sign-in/email`), `getSession` (`GET /me`),
`signUpUser` (`POST /user-auth/sign-up`, exists in backend), `getChannelRate` (`GET /get-channel-rates` — backend has
`/sender-channel-rates` instead), `getTemplates` (`/templates/channel/:vendor/:channel`, exists), `getAllCampaignUsers`,
`scheduleRcs`/`scheduleSms`/`scheduleWatsapp` (`/karix/{rcs,sms,whatsapp}/schedule`, exist but superseded by `/karix/launch`).
Backend routes not used by this UI include `/health`, `/health/redshift|postgres`, `/segments`, `/decisions/:use_case_id`,
`/campaigns/archive-expired`, `/use-cases/complete-expired`, `/karix/bulk-add/templates`, `/karix/launch/:id/preview`,
`/templates/theme/upload`, `/add/themes/import`, `/themes/sync-action-space`, `/template-assignments/batches`, `/queues/:assignment_id`.

Other external: Google Fonts (`DM Serif Display`) from `index.html`.

### 4.2 Exposes

- HTTP on port 8080 (`server.mjs`): the SPA at every non-`/api` GET path; `/api/*` reverse proxy to `BACKEND_URL`.
- No health endpoint; Docker HEALTHCHECK uses `GET /`.
- Hostname seen in backend CORS defaults: `omattributicsaicampaignusecasefeservice.bajajfinserv-direct.in` (and the root copy's
  `omattributicsaicampaignautomationservice.bajajfinserv-direct.in`).

---

## 5. What would break without it

- Marketers would have no way to create/edit/launch use cases, build audiences, assign/approve templates for RL-generated
  campaigns, or schedule Karix launches; usecase-be would keep receiving segments from bandits-service, but campaigns would
  sit unassigned/unapproved and nothing would be launched (`/karix/launch` is only triggered from this UI as far as seen).
- Governance rules, sender configurations, query-builder catalog, themes and templates could only be changed by calling the API
  or DB directly.
- No backend or pipeline service depends on this UI at runtime (it is a pure client).

---

## 6. Unclear / unverified

1. **API base URL in production**: the Dockerfile bakes an absolute `VITE_BACKEND_API_URL` (backend host) while its comment says
   calls go same-origin to `/api` via `server.mjs`. As built, the browser calls the backend directly (needs CORS), and the
   `server.mjs` proxy / `BACKEND_URL` look unused. What `BACKEND_URL` is set to in deployment is unknown.
2. Root copy (`ai-campaign-automation/`) targets `omattributicsaicampaignbackendservice…` — whether that is a separate/older
   backend deployment or an alias of usecase-be is not known.
3. **Logout** calls `GET /sign-out`, which does not exist in usecase-be (would 404; client-side logout still completes).
   `/sign-in/email` and `/me` (better-auth shapes in `src/types/auth.ts`) are also absent; they look like leftovers.
4. **Auth model**: identity is only a `user_id` in localStorage sent as `x-user-id`; no token. Whether the backend enforces
   anything beyond trusting that header was not checked here.
5. **Client-built SQL**: the audience step sends raw SQL (generated or hand-typed) to `POST /init/query`; the only guard in the
   UI is "starts with SELECT/WITH, single statement". Whether the backend re-validates was not checked.
6. `src/lib/karix-test.ts:13-14` hard-codes a Karix SMS API key constant (value not copied here) and the DLT entity id into the
   browser bundle for test-send payloads — a credential shipped to the client; confirm whether intended.
7. `.env` is not git-ignored (only `*.local` is), so it is committed; it currently holds only the backend URL.
8. Unrouted/dead pages: `all-queues` (so `GET /queues` is never called), `review-and-approved` (mock), `review-and-approve/list.tsx`,
   `decisions`, `insight`; `/signup` is a stub. Intent (WIP vs. abandoned) unknown.
9. "Content Studio" card goes to `/templates`; whether it was meant to link to the separate content-studio-fe app is unknown.
10. Field-value dropdown URLs in the query builder come from DB config (`valueSource.url`); which backend endpoints they hit
    could not be determined from code alone.
11. Nothing was built, run or tested; npm scripts and Docker behaviour are read from files only.
