# CLAUDE.md — Dashboard

> **New here? Read [`HANDOFF.md`](./HANDOFF.md) first** — it's the full, exhaustive context
> transfer (state, history, gotchas, how to resume). This file is the short version.
> For the whole-machine picture (all projects, the GitHub-account migration), see
> `..\MIGRATION.md` (not in this repo — kept in the parent `.claude` folder).

## What this is
A standalone, **static** "Craigslist-style" portal that lists David's (Levi & Korsinsky) internal
web tools, each with a live status dot and behind a light password gate. It **only links** to
those apps — it never bundles or couples with them. Published, in active use.

- **Live:** https://davezlk.github.io/site-dashboard/ (GitHub Pages, `main` / root)
- **Repo:** https://github.com/Davezlk/site-dashboard (account **Davezlk**, not the old david9777)

## The only workflow you need
Edit **`sites.json`** (the site list) → commit → `git push origin main` → GitHub Pages rebuilds in
~1 min. No build step, no dependencies.

```bash
# preview locally (don't open index.html as file:// — fetch() is blocked there)
python server.py            # http://localhost:8000  (server.py is local-only; prod is static)
```

## Key conventions
- **Config-driven:** change the site list only in `sites.json` (`{name, url, blurb}` per site,
  grouped into categories = columns). Never hardcode sites into `index.html`.
- **Keep it separate** from every other project — link out, never merge.
- **Commit as Davezlk** with trailer `Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>`;
  one logical change per commit.
- Lowercase, terse, Craigslist-flavored page copy.

## Files
`index.html` = the whole app (HTML/CSS/JS, incl. the password gate). `sites.json` = the data you
edit. `server.py` = optional local dev server (not used in production). `render.yaml`/`Procfile`/
`requirements.txt` = **vestigial** (we host on Pages, not Render). `.claude/launch.json` =
gitignored local preview config.

## Gotchas (see HANDOFF.md §9 for all)
- **Two GitHub accounts** — always work under **Davezlk**. Old `david9777/site-dashboard` is an
  orphaned, frozen copy; ignore it.
- The **password gate is a weak deterrent, not security** — `sites.json` is publicly fetchable and
  bypasses it. Don't commit the plaintext password (public repo); the hash is at `index.html:298`.
- **Open items:** add FirmWatch / ClaimCheck / Careers (need public URLs); decide whether to host
  the OneDrive `dashboard.html`. See HANDOFF.md §8.
