# Changes

## v2.0 (2026-09-14) — complete redesign, built in `site-v2/`, not deployed

A new site written from scratch, inspired by v1.1 but with new design, new
copy, new pages and a stronger search-engine setup. Preview it with
`py tools/serve.py --root site-v2 8082` → http://localhost:8082. The build
is `py tools/v2/build.py` (page bodies in `tools/v2/pages/`, shared shell
and data in `tools/v2/build.py`). Version 1.1 stays in `site/` untouched.

### Owner feedback round 1 (2026-09-17)
- Buttons: soft champagne (#E9DCBE) instead of gold; the small line over
  hero photos is soft white. Owner may still switch to cream.
- Home description uses the owner's own tagline ("From cocktail hour to
  upbeat rock 'n' roll, Reagan's savory voice…"). "One musician, a full
  sound" and every "sounds like a band" claim removed site-wide.
- Numbers: 400+ events, 17+ years (performing since 2009). Best of Zola 2024 kept.
- Positioning: easy to work with, professional, "once you book me, the music
  is taken care of". Voice and one guitar; compared to Jack Johnson, John
  Mayer, Jason Mraz, Amos Lee. Boot Barn grand openings named on the
  corporate page.
- About page rewritten with the owner's story (Stone Soup in Landrum,
  Clemson, RLM since 2021, Greer, Natalie and Beckett, climbing, CrossFit,
  Gateway City Church).
- New FAQs: "Can you play our reception, or do we need a DJ?" and "What
  happens during your breaks?" (same-style playlist). Song FAQ: one or two
  songs learned free for weddings, then a fee; never guaranteed.
- Removed claims the owner had not made: one event per day (the gig log
  shows two in a day), a looper pedal, a first-dance preview.

### Owner feedback, home page (2026-09-21)
- Brand green #142E14 everywhere (hover #275927), as in version 1.1.
- Hero: service-area line in bold spaced capitals with a white map pin.
- Owner's wording for "What I play", "Meet Reagan", and the three booking steps.
- Promo reel described correctly: a studio-recorded sampling of genres (it
  had been called live footage from real events, here and on /welcome).
- Song count shown as "250+" everywhere (SONG_CLAIM in build.py steps up in
  50s as the list grows). Genre pills on the home page open the song list
  with that genre already selected (/song-list?genre=country).
- Client logos scroll continuously again, full colour, on a white band.
  Added Biltmore (official wordmark, recoloured dark) and The Omni Grove
  Park Inn (official black logo). SVG logos live in tools/v2/logos/.

### Owner feedback, launch day (2026-10-17)
- Reply time: every page now says "the same day, usually within an hour"
  (the thank-you page says "I should reply the same day").
- Booking section beside every form rewritten in the owner's words: form,
  same-day reply (a call only if needed), itemized quote, then contract and
  deposit. The "How do I book you?" FAQ, the /pricing call to action and
  /service-area follow the same order. (Quotes on first
  contact only happen on The Bash, which the site does not describe.)
- "Prefer to text? Same number. Based in Greer, SC." is now "Feel free to
  text me at the number above if you prefer!"
- Greer Community Ministries logo added to the scrolling logos (PNG; the
  build now accepts PNG as well as SVG in tools/v2/logos/).
- /wedding-show-form removed; the address redirects to /welcome.
- Home and /welcome: the photo stretches so the photo and the green proof
  bar fill the first screen together. /welcome's "From $500" box is now
  "Best of Zola, 2024 award", like the home page.
- Home and /welcome share one top line and headline ("Live acoustic music
  for your wedding or event"); both reel buttons say "Watch promo reel".
- Home: sound-system line and Tyler Childers in the bio; "What my clients
  have told me"; service-area card wording (no-fee rule: within a 30-minute
  drive one way) and Gastonia, Shelby, Concord added to Charlotte.
- Cost FAQ (every page that shows it): "With a few exceptions,
  performances start at $500."
- Logo strip: heading "Brands I've partnered with" at full heading size;
  logos 110px tall (were 64px; an old phone rule had them at 34px).
- Space above and below every section cut by 25%, then 15% more, on all
  pages. Home: 56px between "Read all the reviews" and the logo heading.
- Weddings hero: shorter headline ("Live acoustic music for your wedding
  day") and a darker shade on the left of the photo behind the text
  (.hero--shade-left; Weddings only).
- Weddings: "(I am not a DJ!)". Each package's "Check my date" button
  jumps to the form and fills in Event Type = Wedding and Additional
  Details = the package name (JotForm prefill via the form address; field
  names typeA17 and requestingInformation, set in JF_PREFILL in site.js).
- Jumping to the booking form stops below the fixed header.
- Weddings: the form starts loading when the package cards come into view
  (a first click had landed on an empty box for ~8 s while JotForm loaded);
  every form box says "Loading the booking form…" until JotForm appears.
  Song ideas: owner's wording; And I Love Her and Baby, I'm Yours replace
  Ho Hey and Amazing Grace.
- Logo strip no longer pauses on hover; the "FAQ: How do I book you?"
  answer links "availability form" to the form.
- About: Tyler Childers in place of Johnny Cash.

### Owner feedback, pricing, corporate and power (2026-10-19 to 2026-10-22)
- Pricing: "Simple, upfront pricing" and the owner's intro. The four rates
  have gold capital headings (Minimum fee, Performance fees, Travel fees,
  Typical range) sized to the column; prices 32px (a CSS rule had shrunk
  them to 15px), descriptions 17px; owner's wording for each. "$500
  minimum". Worked examples: Charlotte "3 hours of music, 3.5 hour
  round-trip travel", about $1,000; Asheville "about 2.5 hour round-trip
  travel". The song-learning bullet removed from "What every booking comes
  with" (two rows of four).
- Corporate events: owner's wording for the intro, the solo-musician
  paragraph, the event types played, "people's conversations", "December
  dates go fast, so book early!", "My own sound system." Review not
  finished.
- Battery power: every "one outlet" line now adds that a portable battery
  is available for a small fee (owner's wording). The equipment and outdoor
  FAQ answers carry the owner's own battery wording (added by the owner and
  committed in 29a8dc4 by mistake under an unrelated message). Corporate events: logo
  heading matches the home page.
- 404 and thank-you pages: solid green header (white menu text was hard to
  read on cream), larger "404" and "Thank you" lines, smaller thank-you
  headline.

### Design
- New look: Fraunces (serif headlines) + Inter (text), cream / deep green /
  gold palette, full-bleed photo heroes with the header floating over them,
  rounded cards, a proof bar under the home hero, and a phone booking bar.
- Home page reviews (2026-09-14): a carousel of all 32 Google reviews with
  arrows (one card per click; swipe on a phone), same as version 1.1. The
  Reviews page still shows them all at once.
- Header on every page: Weddings · Corporate · Private Parties · Pricing ·
  Song List · Reviews · Photos & Videos · FAQ + "Check availability". The
  phone menu adds About, Where I Play and Contact.
- One booking form section (JotForm, trimmed) at the bottom of every page
  that sells something, with "what happens next" beside it.

### Pages (18)
- Home, Weddings (day timeline + packages + song ideas), **Corporate
  events** (new address, /corporate redirects), **Private parties** (new:
  rehearsal dinners, birthdays, anniversaries), Pricing (rates, packages,
  worked examples), Song list (248 songs, search, genre chips), **Reviews**
  (new: all 32 Google reviews), Photos & videos (all six videos on one
  page; /more-videos redirects), FAQ (12 answer-first questions), **About**
  (new), **Service area** (new: regions with drive times and travel
  estimates), Charlotte, **Asheville** (new), Contact, plus welcome,
  thank-you, wedding-show-form and 404. Preferred vendors is dropped
  (redirects to home).

### SEO and AEO
- Titles under 62 characters and descriptions under 165 on every page, one
  H1 per page, canonical links, Open Graph tags.
- Structured data on every page: the business (LocalBusiness +
  ProfessionalService, with area served as cities and a 400 km circle,
  services and price range, links to Google, Zola, The Bash, GigSalad and
  social profiles), Reagan as a Person, the website, the page, breadcrumbs;
  a Service on each service and city page; FAQPage on /faq. No self-serving
  review stars (Google penalises those).
- Answer-first paragraphs and question headings throughout, consistent facts
  (Greer SC, 15+ years, 300+ events, 32 reviews, 250 miles) on every page.
- sitemap.xml, robots.txt and .htaccess (with 301s from old addresses) are
  generated by the build.

### Shared with v1.1
- Photos, the reviews data file (`site/assets/data/reviews.json`) and the
  monthly `refresh-reviews.php` are copied from `site/` at build time, so
  both versions show the same reviews and count.

### Facts I inferred rather than copied (check these)
- "I play one event per day", "a signed booking holds the date", "I reply
  personally, usually within a day", the travel-cost estimates per region on
  /service-area and /pricing, and "most of my ceremonies are outdoors".

## v1.1 (2026-09-11) — first round of improvements, not yet deployed

Test locally with `py tools/serve.py`, then upload the contents of `site/`
(or `deploy/reaganleonardmusic-v1.1.zip`) to `public_html` and purge the
cache in hPanel. Ideas and reasoning are in [REDESIGN-IDEAS.md](REDESIGN-IDEAS.md).

### Every page
- **"Check availability" button** in the header on desktop, and a fixed bar
  at the bottom of the screen on phones (with a tap-to-call button). The
  buttons jump to the booking form on the same page when there is one, and
  go to /contact otherwise.
- **Menu**: Home · Weddings · Corporate · Pricing · Song List · Photos + Videos
  · FAQ. "Contact" moved off the desktop menu (the button replaces it); it is
  still in the phone menu and the page still exists.
- **Footer**: phone and email are tap-to-call / tap-to-email links; a line
  says "Based in Greer, SC. Serving Greenville, the Upstate and Charlotte."
- **Brand carousel** loops seamlessly instead of scrolling empty for most of
  each cycle.
- **Image descriptions** (alt text) filled in for the gallery photos and the
  brand logos.

### Home page
- New first screen: headline "Live acoustic music for weddings & events",
  your existing tagline, a proof line (300+ events · 15+ years · 32 five-star
  Google reviews · Serving the Upstate & Charlotte), and
  two buttons: "Check my availability" and "Watch me play" (scrolls to the
  promo reel). Same photo.
- **Reviews**: the Elfsight widget is replaced by a carousel of all 32
  five-star Google reviews (2026-09-14: was three quotes). Three cards show
  at a time on a computer, two on a tablet, one on a phone; arrows move one
  card at a time, and swiping works on a phone. The hand-picked quotes come first
  (Kelsey Herring, GCM, Rhonda Marchant). Each card links to the Google
  listing, and a line below links to all reviews on Google, Zola and The
  Bash. Weddings shows three wedding reviews (Courtney Bramlett, Katherine
  Holtzman, Morgan Mundell), Corporate three event reviews (GCM, Leighanne
  Howard, Jalyn Whitlock), and /charlotte two reviews from The Bash
  (Davidson, NC and Highlands, NC) plus the Pilettes. Long quotes are
  shortened with "…"; no words were changed.
- **Live review count** (2026-09-14): the number of Google reviews and the
  quotes are no longer typed into the pages. They come from
  `assets/data/reviews.json`, which `refresh-reviews.php` updates from
  Google once a month (Hostinger cron job; setup in
  `deploy/google-reviews-setup.md`). The pages say "N five-star Google
  reviews" while every review is 5 stars, and switch to "N Google reviews,
  4.9 average" by themselves if that ever changes. New reviews are stored
  but only shown once their id is added to `"featured"` in that file.
  `tools/scrape-google-reviews.py` pulls the full list from the public Maps
  listing when needed.
- Structured data added so Google can show the business details (name,
  phone, area served, price range).

### Weddings
- Below the four package cards: "How your wedding day goes with Reagan"
  (ceremony / cocktail hour / reception, what each package covers), the
  travel note, a "Check my availability" button, two reviews, and four
  common questions with a link to the FAQ page.

### Corporate
- Two reviews (Meals on Wheels gala, a Greenville company party) and a
  "Check my availability" button under the intro.

### Song list (now public)
- Listed in the menu and the sitemap (it was hidden and marked "do not
  index"). A search box that filters as you type, jump links to each genre,
  and a "can't find it? ask me" note.
- 2026-09-14: replaced with the updated list from "Full Song List.pdf":
  248 songs in ten genres (Folk is back, Worship Songs added). The genre
  pills now filter the list instead of jumping to a section; several can be
  selected at once, a "Clear filters" button appears when any is selected,
  and the search box has its own clear button in the site's colours.
- The songs live in `tools/song-list.json`; `py tools/render-song-list.py`
  writes them into the page.

### Service area wording (2026-09-14)
- Footer on every page: "Based in Greer, SC. Serving all of Upstate SC,
  Western NC, Charlotte, North GA, and East TN." Home page proof line,
  structured data, weddings FAQ excerpt and the FAQ answer say the same
  area, within about 250 miles of Greer. (The old FAQ said 500 miles.)

### Wording (2026-09-14)
- All six FAQ answers are written in the first person ("My minimum
  performance fee…", "I play all sorts of events…").
- Wherever the site talks about learning a requested song (FAQ, weddings
  "Can you play our song?", Charlotte page) it now says: "I can probably
  learn it but if I don't think I can do it justice, I will be honest and
  straightforward with you about that."
- Charlotte page reworded in Reagan's own words (sound system and
  microphone, detailed invoice with travel fees, deposit and contract secure
  the date, wedding packages, growing song list).

### New: /charlotte
- A page for Charlotte-area work: what you bring, how travel is priced,
  links to packages and the song list, two reviews from North Carolina
  clients, and the booking form. Linked from the footer and in the sitemap.

### /welcome (ad landing page)
- Rebuilt with the new components: headline, proof line, "Check
  availability" button, the three reviews, the promo reel, and the booking
  form (JotForm's banner trimmed here too). Still "do not index".

### FAQ
- Structured data for the six questions, so Google can show them under the
  search result.

### Tools
- Style and script links carry a version code (`site.css?v=…`), written by
  `py tools/stamp-assets.py` after any edit to `site.css` or `site.js`.
  Without it, browsers and the Hostinger CDN could show a new page with a
  style sheet saved up to a month earlier, and the page would look broken.
  The local preview server (`tools/serve.py`) also tells browsers not to
  keep saved copies at all.
- `tools/render-reviews.py` fills the home page carousel with every Google
  review (`data-reviews="all"`) and the other pages with their featured
  quotes.
- `tools/verify.py` now checks SEO tags and links only; add `--full` for the
  old 1:1 text comparison with the archived site (no longer expected to pass).
- `tools/sync-shell.py` knows about /charlotte.
- `tools/generate-pages.py` is the one-time migration and will NOT reproduce
  these changes; do not run it again.

### Not changed, on purpose
- The booking form keeps all its fields and stays on JotForm (your call).
- The preferred-vendors page stays hidden.
- No Atlanta page.

## v1.0 (2026-09-10) — live
1:1 rebuild of the builder site as plain files. See [BUILD-REPORT.md](BUILD-REPORT.md).
