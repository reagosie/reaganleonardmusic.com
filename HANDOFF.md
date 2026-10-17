# Where this project stands (written 2026-10-17)

A short briefing so a new Claude Code session can pick up without re-reading
everything. Longer detail: README.md (how to edit and build), CHANGELOG.md
(what changed and why), deploy/google-reviews-setup.md (the reviews job).

## The two versions

- **Version 1.1** lives in `site/` and is **live** at reaganleonardmusic.com.
  Preview: `py tools/serve.py` → http://localhost:8080
- **Version 2.0** lives in `site-v2/` and is **not live**. It is a complete
  redesign, built by `py tools/v2/build.py` from `tools/v2/pages/*.html`.
  Preview: `py tools/serve.py --root site-v2 8082` → http://localhost:8082
  (port 8081 is taken by the owner's Expo app).

Never edit `site-v2/*.html` by hand; edit the page files in `tools/v2/pages/`
or `tools/v2/build.py`, then rebuild. After editing `site/assets/css/site.css`
or `site/assets/js/site.js` (version 1.1 only) run `py tools/stamp-assets.py`.
Never run `tools/generate-pages.py`.

## Goal for the next session

Finish the owner's feedback on version 2.0 and put 2.0 live the same day.

## Feedback so far (all applied, committed, not pushed)

The owner reviews the site page by page, like a client with a web developer.
He has reviewed **the home page only**. Rounds applied:

1. Buttons are soft champagne `#E9DCBE`, not gold. He may still switch to
   cream. Gold stays for small headings such as "SONG LIST" and footer titles.
2. Brand green is `#142E14` everywhere, hover `#275927` (same as 1.1).
3. Hero: his own tagline, plus a bold capitals line with a white map pin:
   "Based in Greer, SC. Serving the Carolinas, Georgia, and Tennessee."
4. His wording for "What I play", "Meet Reagan" and the three booking steps.
5. Promo reel is described as a studio recording, not live footage.
6. "250+ songs" everywhere; genre pills link to `/song-list?genre=country`.
7. Client logos scroll continuously in full colour on a white band, with
   Biltmore and The Omni Grove Park Inn added.

Positioning rules he set (apply to any new copy): voice and one guitar only,
no band comparison, no backing tracks, lead with "experienced and easy to
work with", receptions only when small, he is not a DJ, never promise to
learn a song. He is not a full-time musician and that stays off the site.
His personal details, numbers and preferences are in the memory file
`user-reagan-leonard.md`.

## Open items

1. **GCM logo.** Waiting on the owner to save Greer Community Ministries'
   logo into Downloads (gcminc.org blocks automated downloads with a
   captcha). Then add `logo-gcm.svg` to `tools/v2/logos/` and an entry in
   `LOGOS` in `tools/v2/build.py`.
2. **Reply time wording.** The home page now says he replies "that same day,
   usually within an hour". Other 2.0 pages still say "usually within a day".
   He has not said which he wants.
3. **Version 1.1 still says 248 songs.** Only 2.0 says "250+". Moot once 2.0
   is live.
4. **The reviews cron job may not be running.** The live
   `assets/data/reviews.json` was last written 2026-09-23 by hand. A monthly
   job set for the 1st should have rewritten it on 2026-10-01. Check hPanel →
   Advanced → Cron Jobs (command, schedule, last run, any email output).

## To put version 2.0 live

1. Finish the remaining feedback, rebuild, and run the checks:
   `py tools/v2/build.py`, `py tools/verify.py`, `node --check
   site-v2/assets/js/site.js`.
2. Rebuild `deploy/reaganleonardmusic-v2.0.zip` from `site-v2/` (the zip in
   the repo is from 2026-09-14 and is stale). Keep
   `deploy/reaganleonardmusic-v1.1.zip` as the way back.
3. Commit and push (the owner asks before every push; six commits are
   already waiting). Tag the release `v2.0`.
4. The owner uploads the zip in hPanel. Hostinger's File Manager will not
   extract into `public_html` directly: he extracts into a temp folder, moves
   the files, then deletes the temp folder and the zip. Watch for a leftover
   `assets.NNNN` folder from the previous upload; it is safe to delete once
   the live CSS matches the new file.
5. Delete the version 1.1 pages that no longer exist: `corporate.html`,
   `more-videos.html`, `preferred-vendors.html`. The 2.0 `.htaccess`
   redirects those addresses, so they must not sit there as real files.
6. Purge the CDN cache in hPanel, then check the live site (all 18 pages,
   the redirects, reviews.json, the version codes on the CSS and JS links).
7. Resubmit `/sitemap.xml` in Google Search Console (14 pages) and request
   indexing for the new pages: /about, /reviews, /service-area,
   /private-parties, /corporate-events, /asheville.
8. `refresh-reviews.php` and `assets/data/reviews.json` are included in the
   2.0 build, so the reviews job keeps working. `reviews-config.json` sits
   one folder above `public_html` and must not be touched.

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
