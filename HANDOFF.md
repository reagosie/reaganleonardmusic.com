# Where this project stands (updated 2026-12-05)

A short briefing so a new Claude Code session can pick up without re-reading
everything. Longer detail: README.md (how to edit and build), CHANGELOG.md
(what changed and why), deploy/google-reviews-setup.md (the reviews job).

## The two versions

- **Version 1.1** lives in `site/` and is **live** at reaganleonardmusic.com.
  Preview: `py tools/serve.py` → http://localhost:8080
- **Version 2.0** lives in `site-v2/` and is **not live**. It is a complete
  redesign, built by `py tools/v2/build.py` from `tools/v2/pages/*.html`.
  Preview: `py tools/serve.py --root site-v2 8082` → http://localhost:8082
  (port 8081 is taken by the owner's Expo app). Start the preview at the
  beginning of a session; the owner reviews in their own browser.

Where things live in 2.0:

- Page text: `tools/v2/pages/<page>.html`. Never edit `site-v2/*.html`; the
  build overwrites it. The build does not delete old output files: if a
  page is removed, delete its `site-v2/` copy too.
- Shared text (FAQ answers, booking section beside every form, header,
  footer, logo list, redirects): `tools/v2/build.py`.
- Styles and scripts: `site-v2/assets/css/site.css` and
  `site-v2/assets/js/site.js`. These are hand-edited sources (not
  generated); the build puts a fresh version code on their links itself.
- Extra client logos for 2.0: `tools/v2/logos/` (SVG preferred, PNG works).

For version 1.1 only: after editing `site/assets/css/site.css` or
`site/assets/js/site.js` run `py tools/stamp-assets.py`. Never run
`tools/generate-pages.py`.

## Goal

Finish the owner's page-by-page feedback on version 2.0, then put 2.0 live.

## How the owner works

- Reviews one page at a time, like a client with a web developer. Sends
  exact replacement wording; use it word for word. For design questions,
  render options (screenshots) and let them choose.
- Not a developer. Write to them in plain language (see their CLAUDE.md).
- Sometimes edits `tools/v2/pages/*.html` or `build.py` themselves. **Run
  `git status` before changing anything, and commit only the files you
  changed** (`git add <paths> site-v2`, not `git add -A`). On 2026-10-17 a
  `git add -A` swept the owner's own FAQ edits into an unrelated commit
  (29a8dc4).
- Asks before every push. Commit locally after each change.

## Review progress

Done: **home, welcome, weddings, pricing, 404, thank-you, corporate-events,
private-parties, about, reviews, song-list, photos-videos, faq, contact.**
/wedding-show-form was deleted at the owner's request (redirects to /welcome).

A page can now use its own wording for a shared FAQ answer:
`FAQ_PAGE_ANSWERS` in build.py (used by /corporate-events for cost and
length). /private-parties FAQ still mentions weddings in three answers;
the owner did not ask to change them.

FAQ answers (all 14 live in `FAQ` in build.py), checked against git
history on 2026-12-05:
- Owner's own wording (commit 29a8dc4): songs, equipment, length, breaks,
  outdoor, ceremony, booking, solo, dj, holiday.
- Only the first sentence is the owner's: cost ("With a few exceptions,
  performances start at $500.").
- Never edited by the owner (first-build wording): events, travel, toasts.

Not yet reviewed: **service-area, charlotte, asheville.** Then launch
(see "To put version 2.0 live"). The owner said on 2026-11-24 they want
to go live as soon as the review is finished.

Site-wide changes already made (owner's decisions; keep them):

- Reply time everywhere: "the same day, usually within an hour"
  (thank-you page: "I should reply the same day").
- Booking order (booking section in build.py `form_section`, the "How do I
  book you?" FAQ, /pricing, /service-area): form → same-day reply by text or
  email, a call only if necessary → itemized quote → contract + deposit.
  Quotes on first contact only happen on The Bash; the site does not
  describe that.
- Texting line beside the form: "Feel free to text me at the number above
  if you prefer!"
- Section spacing is 25% then 15% tighter than the first build.
- Logo strip: heading "Brands I've partnered with" at h2 size, logos 110px
  tall, never pauses on hover. GCM logo added (PNG).
- Battery power: wherever the site says the venue needs one outlet, it now
  adds that the owner can bring a portable battery for a small fee (owner's
  wording, in brackets on most pages). Background: they own a Jackery
  Explorer 300 that runs the sound system for a full event, but do not want
  to be the "play anywhere" musician, so the outlet stays the default and
  the battery costs extra. The two FAQ answers (equipment, outdoor) use
  the owner's own battery wording and do not mention a fee.
- "Up to 500 guests" for the Bose L1 Compact: the owner confirmed it is fine.

## Questions waiting on the owner

Ask these when the relevant page comes up; none block launch on their own.

1. /asheville: "Most of my ceremonies are outside." This was inferred in
   the first build, not stated by the owner. True?
2. /pricing "What every booking comes with": "A planning call and a set
   list built around your requests". The booking steps now say a call
   happens only if necessary. Keep or reword?
3. Charlotte drive time: home "Where I play" card and /service-area say
   "About 90 minutes"; the /pricing example uses 3.5 hours round trip
   (about 1 h 45 each way). Change to "About 90 minutes to 2 hours"?
4. FAQ "holiday" answer says "Book early; December dates go first." The
   corporate page now says "December dates go fast, so book early!" Match?
5. Booking section intro says "a detailed quote"; step 3 says "an itemized
   quote" (owner's wording). One word for both?
6. Rehearsal dinner package button pre-fills Event Type "Wedding". Should
   it be "Private Party"?
7. FAQ battery answers do not mention the fee; every other place does.
   Add it?
8. Very wide logos (Biltmore, Omni) look shorter than the others because of
   the 280px width cap. Raise it?
9. /welcome shares the tighter section spacing although it was approved
   before that change. Owner has not objected.
10. /private-parties: the rehearsal dinner card says $750, and three FAQ
    answers on that page mention weddings. Keep?
11. /song-list on phones: genre buttons could be smaller, and the
    "28 SONGS" label wraps. Change?
12. /photos-videos: put the small gold line above the heading back? Keep
    the heading on green, or move it to cream?
13. The other facts inferred in the first build (CHANGELOG, "Facts I
    inferred"): travel estimates per region on /service-area, "a signed
    booking holds the date". Check them when those pages are reviewed.

## Other open items

1. **The reviews cron job was fixed on 2026-12-05.** Its command was
   missing `public_html/`. In hPanel's PHP mode the field holds only
   `domains/reaganleonardmusic.com/public_html/refresh-reviews.php`
   (hPanel adds `/usr/bin/php /home/u267225798/`). Schedule `32 3 1 * *`.
   First run: OK, count 33. Google's API returns only 5 "most relevant"
   reviews, so new reviews are added by hand in `site/assets/data/reviews.json`
   (John C, 2026-12-04, added that way). `tools/scrape-google-reviews.py`
   reads the count but only 5 cards (scrolling and sort-by-newest fail in
   headless Chrome). Six v2 pages now use `{{review_count}}` instead of a
   typed "32".
2. **Version 1.1 still says 248 songs.** Moot once 2.0 is live.

## Things built this round worth knowing

- **Package buttons pre-fill the form** (/weddings): each "Check my date"
  has `data-package="Diamond Package"` etc. `site.js` (look for
  `JF_PREFILL`) sets JotForm field `typeA17` (Event Type) to "Wedding" and
  `requestingInformation` (Additional Details) to the package name, through
  the form address. Spaces must be `%20`; JotForm shows a `+` literally.
  The form starts loading when the package cards come into view, and every
  form box says "Loading the booking form…" until JotForm appears. If the
  owner re-creates those fields in JotForm, the field names change.
- `.first-screen` (home, /welcome): photo + green proof bar fill exactly one
  screen. Both pages share the same top line, headline and button text.
- `.hero--shade-left` (/weddings only): darker shade on the left of a bright
  photo; evenly darker on phones.
- `.no-hero` body class (404, thank-you): solid green header on pages with
  no photo at the top.
- `.rate__label` (/pricing): gold capital labels sized to their column with
  container units, so "PERFORMANCE FEES" just fits the gold line; 24px cap.
- `#request-quote` has `scroll-margin-top`, so jumps stop below the header.
- `.page-top` (/photos-videos) and `.songs-page` (/song-list): no photo; a
  solid green header (`no-hero`) and the heading on the page itself.
- `.hero--compact` (/faq): shorter photo area. The owner tuned it by eye:
  20px extra top padding so the menu sits on their forehead, and the photo
  at `50% calc(35% + 10px)`. Do not change it without asking.
- `.contact-lines a` (the email link beside every form) shrinks on phones.
  Before this fix, every page with the form could slide sideways at 390px.
  Re-check at 360px after changing anything beside the form.
- Headless Edge screenshots: run from PowerShell (`Start-Process ...
  -PassThru` then `.WaitForExit()`). From Bash, Edge exits but saves no file.

## Checking your work

- Always: `py tools/v2/build.py`, `py tools/verify.py`,
  `node --check site-v2/assets/js/site.js`.
- Screenshots: headless Edge
  (`C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe
  --headless=new --screenshot=... --window-size=W,H URL`). Phone widths
  below about 500px render wrongly in a plain headless window; put the page
  in an `<iframe width="390">` on a scratch page instead.
- To show part of a page, copy the built page to the scratchpad, add
  `<base href="http://localhost:8082/">`, and put test styles just before
  `</head>` (earlier ones lose to site.css). Add
  `--disable-web-security --user-data-dir=<scratch dir>` so fonts load.
  Headings fade in on scroll, so a screenshot may catch them invisible.
- To click things or measure them, drive Edge through its debugging port
  with Python `websocket-client` (installed for the user; do not run with
  `py -I`). Needs `--remote-allow-origins=http://127.0.0.1:<port>` and
  `Page.enable` before navigating.
- Pages that load JotForm can hang `--virtual-time-budget`; wrap the
  command in `timeout 40`. **Never stop Edge with a broad command such as
  `taskkill /IM msedge.exe`**: it can close the owner's own browser
  windows. Stop only the test process.

## To put version 2.0 live

1. Finish the remaining feedback, rebuild, and run the checks above.
2. Rebuild `deploy/reaganleonardmusic-v2.0.zip` from `site-v2/` (the zip in
   the repo is from 2026-09-14 and is stale). Keep
   `deploy/reaganleonardmusic-v1.1.zip` as the way back.
3. Commit and push (ask first; `git log --oneline origin/main..main` lists
   what is waiting: 64 commits as of 2026-12-05).
   Tag the release `v2.0`.
4. The owner uploads the zip in hPanel. Hostinger's File Manager will not
   extract into `public_html` directly: extract into a temp folder, move the
   files, then delete the temp folder and the zip. Watch for a leftover
   `assets.NNNN` folder from the previous upload; it is safe to delete once
   the live CSS matches the new file.
5. Delete the version 1.1 pages that no longer exist: `corporate.html`,
   `more-videos.html`, `preferred-vendors.html`, `wedding-show-form.html`.
   The 2.0 `.htaccess` redirects those addresses, so they must not sit
   there as real files.
6. Purge the CDN cache in hPanel, then check the live site (all 17 pages,
   the redirects, reviews.json, the version codes on the CSS and JS links,
   a package button on /weddings filling in the form).
7. Resubmit `/sitemap.xml` in Google Search Console (14 pages) and request
   indexing for the new pages: /about, /reviews, /service-area,
   /private-parties, /corporate-events, /asheville.
8. `refresh-reviews.php` and `assets/data/reviews.json` are included in the
   2.0 build, so the reviews job keeps working. `reviews-config.json` sits
   one folder above `public_html` and must not be touched.

## Positioning rules the owner set (apply to any new copy)

Voice and one guitar only; never claim to sound like a band; no backing
tracks; lead with "experienced and easy to work with"; receptions only when
small; not a DJ; never promise to learn a song (1-2 free for weddings with
notice, honest if it can't be done justice). Not a full-time musician, and
that stays off the site. Personal details, numbers and preferences are in
the memory file `user-reagan-leonard.md`.

## Reviews pipeline, in one paragraph

`refresh-reviews.php` runs monthly on Hostinger, asks Google for the rating,
total count and latest reviews, and writes `assets/data/reviews.json`.
`site.js` fetches that file on every page load and fills in the count, the
claim sentence and the quote cards. The HTML also holds a static copy of the
quotes for search engines; refresh it with `py tools/render-reviews.py`
before a deploy. Carousels marked `data-reviews="all"` (1.1 home, 2.0 home
and 2.0 /reviews) show every Google review automatically. The three-quote
blocks on other pages are hand-picked by id under `"featured"` and need a
person to add a new id, plus the event label, which Google does not provide.
