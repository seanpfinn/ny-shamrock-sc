# NY Shamrock SC: redesign proposal

[![NY Shamrock SC social preview: four floodlights switch on over a night pitch, the crest and the headline Under the lights since 1960 land, the June 2021 title-clinching scoreline counts to 5–0, the honors ticker scrolls and the mobile tab bar rises](og/og-preview.gif)](og/og-video.mp4)

<sub>Social preview video, 1200×630 at 60 fps. Click for the full-quality mp4.</sub>

A single-file concept homepage for **nyshamrocksc.com**, the website of NY Shamrock SC, an amateur soccer club founded in 1960 in Queens and a member of the Cosmopolitan Soccer League (PO Box 4051, Sunnyside, NY 11104). Replaces the current WordPress.com blog (Twenty Eleven theme, 2011).

## Concept

**Under the lights since 1960.** The club's best moment, the June 2021 CSL Division One title, was won on a Sunday night on Randall's Island under floodlights, with champagne on the turf. So the page opens in the dark: four floodlight rigs switch on one by one over the club's own photo of that night, the headline rises, and the final-whistle scoreline (Shamrocks 5, Greek Americans 0) lands beside it.

From there the page tells the story of a club that never had one permanent ground. Its set piece is **"A club that made the city its ground"**: a night map of Queens, Manhattan and the islands where a ball travels pitch to pitch, from the first game in Central Park in 1960 to Maurice Park, St Michael's, Sunnyside Gardens, Field 74 on Randall's Island, Roosevelt Island's Octagon and Gaelic Park in the Bronx. It plays a tour once when scrolled into view, then works by buttons with an `aria-live` readout.

The roll of honor becomes **"Every season, one square"**: one square per season since 1960–61, lit by how many trophies the club won that year, filterable by team, with the full text list by decade underneath.

**Page order:** floodlit hero → numbers band → find your team (tabs) → life at the Rocks (photos, the Robbie Walsh #14) → roll of honor → the Shamrocks year → pitches map → sponsor → FAQ → join form.

**Carried over from the live brand:** the shamrock shield crest (redrawn as vector from the masthead banner), the masthead's condensed capitals (Oswald, a close open match to its "NY SHAMROCK SC / QUEENS / FOUNDED 1960" lettering), the site's own near-black green `#08110a` (its `theme-color`), the kit green, and the club's own phrases ("the famous green of the Rocks", "Up the Rocks!", "RW ceathair déag").

## Audit summary (live site, December 2026)

1. **The site looks abandoned.** The newest post is from July 9, 2021 ("seeking first team coach for the 2021-22 season"); the committee list, schedules and Little Rocks dates are all 2019–2021. A new player or sponsor landing today can't tell whether the club still plays. → Lead with evergreen content (teams, honors, how to join) and date-gate time-bound posts.
2. **No way to answer "how do I join?"** The homepage is a reverse-chronological blog. There's no page listing the teams, their leagues, levels, training or who to contact; "Players" links to 2017 squad photos. → "Find your team" tabs and a join form, with chips in the hero.
3. **Search and sharing are bare.** Homepage: no meta description, no `og:image`, title is just "NY Shamrock SC" (no "Irish soccer club", "Queens"). Category pages fall back to WordPress's 200×200 `blank.jpg`. No structured data. → Full meta, OG video/image, `SportsTeam` + `FAQPage` JSON-LD.
4. **Key content is trapped in images.** The roll of honor is a single 1138×2500 JPEG; schedules, goalscorers, standings and the club constitution (9 JPEGs) are images too. None of it is searchable, selectable or readable by screen readers. → Honors as real text (this build), constitution as a PDF or page.
5. **Broken links.** Little Rocks schedule lines link to `https://0`, `https://2`… `https://17` (an auto-linker turned dates into links); Last Rock Standing uses `goo.gl` short links, which Google has shut down; one post's image is hot-linked from a private `mail.google.com` attachment; the Twitter sidebar widget no longer renders.
6. **Untitled posts and duplicate headings.** Several posts have empty titles (the committee post, squad posts, schedule posts), so the archive shows blank H1 links, and every page has the site title as an H1 above the post H1s.
7. **Sponsor masthead is one flat JPEG.** Seven sponsor logos are baked into the header image with no links or alt text naming them, and the sponsors page's alt text is a designer's local file path ("C:UsersKeithDropbox…"). → Sponsors as text with links, a sponsorship pack CTA.
8. **Typos and naming:** "Little Rock's Soccer Program", "post-aurgery", "John Duiddy", "Edwad Chris Uy", "May 31, 2019i", the `club-consitution` slug, and the club is "NY Shamrock SC", "Shamrocks Soccer Club" and "NEW YORK SHAMROCKS SOCCER CLUB" on the same page.
9. **Accessibility:** blank alt text on most photos, text in images, a WordPress.com subscribe bar over content on mobile, a 2011 theme that isn't built for phones.
10. **Hygiene/privacy (discuss, don't publish):** volunteers' personal phone numbers and payment details are spread across old posts, and a 2020 photo caption names a member's baby. Worth a tidy-up whichever way the site goes.

## What's in the redesign

- Utility strip (labeled `aside`) with the club email; sticky header with the crest, anchors and **Join the Rocks**; working mobile menu (focus moves in, Escape returns focus).
- **Floodlit hero:** the club's champagne photo, four CSS floodlight rigs that switch on in sequence, the headline, the 2021 final-score card, and "I want to play…" chips that open the matching team tab.
- Numbers band (years since 1960 computed from today's date; 7 adult teams; 2021 champions; 2014 Irish Government honor).
- **Find your team** tabs (`role=tablist`, arrows/Home/End, vertical on desktop, a swipe row on phones with `aria-orientation` switched): Firsts & Reserves, Shamrocks 1960, Over 30s, Legends, Shamrocks Green & White, Little Rocks. Each panel has league, facts and a scoreboard fact card; the panel area reserves its tallest state.
- **Life at the Rocks:** the club's own photos (2021 champions, Legends with the Gillen Cup, the 2017 kits, Shamrocks Green at the banquet, the six-a-side), plus the Robbie Walsh #14 "RW ceathair déag" tribute.
- **Roll of honor:** season grid + decade lists + team filters (`aria-pressed`), from the club's published roll and season reports through 2021.
- **The Shamrocks year:** six-a-side (August), holiday party (December), Last Rock Standing, awards banquet (June).
- **Pitches map** set piece, Riordan quote on field space.
- **Sponsor:** shirt placement diagram (no prices), sponsors as text, membership and payment options, sponsorship pack CTA.
- FAQ (six, mirrored exactly in `FAQPage` JSON-LD) and a join form that opens a pre-filled email to the club address.
- **Mobile tab bar** (≤980px): crest · Teams · Honors · Pitches · **Join** pill. It rises after the floodlights finish, stays visible through the footer (footer padded), and marks Teams, Honors or Pitches with scroll-spy (nothing at the hero).

## Spacing, type, accessibility & performance

- Spacing tokens 8/12/16/24/32/48/64px, section padding `clamp(64px,9vw,112px)`; `--lh-body:1.65`, `--lh-tight:1.06`, `--track-label:.12em`; `text-wrap: balance/pretty`.
- **Type:** Oswald 500–700 (display, after the masthead lettering), Literata italic 600 (accent words: low-contrast, sturdy at small sizes and on the dark sections), Public Sans 400–700 (body). No hairline faces. Minimums 16px body on phones, 13px eyebrows, 12px micro-labels.
- **Color:** lamp yellow `#ffe58f` is a fill with ink text or an accent on near-black; text green `#15623a` on cream; the Robbie Walsh card uses `#18703d` so white text passes.
- **axe-core (WCAG 2.2 AA + best practice): 0 violations at 1440 and 390.** Skip link, landmarks, heading order, focusable labeled swipe rows, 44px controls, focus rings swapped on dark sections.
- One `backdrop-filter` (header), one rAF-throttled scroll handler using `getBoundingClientRect()` (header, reveals, scroll-spy, map trigger), pre-tinted grain, no blend modes, only the font weights used. Hero photo uses WordPress size variants with `srcset` and a preload.
- **Load sequence:** header slides down → headline lines rise from padded masks → lede, CTAs, chips → floodlights switch on one by one as the photo brightens → score card springs in → tab bar rises last. Gated on `load` + `document.fonts.ready` + 250ms (4s fallback); reduced motion shows everything lit at once; without JS everything is visible.
- **Verified** at 1440, 390 and 360px: no page overflow, no console errors, tab bar visible at hero/mid-page/footer with and without reduced motion and hidden on desktop, one scroll-spy item per mapped section, tab keys working, no layout shift between team tabs.

## Notes before launch

- **Crest:** redrawn from the masthead banner (`cropped-shamrocks-website-masthead-banner-header-2019.jpg`). Replace with the club's master vector if it has one (`<symbol id="crest">`, `logo.svg`, `favicon.svg`, icons).
- **Photos** are hotlinked from the club's WordPress.com uploads. Move them to the new host at launch and confirm photographers' permission (Braden Ruddy, Kim Kirnan, Eoin Sweeney are credited on the old site).
- **OG video** uses an illustrated night pitch, not the hero photo (the photo couldn't be pulled into the build environment). Re-cut with the champagne photo once the original file is available.
- **Everything is from the club's own site or public coverage; no invented claims.** Confirm before launch: which teams are running this season (lineup shown is 2019–21); whether Little Rocks still runs; current home ground(s); current sponsors (from the masthead); the 2012 roll entry (partly obscured in the image); the "first game in Central Park as a rugby club" story (Irish Echo); the 2014 Irish Government honor (Wikipedia / Irish Times); whether the club is happy listing payment handles publicly.
- Committee names and personal phone numbers are deliberately left off; everything routes to NYShamrockSC@gmail.com.
- The join form is a demo that opens the visitor's email app. Wire it to a form service if the club prefers.

## Files

`index.html` · `logo.svg` · `favicon.svg` · `apple-touch-icon.png` · `icon-192.png` · `icon-512.png` · `site.webmanifest` · `og/og-video.mp4` · `og/og-image.jpg` · `og/og-preview.gif` · `og/og-video.html`

## Social preview & metadata

Live: https://ny-shamrock-sc.vercel.app

`og:url` and the canonical point at the deploy URL until launch, so Facebook and LinkedIn show this preview instead of re-scraping the old site. **At launch, find-and-replace the deploy URL with the real domain** in `index.html`, then run it through the Facebook Sharing Debugger.
