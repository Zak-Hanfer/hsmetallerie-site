# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Static marketing website + admin panel for **SARL HSMETALLERIE**, a French metalwork/steel-construction company (Versailles). All UI text is in French. No framework, no build step, no bundler — plain HTML/CSS/JS. The backend is **Supabase** (hosted Postgres + Auth + Storage), so the site is host-independent: the static files can be served from anywhere and talk to Supabase over HTTPS.

- `index.html` — public site (hero, services, réalisations gallery, quote form).
- `admin.html` — admin panel, gated by a real Supabase login; manages quote requests and portfolio.

## Running / previewing

No install step. Serve the folder over HTTP (needed so the two pages share an origin and relative script paths resolve):

```
python -m http.server 8000
# http://localhost:8000/index.html  and  /admin.html
```

**Nothing works until Supabase is configured** — see `README.md`. In short: create a Supabase project, run `db/schema.sql` in the SQL editor, create an admin user under Authentication, then fill `SUPABASE_URL` / `SUPABASE_ANON_KEY` in `assets/js/config.js`. There are no tests or linters.

## Architecture

Concerns are separated into files (previously everything was inline in two monolithic HTML files):

```
index.html / admin.html   markup only
assets/css/               styles.css (public), admin.css (admin + login)
assets/js/                config.js, supabase.js, api.js, main.js, admin.js, auth.js
db/schema.sql             tables, RLS policies, storage bucket
```

**Script load order matters** and is the same on both pages: the Supabase CDN SDK → `config.js` → `supabase.js` (creates `window.sb`) → `api.js` (creates `window.API`) → the page controller (`main.js` or `admin.js`); `admin.html` loads `auth.js` last.

**`assets/js/api.js` is the only module that talks to Supabase.** Everything else calls `window.API.*`. It also normalizes DB rows (snake_case columns → the camelCase shape the UI expects, e.g. `type_projet` → `typeProjet`, `created_at` → a formatted `date` string). If you change the data layer or provider, this is the one file to rewrite — do **not** scatter `sb.from(...)` calls into the controllers.

### Data model (Supabase / Postgres — defined in `db/schema.sql`)

- `devis` — quote requests. `statut` ∈ `en-attente` / `traite` / `ignore`.
- `realisations` — portfolio projects; `images` is a `jsonb` array of **public Storage URLs** (images live in the `realisations` Storage bucket, not base64 in the row).

### Data flow & security (RLS)

- Public (anon key) can **INSERT** into `devis` and **SELECT** `realisations` — nothing else. So the quote form reaches the company (visible in admin from any device), and the gallery is world-readable.
- Everything else (reading/updating devis, all portfolio writes, Storage writes) requires an **authenticated** session. There is no public signup; the admin user is created manually in the Supabase dashboard.
- The `anon` key in `config.js` is meant to be public — RLS is what protects the data. Never put the `service_role` key in frontend code.

**Admin auth** (`auth.js`): Supabase email/password. `admin.html` renders `#loginScreen` until a session exists, then reveals `#adminApp` and calls `window.initAdmin()` (defined in `admin.js`). This replaced an earlier fake client-side password — do not reintroduce hardcoded credentials.

## Conventions

- Vanilla JS, no modules/bundler. Controllers expose functions on `window` because markup uses inline `onclick=` handlers (e.g. `switchTab`, `envoyerDevis`, `voirDetail`). Keep that pattern when adding handlers.
- Design tokens are CSS custom properties in `:root` of each stylesheet (`--primary-blue: #0B1B2B`, `--accent-gold: #D99B26`, …). Reuse them; don't hardcode colors.
- Fonts (Google Fonts) and icons (Font Awesome 6.4) load from CDNs, as does the Supabase SDK — the pages need internet access.
- Code, comments, and UI are in French. Match that.

## When editing

- **Always escape user-derived text before putting it in `innerHTML`.** Use `window.API.escapeHtml` (aliased as `esc` in `main.js`/`admin.js`) for every interpolated value — devis fields are submitted by anonymous visitors and rendered in the admin, so unescaped output is a stored-XSS vector. Existing render code already does this; match it.
- The quote form requires a GDPR consent checkbox (`#consentement`, `required`) plus a privacy note. Keep both if you rework the form.
- Changing the shape of `devis` or `realisations` means updating **three** places in sync: the SQL in `db/schema.sql`, the mapping/queries in `api.js`, and any render code in `main.js` / `admin.js`.
- If you add a column the public must write (rare) or read, add a matching RLS policy in `schema.sql` — otherwise Supabase silently returns nothing / rejects the write.
