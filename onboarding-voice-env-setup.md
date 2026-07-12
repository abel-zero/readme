# Onboarding-voice — environment & secrets setup

Configuration for the onboarding voice mode (OpenAI Realtime + Supabase learner
JWT verification). The server key is used **only** to mint short-lived ephemeral
client secrets (`ek_…`) — it is never sent to the browser.

## Client side (desktop — `zero-core-ui`)

| Env var | Where | Effect |
|---------|-------|--------|
| `AIGUIDE_BACKEND_URL` | deploy/CI (main-process env) | Base URL of the deployed aiguideapi, e.g. `https://aiguideapi-dev.<domain>`. **Absent → the voice toggle is hidden entirely.** |
| `VITE_AIGUIDE_BACKEND_URL` | local `.env` | Same, for `npm run dev` (falls back to this). |

## Local dev of aiguideapi itself

```bash
cp .env.example .env
```

Fill in: `OPENAI_API_KEY`, `SUPABASE_URL`, `SUPABASE_ANON_KEY`. Optional
overrides (safe defaults live in `app/config.py`): `OPENAI_REALTIME_MODEL`
(`gpt-realtime`), `OPENAI_REALTIME_VOICE` (`marin`), `OPENAI_REALTIME_URL`,
`OPENAI_REALTIME_WEBRTC_URL`.

## Server side — GitHub Actions repo secrets

`GitHub → repo aiguideapi-imlost-v1 → Settings → Secrets and variables →
Actions → New repository secret`

| GitHub secret | Injected as env var | Required | Value |
|---------------|---------------------|----------|-------|
| `OPENAI_API_KEY` | `OPENAI_API_KEY` | Yes | OpenAI key with **Realtime API** access. Server-only (mints ephemeral `ek_…` secrets; never sent to the browser). |
| `SUPABASE_URL_DEV` | `SUPABASE_URL` (dev) | Yes | The **learner** Supabase project URL (JWT verify calls `{URL}/auth/v1/user`). |
| `SUPABASE_ANON_KEY_DEV` | `SUPABASE_ANON_KEY` (dev) | Yes | The Supabase **anon / publishable** key (NOT the service-role key). |
| `SUPABASE_URL_STAGING` | `SUPABASE_URL` (staging) | Yes (for staging) | Same, staging project. |
| `SUPABASE_ANON_KEY_STAGING` | `SUPABASE_ANON_KEY` (staging) | Yes (for staging) | Staging anon key. |

The dev secrets are wired in `.github/workflows/dev.yml`; the staging secrets in
`.github/workflows/staging.yml`.

## Verify after the next deploy

```bash
curl -i -X POST "$AIGUIDE_BACKEND_URL/v1/onboarding-voice/session" \
  -H "Authorization: Bearer <learner-supabase-jwt>"
# 200 + client_secret = working
# 503 = SUPABASE_ANON_KEY still empty
# 401 = bad JWT / wrong SUPABASE_URL
```
