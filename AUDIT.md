# goldenservice.ca audit backlog

Running backlog for the nightly website agent. Newest scores on top. Rejected items stay listed so they are never raised again. Earlier one-off report: `_docs/audit-2026-11.md` (its open items are carried over below).

Priority: **P1** = costs leads or rankings now. **P2** = worth doing this month. **P3** = tidy-up.

## Scores

| Date | Conversion path | Mobile UX | Copy hygiene | Code & a11y | Being read well | Notes |
|---|---|---|---|---|---|---|
| 2026-12-01 | 8 | 8 | 9 | 8 | 7 | First nightly audit. Scores are after tonight's PR. |

## Open

| # | Pri | Item | Status / proposal |
|---|---|---|---|
| 1 | P2 | Quote form submits are not counted, so there is no way to see which page a quote came from. | Cloudflare Web Analytics is ALREADY ON (automatic setup, enabled ~May 2026; page views show in the dashboard). Cloudflare only injects the beacon for browser requests, so a plain `curl` or reading the repo shows nothing. Verify with a browser User-Agent: `curl -s -A "Mozilla/5.0 ... Chrome/131.0 Safari/537.36" --compressed https://goldenservice.ca/ \| grep cloudflareinsights`. Do not add a script tag and do not re-raise "no analytics". Open question for TK: whether to track quote submits (would need GA4 or a Meta pixel; Cloudflare counts page views only). |
| 2 | P3 | Holiday packages taken off `/corporate/` on 2026-12-01 (most parties already booked). | Bring back in early September 2027 for the next season: saved HTML and steps in `_docs/holiday-packages-corporate.html`. Raise this as a reminder from 2027-08-15. |
| 3 | P2 | PageSpeed Insights / Core Web Vitals never run (carried from November report). | TK: run pagespeed.web.dev on `/`, `/corporate/`, `/weddings/`. Local check: homepage ~320 KB on first load at 390px, no console errors, no horizontal scroll. |
| 4 | P3 | Cloudflare dashboard Bots / AI Crawl Control not inspected (carried). Live behaviour shows no blocking. | TK: 30-second check. |
| 5 | P3 | Old WordPress URLs (`/tag/cafe/`, `/blog/` etc.) still in Google, all 404 (carried). | Optional: Search Console removals. They will drop on their own. |
| 6 | P3 | `venues/golden-service-monogram.png` is 54 KB for a 360px gold gradient. Palette compression bands the gradient. | Convert to WebP (~15 KB) with a `<picture>` fallback next time the venue sheet is touched. |
| 7 | P3 | `aggregateRating` on the LocalBusiness schema is self-served, so Google will not show stars from it. | Harmless. Keep (it still helps AI answers). No action. |
| 8 | P3 | Small inline text links (banner "See packages", trust strip Google link, "Read them all on Google") are 18 to 24px tall. | Pass WCAG 2.2 AA (24px or inline-in-sentence exemption). Leave unless they get redesigned. |

## Done

| Date | Item |
|---|---|
| 2026-12-01 | Item 1 corrected: Cloudflare Web Analytics was already running; the first audit missed it because the beacon is only injected for browser requests. |
| 2026-12-01 | Holiday packages, banner, nav link and holiday FAQ removed from `/corporate/` (TK). Hero CTA now "Check your date". Title, meta, schema and llms.txt no longer say holiday. |
| 2026-12-01 | Mobile hamburger tap area 30x24 → 44x44 (invisible hit area, no visual change). |
| 2026-12-01 | Footer links and social icons tap areas 17-18px → ~41-44px on all pages (invisible hit area). |
| 2026-12-01 | Hero "Or call 902-497-0006" link tap area 21px → 45px. |
| 2026-12-01 | Quote form radio rows 34px → 44px tall. |
| 2026-12-01 | "Also served" client list on the homepage showed dots at line ends and dropped dots between names on the same line at phone widths (e.g. "Deloitte EY", "TELUS ·"). Fixed the script: dots now glue to the name before them and only hide at line ends, re-checked after web fonts load. Verified at 320, 360, 390, 414, 768, 1280px. |
| 2026-12-01 | Share images: new 1200x630 `og-*.jpg` files (75-117 KB) for all 5 indexable pages, replacing 1200x900 to 2400x1160 originals (up to 297 KB) that Facebook/LinkedIn/iMessage crop unpredictably. Added `twitter:image`. |
| 2026-12-01 | `og:image:alt` on corporate and licence guide described a bartender/team that is not in the photo. Now describes the actual photo. |
| 2026-12-01 | 8 client logo PNGs compressed 448 KB → 114 KB total (256-colour palette, visually identical). Corporate page logo weight drops 285 KB → 66 KB. |
| 2026-12-01 | LocalBusiness schema: added `@id` and `logo`, removed `servesCuisine` (not a LocalBusiness property). |
| 2026-12-01 | Announcement banners on corporate and weddings now a labelled region (axe "region" warning). |
| 2026-12-01 | Empty first header cell in both guide comparison tables now has screen-reader text (axe). |
| 2026-12-01 | Removed invalid `autocomplete` from the hidden Web3Forms botcheck checkbox (HTML validator error). |
| 2026-12-01 | `sitemap.xml` lastmod brought up to the real last content change per page. |
| 2026-12-01 | `llms.txt`: added the Hard Patch sound and lighting referral, matching the site's FAQ. |
| 2026-11-27 | Founding year, meta description lengths (see `_docs/audit-2026-11.md`). |

## Rejected / by design (do not re-raise)

- Em dashes inside customer review quotes: customers' own words, left as written.
- No "how it works" strip; hero secondary action stays "Or call" (November report, TK agreed).
- No contact page: quotes go through `#quote` on each page.
- No bar prices, tiers, sample quotes or licence fees anywhere (PRODUCT.md).
