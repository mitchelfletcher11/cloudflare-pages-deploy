# cloudflare-pages-deploy — Claude Code skill

Publish a folder of static files to Cloudflare Pages — free, global CDN, automatic HTTPS, a public pages.dev URL. Node + wrangler only during the deploy.

## Install
```bash
git clone --depth 1 https://github.com/mitchelfletcher11/cloudflare-pages-deploy.git ~/.claude/skills/cloudflare-pages-deploy
```
This brings `SKILL.md` **and every bundled resource** the skill needs. Then see **SETUP.md** for any
credentials or wiring.

## What it is
A [Claude Code](https://claude.com/claude-code) skill: drop it in `~/.claude/skills/` and Claude loads
it automatically when the task matches. See `SKILL.md` for the full behaviour.
