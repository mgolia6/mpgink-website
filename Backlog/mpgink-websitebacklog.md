# mpgink.com — Backlog / Overhaul Roadmap

## Pending from Claude Duet (2026-12-11)
- [ ] **Fold the life ledger into wake and wrap** (added 2026-12-11). `life/ledger.md` records each
      change Claude Duet makes to this repo: the date, what was asked and what changed. Read-only
      visits get no line. **Wake:** check it for lines dated after the last session and mention them.
      **Wrap:** leave those lines as they are. If wake and wrap here come from the shared session kit,
      the lasting change belongs there; until then, check by hand. Close this once the routine covers it.

## 🧢 Brand mark + merch arc (session 011, 2026-11-22 → 11-24) — IN PROGRESS
Started as "update the mpgink hoodie Etsy listing with a stealth QR". Became two tracks. The
Etsy listing itself is **not touched yet** (no Etsy connector; listing changes are Matthew's).

**Track 1: brand stack. Built, not printed.** `merch/brand-stack/`: each brand's real favicon,
URL and QR (mpgink, Phreezer, Job Odyssey, One Percent), stacked. Light, dark, and dark-with-QR-backing
versions, transparent. Every QR decodes to exactly its own URL; see merch/README.md for the test.
- [ ] Matthew: placement + garment (back shoulder was floated), then a **printed test**. Scan it
      with a phone before ordering. Simulated decoding is not a fabric scan.
- [ ] Add Aloha Friday Motivation (mpgink.com/newsletter.html) and/or Metta (no live URL yet)? Matthew's call.
- [ ] QR codes carry no tracking tag, so hoodie scans can't be attributed. Add utm_source=merch? Matthew's call.
- [ ] Phreezer and One Percent favicons have dark backgrounds that disappear on black garments.
      Thin outline, or leave it? Matthew's call.
- [ ] Print-on-demand cost for the extra print area: **unmeasured**. Check before pricing.
- [ ] Then: the Etsy listing update (copy draft by Claude; upload and mockups by Matthew).

**Track 2: the mpgink mark. Open, Matthew drawing.** Many directions were tried and rejected this
session (see the 11-22 log, "What was ruled out"). **Next step is Matthew's own hand-drawn mark.** His
2026-11-24 phone sketch is traced at `merch/drawn-mark/` as inspiration. Claude traces drawings
faithfully; it does not redesign them.
- [ ] Matthew: redraw on a bigger canvas or paper, with room below for the g's tail, black on white,
      several takes. Claude traces the one he circles.
- [ ] Favicon: derive from the final mark (a single letter, since the full word is too fine below ~120px).

**Track 3: one QR → a landing page listing every brand.** Discussed, not started.

## ⚠ Process gap: AFM close-outs skip this repo's records (found 2026-11-22)
Ed320 (10-09) and Ed321 (11-06) were pushed here from AFM sessions with no Logs/ entry and
no State/ update. Records went 35 days stale. Fix belongs in the AFM skill's close-out:
when it pushes an edition here, it also appends this repo's log + bumps State counts.

## 🚀 One Percent launch copy — ✅ SHIPPED 2026-09-18 (`ab0673d`, merged to main)
The app went live 12:18 UTC and the site still said "LAUNCHING END OF AUGUST".
Fixed on `index.html` (status chip → LIVE SEPT 18) and `one-percent.html`
(meta/OG launch-framed, hero chip NOW LIVE, both CTAs → onepercent.mpgink.com
with utm tags, sign-in → /login, a terms line under the placard, the `#join`
block reframed from waitlist to the AFM letter). `#join` and the
`one-percent-page` source tag kept on purpose — the app's daily reminder email
lands there and the subscribe endpoint attributes by that tag. Lesson count
deliberately left off the page; a typed number rots. Site check #13 + Pages #108
green; headless 0px overflow at 1280 and 375.
- [ ] **Matthew: open /one-percent.html and tap START TODAY on a phone.** Nothing
      here is live-verified — the sandbox proxy blocks mpgink.com.
- [x] OG description launch-framed — closes the old "product-framed, not
      early-access framed" item from the 08-21 state.

## 📸 AFM Ed319 + photo support — ✅ SHIPPED 2026-10-02 (`5fe4522`, on main)
- [ ] **Matthew: open https://mpgink.com/afm/ed319.html** — five photos after the
  cardboard-fleet and costume lines; two across on desktop, stacked on a phone.
- [ ] **Regenerate the 96 Wing B pages** in their own commit — they predate the 08-28 `h2`
  CSS; `build-afm-email-pages.mjs` rewrites every one. Harmless, but the outputs are stale
  against their generator. Run check-site after.

## ⚠ PORT THE HARD-WRAP GUARD — highest-value open fix in this repo
**When porting (2026-10-02):** the AFM email builder's guard rejected every standard edition
until it learned to exempt the 🌺 greeting/sign-off lines (`Happy Aloha Friday`, `Mahalo Nui`)
and `![caption](url)` photo lines. Port those exemptions with it.
`scripts/build-afm-pages.mjs` splits paragraphs on newlines, so a hard-wrapped
narrative shatters an archive page **silently**. The AFM repo now refuses at the
email step; this repo does not. **It already bit once** — ed318 was pushed broken
on 2026-09-11 and only the email build exposed it.

## 📰 AFM web archive — ✅ SHIPPED 2026-08-21 (branch `claude/afm-archive-website-t5cjkn`)
mpgink.com now carries the editions themselves — **221 pages in three wings**:
A `afm/ed252–316.html` (65, LinkedIn era) · B `afm/email/` (96, 2021–2024) ·
C `afm/founding/` (60, Aug–Dec 2018, back to edition 1). Each wing has its own
manifest + generator that produces the pages AND its block in newsletter.html
(`AFM-CATALOG` / `AFM-EMAIL` / `AFM-FOUNDING` markers) — never hand-edit an
output. One search box spans all three (`FILTER_SCRIPT` in `afm-chrome.mjs`),
guarded by `scripts/check-filter-wiring.mjs`. Build check PASS; headless-verified
at 1600px and 375px. Weekly flow = AFM directions Step 11.
- [x] Merge (arc 1) — ✅ 2026-08-21, Pages run green on 5798ae2
- [ ] **Matthew's browser check** of the live archive post-merge:
      /newsletter.html (all three wings + the search box),
      /afm/founding/ed001.html (the first edition), /afm/ed290.html
      (banner-fallback page) — nothing live-verified from the sandbox
- [x] **Deep backfill, LinkedIn era (252–316)** — ✅ 2026-08-21 arc 2, same
      session: 65 pages live in the repo, dates from Day at a Glance v2.xlsx
      tabs + card faces, titles/URLs from the Claude-in-Chrome scraped CSV,
      8 narratives from Drive docx, 55 cards from DM PNGs/screenshots.
      Commit c4e9204. Provenance: AFM repo AFM_EditionRegistry_2026-08-21.csv.
- [x] **Email era (Wing B) — 2021–2024** ✅ 2026-08-21 arc 3: 96 editions
      parsed from 100 `.eml` files in Drive `Motivation/Archive/`, published
      date-first at `afm/email/<slug>.html`. No lifetime numbers invented.
      Pipeline preserved in the AFM repo at `scripts/email-era/`.
- [x] **Founding era (Wing C) — eds 1–60, Aug–Dec 2018** ✅ 2026-08-21 arc 4:
      60 card pages at `afm/founding/ed###.html`, rebuilt from Motivation
      Index.xlsx + Day at a Glance v2.xlsx. No prose survives from 2018 and
      none was invented — the pages print the card and say so.
- [ ] **Eds 243–251 (9 editions)** — dated in the Day at a Glance workbook,
      not yet built. The only recoverable stretch still missing.
- [ ] **Eds 61–242: no records found anywhere.** 2019 and 2020 are absent from
      every source checked. Reopen only if Matthew finds another archive.
- [ ] **Mobile pass on a real phone** — promised follow-up to arcs 2–4.
      Headless 375px is clean; Matthew flagged layout issues by eye.
- [ ] **Card-only pages → full narratives** when Claude-in-Chrome's full-copy
      file lands (all 65 editions' text): add content .md + drop cardOnly in
      the manifest, rebuild. 48 pages upgradeable.
- [ ] **Ed268 numbering conflict — Matthew's call:** card/tab say 12/13/24,
      LinkedIn "End of Year Edition #268" is 12/28/24. LinkedIn URL held back
      from the archive page until resolved.

## 🖼 2026 "Gallery at Night" redesign (Quad Design handoff) — ✅ LIVE 2026-08-06
All 12 pages + style.css + mobile version rebuilt from
`design_handoff_mpgink_website_2026`. See State/ + Logs/ 2026-08-06.
- [x] Merge to main — ✅ 2026-08-06 on Matthew's go; Pages run #87 SUCCESS
      (note: the 3 prior main builds died unrunnered in GitHub's queue —
      site had been silently frozen since Aug 4 until this deploy)
- [x] Mobile version — ✅ same session: MENU/CLOSE toggle nav <840px
      (site.js), zero-overflow verified on all 12 pages at 375×812
- [ ] **Matthew: production eyeball (STILL OPEN)** — Google Fonts
      typography, Etsy shop images, mobile nav on a real phone
      (no sandbox can reach mpgink.com; three sessions have flagged this)
- [ ] Compress collateral canvases (mission/vision/tenets/history ~3MB each;
      handoff says compress for production — no image toolchain in sandbox)
- [ ] Shop OG image still favicon (design has no dedicated shop share image)
- [x] App Instagram links — ✅ 2026-08-06 same session: Matthew confirmed the
      handles exist (on record since 07-21). FOLLOW @… mono links added to
      the three app-page heroes (@phreezerapp / @jobodyssey /
      @getonepercentsmarter), Metta pattern; verified headless.
- [ ] Phreezer Signal gallery (4 files from Matthew) — re-slot into the new
      phreezer.html once files arrive
*Created 2026-07-21 (overhaul session). The overhaul thesis: catch the site up
to the collective framing established at the 2026-07-21 LinkedIn launch.
Canon: BRAND-COPY-2026-07-21.md. Nothing ships without Matthew's review.*

## ✅ Shipped 2026-07-21
- Favicon + home-screen icons on all 8 pages (32/192/512 + apple-touch + manifest)
- Homepage overhaul: collective hero, 13·16·7 cipher band, What we build grid
  (Phreezer / Job Odyssey / One Percent / AFM, real collateral, status chips),
  Metta coming-soon strip (name + mark only), The studio section, new footer line
- style.css: fixed footer logo broken since the 5/31 image rename
- Brand doc amendments recorded: Metta name-only tease OK; One Percent public
  launch end of August

## 🔨 The page-by-page overhaul (current arc, in order)
1. ~~**about.html**~~ ✅ 2026-07-21 — collective opening, History "2026 — The
   Collective" era (scorecard→Phreezer corrected), exit door to What We Build.
2. ~~**one-percent.html**~~ ✅ 2026-07-21 — 10 registry categories/colors, The
   Standard (human-verified) card, launch chip, invite CTAs.
3. ~~**phreezer.html / job-odyssey.html / metta.html**~~ ✅ 2026-07-21 — NEW
   dedicated product pages (Matthew's ask): Phreezer in its terminal identity
   w/ real app shots + Signal Aug 1 callout; Job Odyssey navy/gold w/ 4-stage
   journey + beta CTA; Metta minimal name-and-mark teaser (guardrail held).
   Sidebar nav now canonical across all pages (products grouped).
4. ~~**newsletter.html**~~ ✅ 2026-07-21 — full AFM page: since-2018 story,
   anatomy of an edition, real recent editions (308–312 from the content log),
   subscribe CTAs. No subscriber counts.
5. ~~**books.html**~~ ✅ 2026-07-21 — REAL cover copy pulled from Matthew's
   Google Drive (Arlo&Ash folder): "Arlo and the Million-Mile Truck" by Arlo
   Golia (with a little help from dad); series name corrected to "Explorers
   Series" site-wide.
6. ~~**contact.html**~~ ✅ 2026-07-21 — email matthew@mpgink.com (CONFIRMED
   by Matthew), form placeholder cut.
7. ~~**ai-usage.html**~~ ✅ 2026-07-21 — light tune: "Building & shipping apps"
   pill + 2026 build-partner paragraph. Manifesto untouched otherwise.

## 🛍 Shop / merch arc (Matthew, 2026-07-21 — next arc after pages)
- Matthew has shop content changes incoming
- Spin up brand-specific merch lines (Phreezer / Job Odyssey / One Percent /
  AFM / mpgink) — Canva connector is available for design work
- Retire a batch of current listings — Matthew to specify which
- Then re-verify shop.html prices/listings against Etsy

## 🔁 Cross-page sweeps
- ~~Footer brand line~~ ✅ collective line on all 11 pages
- ~~Canonical sidebar nav~~ ✅ all pages (products grouped)
- ~~newsletter duplicate stylesheet link~~ ✅ (killed in rewrite)
- OG images: index/about/one-percent/phreezer/job-odyssey/metta/newsletter done;
  books/contact/shop still on the 512px favicon (low priority)

## 📐 Process rule (Matthew, 2026-07-21)
**Mocks BEFORE building, always.** Visual/layout changes get a mock in the
artifact (claude.ai/code/artifact/7e8ae6d9-...) and Matthew's approval before
touching the live site. Copy corrections from verified sources may ship direct.

## 🖼 Layout restyle — ✅ APPROVED + SHIPPED 2026-07-21
Graffiti as gallery plaques (about + ai-usage), hero 40vw→32vw, section
padding tightened. Per Matthew's feedback the CIPHER BAND WAS DROPPED
ENTIRELY (duplicate imagery + tease too on-the-nose). Also shipped from the
same feedback: scroll-cue arrow now anchors to #build, smooth scrolling
site-wide (reduced-motion aware), umbrella line scrapped, studio card images
uncropped (object-fit contain), Books card copy restored to the repo's
original Arlo & Ash line.

## 📸 Instagram — SHIPPED 2026-07-21 (handles from Matthew)
@mpgink (index footer icon) · @phreezerapp · @jobodyssey ·
@getonepercentsmarter · @metta.lovingkindness (spelling confirmed by
Matthew) — follow links on each product page bottom.

## 🚢 Mock board round — ✅ ALL SIX APPROVED + SHIPPED 2026-07-21
Phreezer v2 (blog-post copy, verb trio, click-to-reveal features, giants
links row, IG chip up top) · Job Odyssey v2 (OdysseyVal + Compass drawn as
brand visuals, copy halved, IG chip; "Make it an odyssey" kept — Claude's
line, Matthew approved) · One Percent v2 (3 design-comp screens, corrected
loop: lesson → Lock It In → Keep It Sharp, category chips) · AFM header →
plaque · The Studio = books+blog+store merged (books.html now redirects;
nav slimmed to 9 entries) · Contact v2 ("Say aloha", color cards, what
broke / what ruled).

## 🔁 One Percent deep rebuild — ✅ 2026-07-21 (post-feedback)
Matthew called the v2 pass shallow: rebuilt app-native with a REAL lesson
(CM.5 Intent vs. Impact w/ verbatim key_points), Lock It In chat, Keep It
Sharp resurface card — all in the app's own design tokens; IG chip added to
the hero. Design comps in the app repo render blank outside its runtime —
native recreation is the pattern for app visuals without screenshots.

## ⏳ Waiting on Matthew
- **4 Phreezer Signal screenshots** (Your Signal · On This Day live · Rated
  view · Song History) — seen in chat but vision-only; need actual files.
  Drop into any repo folder (e.g. Phish_Scorecard) or attach again.
  Gallery markup is staged in phreezer.html behind a comment with final
  filenames: phreezer-shot-{your-signal,on-this-day,rated,song-history}.jpg
- **Phreezer mobile images** (Matthew has them)
- ~~**AFM latest edition links** (Matthew sending)~~ — moot 2026-08-21: the
  archive now hosts 308–316 with LinkedIn URLs from the content log; the
  68-edition link list folds into the deep-backfill arc above

## 🅿 Parked / blocked
- **13·16·7 cipher: find it a graceful home** — band removed from homepage;
  Matthew wants the cipher handled subtly somewhere else (footer whisper?
  about-page easter egg?) — propose via mock
- **Regenerate graffiti hero to 13/16/7** — needs image work outside this repo;
  until then the cipher band (correct tiles) carries the cipher
- **Shop page price verification vs Etsy** — separate arc (PROJECT_PLAN note)
- **mpgink-cover-* uploader fallbacks** — brand doc lists them; not in images/
- One Percent card art: swap og-image copy if the app's branding evolves before
  the August launch

## Session exit
- ~~Wrap 2026-07-21~~ ✅ — State/mpgink-websitestate.md +
  Logs/mpgink-websitelog-2026-07-21.md created (repo's first records,
  May→July gap reconciled). Session closed; resuming next session with the
  Waiting-on-Matthew items above.
