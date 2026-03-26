# Deployment Guide
### MAS Kampong Bharu — GitHub → Netlify CI/CD Pipeline

---

## Overview

```
Developer pushes to GitHub
         │
         ▼
  GitHub Actions runs
         │
    ┌────┴────┐
    │ validate│  ← syntax check, file size, config warnings
    └────┬────┘
         │ passes
    ┌────┴──────────────────┐
    │                       │
    ▼                       ▼
push → main           pull_request
    │                       │
    ▼                       ▼
 Production            Draft Preview
 (live site)       (temporary URL, posted
                    as comment on PR)
```

Every push to `main` deploys automatically. Pull requests get a temporary preview URL — useful for reviewing changes before they go live.

---

## Files Added

| File | Purpose |
|------|---------|
| `.github/workflows/deploy.yml` | GitHub Actions workflow — validate + deploy |
| `netlify.toml` | Netlify config — publish dir, security headers, cache rules |
| `DEPLOYMENT.md` | This guide |

---

## One-Time Setup (Do This Once)

### Step 1 — Push the project to GitHub

If you haven't already:

1. Go to [github.com](https://github.com) and create a new repository
2. Name it `mas-kampong-bharu` (or anything you prefer)
3. Set it to **Public** or **Private** — both work with Netlify
4. On your local machine, open a terminal in the project folder and run:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/mas-kampong-bharu.git
git push -u origin main
```

---

### Step 2 — Create a Netlify site (linked to GitHub)

1. Go to [app.netlify.com](https://app.netlify.com) and log in (or sign up free)
2. Click **"Add new site"** → **"Import an existing project"**
3. Choose **GitHub** and authorise Netlify to access your repositories
4. Select your `mas-kampong-bharu` repository
5. In the build settings screen:
   - **Base directory:** *(leave empty)*
   - **Build command:** *(leave empty)*
   - **Publish directory:** `.` *(a single dot)*
6. Click **"Deploy site"**

Netlify will do a first deploy. After this, **disable Netlify's automatic deploys** — GitHub Actions will handle all future deployments:

7. In your Netlify site → **Site configuration** → **Build & deploy** → **Continuous deployment**
8. Click **"Edit settings"** → set **Auto publishing** to **Off**

> ⚠️ If you skip step 7–8, both Netlify and GitHub Actions will deploy simultaneously on every push — causing duplicate deployments.

---

### Step 3 — Get your Netlify Auth Token

1. In Netlify, click your **avatar** (top right) → **"User settings"**
2. Go to the **"Applications"** tab
3. Under **"Personal access tokens"**, click **"New access token"**
4. Name it `GitHub Actions — MAS Kampong Bharu`
5. Click **"Generate token"**
6. **Copy the token immediately** — it will not be shown again

---

### Step 4 — Get your Netlify Site ID

1. Go to your Netlify site dashboard
2. Click **"Site configuration"** (or **"Site settings"**)
3. Under **"Site information"**, find **"Site ID"** (also called API ID)
4. Copy the value — it looks like: `12345678-abcd-1234-efgh-123456789abc`

---

### Step 5 — Add secrets to GitHub

1. Go to your GitHub repository
2. Click **Settings** → **Secrets and variables** → **Actions**
3. Click **"New repository secret"** and add these **three** secrets:

| Secret name | Value | Where to get it |
|-------------|-------|----------------|
| `NETLIFY_AUTH_TOKEN` | Personal access token | Step 3 above |
| `NETLIFY_SITE_ID` | API ID of your Netlify site | Step 4 above |
| `SHEET_ID` | Your Google Sheet ID | The string between `/d/` and `/edit` in your Sheet URL |

**How to find your Sheet ID:**
```
https://docs.google.com/spreadsheets/d/1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms/edit
                                        ↑ this part is your Sheet ID ↑
```

> ⚠️ Secret names must be typed **exactly** as shown — the workflow reads them by name. `sheet_id` will not work; it must be `SHEET_ID`.

---

### Step 6 — Trigger the first pipeline run

Push any change to the `main` branch to trigger the first automated deploy:

```bash
# Make a trivial change (e.g. update last_updated in site_config)
# then:
git add .
git commit -m "chore: trigger initial CI deploy"
git push
```

Go to your repository on GitHub → **Actions** tab to watch the pipeline run in real time.

---

## Day-to-Day Usage

### Deploying a content update

For most updates you don't need to touch GitHub at all — edit the Google Sheet and visitors see the change immediately (the site fetches the Sheet live on every page load).

You only need to deploy when `index.html` changes (e.g. layout updates, new sections):

```bash
git add index.html
git commit -m "feat: add new gallery section"
git push
```

GitHub Actions picks it up, validates, and deploys to production automatically.

---

### Previewing changes before they go live

Create a branch, push it, then open a pull request against `main`:

```bash
git checkout -b update/hero-copy
# make your changes
git add .
git commit -m "update hero headline"
git push -u origin update/hero-copy
```

Then on GitHub, open a pull request. The pipeline will:
1. Run the validation checks
2. Deploy a temporary preview URL
3. Post the URL as a comment on the PR

Review the preview, then merge the PR to push to production.

---

## Pipeline Stages Explained

### `validate` job

Runs on every push and PR against the **source file** (before injection). Fails fast before wasting a deploy.

| Check | What it does |
|-------|-------------|
| **File exists** | Confirms `index.html` is in the repo root |
| **File size** | Warns if `index.html` exceeds 512 KB |
| **Sheet ID placeholder** | Confirms `YOUR_GOOGLE_SHEET_ID` is still in source — this is *correct and expected* |
| **HTML syntax** | Python's `html.parser` checks for structural errors |
| **Config markers** | Confirms `<!-- CONFIGURE -->` and `SHEET_ID` markers are in place |

### `deploy` job — Sheet ID injection

This is the key masking step. Runs only after `validate` passes.

```
GitHub repo (source)          Runner (ephemeral memory)       Netlify (deployed)
─────────────────────         ─────────────────────────       ──────────────────
YOUR_GOOGLE_SHEET_ID   ──►   sed inject from SHEET_ID  ──►   1BxiMVs0XRA5n...
  (placeholder,              secret at runtime               (real ID, only
   safe to commit)           (never written to disk)          in deployed file)
```

1. `checkout` — pulls source with placeholder intact
2. **Inject Sheet ID** — `sed` replaces `YOUR_GOOGLE_SHEET_ID` with the value from the `SHEET_ID` secret in the runner's working copy only. The repo is never modified.
3. Verifies the replacement worked (without logging the actual ID value)
4. Deploys the injected file to Netlify

| Trigger | Behaviour |
|---------|-----------|
| `push` to `main` | `--prod` deploy — updates the live site |
| `pull_request` to `main` | Draft deploy — temporary preview URL, auto-posted as PR comment |

Uses [`nwtgck/actions-netlify@v3`](https://github.com/nwtgck/actions-netlify) — handles production vs. preview logic, PR comments, and deploy message formatting automatically.

> **What if `SHEET_ID` is not set?** The deploy continues with the placeholder intact — the site works and shows fallback content. This lets you deploy a working "coming soon" version before the Sheet is ready.

---

## Branch Strategy

```
main ─────────────────────────────────────────► (production)
      │          │
      └─ feat/X  └─ fix/Y  (PRs get preview URLs, merged → production)
```

| Branch | Deploys to |
|--------|-----------|
| `main` | Production (live site) |
| Any other branch (via PR) | Preview URL |
| Direct push to other branches | Nothing (workflow only triggers on `main` push or PR → `main`) |

---

## Troubleshooting

### Sheet ID injection fails — "placeholder still present after sed"

The `SHEET_ID` secret value may contain unexpected characters. Verify:
1. Go to **Settings → Secrets and variables → Actions** in your GitHub repo
2. Check that `SHEET_ID` contains only the raw ID string (no quotes, no spaces, no URL around it)
3. Correct format: `1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms`
4. Wrong format: `https://docs.google.com/spreadsheets/d/1BxiMVs0.../edit`

### Site deployed but still shows fallback content (Sheet data not loading)

The `SHEET_ID` secret may not be set, or was set incorrectly. Check the **"Inject Google Sheet ID"** step in the Actions run log — it will say either "injected from secret" or "SHEET_ID secret is not set". If not set, add or correct the secret and re-run the workflow.

### Pipeline fails at "validate" — HTML syntax error

Run the same check locally:
```bash
python3 -c "
from html.parser import HTMLParser
p = HTMLParser()
p.feed(open('index.html').read())
print('OK')
"
```

### Pipeline fails at "deploy" — authentication error

Check that both `NETLIFY_AUTH_TOKEN` and `NETLIFY_SITE_ID` are set in **Settings → Secrets and variables → Actions** on GitHub. Names are case-sensitive.

### Deploy succeeds but site shows old content

The Netlify CDN may be serving a cached version. Force-refresh in your browser (**Ctrl+Shift+R** / **Cmd+Shift+R**). CDN propagation usually takes under 60 seconds.

### Both Netlify and GitHub Actions are deploying at the same time

Netlify's auto-publishing is still enabled. Go to **Netlify site → Site configuration → Build & deploy → Continuous deployment** and set **Auto publishing** to **Off**.

### PR preview comment is not appearing

Confirm the workflow has `permissions: pull-requests: write` (it does by default in `deploy.yml`). If your organisation has restricted default permissions, go to **Settings → Actions → General → Workflow permissions** and set it to **"Read and write permissions"**.

---

## Security Notes

`netlify.toml` sets the following response headers on every page:

| Header | Purpose |
|--------|---------|
| `X-Frame-Options: SAMEORIGIN` | Prevents clickjacking (the page can only be embedded by itself) |
| `X-Content-Type-Options: nosniff` | Prevents MIME-type sniffing attacks |
| `X-XSS-Protection: 1; mode=block` | Legacy XSS filter for older browsers |
| `Referrer-Policy: strict-origin-when-cross-origin` | Limits referrer leakage to external sites |
| `Permissions-Policy` | Disables camera, microphone; restricts geolocation to same origin |
| `Content-Security-Policy` | Whitelists Google Fonts, Google Sheets, Google Drive, Google Maps — blocks everything else |
| `Cache-Control: no-cache` on `index.html` | Forces fresh fetch on every visit so Sheet updates are always visible |

---

*For questions about the CI/CD setup, contact your web developer with the GitHub Actions run URL (found under the Actions tab in your repository).*
