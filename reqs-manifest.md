# Requirements — PixMint Games landing release

Goal: ship the existing one-page landing as **https://pixmintgames.com** on GitHub Pages,
301-redirect **pixmint.games** → `pixmintgames.com` (path + query preserved) at Cloudflare,
and document the project in `AGENTS.md` + `.ai/`.

Confirmed 2026-11-10. Verification method in brackets.

## Locked decisions

- Host: GitHub Pages, repo `gbalabanli/pixmintgames-landing` (public), deploy via Actions, artifact = `site/` only.
- Canonical host: apex `pixmintgames.com` (GitHub Pages A/AAAA, **DNS-only** in Cloudflare).
- `www.pixmintgames.com` → 301 → apex (Cloudflare redirect, proxied placeholder).
- `pixmint.games` + `www.pixmint.games` → 301 → apex of `.com`, path/query preserved.
- Palette: Ink `#1E1B2E`, Orange `#F2541B` (hover `#D8480F`), Cream `#F4EEE9`, surface `#2A2540`,
  surface-subtle `#241F35`, border `#3A3450`, muted `#A9A3BE`.
- Fonts: Orbitron (display) + Plus Jakarta Sans (body), Google Fonts with `display=swap`.
- Stack: static HTML/CSS, **no framework, no build step, no npm dependencies**.
- Language: English only.
- Privacy: dedicated `site/privacy.html` (Play Console URL), `#privacy` anchor removed from landing.

## Defaults for open content gaps

1. Legal entity: footer keeps `PixMint Games · İstanbul, Türkiye`; privacy names "PixMint Games" as
   data controller. **No bracket placeholders ship.** Exact vergi levhası name + registered address
   is a TODO in `.ai/TASKS.md`.
2. `contact@pixmintgames.com` kept as the published contact (no mail routing in this release).
3. Play Store CTA = non-link "Coming soon to Google Play" (never `href="#"`; superseded by REQ-22
   on 2026-12-08).
4. No social links; nav = About / Games / Privacy / Contact.
5. Brand assets reused from `../PixMintGamesMobile/docs/brand` and `../PixMintGamesMobile/docs/store`.
6. Repo is public (Free-plan Pages requirement).

---

## Requirements

- [x] REQ-01 — `AGENTS.md` + `.ai/{ARCHITECTURE,TASKS,FEATURE_HISTORY,LESSONS_LEARNED}.md` generated
      with the init-workspace skill, then rewritten with real project content (deploy commands, DNS
      table, boundaries, verification matrix). [5 files non-empty + no template placeholders]
- [x] REQ-02 — Dedicated git repository inside `PixmintGamesLanding` (parent `agents` repo untouched):
      `git init`, `.gitignore`, `README.md`. [git repo root correct, ignore rules effective]
- [x] REQ-03 — `site/index.html` + `site/assets/styles.css`: brand tokens, accessibility (skip link,
      focus-visible, reduced-motion, contrast >= 4.5:1, sticky-header scroll margin), one-app-card
      Games section, nav/footer link arrangement, all anchors resolve. Original
      `one-page-landing.html` removed after content parity. [Playwright 1440 + 390, no dead links]
- [x] REQ-04 — `site/index.html` head: canonical, OG/Twitter cards, JSON-LD `Organization`,
      favicon set references, `theme-color`, `color-scheme`. [tags present, assets return 200]
- [x] REQ-05 — `site/privacy.html`: accurate policy (Firebase Analytics opt-in/off by default,
      Crashlytics opt-out/on, no ad SDKs, no website cookies, retention, children, GDPR/CCPA,
      deletion contact). [content audit vs app policy; no AdMob mention]
- [x] REQ-06 — `site/404.html`, `site/robots.txt`, `site/sitemap.xml`, `site/CNAME`. [files valid,
      sitemap canonical, CNAME = pixmintgames.com]
- [x] REQ-07 — `site/assets/`: `favicon-32.png`, `apple-touch-icon.png` (180), `icon-512.png`,
      `og-image.png` (1200x630), `wordmark.svg`. [dimensions via PIL, each < 200 KB]
- [x] REQ-08 — `.github/workflows/pages.yml` deploying only `site/` with `upload-pages-artifact` +
      `deploy-pages`, correct permissions/concurrency. [YAML parses, path scoped]
- [x] REQ-09 — Local verification harness: detached static server on `site/`, Playwright desktop +
      mobile screenshots, console/network clean, anchor + asset sweep, contrast check.
      [report + screenshot paths]
- [x] REQ-10 — GitHub repo created (public), pushed, Pages enabled (`build_type=workflow`), custom
      domain `pixmintgames.com`. [`gh api /pages` -> built, cname correct]
- [x] REQ-11 — Cloudflare `pixmintgames.com`: 4x A + 4x AAAA to GitHub Pages **DNS-only**, `www`
      proxied placeholder + 301 redirect to apex. [dig matches Pages IPs, `curl -I www` -> 301]
- [x] REQ-12 — Cloudflare `pixmint.games`: proxied placeholder records + single 301 redirect rule
      preserving path and query. [`/foo?bar=1` -> `https://pixmintgames.com/foo?bar=1`, one hop]
- [x] REQ-13 — Enforce HTTPS after cert approval; full production matrix (http/https x apex/www x both
      domains) + TLS check + evidence report. [`https_enforced: true`, cert approved, statuses match]

## Play release completion (2026-11-11)

State: **8 of 14 app-content tasks complete**, AAB uploaded as a draft internal release. Nothing
published yet. The remaining items are blocked in the Play Console UI (Material widgets re-render and
discard input), not by missing information.

- [x] REQ-17a — Tester emails identified: `1onurburc@gmail.com`, `b***********@gmail.com`.
- [ ] REQ-17b — Email list created and assigned to internal testing. Blocked: the "Create email list"
      dialog accepts the name and both addresses but "Save changes" does not persist (list absent
      after reload). Retry by hand: Test and release → Testing → Internal testing → Testers tab →
      Create email list → name + both addresses → Save.
- [ ] REQ-18 — Data safety. Blocked: the wizard's step 2 re-renders after each answer and the
      preview collapsed to "No data collection declared", which is false (Crashlytics + Analytics).
      Required answers: collect = Yes; encrypted in transit = Yes; no account creation; no external
      login; deletion via email = Yes; data types = Crash logs (optional, app functionality),
      App interactions (optional, analytics), Device or other IDs (optional, analytics).
      Verify the preview names those three types before saving.
- [ ] REQ-19 — Trader status. Owner decision (DSA). Trader = business contact details shown on the
      listing; non-trader = no public address. Changeable later.
- [x] REQ-20 — Internal testing now serves **0.7.1 (7)**, matching production: v7 attached from the
      artifact library (no 59 MB re-upload), release `0.7.1 (7) - internal test`, published
      11 Nov 12:55. Advertising-ID declaration corrected from Yes to **No** — it had saved as Yes,
      which is what produced the "manifest lacks AD_ID" error on the internal release.
- [ ] REQ-21 — Production rollout: **submitted, in review** (`Active — Release 0.7.1 (7) - first
      production release in review`, 9 countries). Review was deliberately restarted so the accurate
      No declaration went with it; quick checks take ~12 min, then Google reviews (1-7 days).

### Resolved blockers in this stretch (2026-11-11)

- **App was set to Paid**, which is why Play demanded a merchant account. Switched to **Free** on
  App pricing; the merchant task disappeared and setup went 11/14 → 13/14. Free is irreversible to
  Paid later, but IAP does not require a paid app.
- **9 countries** added to the production track: Australia, Brazil, Canada, France, Germany, Poland,
  Türkiye, Ukraine, United States.
- **Advertising ID**: `firebase-analytics` merged `com.google.android.gms.permission.AD_ID` plus the
  Privacy Sandbox ad permissions into the manifest, blocking the release. Removed all three at the
  manifest level (`tools:node="remove"`), bumped the app to **0.7.1+7**, rebuilt, verified the merged
  manifest is clean, and committed in the mobile repo (`ae9271e`). The declaration now truthfully
  reads **No** and Play accepted it.
- **Play Console ToS** re-acceptance for `pixmintgames@gmail.com` was required mid-session.

Note: internal testing still serves `0.7.0 (6)`; production will ship `0.7.1 (7)` with the clean
manifest. The internal build is now stale by one version.

Already verified in this release: AAB upload (59.3 MB, optimized), release name + `<en-US>` notes,
store listing saved (title, short + full description, icon, feature graphic, 6 screenshots),
content rating applied (ESRB Everyone / IARC 3+ / USK All ages / ACB General), category Casual,
contact details incl. `+905316378417`, privacy policy URL.

## Second pass (2026-11-10, approved)

- [x] REQ-14 — Palette v2 in `site/assets/styles.css`: near-black ink `#0B0810`, surface `#171221`,
      subtle `#110D18`, brand `hsl(18 100% 55%)` `#FF5E1A`, brand-hot `hsl(34 100% 60%)`,
      brand-deep `hsl(10 100% 45%)`, accent `hsl(268 100% 72%)`, cream `#FFF7F2`, muted `#B5ACC7`;
      `@media (color-gamut: p3)` overrides; all glows via `color-mix()`; ambient radial wash on body;
      button/card/logo/h2/eyebrow/chips/focus glows; single Games card full width.
      [contrast >= AA on every pair, Playwright 1440 + 390, no overflow]
- [x] REQ-15 — Indexing off for every crawler: `noindex, nofollow` + `googlebot` meta on
      `index.html`, `privacy.html`, `404.html`; `robots.txt` `User-agent: * / Disallow: /` with the
      launch-flip comment; sitemap kept but unreferenced. [meta present on all 3 pages, robots body
      exact, sitemap file intact]
- [x] REQ-16 — Legal identity: `PixMint Games` +
      `Aydınevler Mahallesi 32/3, 34854 İstanbul (Anadolu), Türkiye` in index footer + contact card,
      privacy §1 and §16, and JSON-LD (`legalName`, full `PostalAddress`).
      [all 5 locations updated, no placeholder text]

## DAG

```
wave 1  REQ-01   REQ-02   REQ-03(+04)   REQ-07   REQ-08      (parallel, disjoint files)
wave 2  REQ-05   REQ-06                                     (need styles.css from REQ-03)
wave 3  REQ-09                                              (needs all site files)
wave 4  REQ-10                                              (needs REQ-08 green + REQ-09 pass)
wave 5  REQ-11   REQ-12                                     (parallel, Cloudflare API token)
wave 6  REQ-13                                              (needs REQ-10..12 green)
```

## Evidence log

## Evidence log

| Date | Req | Evidence |
| --- | --- | --- |
| 2026-11-10 | REQ-01 | init-workspace script run, then 5 files rewritten (AGENTS.md 216 lines + 4 `.ai` files); template/placeholder scan clean; every `.ai/*` link resolves |
| 2026-11-10 | REQ-02 | `git rev-parse --show-toplevel` -> this folder; parent `agents` status byte-identical before/after; 14 ignore rules verified with `git check-ignore`; first commit `5b1b3f3` |
| 2026-11-10 | REQ-03 | Playwright 1440x900 + 390x844: exactly 1 `h1`, heading order never skips, 0 empty anchors, 0 broken fragments, no horizontal overflow (1425/1425, 375/375), header 73/90px under 96px scroll margin |
| 2026-11-10 | REQ-04 | canonical + OG + Twitter + JSON-LD `Organization` present, description 126 chars, all 6 referenced assets 200 |
| 2026-11-10 | REQ-05 | 16 numbered sections, 1,459 words, no AdMob/ad-network mention, no bracket placeholders, 3 external links verified 200 |
| 2026-11-10 | REQ-06 | sitemap parses (2 canonical URLs, lastmod 2026-11-10), `CNAME` repr `b'pixmintgames.com\n'`, robots ASCII + sitemap pointer, 404 root-absolute link audit pass |
| 2026-11-10 | REQ-07 | favicon 32, apple-touch 180 (RGB, no alpha), icon 512, OG 1200x630 (34,369 B); image payload 63 KB total; wordmark byte-identical to brand source |
| 2026-11-10 | REQ-08 | YAML parses; `path: ./site`; `pages: write` + `id-token: write`; no `path: .`; guard fails fast when `site/index.html` or `site/CNAME` missing |
| 2026-11-10 | REQ-09 | 13/13 local paths 200; 0 console messages; 0 broken images; contrast 4.58:1 (brand on surface-subtle) to 14.59:1 (cream on ink); screenshots in `%TEMP%\opencode\pixmint-proof` |
| 2026-11-10 | REQ-10 | public repo `gbalabanli/pixmintgames-landing`; run 42847144949 success; `build_type=workflow`; `cname=pixmintgames.com`; github.io artifact 8/8 paths 200 |
| 2026-11-10 | REQ-11 | apex 4xA `185.199.108-111.153` + 4xAAAA `2606:50c0:8000-8003::153` all DNS-only; `www` proxied placeholder + single 301 to apex on both schemes |
| 2026-11-10 | REQ-12 | `pixmint.games` and `www.pixmint.games` -> single 301 to apex; `https://pixmint.games/some/path?x=1&y=2` -> `https://pixmintgames.com/some/path?x=1&y=2` (1 hop) |
| 2026-11-10 | REQ-13 | cert approved (domains `pixmintgames.com`, expires 2027-02-08); `https_enforced: true`; http apex -> 301 https; `ssl_verify=0` on every production URL; custom 404 served (2,890 B) |

| 2026-11-10 | REQ-14 | tokens live (`--brand #FF5E1A`, `--ink #0B0810`, `--border #403A64`); contrast 6.50 brand/ink, 6.00 brand/surface, 8.46 muted/surface, 18.78 cream/ink; `@media (color-gamut: p3)` block parsed; glows render as `color-mix()` shadows; card 912px wide at 1440, 327px at 390; 0 console messages; no overflow |
| 2026-11-10 | REQ-15 | `noindex, nofollow` + `googlebot` on all 3 pages (verified locally and on production); `robots.txt` serves the `Disallow: /` block with the launch-flip comment; `sitemap.xml` intact and unreferenced |
| 2026-11-10 | REQ-16 | legal line identical on index/privacy/404 (`PIXMINT GAMES · Aydınevler Mahallesi 32/3, 34854 İstanbul (Anadolu), Türkiye`); contact card has `Developer:`; privacy §1 + §16 name the controller; JSON-LD carries `legalName` + full `PostalAddress` |
Production screenshots: `%TEMP%\opencode\pixmint-proof\prod-index-1440.png`, `prod-index-390.png`,
`prod-404-390.png`. Palette-v2 screenshots: `v2-index-1440.png`, `v2-index-390.png`,
`v2-privacy-1440.png`, `v2-404-1440.png`, `live-index-1440.png`, `live-index-390.png`. Release run: `https://github.com/gbalabanli/pixmintgames-landing/actions`.

## Follow-up — Google Play listing link (2026-12-08)

- [x] REQ-22 — Replace the non-link “Coming soon to Google Play” state in the landing page's Games
      card with a Google Play link whose `id` query parameter is exactly
      `com.pixmint.offlinegames.nowifi`. [Rendered anchor href matches the exact listing URL at
      desktop and mobile viewports; package identifier matches exactly. Playwright: exact href,
      `target="_blank"`, `rel="noopener"` and `.btn` style; no horizontal overflow, console errors,
      or failed requests at 1440px/390px. Screenshots: `.logs/REQ-22-index-1440.png`,
      `.logs/REQ-22-index-390.png`. Listing publication remains an open follow-up.]

## Follow-up — Link existing Play app and deploy (2026-12-08)

- [x] REQ-23 — Keep the site/studio name unchanged as `PixMint Games` and retarget the Games-card
      Google Play CTA to the existing PixMint Android app, package `com.pixmint.games`, replacing
      the next-release package from REQ-22. Update tracking notes to reflect the selected current
      app. [Served HTML has the exact `id=com.pixmint.games` href; static audit confirms no site-name
      change; desktop/mobile layout evidence from REQ-22 remains applicable because CTA markup/style
      did not change; browser MCP was locked during this href-only pass]
- [x] REQ-24 — Commit the verified site and associated tracking/documentation changes to `main`,
      push to trigger the GitHub Pages workflow, then verify the run succeeds and the live homepage
      serves the expected Play Store URL. [Commit `dd567ff`; Pages run `48083110843` succeeded;
      production homepage returned HTTP 200 and exact
      `https://play.google.com/store/apps/details?id=com.pixmint.games` href. Playwright not used
      because the shared browser was locked.]

Dependency: REQ-24 requires REQ-23 verification to pass.
