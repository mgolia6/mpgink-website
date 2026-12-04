# mpgink-website Session Log — 2026-12-04

## AFM Ed322 web edition: "Help on the Way"
Shipped from an Aloha Friday Motivation session (that repo's branch `claude/fervent-archimedes-7p26cr`).
This repo's State/ wasn't regenerated in that session; the next session here should fold this in.

- **`490055f` on `main`** (fast-forward from `ba7fddb`, on Matthew's "we can merge it"): the Ed322
  web edition. New: `afm/ed322.html`, `afm/content/ed322.md`, `images/afm/afm-ed322-card.jpg`,
  `images/afm/thumbs/afm-ed322-thumb.jpg`, a row in `scripts/afm-editions.json`. Regenerated:
  the `newsletter.html` catalog (71 rows) and `afm/ed321.html` (its next-edition link).
- **`7031d81` on `main`** (fast-forward, on Matthew's "merge all three"): the Ed322 page's
  sign-off changed from "— Matthew" to "mpg". Matthew signs AFM "mpg" from now on; the generator
  needed no change because it renders the narrative's last line as written.
- No shared CSS, JS or other pages were touched.

**Observed after each deploy (mpgink.com is reachable from the mpgink environment now):**
- https://mpgink.com/afm/ed322.html returned 200 with the title "AFM #322 — Help on the Way —
  mpgink", the LinkedIn link, and, after the second deploy, `<em>mpg</em>`.
- `images/afm/afm-ed322-card.jpg` and its thumb returned 200. The AFM send script's own image
  check (run on GitHub) reported 4/4 images 200 before the email went out.
- `newsletter.html` contains the `ed322.html` row.
- Not yet looked at by Matthew in a browser.

**Measured at 7031d81:** `check-site.mjs` PASS, **243 HTML pages / 8,329 local refs**;
`check-filter-wiring.mjs` PASS.

**State lines this makes stale** (`State/mpgink-websitestate.md`, dated 2026-11-24):
- "Live site: `main` at `a1a5d5e`" → `7031d81`.
- "241 HTML pages / 8,264 local refs" → 243 / 8,329.
- "Wing A 70 (ed252–ed321)" and "226 editions" → Wing A 71 (ed252–ed322), 227.
- "Not live-checked from the sandbox, which can't reach mpgink.com" → it can now.
(The 11-25 entry's `explore.html` is also still to be folded in.)

**Standing note for AFM pages:** from Ed323 the narrative ends `*mpg*`. The email template in the
AFM repo now carries a Buy Me a Coffee link; this site's AFM pages already had one.
