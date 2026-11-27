# GOTOU X — Website Build

## Setup
- [x] Inspect brand image, define visual direction (black + neon green, anime gaming)
- [x] Create assets (hero, VIP art, about art, security art)

## Build
- [x] Write design system CSS (tokens, layout, components, responsive)
- [x] Build index.html with all 13 sections
- [x] Write main.js (nav, reveal, filters, tracking, FAQ, counters)

## Checkout Pages (Phase 2)
- [x] Optimize Free Fire + Mobile Legends banners into assets/img
- [x] Write checkout.css (hero, steps, package grid, QR, sticky summary, modal, mobile bar)
- [x] Write checkout.js (verify account, tabs, package select, discount gating, QR, confirm)
- [x] Build generator script with all 39 FF + 26 ML packages and exact pricing
- [x] Generate free-fire.html and mobile-legends.html
- [x] Rewire homepage game cards to the real checkout pages
- [x] Test happy path, validation paths, console/page errors (all clean)

## Verify & Deliver
- [x] Serve locally, screenshot desktop + mobile, fix issues
- [x] Deploy and share final URL
- [x] Rebuild dist with checkout pages and verify live (200, 39/26 packages, 0 errors)

## Checkout Pages v2 (Phase 3)
- [x] Rewrite checkout.js as a config-driven 6-step engine (account vs redeem-code)
- [x] Extend checkout.css (no-ID panel, redeem code, processing strip, compact grid, tab scroller)
- [x] Build build_checkout_v2.py with Roblox / MLBB / Free Fire data tables
- [x] Generate roblox.html (4 pkgs), mobile-legends.html (32), free-fire.html (18)
- [x] Rewire homepage Roblox card to roblox.html
- [x] Playwright QA: package counts, discount math, modal, redeem code, 0 errors, mobile overflow
- [x] Rebuild dist and deploy
- [x] Live smoke test on the three deployed checkout pages

## Blood Strike (Phase 4)
- [x] Generate Blood Strike key art and optimize to assets/img/bs-banner.jpg
- [x] Add BS_GOLD data table (10 packages) + blood-strike config to generator
- [x] Generate blood-strike.html with 6-step flow
- [x] Add Blood Strike game card to homepage grid + footer Top Up links
- [x] Playwright QA: 10 pkgs, validation, live summary, discount math, 0 errors, no mobile overflow
- [x] Rebuild dist, deploy, live smoke test

## Bilingual EN/KM + New Games (Phase 5)
- [ ] Build i18n engine (assets/js/i18n.js) + Khmer font + lang toggle CSS
- [ ] Rewrite index.html bilingual (14 sections, 9 games, search/filters)
- [ ] Add lang toggle to checkout shell + translate all checkout strings
- [ ] Add PUBG Mobile page (10 UC + 3 special packages)
- [ ] Add Genshin Impact page (contact-for-price products)
- [ ] Correct Blood Strike pricing (Strike Pass + Gold table)
- [ ] QA both languages on all pages, 0 errors, no overflow
- [ ] Deploy + live verification
