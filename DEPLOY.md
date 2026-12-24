# Deploying The Crown Report

The site deploys as the Cloudflare Worker **crownreport1**, configured entirely by `wrangler.jsonc`:

1. Connect this repo to the Worker (dash.cloudflare.com → Workers & Pages → crownreport1 → connected Git repo). Every push auto-builds and deploys via `wrangler.jsonc`; no manual upload.
2. Static assets are served from the repo root (`assets.directory: "."` with the `ASSETS` binding). `.assetsignore` keeps non-site files (zips, markdown, config, `worker.js` source) out of the published assets.
3. `worker.js` is the Worker entry. It handles all `/api/*` routes (`run_worker_first`): `/api/submit`, `/api/stories`, `/api/admin/list`, `/api/admin/update`, and adds security headers to asset responses.
4. The KV namespace is bound as `STORIES` in `wrangler.jsonc` (holds submissions and rate-limit counters). No dashboard binding needed.
5. Optional: set an `ADMIN_KEY` secret (20+ chars) as a backup admin login; the built-in hashed credentials in `worker.js` work with zero setup.
6. Admin panel: `/admin.html`. Approve/reject/delete submissions; approved stories appear on `/reader-results.html` (capped to the 30 most recent).

Notes:
- The form and stories only work on the deployed site, not when opening files locally.
- robots.txt hides admin.html from search; the login is what actually protects it.
- Free tier KV limits (1k writes/day, 100k reads/day) are far beyond what this needs.
