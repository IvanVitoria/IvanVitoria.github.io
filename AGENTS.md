# AGENTS.md

Official website for **IVNV**, a techno DJ from Barcelona. The production site is a
two-page **Astro 7 + Tailwind CSS 4** app under `src/`, deployed to GitHub Pages at
**https://www.ivnvmusic.com**.

> **Migration status (2026-11-12):** cutover is complete. GitHub Pages serves the
> Astro build from GitHub Actions, and the legacy root-level static files have been
> removed. The old site is preserved on the `pre-astro` tag only — keep that tag.
> See `docs/DEPLOYMENT.md`.

## Commands

Use `npm.cmd` on Windows PowerShell; `npm.ps1` is blocked on the current machine.

```powershell
npm.cmd install
npm.cmd run dev
npm.cmd run build      # astro check && astro build → dist/
npm.cmd run preview
npm.cmd run check
npm.cmd run check:security   # after a build; scans dist/ + src/
```

`npm.cmd run build` must finish with **0 errors, 0 warnings, 0 hints**. There are
no unit tests; validate changes in a browser and with the build.

## Git workflow

- **Never commit to `main`.** Every request gets its own branch, even a one-line
  fix, and every change lands through a pull request.
- Branch names: `feat/<slug>`, `fix/<slug>`, `chore/<slug>`, `sec/<slug>`,
  `docs/<slug>`. One branch per request; do not mix unrelated changes.
- If a request arrives while you are on `main`, create the branch first
  (`git switch -c feat/<slug>`) and only then start editing.
- Open a PR against `main`. The **Security** workflow must pass before merge and
  `main` is protected, so direct pushes are rejected.
- Do not force-push `main`, rewrite published history, or merge with red checks.
- `main` is what deploys to production; feature branches never publish.

## Source of truth

All published facts live in `src/data/`:

- `site.ts` — name, URL, description, email, city/region/country, update date,
  BPM, recognition, genre tags, bio, social profiles.
- `appearances.ts` — verified past appearances and the recorded/private entries.
- `music.ts` — the DARK & LOVELY episodes, contest sets, radio/podcast features
  and archive mixes, with YouTube and/or SoundCloud links.
- `press.ts` — press-kit gallery photos (`PRESS_PHOTOS`) and the technical
  rider (`TECH_RIDER`).

Pages, JSON-LD, the sitemap, `llms.txt` and `/index.md` + `/press-kit.md` render
from those files. **Do not duplicate facts in templates.** Update the data, then
bump `SITE.updated`.

### Content rules

- Verified facts only. No invented venues, event schedules, fees, travel radius,
  rider details or credentials.
- Role is **DJ**, not producer.
- Genres: Techno (Raw / Deep / Hypnotic), Techno (Peak Time / Driving), Minimal
  Techno. BPM: 138–148.
- Publish only `contact@ivnvmusic.com`.
- Five dated club appearances (Fluxs, Lab65 by ELEKTR’ÂME, Unplug, Absenta del
  Raval, Can Luis Ob Rem), the TechnoZulo recorded set, and the generic private
  events entry. No upcoming dates are announced.
- The tour-dates section and its navigation entry are temporarily hidden by
  `SHOW_TOUR_DATES = false` in `src/data/site.ts`. The appearance data, JSON-LD,
  Markdown and `llms.txt` entries remain so the section can be restored by
  flipping the flag.
- DARK & LOVELY has 16 episodes. Episodes 10 and 11 were published out of numeric
  order; keep the real numbers and dates.
- Music rows keep separate YouTube and SoundCloud links; do not make the whole
  row clickable or replace the links with a generic “Watch” action. Series are
  DARK & LOVELY Episodes, Contests, Radio & Podcasts and Mixes; third-party posts
  stay Radio & Podcasts and link to the host.
- `Oneira Party` and `Slow BCN` were private events. Do not add them as named
  public bookings; the existing private-events entry stays generic.
- No photographer credits are published.
- No ZIP/logo download buttons unless the assets exist.

## Architecture

```
src/
  assets/press/       source photos; Astro emits optimized WebP
  components/         SEO, Header, Footer, MusicLedger
  data/               site, appearances, music, press
  layouts/            BaseLayout.astro
  lib/                schema, format, jsonld, markdown
  pages/              index.astro, press-kit/index.astro, 404.astro,
                      sitemap.xml.ts, llms.txt.ts, index.md.ts, press-kit.md.ts
  styles/             global.css (Tailwind @theme tokens + base)
public/               CNAME, robots.txt, .nojekyll, favicon, OG images, js/menu.js,
                       js/press-carousel.js
scripts/              check-security.mjs — security invariants for the build
.agents/skills/       security + workflow skills (see docs/SECURITY-SKILLS.md)
.github/              Pages deploy + Security workflows, PR template, Dependabot
```

- Static output only; no React/Vue/Svelte, CMS, database, server, forms, cookies
  or analytics.
- Fonts are self-hosted with `@fontsource-variable` (Anybody, Inter, JetBrains
  Mono). Do not add Google Fonts or a CDN.
- Custom JS is limited to two external files (`public/js/menu.js` for the mobile
  menu and `public/js/press-carousel.js` for the press-photo lightbox), loaded
  externally so the production CSP can stay strict.
- Production pages carry a meta CSP. The inline JSON-LD script is allowed by a
  SHA-256 hash computed in `BaseLayout.astro`; do not add unhashed inline scripts.

## SEO / AEO

- `src/components/SEO.astro` owns canonical, robots, OG/Twitter and JSON-LD.
- `src/lib/schema.ts` builds `MusicGroup`, `WebSite`, `MusicEvent`, `ProfilePage`
  and `BreadcrumbList`.
- `src/pages/sitemap.xml.ts` serves `/sitemap.xml`; keep `/` and `/press-kit/`.
- `src/pages/llms.txt.ts` serves `/llms.txt`; it is generated from `src/data` and
  must not be hand-edited.
- `src/pages/index.md.ts` and `src/pages/press-kit.md.ts` serve Markdown versions;
  each page advertises its version with `<link rel="alternate" type="text/markdown">`.
- `public/robots.txt` preserves the existing crawler policy and points at
  `/sitemap.xml`.
- Keep `SITE.updated`, the sitemap `lastmod` and the `llms.txt` date in sync.

## Security review

Skills live in `.agents/skills/`; provenance and licenses are in
`docs/SECURITY-SKILLS.md`. Load the matching skill **before** editing, and run
`npm.cmd run check:security` before reporting a change as done.

| Change touches | Load first |
| --- | --- |
| `src/pages/`, `src/components/`, `src/layouts/`, `src/lib/`, `public/js/` | `client-side-security` |
| CSP, meta tags, headers | `client-side-security`, `http-security-headers` |
| `package.json`, `package-lock.json` | `dependency-vulnerability-audit`, `supply-chain-risk-auditor` |
| `.github/`, CI or deploy config | `secure-by-design` |
| Any diff | `secrets-detection-patterns` |
| An AI-authored diff | `ai-code-review` |

`npm.cmd run check:security` fails on a missing or weakened CSP, an unhashed
inline script, a third-party subresource, an iframe, an inline event handler, a
non-HTTPS or badly-rel'd external link, `set:html` outside the JSON-LD, and
`innerHTML`/`eval`-style sinks in `public/js/`.

Never weaken a check to make it pass. If a rule is genuinely wrong, change the
rule, the script and this file together in the same PR.

## Deployment and security

- Deploy via `.github/workflows/deploy.yml` (GitHub Actions → Pages). The Pages
  source must be **GitHub Actions**; custom domain `www.ivnvmusic.com` and HTTPS
  stay in place.
- Runbook and rollback: `docs/DEPLOYMENT.md`.
- Keep the lockfile committed and use `npm ci` in CI.
- `.github/workflows/security.yml` runs on every pull request (gitleaks, `npm audit
  --audit-level=high`, build, `check:security`) and `deploy.yml` calls it, so a
  push to `main` cannot publish if it fails.
- Branch protection on `main`: require a pull request and the **Security / Audit**
  check. That is what enforces the branch rule for every agent, not just OpenCode.
- No secrets, env vars, analytics, iframes or third-party scripts.
- External links use `target="_blank"` with `rel="noopener noreferrer"` and a
  screen-reader new-tab hint.
- `package.json` carries `"overrides": { "css-what": "^8.1.0" }`. It exists
  because the css-what 7 advisories (GHSA-4x64-245j-54h4, GHSA-2xp8-p559-r942,
  GHSA-9j36-46c5-8qff) are fixed only in 8.1.0 while `svgo` and `css-select`
  still pin `^7.0.0`, so Dependabot's `css-what` security-update job cannot
  resolve and fails with `security_update_not_possible`. The build output is
  byte-identical with the override and `npm audit` reports 0. Remove the
  override once astro/svgo depend on css-what `^8`.

## Legacy site (removed)

The pre-Astro static site (`index.html`, `css/`, `js/`, `sass/`, `fonts/`,
`images/`, and the root `robots.txt`, `sitemap.xml`, `llms.txt`, `CNAME`) has been
deleted from the working tree. It is preserved only on the `pre-astro` tag — do
not delete that tag, and do not re-add those files. Everything is generated from
`src/` and `public/`.

- Do not reintroduce Jekyll (`_config.yml`, Gemfile, `_posts`, etc.).

## Validation

- `npm.cmd run build` (types + build).
- `npm.cmd run check:security` (security invariants; needs a build first).
- Load `/`, `/press-kit/`, `/404.html`, `/llms.txt`, `/index.md`,
  `/press-kit.md` and `/sitemap.xml` in a browser/preview.
- Check 375–390px, 768px and 1400px layouts, keyboard focus, mobile menu open/close
  and Escape, and internal/external links.
- Lighthouse targets: 100 performance, 100 accessibility, 100 best practices and
  100 SEO on mobile. Current pages meet them in the local simulated run. Size
  budget: home HTML 41 KB raw / 5.7 KB gzip (the raw 40 KB guideline is exceeded
  only by the JSON-LD and copy), CSS 9.8 KB gzip, JS 231 B gzip, fonts 112.7 KB,
  mobile LCP 0.8 s.
