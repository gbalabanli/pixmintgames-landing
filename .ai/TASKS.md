# Tasks — PixMint Games landing release

Source of truth for scope: `reqs-manifest.md` (16 baseline requirements across six waves and a second
pass, plus follow-ups REQ-22 and REQ-23). This file mirrors that tracker with acceptance criteria and status.
Update checkboxes as work lands; never edit the manifest.

Legend: `[ ]` not started · `[/]` in progress · `[x]` done and verified.

## Wave 1 — parallel foundation

- [x] **REQ-01 — Workspace docs.** `AGENTS.md` + `.ai/{ARCHITECTURE,TASKS,FEATURE_HISTORY,LESSONS_LEARNED}.md`
      generated with the init-workspace skill, then rewritten with real project content: file layout,
      detached preview command, deploy + DNS commands, boundaries, verification checklist.
      *Done when:* 5 files non-empty, no template placeholders, every `.ai/*` link in `AGENTS.md`
      resolves on disk.
- [x] **REQ-02 — Dedicated git repo.** `git init` inside `PixmintGamesLanding`, `.gitignore`,
      `README.md`; parent `agents` repo untouched.
      *Done when:* `git rev-parse --show-toplevel` prints this folder, ignore rules verified with
      `git check-ignore`, no staged files from `../`.
- [x] **REQ-03 — Landing page + stylesheet.** `site/index.html` + `site/assets/styles.css`: brand
      tokens as custom properties, one app card in Games, nav = About / Games / Privacy / Contact,
      skip link, `:focus-visible`, `prefers-reduced-motion`, contrast >= 4.5:1, sticky-header scroll
      margin, all anchors resolve. Legacy single-file source removed after the parity audit.
      *Done when:* Playwright at 1440px and 390px shows no overflow/dead links.
- [x] **REQ-04 — Head metadata.** Canonical, OG + Twitter cards, JSON-LD `Organization`, favicon set,
      `theme-color`, `color-scheme`.
      *Done when:* tags present and every referenced asset returns `200`.
- [x] **REQ-07 — Asset set.** `favicon-32.png`, `apple-touch-icon.png` (180), `icon-512.png`,
      `og-image.png` (1200x630), `wordmark.svg` in `site/assets/`.
      *Done when:* PIL reports exact dimensions and each file is < 200 KB.
- [x] **REQ-08 — Pages workflow.** `.github/workflows/pages.yml` uploads only `site/` via
      `actions/upload-pages-artifact` and publishes with `actions/deploy-pages`; permissions
      `pages: write` + `id-token: write`; concurrency configured.
      *Done when:* YAML parses and the artifact path is scoped to `site`.

## Wave 2 — legal + crawler files

- [x] **REQ-05 — Privacy policy.** `site/privacy.html`: Firebase Analytics opt-in (off by default),
      Crashlytics opt-out (on by default), no ad SDKs, no website cookies, retention windows,
      children's privacy, GDPR/CCPA rights, deletion via `contact@pixmintgames.com`.
      *Done when:* audited against the app policy, no AdMob mention, no bracket placeholders.
- [x] **REQ-06 — Static support files.** `site/404.html`, `site/robots.txt`, `site/sitemap.xml`,
      `site/CNAME`.
      *Done when:* sitemap lists canonical URLs only, `CNAME` is exactly `pixmintgames.com`,
      `robots.txt` references the sitemap.

## Wave 3 — verification harness

- [x] **REQ-09 — Local verification.** Detached static server on `site/`, Playwright desktop (1440)
      and mobile (390) screenshots, clean console/network, anchor and asset sweep, contrast check.
      *Done when:* report exists with screenshot paths and zero failures.

## Wave 4 — repository + Pages

- [x] **REQ-10 — GitHub repo live.** Public repo `gbalabanli/pixmintgames-landing`, pushed `main`,
      Pages enabled with `build_type=workflow`, custom domain `pixmintgames.com`.
      *Done when:* `gh api repos/gbalabanli/pixmintgames-landing/pages` shows `status: built` and
      `cname: pixmintgames.com`. *Note:* the API returns `status: null` for workflow builds even
      when the deployment succeeded; use `gh run list` + a live `curl` as the real check.

## Wave 5 — DNS + redirects

- [x] **REQ-11 — Canonical zone.** Cloudflare `pixmintgames.com`: 4x A + 4x AAAA to GitHub Pages,
      **DNS-only**; `www` proxied placeholder + 301 to apex.
      *Done when:* `dig` returns the Pages ranges and `curl -I https://www.pixmintgames.com/` is a
      single `301` to the apex.
- [x] **REQ-12 — Alias zone.** Cloudflare `pixmint.games`: proxied placeholder records + one 301
      rule to the `.com` apex preserving path and query.
      *Done when:* `https://pixmint.games/foo?bar=1` → `https://pixmintgames.com/foo?bar=1` in one hop.

## Wave 6 — HTTPS enforcement + production matrix

- [x] **REQ-13 — Enforce HTTPS.** Enable only after the Pages certificate is approved; run the full
      matrix (http/https x apex/www x both domains) + TLS check and capture evidence.
      *Done when:* `https_enforced: true`, certificate approved, all status codes match expectations.

## Second pass — visual + legal + indexing (2026-11-10)

- [x] **REQ-14 — Palette v2.** `site/assets/styles.css`: near-black ink `#0B0810`, surface
      `#171221`, subtle `#110D18`, border `#403A64`, brand `#FF5E1A` (hsl 18 100% 55%), brand-hot
      `#FFA733` (hsl 34 100% 60%), brand-deep `#E62600` (hsl 10 100% 45%), accent `#B370FF`
      (ambient glow only), cream `#FFF7F2`, muted `#B5ACC7`; `@media (color-gamut: p3)` overrides;
      `color-mix()` glow tokens; body ambient radial wash; single Games card full width; disabled
      CTA keeps its label colour.
      *Done when:* contrast >= AA on every text pair, Playwright 1440 + 390, no overflow.
- [x] **REQ-15 — Indexing off (superseded 2026-12-08).** Shipped `noindex, nofollow` + `googlebot`
      metas on `index.html`, `privacy.html`, `404.html`; `robots.txt` `User-agent: *` / `Disallow: /`
      with the launch-flip comment; sitemap kept but unreferenced. All three layers were flipped to
      indexable at launch — see the indexing item under Open items.
- [x] **REQ-16 — Legal identity.** `PixMint Games` + `İstanbul - Türkiye` in the index footer +
      contact card, privacy §1 and §16, the privacy/404 footers, and JSON-LD (`legalName` +
      `PostalAddress` with locality `İstanbul`, country `TR`).
      *Done when:* all locations updated, no placeholder text.

## Follow-up — Google Play listing link (2026-12-08)

- [x] **REQ-22 — Configure Google Play listing CTA.** Replace the Games card's inactive CTA with an
      accessible external link to the intended next-release URL
      `https://play.google.com/store/apps/details?id=com.pixmint.offlinegames.nowifi`, opening in a new
      tab with `rel="noopener"` and reusing the existing button style. **Superseded by REQ-23:** the
      future-package link was replaced with the existing Android app package.
      *Done when:* the rendered desktop and mobile anchor used that exact URL and package ID.
- [x] **REQ-23 — Point Google Play CTA at the existing Android app package.** Update the Games CTA to
      `https://play.google.com/store/apps/details?id=com.pixmint.games`; retain its accessible label,
      new-tab behavior, `rel="noopener"`, and button styling.
      *Verified:* local server returned the exact href; CTA markup/style are unchanged from the
      desktop/mobile Playwright proof under REQ-22, so that visual and overflow evidence still applies.
      The shared Playwright browser was locked during this href-only pass.

- [x] **REQ-24 — Deploy the verified link.** Commit the site and related tracker/docs changes to
      `main`, push to trigger GitHub Pages, then verify the Pages workflow and live homepage URL.
      *Verified:* commit `dd567ff` pushed to `origin/main`; Pages run `48083110843` succeeded, and
      the production homepage returned HTTP 200 with the exact `id=com.pixmint.games` href.
      Playwright was not used because the shared browser was locked.

---

## Open items (TODO)

Owner: project owner. Resolve before or shortly after launch.

- [x] **REQ-09..13 pending:** local Playwright acceptance, GitHub repo + Pages, Cloudflare DNS/redirects,
      HTTPS enforcement.
- [x] **Legal entity details — shipped 2026-11-10, address shortened 2026-12-08.** Registered
      identity recorded as `PixMint Games`; the site publishes the short address
      `İstanbul - Türkiye`. Applied to the index footer + contact card (`Location:` and
      `Developer:` lines), privacy §1 (controller) and §16 (contact block), the privacy/404 footers,
      and the index JSON-LD (`legalName` + `PostalAddress`).
- [x] **Enable indexing — shipped 2026-12-08.** All three pages flipped to `index, follow`
      (robots + googlebot), `site/robots.txt` now serves `User-agent: *` / `Allow: /` plus
      `Sitemap: https://pixmintgames.com/sitemap.xml`, and the sitemap `lastmod` dates were bumped to
      2026-12-08. All three edits landed together; see `AGENTS.md` → Indexing.
- [ ] **Search Console submit.** Add `https://pixmintgames.com/sitemap.xml` in the domain property
      and request indexing for `/` after the Pages deploy goes green.
- [x] **Contact mailbox — live 2026-11-10.** Cloudflare Email Routing enabled on `pixmintgames.com`
      (MX `route1/2/3.mx.cloudflare.net`, SPF `include:_spf.mx.cloudflare.net`, DKIM
      `cf2024-1._domainkey`), destination `pixmintgames@gmail.com` verified, rule
      `contact@pixmintgames.com` → forward → `pixmintgames@gmail.com` enabled. **End-to-end test
      passed 2026-11-10**: Google Play verification codes sent to `contact@` arrived in the Gmail inbox.
- [x] **Google Play developer account — created 2026-11-10.** Organization account `PixMint Games`,
      ID `8589205052734638037`, owner `pixmintgames@gmail.com`; payments profile mirrors DUNS
      `751177348`; website verification complete via the Search Console domain property.
      Outstanding (owner): identity documents, trader-status declaration, phone verification.
- [ ] **Verify/publish Google Play listing.** REQ-23 configures the Games CTA for the existing Android
      package `com.pixmint.games`, superseding REQ-22's future-package URL
      (`com.pixmint.offlinegames.nowifi`). Confirm listing availability before describing the CTA as
      a verified public listing.
- [ ] **Terms of service page (optional).** Only needed if the studio wants contractual terms
      separate from the privacy policy; would add `site/terms.html` plus a sitemap entry.
- [ ] **Turkish locale (optional).** English-only was a locked decision for this release. A future
      `tr` locale would need `site/tr/` (or `/tr.html`), `hreflang` pairs, and translated privacy text
      reviewed for legal accuracy.
