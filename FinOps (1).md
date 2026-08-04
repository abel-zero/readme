Pick **three random strings per environment**. Everything else is just those same three strings under different variable names.

|Value|What it can do|Master name (in `zero-finops`)|
|---|---|---|
|**A — gate token**|_Spend_: reserve / settle / balance, `/internal/*` floor|`FINOPS_INTERNAL_API_TOKEN`|
|**B — admin token**|_Mint_: all `/v1/admin/*`, plus the mint routes on `/internal/*`|`FINOPS_ADMIN_API_TOKEN`|
|**C — dashboard token**|Opens the finops `/dashboard` + `/docs` page|`FINOPS_DASHBOARD_TOKEN`|

**Set C = B.** They're separate knobs but making them equal is the only combination where the dashboard page opens _and_ its own API calls work. Reason: the page gate accepts `DASHBOARD || INTERNAL`, the admin API accepts `ADMIN || DASHBOARD` and **deliberately refuses A**. The dashboard JS reuses whatever unlocked the page as its bearer — so if you leave C unset it falls back to A, the page opens, and every call inside it 401s. That is your finops dashboard auth bug.

## Who needs which token

|Repo|Variable|Set it to|If missing|
|---|---|---|---|
|**zero-finops**|`FINOPS_INTERNAL_API_TOKEN`|**A**|gate 401s everywhere|
||`FINOPS_ADMIN_API_TOKEN`|**B**|mint routes silently drop to token A|
||`FINOPS_DASHBOARD_TOKEN`|**B**|dashboard opens but 401s inside|
|**zero-learner-platform-backend**|`FINOPS_SERVICE_TOKEN`|**A**|reads/balance 401|
||`FINOPS_ADMIN_API_TOKEN`|**B**|⚠️ **no signup credits** — your staging bug|
||`FINOPS_WEBHOOK_SECRET`|own secret, must match finops|webhooks rejected (fails _closed_)|
|**zeroai-core-v1**|`FINOPS_SERVICE_TOKEN`|**A**|calls go out unauthenticated|
|**livekit-agent**|`FINOPS_SERVICE_TOKEN`|**A**|calls go out unauthenticated|
|**zero-orchestration-core**|`FINOPS_INTERNAL_API_TOKEN`|**A**|outbox drain 401s → paid checkouts never grant|
|**zero-ops-backend**|`FINOPS_INTERNAL_TOKEN` (no `_API_`)|**A**|learner-spend panel blank|
||`FINOPS_ADMIN_TOKEN` (no `_API_`)|**B**|finops health reads "unknown" forever|

## URLs — three names, three different surfaces

|Repo|Variable|Points at|
|---|---|---|
|zero-learner-platform-backend|`FINOPS_URL`|finops root (`/v1/*`)|
|zeroai-core-v1, livekit-agent|`FINOPS_GATE_URL`|finops root (gate)|
|zero-orchestration-core, zero-ops-backend|`FINOPS_INTERNAL_URL`|finops root (`/internal/*`)|

Same host, three names. **`FINOPS_INTERNAL_URL` defaults to a hardcoded internal hostname** if unset, so a wrong deploy fails silently rather than loudly.

## Usage bus — same value in all five

`FINOPS_USAGE_QUEUE_URL` — set in zero-finops, learner-platform-backend, zeroai-core-v1, livekit-agent, zero-orchestration-core. Unset anywhere = that service's usage events are **discarded silently**, nothing is ever debited.

## Two finops-only switches

|Variable|Set to|Why|
|---|---|---|
|`APP_ENV`|`dev` / `dev1` / `staging` / `prod`|`NODE_ENV` is `production` on _all four_; this is the only thing that tells them apart, and prod's dev-tool lockout fails closed without it|
|`FINOPS_INPROCESS_WORKERS`|leave unset|on by default; only the literal string `"false"` disables it, and disabling kills the money path|

## Four gaps I found while checking

1. **learner-platform-backend `prod.yml` never sets `FINOPS_ADMIN_API_TOKEN`** — same bug as staging, already waiting in prod. Fix before you promote.
2. **staging.yml omits `FINOPS_WEBHOOK_SECRET`** on the first of its two blocks.
3. **orchestration-core sends only token A**, but `/internal/settle`, `/rollup`, `/recruiting/*` and `/archive` now require **B**. The outbox drainer is fine (no admin auth), so money still flows — but session settle and the periodic trues-up will 401 once B is set. It needs a `FINOPS_ADMIN_API_TOKEN` too, which is a code change, not just a secret.
4. **zero-ops-dashboard-web writes `FINOPS_ADMIN_API_TOKEN` into its build `.env` and nothing reads it.** It's a Vite app with no `VITE_` prefix, so it can't reach the bundle — but it's a mint-capable secret sitting in a frontend build host for no reason. Delete it from the managed block.