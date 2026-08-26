# Operator secrets and authentication setup

The D-0 runbook covers the VPS, Coolify, services, DNS, volumes, and smoke test. This guide lists the
authentication and secret values that the app needs. The requirements come from `veridex/config.py`,
`veridex/api/router.py`, `veridex/api/auth_privy.py`, and `veridex/api/server.py`.

## Required environment variables

Set these values on `api-runtime` in Coolify unless the table specifies a different service. Compose
uses `${VAR:?}` for each required value, so startup stops if a value is missing.

| Var | Service | Value |
|---|---|---|
| `APP_ENV` | api | `production` (turns on the fail-closed auth boundary) |
| `AUTH_MODE` | api | `privy` (required in production; `dev` is REFUSED when APP_ENV=production) |
| `PRIVY_APP_ID` | api | your Privy App ID (Tier-1 auth) |
| `PRIVY_VERIFICATION_KEY` | api | your Privy ES256 SPKI/PEM verification key (Tier-1 auth) |
| `OPERATOR_TOKEN` | api | a strong random secret you generate (control-plane bearer) |
| `OPERATOR_ID` | api | any stable operator identifier (e.g. your email/uuid). Optional but recommended |
| `DATABASE_URL` | api | Coolify Postgres connection string, host = the postgres service name (e.g. `postgresql://USER:PASS@postgres:5432/DB`) |
| `CORS_ORIGINS` | api | your WEB origin(s), comma-separated exact URLs (e.g. `https://arena.veridex.example`) |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` | postgres | operator-generated |
| `NEXT_PUBLIC_API_BASE` | web (BUILD ARG) | absolute API origin the browser calls (e.g. `https://api.veridex.example`) |
| `WAL_DIR` / `REPLAY_PACK_ROOT` | api | non-secret; defaults already correct in compose (volume mounts) |

## 1. Privy values

There are two levels. The hackathon demo needs only level 1.

### Level 1: required user authentication

Production requires `PRIVY_APP_ID` and `PRIVY_VERIFICATION_KEY`. The app stops during startup if
either value is missing (`config.py:176`). It checks each access token without a network request. It
checks `iss == "privy.io"`, `aud == PRIVY_APP_ID`, and the ES256 signature against
`PRIVY_VERIFICATION_KEY`.
- **`PRIVY_APP_ID`**. Privy Dashboard → your app → **App settings** → App ID (a `cl...`/`cm...` string).
- **`PRIVY_VERIFICATION_KEY`**. In the Privy Dashboard, open **App settings → API keys /
  Authorization → Verification key**. Copy the ES256 public key in SPKI PEM format. It starts with
  `-----BEGIN PUBLIC KEY-----`. Paste all lines into Coolify. This is a public verification key.
- In the Privy Dashboard, make sure **login methods** (wallet/email/etc.) are enabled and your web domain is in **Allowed origins** (Privy's own CORS allowlist for the login SDK).

### Level 2: optional execution wallet
This level provisions a Privy execution wallet (II-5b). It uses a wallet policy, an authorization
quorum, and an authorization key. `PRIVY_PROVISIONING_ENABLED` controls it and defaults to `false`.
When it is off, the deployment does not create a wallet and does not make a wallet claim. The demo
does not need this level.
- **Leave `PRIVY_PROVISIONING_ENABLED` unset or set it to `false` for the demo.** Do not set the
  execution policy, quorum, content hash, threshold, owner, or authorization-key values. The demo
  also does not need `privy_authorization_private.pem`. If you enable provisioning, the app requires
  all these values (`config.py:180+`).
- `privy_authorization_private.pem` in `~/.veridex-secrets/` is only for level 2. Rotate the old key
  in the Privy Dashboard because it was previously in the repository.

## 2. Create `OPERATOR_TOKEN`

You must generate this value. A control request must send
`Authorization: Bearer <OPERATOR_TOKEN>`. The API returns 401 for any other value
(`router.py:475-481`). If the value is not set, the API rejects every control request.
- Generate: `openssl rand -hex 32` → paste the output as `OPERATOR_TOKEN` in Coolify.
- `OPERATOR_ID` = any stable string identifying you (compared for per-competition ownership; owner-less competitions accept any authenticated operator).
- Use it in the smoke / demo for authenticated actions: `curl -H "Authorization: Bearer $OPERATOR_TOKEN" ...`.

## 3. Set `CORS_ORIGINS`

This required value lists the web origins that can call the API (`server.py:54-62`). There is no
default localhost origin.
- Value = your WEB service's public origin: `https://arena.veridex.example`.
- Multiple/local testing: comma-separate, e.g. `https://arena.veridex.example,http://localhost:3000`. For production, just the real web domain.
- This is the API's OWN CORS allowlist (distinct from Privy's login-SDK allowed-origins in the dashboard).

## 4. Follow the Coolify runbook
- **Deployment:** Follow sections 3 to 10 of the runbook. Set the `api-runtime` base directory to
  `/` because `Dockerfile.api` copies `veridex/`. Set the `web` base directory to `/apps/web`.
  Keep Postgres private without a domain. In `DATABASE_URL`, use the Postgres service name as the
  host.
- **What the runbook defers to you (this doc):** the specific auth values above (§1-§3) + `APP_ENV=production` + `AUTH_MODE=privy`.
- **Deploy from** the current `post2d-sdd` HEAD (includes the 4 verified build fixes: agent extra, python-multipart, web native toolchain, web fixtures/hermetic-fonts).
- **Verification:** Follow section 11 of the runbook. `GET /readyz` must return 200. The public smoke
  test must report 4/4 PASS. Run `--ac13-pre`, restart `api-runtime`, and run `--ac13-post`. AC-13
  must report MET. Then make one authenticated request with `OPERATOR_TOKEN` or a Privy token.

## Common setup errors
- `APP_ENV=production` + `AUTH_MODE=dev` → refuses to start (by design). Use `AUTH_MODE=privy`.
- `APP_ENV=production` without `PRIVY_APP_ID` or `PRIVY_VERIFICATION_KEY` → refuses to start.
- Missing `CORS_ORIGINS` → refuses to build. Set it to the web origin.
- Missing `DATABASE_URL` → refuses to start (no in-memory fallback) → `/readyz` never green.
- `PRIVY_VERIFICATION_KEY` must be the **public** SPKI PEM (verification key), NOT a private key.
