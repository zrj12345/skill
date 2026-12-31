---
name: overseas-cloudflare-dokploy-deploy
description: >-
  Runbook for deploying overseas web apps and SaaS stacks using Cloudflare Workers
  Static Assets for frontends and Dokploy (Docker + Traefik + PostgreSQL) on a VPS
  for backends. Use when configuring Cloudflare Workers builds or subdomains,
  calling Dokploy REST APIs, deploying a monorepo Dockerfile, or provisioning
  PostgreSQL and Let's Encrypt HTTPS for api/app subdomains.
---

# Overseas Cloudflare Workers + Dokploy Deployment Runbook

## 1. Cloudflare Workers Static Assets (Frontend / SEO Site)

1. **Configuration (`wrangler.jsonc`)**: New Cloudflare Git integrations default to Workers rather than Pages.
   - Use `npx wrangler deploy` as the deploy command and `npx wrangler versions upload` as the preview command (never the deprecated `npx wrangler preview`).
   - For SSG / SEO sites, set `"html_handling": "auto-trailing-slash"` and `"not_found_handling": "404-page"`.
   - For client-side SPA consoles, set `"not_found_handling": "single-page-application"`.
   - **SEO Requirement**: Keep **Cloudflare Access** OFF on public SEO sites so Googlebot and crawlers are not blocked.
2. **Binding a Subdomain to an Existing Zone** (e.g., `app.example.com` when `example.com` is already in Cloudflare):
   - Open **Workers & Pages → `<project>` → Domains → Add Domain**.
   - **Click the existing root domain directly in the list** (e.g., `example.com >`), then enter only the subdomain prefix (`app`).
   - Do **not** type the full subdomain into the search box and click "Onboard/Connect Domain", which mistakenly launches the new-zone onboarding wizard.

## 2. Dokploy REST API Operations (Backend VPS)

1. **Authentication & Proxy Bypass**:
   - Always pass the custom header `x-api-key: <KEY>` (do **not** use `Authorization: Bearer`, which returns `401`).
   - On Windows with a local proxy, bypass the system proxy using `curl.exe --noproxy '*'` or native `node:http` / `node:https`.
2. **Inspect Before Creating**:
   - Call `GET /api/project.all` first to reuse existing projects and default environment IDs.
   - Call `GET /api/github.githubProviders` and `GET /api/github.getGithubRepositories?githubId=...` to select the exact provider authorized for the target repository.
   - Read `/api/settings.getOpenApiDocument` if unsure about required request fields (e.g., `saveBuildType` requires explicit `null` for unused fields).
3. **Monorepo Dockerfile Settings**:
   - Avoid combining `buildPath: "/apps/<subapp>"` with `dockerContextPath: "."` (Dokploy can resolve the context to the repo root, causing `COPY` failures).
   - Use:
     - `buildPath`: `"/"`
     - `dockerfile`: `"apps/<subapp>/Dockerfile"`
     - `dockerContextPath`: `"apps/<subapp>"`
     - `watchPaths`: `["apps/<subapp>/**"]`
   - If a deployment fails, inspect logs immediately via `GET /api/deployment.readLogs?deploymentId=<id>`.

## 3. PostgreSQL, DNS & Safety Guardrails

1. **Self-Hosted PostgreSQL Hostname**:
   - Dokploy often appends a random suffix to `appName` (e.g., `channelkit-pg-xxxxxx`). Always read `appName` from the `postgres.create` response and use it in `DATABASE_URL` with `DATABASE_SSL=false` over the internal Docker network.
2. **Never Delete `dokploy-postgres`**:
   - Seeing two PostgreSQL containers in `docker ps` is normal: `dokploy-postgres` is Dokploy's internal system database (users, projects, deployments, API keys). Never stop or remove it; only app databases created inside projects belong to your app.
3. **HTTPS & Cloudflare Proxy Sequencing**:
   - Point the backend DNS `A` record to the VPS IP with **DNS only (grey cloud)** first so Traefik + Let's Encrypt can issue the TLS certificate.
   - Once `https://api.<domain>/api/health` passes real TLS verification, optionally turn on the orange proxy cloud for WebSocket proxying and edge acceleration.
4. **Secret Hygiene**:
   - Generate DB passwords (alphanumeric for URL safety) and 64-char hex keys (`JWT_SECRET`, `TOKEN_ENC_KEY_HEX`) with a CSPRNG. Never print secrets in chat or logs.
   - Delete temporary local state files containing generated secrets after verification, and remind the user to revoke/rotate any Dokploy API key shared in chat.

## 4. End-to-End Verification Checklist

Run live checks without disabling TLS verification (`curl.exe --noproxy '*'`):
1. `GET https://api.<domain>/api/health` returns HTTP `200` and expected DB engine (`"db":"postgres"`).
2. `HEAD` / request with `Origin: https://app.<domain>` returns matching `Access-Control-Allow-Origin`.
3. Auth + protected DB read (e.g., session creation + list endpoint) returns HTTP `200` with persisted data.
4. All production frontend and backend URLs return HTTP `200`.

## 5. Post-Deploy Cloudflare Hygiene, Git 443 Push & DB Seed Sync

1. **Cloudflare Web Analytics (New UI Path):**
   - Located under **Observability → Data & Analytics (`数据分析`) → Web Analytics** (or press `Ctrl+K` → search `Web Analytics`; do not confuse with Tunnels).
   - Add **Hostname filters** (`<domain>` vs. `app.<domain>`) so console testing does not pollute SEO landing metrics.
2. **Free Email Routing & `www` Redirect:**
   - Enable **Cloudflare Email Routing** for `support@`, `billing@`, and `privacy@` so domain contact addresses never bounce during directory reviews or user inquiries.
   - Add a proxied `www` CNAME pointing to root + a **Redirect Rule** (`www → root`, 301 permanent).
3. **Cloudflare SEO Guardrails:**
   - Turn **Crawler Hints** ON (**Caching → Configuration**).
   - Keep free-tier **Bot Fight Mode** OFF (can inadvertently block search crawlers or webhooks) and **Cloudflare Access** OFF on public SEO domains.
4. **GitHub Push over Port 443 & Rebase Safety:**
   - When SSH port `22` is blocked or unstable behind local Windows proxies, push via `ssh://git@ssh.github.com:443/<owner>/<repo>.git`.
   - Always `fetch` and `rebase` before pushing if server/CI commits exist on `main`; re-run both frontend SSG/SEO audits and backend `tsc`/E2E tests after rebasing, and double-check locale fallback paths (`'/'` vs. `'/en/'`) if root routing changed remotely.
5. **Idempotent Reference Table Seeds:**
   - For PostgreSQL reference tables (such as pricing rate cards) updated via backend startup seeds, use `ON CONFLICT (...) DO UPDATE` instead of `DO NOTHING` so redeploying the container refreshes production rates automatically.
