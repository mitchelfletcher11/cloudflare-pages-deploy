---
name: cloudflare-pages-deploy
description: >-
  Deploy a folder of static files to Cloudflare Pages — free, persistent, global-CDN, automatic
  HTTPS. Use whenever you need to publish a static website / demo / single-page build to a public
  https URL (e.g. <slug>.pages.dev), or when another workflow's deploy step calls for Cloudflare
  Pages. This is the single source of truth for the deploy mechanics — it is composed by
  `rest-website-demo` and `any-website-workflow`, and is also usable directly. Handles credential
  storage, the Node-version/wrangler caveat, project creation, deploy, verification, and the
  public-URL warnings.
---

Publish a folder of static files to **Cloudflare Pages**: free, unlimited projects + bandwidth,
persistent, global CDN, automatic HTTPS. The machine only needs Node + wrangler during the deploy —
nothing stays running afterward, and the result is a public `https://<slug>.pages.dev` URL.

## 1 — Credentials (store once, securely; never commit or print)

```bash
printf '%s' '<CF_API_TOKEN>'  > .cloudflare-token   && chmod 600 .cloudflare-token
printf '%s' '<CF_ACCOUNT_ID>' > .cloudflare-account && chmod 600 .cloudflare-account
for e in .cloudflare-token .cloudflare-account; do grep -qxF "$e" .gitignore 2>/dev/null || echo "$e" >> .gitignore; done
```
- **Token** = Cloudflare dashboard → My Profile → API Tokens → Create Token → permission
  **Account ▸ Cloudflare Pages ▸ Edit**.
- **Account ID** = the Workers & Pages page (32-char hex).
- Reuse the same two files across all projects/clients; they are not per-site.

## 2 — wrangler version caveat (read this — it bites)

`wrangler` v4 requires **Node ≥ 22**. On Node 20 it errors out. If on Node < 22, install **wrangler v3**
into a shared tooling dir and call that binary directly:
```bash
npm i wrangler@3   # e.g. inside a shared _tooling/ dir
WR=<tooling>/node_modules/.bin/wrangler   # use $WR below
```
On Node ≥ 22 you can use `npx wrangler@latest` instead.

## 3 — Create the project (first time only) + deploy

```bash
export CLOUDFLARE_API_TOKEN="$(cat .cloudflare-token)"
export CLOUDFLARE_ACCOUNT_ID="$(cat .cloudflare-account)"
"$WR" pages project create <slug> --production-branch=main          # first deploy only; ignore "already exists"
"$WR" pages deploy <dir> --project-name=<slug> --branch=main --commit-dirty=true
```
- **Reuse, don't duplicate — list first.** Run `"$WR" pages project list` before `project create`; if the slug already exists, skip create and deploy straight to it. Pages projects **can't be renamed**, so a typo'd or near-duplicate slug sticks around on the account.
- `<dir>` = the folder of static files (e.g. `site/` or `website/`).
- **ECONNRESET / "Failed to upload files" mid-upload** → just re-run the same `pages deploy`. wrangler
  caches uploaded files by content hash and resumes, so each retry makes progress.
- **Video / large-asset builds are slow — bump the Bash timeout.** A build with a few multi-MB assets
  (e.g. three ~5 MB `.mp4`s) can run past the default 2-min Bash timeout and get killed mid-upload. Run
  the deploy with `timeout=360000` (6 min). It's safe to re-run: wrangler content-hashes assets and only
  uploads new/changed ones (e.g. "Uploaded 4 files, 21 already uploaded"), so a retry resumes rather than
  re-uploading. Verify a sample asset URL returns 200 in prod (e.g. `video/mp4`), not just the HTML.
- Re-deploying later: rerun the same `pages deploy` command — it overwrites the production deployment.

**Preserving versions / multiple live URLs.** To keep an old build live as a permanent example while
iterating on a new one, deploy each preserved version to its **own separate pages project** (a distinct
`<slug>.pages.dev`) — `pages.dev` only supports single-label subdomains, so a requested
`name-v7.duesseldorf.pages.dev` becomes a distinct project `name-v7-duesseldorf`. Notes:
- Projects **can't be renamed** — to "rename" a version's URL, create a new project and redeploy.
- Assets are **content-addressed per account**, so once a folder's assets are uploaded to one project,
  deploying the SAME assets to a sibling project uploads only the changed `index.html`
  ("Uploaded 1 files, 31 already uploaded", ~2 s) — spinning up per-version URLs is cheap after the first.
- To serve multiple versions from ONE working folder, swap `index.html` and redeploy per project, then
  restore. (Hardlinking assets into a different filesystem — e.g. `/tmp` scratch — fails with "Invalid
  cross-device link"; rely on the per-account dedup instead of copying.)
- Remove a project (and its URL, which then returns curl code 000) with
  `"$WR" pages project delete <name> --yes`.

## 4 — Verify

Check the **production** URL (not the per-deploy alias):
```bash
curl -s -m20 -o /dev/null -w "%{http_code}\n" "https://<slug>.pages.dev/"   # expect 200
```
The per-deployment `https://<hash>.<slug>.pages.dev` alias can lag/return 000 right after deploy —
trust the production `https://<slug>.pages.dev`. Optionally load it headless to confirm assets render.

## 5 — Warn the user (required)

- The URL is **public and discoverable**. If the build is still a **placeholder / not final**, offer to
  add a `noindex` meta + `robots.txt` (disallow), or to keep it unshared, or
  `"$WR" pages project delete <slug>` until it's ready.
- Don't put the link in a legal **Impressum** or share it as final until real content + any required
  legal pages are in place.
- Give the user the clean `https://<slug>.pages.dev` link (works from any device — no local server needed).

## Final Step — Write observation

Append a timestamped entry to `~/.claude/skills/cloudflare-pages-deploy/observations.md`:

```markdown
## [ISO 8601 timestamp]
[One sentence: what was deployed, the slug/URL, any wrangler/Node or upload gotcha hit.]
```

If `observations.md` does not exist, create it with this frontmatter first:

```markdown
---
last-reviewed: 1970-01-01T00:00:00Z
---
```
