# cloudflare-pages-deploy — setup

The skill deploys through the **Cloudflare** dashboard + `wrangler`. One-time setup, all detailed in
`SKILL.md`:

- **Cloudflare API token** — dashboard → My Profile → API Tokens → Create Token → permission
  **Account ▸ Cloudflare Pages ▸ Edit**. Stored as `.cloudflare-token` in the deploy folder (chmod 600, gitignored).
- **Account ID** — the 32-char hex on the Workers & Pages page. Stored as `.cloudflare-account`.
- **Node** — wrangler v4 needs Node ≥ 22; on Node 20 the skill installs and uses wrangler v3. No global install required.

No account? Create a free one at <https://dash.cloudflare.com/sign-up>. The two credential files are
reused across all projects — they are not per-site.
