# Blueprint — site

Static landing/preview for Blueprint. **No build step** — it's plain HTML, so Vercel serves it
as-is. `index.html` is the warm theme; `/dark` is the graphite theme.

## Deploy on Vercel (two clicks)

### Option A — GitHub, then Vercel (recommended)
1. Put these files in a GitHub repo (drag-and-drop works: on the repo page choose
   **Add file → Upload files**, drag everything in this folder in, then **Commit**).
2. Go to **vercel.com → Add New… → Project → Import** that repo.
3. Framework Preset: **Other**. Build Command: *(leave empty)*. Output Directory: `./`.
4. **Deploy.** Done — you get a `*.vercel.app` URL instantly.

### Option B — drag-and-drop straight to Vercel (no GitHub)
Go to **vercel.com/new**, then drag this whole folder onto the page. It deploys immediately.

## Custom domain
Vercel → Project → **Settings → Domains → Add** your domain, then follow the DNS instructions
(usually a CNAME to `cname.vercel-dns.com`). HTTPS is automatic.

## Files
- `index.html` — warm theme (white + terracotta)
- `dark.html` — graphite theme  (reachable at `/dark`)
- `vercel.json` — static config (clean URLs + basic security headers)
