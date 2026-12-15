# DEPLOY — The Main Chapter (Hubbard OH) — slug main-chapter-hubbard-oh — card t_55d7ba17 — 2026-12-14

## Live
- Demo origin: https://main-chapter-hubbard-oh-demo.up.railway.app (canonical funnel host)
- White-label pitch URL (registered, pending cert): https://main-chapter-hubbard-oh.onsmalltalk.com — wildcard-router map entry pre-registered; `*.onsmalltalk.com` cert NOT yet issued (LE rate-limit window; card t_0294f820 + waker 5a2a379b, ~2026-12-18). Siblings lucky-13/casa-prime in identical state.
- GitHub: https://github.com/gnaritas/main-chapter-hubbard-oh (public)
- Railway: project d26b7ebe-7e42-4325-90b8-0d5a9c8479ff (onsmalltalk-fleet-5) · env a7d3737c-6a25-4654-a7c6-e2f70efb8691 (production) · service c63705e7-0c46-4afb-9b3e-7e4485e61eb7 · domain 29306643-26f7-4e2e-8a65-3db07ea08b60 (renamed -demo, ACTIVE)
- Current deployment: de8ab04b (SUCCESS). History: 40c44366 → 90cbd6b4 → 19f9c559 (photos) → b2c4899d (btn ink fix) → de8ab04b.
- Redeploy: `railway up -d -y -p d26b7ebe-7e42-4325-90b8-0d5a9c8479ff -e production -s main-chapter-hubbard-oh`
- Env var: BREVO_API_KEY set via `railway variable set BREVO_API_KEY --stdin -e production` (value never committed; fingerprint len 89, sha256 cffe2fd403422f54…)

## Stack
- server.js: template-v2 static server + Brevo HTTP relay; SITE="The Main Chapter"; /open + /pixel.gif + /healthz + POST /contact (415/400/503/502/405 branches, 303 /thanks); utm CLICK logging; x-robots-tag noindex,nofollow on every response.
- railpack.json node pin (staticfile trap guard).
- 9 pages: index/about/books/events/visit/contact/privacy/thanks/404. Nav: Our Story | Books | Events | Visit | Contact | Say hello(mailto). No tel: — no phone published by the shop (only themainchapterbooks@gmail.com + FB page).
- Gallery: 4 GBP photos (fid 0x8833e97e0e363097:0x53810330a2db0d6e, matched_name "The Main Chapter"), sips 640px/q72 = 439,659 B total (weight gate 500KB).

## Gates passed
- _verify.py PASS: 9 pages, 0 fail, 0 warn, maxw 444.6 KB.
- Live sweep: 9 routes 200 + /nope 404; healthz ok; /open + /pixel.gif 200 gif 43B; utm 200; POST /contact → 303 /thanks; Railway logs carry OPEN/CLICK/CONTACT "The Main Chapter" lines.
- Render sweep: 18/18 DOM PASS. Vision defects found + fixed: cream-on-cream outline buttons (404/thanks via .centerpage rule; index/about/books/privacy via section:not(.sec-green):not(.hero) rule) — re-sweep PASS, re-vision ALL CLEAN. Vision misreads adjudicated (hours, opening year) = downscale OCR confabulation, served HTML grep-verified correct.

## Facts on site (sourced)
Owner Danae Kempe + husband; opened 2026-12-09 (ribbon cutting noon); 6 W Liberty St, Hubbard OH 44425; Tue–Fri 9–5, Sat 10–4; themainchapterbooks@gmail.com; FB facebook.com/profile.php?id=61590417013293; building history gas station → storage unit → 20 years water off → renovated; community donation drops; bookmark hide-and-seek promo. No invented phone/hours/policies.

## Pitch seat
Owner email themainchapterbooks@gmail.com (FB Page contact block, press-linked by Mahoning Matters). Registry lineage: flips 21292/21807/21899 (no_contact → email published, re-verified 12-14). Founder bundle $249 + $39/mo. Pitch angle: owner-held parked mainchapter.com (registered May 2026, pre-opening) = site intent. t1 seat: to be created.
