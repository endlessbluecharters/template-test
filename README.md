# Client Site Starter

A reusable template for building client websites with three environments:
**Dev → Staging → Live** (GitHub for code, Netlify or Hostinger for hosting).

Comes pre-wired with:
- A clean, brandable one-page `index.html` (edit the `:root` tokens to re-skin)
- `netlify.toml` for instant Netlify branch deploys
- `.github/workflows/deploy.yml` — auto-deploys the LIVE site to Hostinger via FTP on every push to `main`
- `dev` and `staging` branches ready to go

---

## Start a new client site (2 minutes)

1. Click **Use this template → Create a new repository**. Name it `CLIENT-site`.
   *(Check "Include all branches" to copy `dev` and `staging`.)*
2. Edit `index.html` — change the brand tokens in `:root`, the text, and the title.
3. Set up hosting (below).

---

## The environments

| Env | Branch | Option A (Netlify + Hostinger) | Option B (All Hostinger) |
|-----|--------|-------------------------------|--------------------------|
| **Dev** | `dev` | `CLIENT-dev.netlify.app` | `dev.clientdomain.com` |
| **Staging** | `staging` | `CLIENT-staging.netlify.app` | `staging.clientdomain.com` |
| **Live** | `main` | `clientdomain.com` (Hostinger) | `clientdomain.com` (Hostinger) |

**Option A** = fastest: Netlify auto-deploys `dev`/`staging` for free, Live on Hostinger.
**Option B** = one dashboard: all three on Hostinger subdomains.

### Set up Dev + Staging on Netlify (Option A)
For each: app.netlify.com → Add new project → Import this repo → set **Branch to deploy** (`dev`, then `staging`) → Publish dir `.` → Deploy.

### Set up Live on Hostinger
This repo already deploys `main` to Hostinger via GitHub Actions. Just add the FTP secrets:
1. hPanel → **Files → FTP Accounts** → note host / username / password.
2. GitHub → repo → **Settings → Secrets and variables → Actions** → add:
   `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD`.
3. Push to `main` → the site uploads to `public_html` automatically. (Or run it from the **Actions** tab → "Deploy to Hostinger (Live)" → Run workflow.)

> Prefer no Actions? Use hPanel → **Advanced → Git** to pull `main` into `public_html` instead (Premium/Business plans), or upload files manually via **File Manager**.

---

## Day-to-day workflow

- **Push to Dev** — commit to `dev`. Dev environment updates. Review privately.
- **Deploy to Staging** — merge `dev → staging` (GitHub → New pull request, base `staging` ← `dev` → Merge). Send the Staging link to the client.
- **Publish to Live** — merge `staging → main` (base `main` ← `staging` → Merge). Live deploys to Hostinger automatically.

`edit → DEV → (Deploy to Staging) → STAGING → (Publish to Live) → LIVE`

---

## Domain + SSL (Live)
- Domain at Hostinger: already pointed — ensure files land in `public_html`.
- Domain elsewhere: set nameservers to Hostinger's, **or** an A record `@` → Hostinger IP and CNAME `www` → domain.
- Turn on free SSL: hPanel → Security → SSL.
