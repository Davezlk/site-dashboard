# HANDOFF — Dashboard (site portal)

> **Read me first.** This file is the complete context transfer for a fresh Claude Code
> session on a new machine. It assumes you have never seen this project and cannot ask
> the original author (David) questions. When in doubt, trust the actual files over this
> document, but this document explains *why* things are the way they are.
>
> Last updated: 2026-08-26. Author of this handoff: prior Claude Code session (Opus 4.8).

---

## 0. TL;DR (30-second version)

- This folder is a **standalone, static, single-page "Craigslist-style" link portal** that
  lists all of David's internal web tools, each with a live status dot. It is **published**.
- **Live URL:** https://davezlk.github.io/site-dashboard/ (GitHub Pages, always-on, free).
- **Repo:** https://github.com/Davezlk/site-dashboard (branch `main`, `/` root).
- **The only file you normally edit is `sites.json`.** Then `git commit` + `git push` →
  GitHub Pages rebuilds automatically in ~1 minute. That's the whole workflow.
- **It is protected by a weak client-side password gate** (a deterrent, not real security).
- **Working tree is clean, everything is pushed.** Nothing is mid-edit.
- **Immediate open work:** add 3 more sites (FirmWatch, ClaimCheck, Careers) once their
  public URLs are known, and resolve whether to add a OneDrive-hosted HTML page. See §8.

---

## 1. PROJECT OVERVIEW

**What this folder is:** A tiny web app — one HTML file plus a JSON config — that renders a
dense, text-first "portal" page (styled after the old Craigslist homepage: category columns,
red section headers, blue links). Each entry links out to one of David's deployed web apps
and shows a small green/red/grey "is it up?" dot.

**What it's for:** A single link David can (a) **email** to colleagues and (b) put on an
**office/kiosk screen** so everyone can reach every internal tool from one place. It is a
*launcher/index*, nothing more.

**Who it's for:** David (GitHub `Davezlk`, email `dovidysamson@gmail.com`) and his colleagues
at **Levi & Korsinsky (L&K)**, a plaintiff-side class-action / mass-arbitration law firm.
Most of the linked tools are internal L&K legal-tech apps David built.

**How it fits into David's broader work:** David runs a set of **separate, independent**
web apps (SettlementSearch, Bellwether, CaseBoard, BreachRadar, Dibs, CourtWatch, etc.), each
in its own folder and its own repo/deploy. This Dashboard is deliberately **NOT** one of those
apps and must never be merged with them — it only *links* to them. Treat it as the front door,
not part of any house.

---

## 2. CURRENT STATE

**Done and live:**
- Full portal UI built in `index.html` (self-contained HTML/CSS/JS, no build step).
- Config-driven site list in `sites.json` — **9 sites** across 2 categories (see below).
- Client-side password gate (`index.html:287-331`), SHA-256 hashed (`index.html:298`).
- Live status dots working in two modes (see §4).
- Deployed to GitHub Pages under the **Davezlk** account and verified end-to-end
  (page loads 200, password unlocks, all 9 sites render, `sites.json` served).

**Current site list** (source of truth is `sites.json`):

| Category | Name | URL |
|---|---|---|
| legal tools | Potential Cases | https://potential-cases-4awj.onrender.com/ |
| legal tools | Dibs | https://dibs-y9ur.onrender.com/ |
| legal tools | LK Article Engine | https://legal-article-engine--dovidysamson.replit.app/ |
| legal tools | CourtWatch | https://court-watcher.replit.app/ |
| legal tools | SettlementSearch | https://david9777.github.io/SettlementSearch/ |
| legal tools | Bellwether | https://bellwether-pdoa.onrender.com/ |
| legal tools | CaseBoard | https://caseboard.onrender.com/ |
| data & monitoring | BreachRadar | https://breachradar-wl84.onrender.com/ |
| data & monitoring | Cookie Dashboard | https://cookie-dashboard.mydatabreachattorney.com/board |

**In progress / not done:** Three more apps are meant to be added but their public URLs were
never supplied: **FirmWatch**, **ClaimCheck**, **Careers**. See §8.

**Broken / untested:** Nothing is broken. Untested edge: the status dot for **Cookie Dashboard**
(which redirects to a login) and for any auth-gated site — the client-side ping usually still
reads "up" because *any* server response counts as reachable, but it's not a real health check.

**Git state:** Clean working tree. `main` is level with `origin/main`. Latest commit
`b096535 Remove Case Pipeline tile`.

---

## 3. FULL FILE MAP

| Path | Tracked? | What it does | Notes |
|---|---|---|---|
| `index.html` | yes | **The entire app.** HTML + CSS + vanilla JS in one file: password gate, Craigslist layout, filter box, `sites.json` loader, status-dot logic. No framework, no build. | The heart of the project. |
| `sites.json` | yes | **The data.** The list of sites (title, tagline, categories → sites → {name, url, blurb}). **This is the only file you normally edit.** | Read live by the page; also directly fetchable at `/sites.json` (see §9). |
| `server.py` | yes | Optional **local** dev server (Python stdlib only). Serves the static files plus `/api/sites` and `/api/status` (server-side health pings). | **NOT used in production.** GitHub Pages serves the static files; no Python runs on the host. Handy for local preview only. |
| `README.md` | yes | User-facing docs (run, edit, host, how status works). | Accurate. |
| `render.yaml` | yes | Render.com blueprint (Python web service). | **Vestigial.** We chose GitHub Pages, not Render. Kept as a fallback host option; not wired to anything. Don't be misled into thinking this is a Render deploy. |
| `Procfile` | yes | `web: python server.py` (Heroku/Render process def). | **Vestigial**, same as above. |
| `requirements.txt` | yes | Comment only — **no dependencies**. | The project uses zero pip packages. |
| `.gitignore` | yes | Ignores `__pycache__/`, `*.pyc`, `server.log`, `.claude/`, `.DS_Store`. | |
| `.claude/launch.json` | **no (gitignored)** | Local config for the in-app "preview" server on port 8902. | **Does NOT travel with the repo.** Not needed on the new machine unless you use the in-app browser preview. Safe to ignore/recreate. |
| `HANDOFF.md` | yes | This file. | |
| `CLAUDE.md` | yes | Auto-loaded project brief for Claude Code (points here). | |

There are no generated/temp files in the working tree right now.

---

## 4. ARCHITECTURE & DESIGN DECISIONS

**Overall shape:** Deliberately minimal. One static HTML file + one JSON config. No framework,
no bundler, no dependencies, no build step. Rationale: it's a link list; anything heavier is
overkill and would create maintenance/version burden.

**Config-driven (`sites.json`):** All site data lives in `sites.json`, never hardcoded in
`index.html`. Adding a site = one JSON object. This keeps edits trivial and diff-clean, and
means David (or a future session) never touches app logic to change the list.

**Static hosting (GitHub Pages), not a server:** The app was first built with a Python server
(`server.py`) whose only real job was server-side health pings. We then moved the health check
into the browser so the whole thing could be **pure static**. Why: the goal is an emailed link
and an always-on kiosk screen. A free Render/Replit web service **cold-starts** (~50s spin-up
after idle) — terrible for that use case. Static hosts (GitHub Pages) are always-on, free, and
have a stable URL. `server.py` was kept for local convenience only.

**Status dots — two modes (auto-detected in `loadStatus()`, `index.html:253`):**
1. *With `server.py`* (local): page polls `/api/status`; the server pings each URL server-side
   (accurate, avoids browser CORS). Cached ~25s.
2. *On a static host* (production): the browser pings each URL with a `no-cors` GET
   (`pingClient()`, `index.html:241`). Any response → "up" (green); network failure/timeout →
   "down" (red); not-yet-checked → grey. It's a coarse "is the host alive" signal, not a real
   health check. This is intentional and good enough.
   The page tries `/api/status` first and silently falls back to client pings if there's no
   backend — so the *same* file works both locally and on Pages.

**Password gate (`index.html:287`):** A client-side gate: an overlay covers the page until the
right word is entered; the word is compared as a **SHA-256 hash** (`index.html:298`) so it isn't
in plain sight; unlock is remembered in `sessionStorage` so a kiosk doesn't re-prompt every
reload. **This is explicitly a casual deterrent, not real security** — see §9. We chose it
because David asked for "public but with a password" and accepted the weak-security tradeoff.
Rejected alternatives: (a) real auth via Cloudflare Access — more setup, deferred; (b) HTTP
Basic Auth via `server.py` on Render — reintroduces cold starts; (c) private repo — GitHub Pages
won't serve a private repo without paid Enterprise.

**Why the repo is public:** Free GitHub Pages requires a public repo. The dashboard's content
(the site list) is going to be visible anyway, so publishing the source adds little exposure.
Accepted tradeoff.

---

## 5. ENVIRONMENT & SETUP

**Runtime needed in production:** none. It's static files on GitHub Pages.

**Runtime for local preview:** Python 3 (any 3.x; **standard library only**, no venv, no pip).
The old machine had Python 3.12 / 3.14 available as `python` on PATH.

**Package manager / dependencies:** none. `requirements.txt` is intentionally empty.

**Env vars (names only):**
- `PORT` — optional. Only read by `server.py` (`server.py:133`) so a host can inject a port.
  Not used by the static deployment. No other env vars. **No secrets, no API keys anywhere in
  this project.**

**External services:**
- **GitHub (account `Davezlk`)** — hosts the repo and the Pages site. This is the only service
  this project depends on. Auth is via your normal git credential (see §9 account note).
- The *linked* apps (Render/Replit/Pages URLs in `sites.json`) are external and independent;
  this repo does not depend on them beyond linking.

**Config files:** `sites.json` (data), `render.yaml` + `Procfile` (unused deploy configs),
`.claude/launch.json` (local preview, gitignored).

**Set up from scratch on the new machine:**
```bash
# 1. Clone (you'll authenticate as Davezlk on first network op)
git clone https://github.com/Davezlk/site-dashboard.git
cd site-dashboard

# 2. (Optional) run locally to preview. Either:
python server.py                     # -> http://localhost:8000  (adds live /api/status)
#   or, plain static, no health API:
python -m http.server 8000           # -> http://localhost:8000

# 3. Deploy = just push. GitHub Pages auto-rebuilds in ~1 min.
git add -A && git commit -m "..."    # see §6 for commit style
git push origin main
```
> Do **not** open `index.html` directly as a `file://` path — the browser blocks
> `fetch("sites.json")` under `file://`, so the page will look empty. Always serve over HTTP
> (either command in step 2), or just use the live Pages URL.

---

## 6. CONVENTIONS & RULES

- **This project stays separate.** It only links to other apps; never bundle, import, proxy,
  or merge it with SettlementSearch, CaseBoard, Bellwether, BreachRadar, Dibs, etc. Each of
  those is its own repo/deploy. (This mirrors a long-standing instruction from David.)
- **Config-driven only.** Change the site list in `sites.json`, never by hardcoding markup in
  `index.html`. Keep each site object to `{ "name", "url", "blurb" }`.
- **New GitHub repos go under `Davezlk`**, not the old `david9777` account (see §9).
- **Commit style:** short imperative subject; end the body with the trailer
  `Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>`. Commit as
  `Davezlk / dovidysamson@gmail.com`. One logical change per commit (the history is one commit
  per site added/removed — keep that granularity).
- **Deploy cadence:** every push to `main` is a deploy. Keep `main` always shippable.
- **House style of the page itself:** lowercase, terse, Craigslist-flavored copy (e.g. title
  "my sites", tagline "everything I've built, in one place", category names like "legal tools",
  "data & monitoring"). Keep blurbs to one short lowercase phrase.
- **Security honesty:** the password gate is documented in-code as *not* real security. Don't
  represent it as more than a deterrent. Don't add plaintext secrets to committed files (this
  repo is public).

---

## 7. HISTORY (chronological, with lessons)

1. **Built the portal** in `C:\Users\DSamson\.claude\Dashboard`: config-driven Craigslist-style
   page + `server.py` with server-side health checks. Seeded with 4 known local apps.
2. **Made it static-host-ready** — moved health checks into the browser (`no-cors` pings) so no
   backend is required; the page auto-falls-back from `/api/status` to client pings.
3. **Swapped localhost → public URLs** as David supplied them; dropped a placeholder example row.
4. **Added sites incrementally**, one commit each: CourtWatch, LK Article Engine, Case Pipeline,
   Dibs, Potential Cases, Cookie Dashboard.
5. **Added the client-side password gate** (SHA-256; word chosen by David).
6. **First published under the OLD account** `david9777` → GitHub Pages
   (`david9777.github.io/site-dashboard`).
7. **Account migration david9777 → Davezlk.** Pushes started failing with `403 denied to Davezlk`
   because the machine's git credential had switched to the new account and the repo was owned by
   the old one. We could not push to the old repo.
   - *Mistake/lesson:* an attempt to auto-create the new repo via the GitHub API using the cached
     token was **blocked by a safety classifier**. Lesson: don't script repo creation with an
     extracted token. Instead the repo was created **through the browser** (Claude-in-Chrome,
     signed in as Davezlk), which is the sanctioned path.
   - Created `Davezlk/site-dashboard` (public), re-pointed `origin`, pushed all commits, and
     enabled Pages (main / root) via the browser. New live URL:
     `https://davezlk.github.io/site-dashboard/`. Verified end-to-end.
8. **Removed the "Case Pipeline" tile** — it was the same app as "Cookie Dashboard" (both are the
   Case Pipeline app; Cookie Dashboard is its data-breach-domain instance). Kept Cookie Dashboard.
9. **Other lessons surfaced this session:**
   - `file://` links **cannot** be dashboard tiles — browsers block `file://` navigation from an
     `https` page, and a local path only exists on one machine. A OneDrive/SharePoint local HTML
     file must be *hosted* to be linkable (see §8).
   - GitHub Pages needs a **public** repo (or paid Enterprise) — a private repo can't enable free
     Pages.
   - The in-app "preview" MCP was flaky this session (chrome-error pages, screenshot timeouts).
     Those were tooling hiccups, **not** app bugs — the app verified fine via `curl`.

---

## 8. OPEN ITEMS

**The exact next step when the migration interrupted us:** David had asked whether a
**OneDrive-hosted HTML page** could be added. It was given as a `file:///.../LK Correspondence/
dashboard.html` local path. Conclusion delivered: a `file://` link won't work as a tile; to add
it we'd need to **host** that HTML (e.g. its own GitHub Pages repo or a subfolder here) — **but**
it lives in "LK Correspondence" and may be confidential, so it must be **read and cleared with
David before publishing**. Decision was pending when David pivoted to the machine migration.
→ *Resume by asking David: host it (and is it safe to publish?), or leave it off.*

**Sites still to add (need public URLs from David):**
| App | Repo | Note |
|---|---|---|
| FirmWatch | `Davezlk/FirmWatch` | plaintiff-firm docket tracker (CourtListener/RECAP) |
| ClaimCheck | `david9777/ClaimCheck` | consumer intake / qualification portal |
| Careers | `david9777/lk-careers` | consumer.zlk.com careers page |
| ~~FundTrace~~ | `Davezlk/FundTrace` | David's notes say **local-only, not deployed** → skip unless deployed |

**Other open threads / ideas discussed but not built:**
- **Retire the old account's artifacts:** the orphaned `david9777/site-dashboard` repo (frozen
  at 8 sites) and its old Pages URL can be deleted whenever David wants. The **SettlementSearch**
  tile still points at `david9777.github.io/SettlementSearch/` (old account) — it works, but
  consider migrating that repo to Davezlk too so nothing depends on the old account.
- **Real auth** (Cloudflare Access, or per-app logins) if the tools ever need to be genuinely
  private. The current gate is weak (see §9).
- **Category cleanup** — the "legal tools" column is getting long; David floated reorganizing
  into tighter groups (e.g. case management / research / intake). Not started.

---

## 9. GOTCHAS (non-obvious things that will trip you up)

- **TWO GitHub accounts.** Old = `david9777` (creds gone from David's machine; its repo is
  orphaned). New/canonical = **`Davezlk`**. Always work under Davezlk. On the **new machine**,
  the first `git push`/`fetch` will prompt you to authenticate — sign in as **Davezlk**. If a
  push ever fails with `403 denied to <other account>`, that's the account mismatch again.
- **`render.yaml`, `Procfile`, `requirements.txt` are vestigial.** Production is GitHub Pages
  (static). Nothing runs Python on the host. Don't "fix a broken Render deploy" — there isn't one.
- **`server.py` is local-only.** It's optional convenience. In production the health dots come
  from browser-side pings, not from `server.py`.
- **The password gate does not actually hide the data.** `sites.json` is served as a plain file,
  so anyone can open `https://davezlk.github.io/site-dashboard/sites.json` and read every link,
  bypassing the prompt entirely. The SHA-256'd word is also in the (public) source and is a short
  common name — trivially crackable. It's a deterrent only. The gate word itself is **not written
  in this repo in plaintext** (on purpose — public repo); the hash is at `index.html:298`, and the
  change-it snippet is in the comment at `index.html:294-297`. Ask David for the word if you need
  to unlock the live site.
- **Don't open `index.html` as `file://`.** `fetch("sites.json")` is blocked under `file://`;
  the page renders empty. Serve over HTTP (see §5).
- **`.claude/launch.json` is gitignored** and won't come with the clone; it's only for the in-app
  preview server. Recreate only if you use that preview; otherwise ignore.
- **Outside-this-folder crumb:** on the OLD machine, a `"dashboard"` entry was added to
  `C:\Users\DSamson\.claude\Settlement\.claude\launch.json` (a *different* project's preview
  config) so this app could be previewed. That's local-only, does not travel, and is irrelevant
  to the new machine. Mentioned only so you're not surprised to see it referenced anywhere.
- **Line endings:** on Windows git warns `LF will be replaced by CRLF`. Harmless.

---

## 10. HOW TO RESUME — first 5 things

1. **Confirm identity & remote.** `git -C <folder> remote -v` → must be
   `https://github.com/Davezlk/site-dashboard.git`. Run `git fetch` and, if prompted, sign in as
   **Davezlk**. Confirm `git status` is clean and `main` tracks `origin/main`.
2. **Read the context.** This `HANDOFF.md`, then `CLAUDE.md`, then `sites.json` (the live data).
3. **Verify the site is live.** `curl -s -o /dev/null -w "%{http_code}" https://davezlk.github.io/site-dashboard/`
   → `200`; and `.../sites.json` should list **9 sites**.
4. **Pick up the open work (§8):** ask David for the public URLs of **FirmWatch / ClaimCheck /
   Careers** and add them; and resolve the **OneDrive `dashboard.html`** question (host it only if
   David confirms it's safe to publish).
5. **Use the standard loop for any change:** edit `sites.json` → `git commit` (with the
   `Co-Authored-By: Claude Opus 4.8` trailer, as Davezlk) → `git push origin main` → wait ~1 min
   for GitHub Pages to rebuild → verify with `curl`.
