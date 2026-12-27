# SEO changelog

Newest first. One entry per piece of work, with the reasoning, so a decision can
be revisited without re-deriving it.

---

## 2026-12-27 - Bring Your Playlists: the playlist feature is free, under our own name

The feature that lets guests and staff pick songs from their own Spotify playlists is now part of
song requests at no extra cost, not a paid add-on, and goes by our own name. Spotify's Developer
Policy rules out selling access to a feature built on its platform, putting its trade marks in the
name of a product or page, implying any tie-in, and using its logo as decoration. The site did all four.

- **/spotify-integration/ is now /bring-your-playlists/**, called Bring Your Playlists, with an
  ordinary icon. The old address forwards to it (noindex, out of the sitemap). The page says what the
  apps do today: guests in the eJukebox Request app and staff in the eJukebox Admin app, each signing
  in to their own Spotify account; only the venue's songs are listed; nothing plays from Spotify;
  signing out deletes the sign-in. It doesn't promise that every Spotify account works. The old
  feature video is off the pages, because it names and sells the add-on.
- **pricing.yml:** the `spotify` add-on is gone and Bring Your Playlists is an included item for Core
  and Complete, so /pricing, /wholesale, /products.html and pricing.json (the Admin app's price
  sheet) carry no Spotify item. Complete's points no longer name Spotify.
- **Menus, cards and the contact form** use the new name and icon: features.yml, song requests,
  Playing Across the Country, song previews, full package, contact and the pre-tick map in
  pricing-menu-assets. The Request app's list in apps.yml too.
- **llms.txt** says the same: no Spotify add-on or Complete item, and the feature line, its FAQ and
  the search terms rewritten.
- **why-us** keeps its licensing comparison but loses the Spotify logo from its heading.
- Lines that explain why a personal Spotify account can't play in a business stay. That is Spotify's
  own terms, said in running text, not their name on our product.

---

## 2026-12-24 - Pubs page: the one page for "background music for pubs"

This is the page a pub looking for "background music for pubs" should land on. It never said
"background music" in its title or heading, and no other page linked to it from its text, so search
engines had little reason to pick it over the nightclubs or why-us pages. The figures are in the
monthly report, not here - this repo is public.

- **music-for-pubs-bars** now leads with the phrase in the title, description, H1, intro and hero
  alt text. Two new questions - what background music suits a pub, and can I play Spotify in my
  pub - and the licence answer links to OneMusic's own fee page. Requests are written as the
  venue's choice.
- **Links to it from body text** on nightclubs, irish-pub-music, why-us2, music-for-hotels,
  automated-jukebox-system and the home page, all saying "background music for pubs".
- **/big-screen.html forwards to /in-venue-screens/.** The old page was merged into it on 25 Aug
  and its address had been a 404 since.
- **llms.txt:** the pubs line says the same as the page.
- **ejukebox.music** kept its title - it is set up to answer hospitality searches in its own right -
  and gained a link to this page.

---

## 2026-12-04 - Admin app: the first sign-in video leads /admin-app/

Marc, Fri 4 Dec: put the new first sign-in video "at the very top" of /admin-app/, ready to
play with a big play button, the two store links straight under it, live straight away.

- **The hero is now the video.** Its poster (`assets/images/videos/admin-sign-in-video-ejukebox.webp`,
  the video's title slide, 1280x720, 28KB) fills the hero's first column, with the store badges
  straight under it and three short lines: sign in with Google, Microsoft or Apple, using the
  email and password you already use; the first sign-in sends a request to the venue's manager
  and to eJukebox, who approve it as Administrator or User; and the step people miss, Ask to be
  added in the Almost there box. The headline sits beside it on desktop and follows it on a
  phone, where the video is the first thing under the menu and the badges sit side by side.
- **Play.** A big round button sits under the poster's title rather than over it (a dead-centre
  button covered the word "app"). A click or tap anywhere on the poster starts it with sound,
  with the browser's own controls from then on. File: `websiteblobs/howto/eJukebox-Admin-App-First-Sign-In.mp4`
  (4:42, 24MB, moov at the front). A re-cut goes in the button's `data-src`.
- **Kept out of video search.** It is a how-to, and Ben (ITV Systems) asked in June to keep
  how-to videos unindexed. No `data-vid` marker, so no VideoObject; not in llms.txt or the
  sitemap's images; and the page carries only the poster - the video element is made when
  someone presses play, so there is no `<video>` for a crawler to index and nothing downloads
  until then.
- **The Music menu fan** (what's queued, the Music menu, the remote) moved from the hero to just
  under the Friday-night story, captioned like the Voice and Screen fans.
- **Seeking in Chrome - fixed Sat 5 Dec, outside the site.** In Chrome, Edge and Android you
  could not skip ahead in this or any of our videos. The storage account answered at its default
  service version, 2009-09-19, so Chrome's open-ended range request got the whole file (200, no
  Accept-Ranges), and Chrome treated the video as a live stream (seekable 0-0, so a seek
  restarted it). Checked in Chromium Fri 4 Dec. Marc said yes, and the New Player Setup chat
  set `ejukebox01`'s default service version to 2021-08-06. Open-ended ranges now get 206 with
  Accept-Ranges, and seeking works. A browser that played a video in the day before may keep
  the old answer in its cache until it expires or a hard refresh.
- Sitemap lastmod 2026-12-04.

---

## 2026-11-24 - Davistown RSL testimonial

Ian Roberts, General Manager of Davistown RSL Club, emailed Marc a testimonial on Tue 24 Nov
(1:58pm), answering our ask of Thu 12 Nov, which asked to share it with his name and the club's
and to put it on the website. Marc confirmed the OK for the website the same day.

- **`_data/testimonials.yml`:** new `davistown-rsl` entry, his words exactly (curly apostrophes
  straightened to match the others). Credited "General Manager, Davistown RSL Club, Central
  Coast NSW" - the suburb would have said Davistown twice.
- **Shown wherever the other testimonials are:**
  - **/ (homepage):** Ian and Samantha side by side, Diana F. full width underneath. Three in
    one row wrapped two plus one below about 1000px and left Diana stranded.
  - **/people-love-ejukebox.html:** beside Diana F., Ian's the wider card (`tm-row-lead`).
  - **/why-us2.html:** beside Peak's card, under "What venues tell us" (was "What a venue told
    us"). A page-scoped rule keeps the pair as close to the heading as the single card was.
  - **/music-for-rsl-clubs/:** `testimonial: davistown-rsl` - the venue layout shows it under
    the three benefits, as Peak's does on /music-for-gyms/.
- **Companions:** llms.txt's Testimonials and RSL clubs lines name Davistown. No schema: the
  testimonial rule is no Review or AggregateRating markup (`_seo/structured-data.md`). Sitemap
  lastmod 2026-11-24 for the four pages.

---

## 2026-11-23 - Sunset photo off two more pages; fifteen seconds

Marc said yes to swapping the sunset silhouettes (`party-crowd-sunset.jpg`) on the two other
pages that still carried it. It is now on no page.

- **/why-us2.html (Why Choose Us, in the menu and footer):** it was the hero. File 4 of our set,
  a woman laughing and dancing at a sunny bar, now fills it as a `<picture>` like the feature
  heroes: a `-tall` crop beside the copy from 821px up (880x1080, 55KB), the wide crop on
  phones (1200w and 760w, 41KB and 23KB). Page-scoped `wu-hero-img` framing.
- **/people-love-ejukebox.html:** file 30, a crowd dancing on a big night out, under the
  existing caption "Real rooms, every night of the week." 1600w and 960w, 73KB and 39KB.
- **/in-venue-screens/:** the story now says "Fifteen seconds later it is up on the wall",
  matching the heading and the intro (Marc: 15 seconds is right). It said twenty.
  Functions & Events' "Checked and live in 8 seconds" counts from the send, so it still fits.

---

## 2026-11-23 - Unrelated photos off four pages

Marc, Mon 23 Nov: four pages carried photos that had nothing to do with them - a DJ on
/functions-events/ and beside the player on /behind-the-scenes.html, and a phone snapping a
street, a phone filming a concert and silhouettes at sunset on /ejukebox-request-portal.html
and /in-venue-screens/. The Request caption, "The people who never ask for a song finally
do.", didn't make sense either.

- **Functions & Events:** the DJ is out (eJukebox is the function's music, so a DJ says the
  wrong thing). In its place is file 32 of our photo set, friends in party dresses dancing.
  900w and 480w, 46KB and 20KB.
- **Behind the Scenes:** the DJ deck beside "A small player that does a big job" is now file
  1, a pub corner with leather booths and copper lights. 1100w and 640w, 73KB and 36KB. A
  photo of the player itself would be better still, with the maker's name out of shot.
- **Song Requests and In-Venue Screens:** the stock band is off both pages. Marc will supply
  grabs of real requests coming in (Apple Watch, iPhone) for the Request page. Real photos of
  the screens at Club Buffalo would do the same job for In-Venue Screens.
- `dj-at-work`, `dance-club`, `smartphone-photo` and `concert-phone` are now on no page.
  `party-crowd-sunset` is still on /people-love-ejukebox.html and /why-us2.html.
- Sitemap: new lastmod on all four, and image entries for the two new photos.
- File 1's watermark sits bottom right, not bottom left (file 2's too), so check each photo
  in the set before cropping. Crops are in `image-credits.md`.

---

## 2026-11-23 - Reindex requested in Google and Bing

Marc asked Google Search Console and Bing Webmaster Tools to reindex ejukebox.com.au on Mon 23
Nov, after the day's three changes below (the Digital Jukebox photos, the site-wide alt text
and the sharper feature heroes). Use that date as the start line when measuring image search
and the pages changed that day; allow about four weeks.

---

## 2026-11-23 - Sharp heroes on three feature pages

/music-channels/, /song-previews/ and /playing-across-the-country/ served a wide crop into the
hero box, which is portrait beside the copy from 821px up. A width-based `srcset` picked the
760w file at 1440 wide and `object-fit:cover` stretched it about 1.45x (measured on
/song-previews/), more on a high-density screen.

- Each hero is now a `<picture>`, as on /automated-jukebox-system.html: a `-tall` crop from
  821px up, the wide files below. At 1440, 1100 and 900 wide the browser now scales each photo
  down (0.54-0.98), so nothing is stretched. Page-scoped `mc-`, `sp-` and `pc-hero-img` rules
  keep each subject clear of the copy's dark fade on desktop and keep the phone framing as it
  was. The `sizes` now describe the phone strip, the only place the wide files show.
- The Song Previews and Playing Across the Country wide crops are cut again: the 3 Nov crops
  had caught the top of the watermark's waveform, bottom left. Music Channels' was clean.
- The Music Channels tall crop stops above the ashtray on the table.
- New files 31-44KB; the re-cut wide ones are 16-45KB.

---

## 2026-11-23 - Alt text: brand, place and keyword on every photo

Marc, Mon 23 Nov: look at all the alt tags and make sure each has "a little bit of branding a
little bit of Geo location a little bit of keywords ... without stuffing", using the keywords
we have research on and the theme of each page.

- **57 photo alts on the 36 indexable pages** (31 files). Each still says what the photo
  shows, then works in eJukebox, a place and the page's keyword: the venue pages' "music for
  <venue>, Australia", "digital jukebox", "in-store radio", "OneMusic licence", "song
  requests", "guest photo wall". The keywords come from the master keyword list
  (Website/Corporate Website/Keywords, July 2026), the Search Console download of Thu 15 Oct
  and `functions-events.md`.
- **No stuffing.** A page with one photo gets all three; a page with several shares them out,
  and no phrase repeats on a page. 49 of the 57 name eJukebox and 40 name Australia.
- **The place goes on the service** ("for Australian cafés", "across Australia"), never on where
  a stock photo was taken. The one named place is the Mercantile Hotel in The Rocks, which is
  what that photo shows.
- **/BenefitsofMusic.html's four graphics are OneMusic's research** (each links to a OneMusic
  PDF), so they credit OneMusic, not us. Three described something else - the "wine" one shows
  louder music lifting drinks from 2.6 to 3.4 - and now say what they show.
- **Licensing alts keep to the OneMusic claim rules:** a lower tier for the retail shop, and the
  authorised representative for the pub only.
- App screens were already branded; one says "trending across Australia" for "nationwide".
  Logos and store badges are unchanged.

---

## 2026-11-23 - Digital Jukebox page: our own photos, cropped and compressed

Marc flagged on Thu 15 Oct that the page's photos did not match it - the hero was a DJ on
turntables beside "No DJ, no jukebox cabinet". On Mon 23 Nov he picked replacements from
Alysia's 15 Oct photo set: 34 for the hero, 29 in place of the nightclub dance floor, 28 in
place of the beach at sunset, and the bartenders kept.

- **Hero as a `<picture>`.** The photo box is portrait beside the copy on desktop (about
  512x669) and a wide strip on phones and tablets (343x230 on a phone), so one crop cannot
  suit both. Desktop gets a tall crop (575x735); 820px and below get a wide one (1440 and
  960). `.aj-hero-img` frames it at 72% on desktop, which keeps her face clear of the copy's
  fade down to 821px, and at 50% on phones, where the whole group shows.
- **Strip in two widths.** `photo-band.html` now takes `srcset`, `srcset2` and `srcset3` (and
  `pos2`, `pos3`) and sets `sizes` itself; pages that pass none render exactly as before. The
  big photo is cut near 3:2 and the two small ones near 1.84:1, the shape of their boxes, so
  the browser's choice of width is the right one.
- **Weight.** The four photos were about 920KB of JPG. Now about 130KB on a desktop, 185KB on
  a phone and 255KB on a high-density phone, every file under 100KB.
- **Alt text** rewritten for all four: each describes the scene and, at Marc's request, works
  in the brand - "to eJukebox music", "requesting a song on eJukebox". `hero_image:` makes the
  new hero the page's `primaryImageOfPage`, and the sitemap lists the four photos.
- No llms.txt change: no facts changed. Provenance is in `image-credits.md`.

---

## 2026-11-13 - No prices on any public page; /pricing kept from crawlers

Marc, Fri 13 Nov: "remove the pricing from everywhere we have listed it", and keep /pricing - the
page we send venues - away from bots, without changing how it works.

- **Copy without prices.** The cost answers on the home page, /music-channels/ and six venue
  pages (cafes, hotels, pubs and bars, retail, RSL clubs, salons and spas) now say what the price
  depends on and how to get one; none uses the `${core}` tokens any more. The three plan cards
  and the zones row on /background-music-for-business/ follow `public_prices`, as the plans page
  does. llms.txt drops every figure (twelve lines) and says pricing is per venue and not
  published. The hidden /full-package.html lost its figures too.
- **Three videos held back.** Solo - Streams To Your Device ($49 a month), Two Zones Included
  ($39 a zone) and On-Site Player ("typically under $500 + GST") say the price and show it on
  their title slide. `video_shows_price: true` in `pricing.yml` keeps them off every public page
  while `public_prices` is false: `feature-video.html` renders nothing, the venue layout drops
  its video section, Behind the Scenes drops its "player and zones" section, the business music
  page shows only the one-area Solo video, and the plans page cards lose their Watch button.
  /pricing and /wholesale still play them. Delete the flag once a video is re-recorded.
- **A guard.** `_seo/audit.py` now flags any whole-dollar figure on an indexable page (text,
  title, description or JSON-LD) or in llms.txt while `public_prices` is false. Figures with
  cents are OneMusic fees and research numbers; the referral pages are allowed.
- **/pricing and /wholesale.** robots.txt now disallows both (and /pricing.json, by prefix) in
  every crawler group - a crawler that finds its own name reads only that group. /pricing has
  been noindex since 16 Jul 2026, so nothing is left in Google to strand. /pricing's script data
  is now retail-only: the 15 wholesale figures it carried in its source are gone, with no change
  to what the page shows or how it adds up ($169, +$29 Spotify, +$39 a zone, checked).
  /wholesale keeps them. Both pages read word for word as before.
- **Menu at 1024px.** In the scrolled bar the full menu needs a window 1035px wide, so on an
  iPad on its side Free Trial dropped onto a second row. The phone menu now takes over from
  768px to 1065px (it was 768px to 879px). The two padding rules meant to narrow the menu lose
  to the theme's link styles and never did.

Still open: the GitHub repo is public, so `_data/pricing.yml` - every retail and wholesale
figure - is readable there (open-items.md).

---

## 2026-11-08 - No prices on the public plans page; a video for every feature

Marc, Sun 8 Nov: take /pricing and /wholesale out of every menu but keep them live and
unindexed, and don't change them. Keep /products.html with all its plans and products, but no
prices - wherever a price was, a "Contact us" that goes to the contact form. And every page under
the Jukebox Features menu should carry the plans-page video for each feature it covers.

- **/pricing and /wholesale are untouched.** Neither was in any menu (the only link to one was
  the unshipped TV draft); both are noindex and out of the sitemap. Their page text is word for
  word what it was - only the site menu around them changed (below). They share the plans-page
  code, so they also pick up the two phone fixes at the end of this entry.
- **One switch: `public_prices: false` in `_data/pricing.yml`.** It drives the public mode of
  `_includes/pricing-menu.html`, the plans-page script, the contact form's plan cards and the
  structured data. `true` puts every price back. /pricing, /wholesale and /pricing.json (the
  Admin app) ignore it.
- **/products.html with the switch off.** Each plan says "Contact us for pricing", each add-on
  "Contact us", the player and touchscreen "quoted for your venue - contact us", and the package
  bar's button "Contact us for pricing". Every one of those links opens /contact/ with the
  package already ticked: plan, zones, add-ons, and a message naming the package. The page's
  script now carries **no retail or wholesale figures at all** - until today the live page held
  every wholesale rate in its source. The schema describes the three
  plans as Services, with no price on any offer.
- **/contact/.** The plan cards show each plan's tagline instead of a price, and the form fills
  itself in from the link (`plan`, `zones`, `feature`, `package`).
- **Menu and buttons.** "Pricing" is now "Plans", "All Plans & Pricing" is "All Plans", and the
  "See plans & pricing" buttons (26 files) read "See the plans".
- **Feature videos, consistent across the Jukebox Features menu.** Each page now shows the
  plans-page video for every feature it describes, with the video's own title-slide poster:
  Digital Jukebox 2 -> 5 videos, Song Requests 3 -> 8 (trending, dedications, photo wall,
  Spotify, request screen), Functions & Events 2 -> 4 (dedications, AI song search). Voice
  Announcements, Live Microphone and Spotify Integration swapped their stock-photo posters for
  the title slides, and Behind the Scenes got a heading over its videos. An odd video out now
  sits centred at half width instead of alone on the left.
- **Phone fixes on the plans pages.** The hint boxes no longer split a bold word into a column
  of its own, and each step's grey aside drops under the step title instead of squeezing it.
- `last_reviewed` and the sitemap date moved to 2026-11-08 on the nine pages whose content
  changed.

Prices still shown elsewhere are listed in open-items.md for Marc to decide on.

---

## 2026-11-04 - Tidy-up pass: tags that wrap, phone and tablet layouts, OneMusic wording

Marc spotted the orange hardware tag running off the edge of the add-on cards on /products.html
(and /pricing, /wholesale). It was `white-space:nowrap`; it now wraps inside the card at every
width. Then a check of every page at eleven widths, 340px to 1440px, for any text outside its box
and any page that scrolls sideways. It found and fixed:

- **The Voice Suite saving line** ("Saves $19/mo compared with...") on the pricing pages, on a
  small phone - its column could not shrink.
- **/free-trial.html** scrolled sideways on a 360px phone - the form grid was sizing to its content.
- **Venue page headlines on phones.** The theme pins every `#main-content h1` at 40px with
  `!important`, so the hero's own sizing never applied, and "Accommodation" was clipped on
  /music-for-hotels/. Phones now get 32px (28px under 380px); desktop is unchanged.
- **The top menu between 768px and 880px** broke onto two rows. The phone menu takes over there now.

Copy that read wrong:

- **OneMusic licence admin is pubs only.** The site said "for pubs and clubs we can collect and
  pay it" in 27 places. Per the tracker (Shane Carroll, Mar 2026) and llms.txt, we act as the
  authorised representative on a pub's licence; clubs are not covered. Aligned everywhere,
  including the pricing data, the comparison table and the venue layout. The clubs page now says
  the club pays OneMusic itself.
- **The pricing menu:** the videos are about a minute, not 30 seconds; they are feature guides, not
  "the real system"; Complete has every screen feature, not "both screens"; the touchscreen is
  for the request screen only (the slideshow and photo wall use a TV you have); and the base
  product no longer says "not streamed down from the cloud", which contradicted llms.txt.
- `/controller-app.html` now redirects to /admin-app/ (the Controller app is gone from the stores).
- Home page: "medical center" and "ambiance" (US spelling) rewritten; a doubled word on the
  hidden Bells Hotel page.
- llms.txt: the Complete line names all three screen features, and the old trading-name note is
  gone (Marc, 29 Oct: do not mention it).

---

## 2026-11-03 - Every feature video on the site; music channels and song previews pages

Marc uploaded twelve new feature videos to the `ejukebox01` storage account
(`websiteblobs/features/`, 3 Nov). They are the twelve features that had no video, so every
tile on /products.html, /pricing and /wholesale now plays one - no more "Video coming soon".
`pricing.yml` holds each file name (spaces as `%20`, because the Admin app opens
`video_base + video` as a link), plus `video_secs` and `video_date` for the schema.

- **Videos across the site, not just the pricing menu.** `_includes/feature-video.html` now
  defaults to a poster grabbed from the video's own title slide (`assets/images/videos/`,
  1280x720 WebP, 30-70KB), shows the running time, and carries its own styles, so it works on
  any page. Videos went onto the feature pages they explain (song requests, admin app,
  screens, functions, licensing, behind the scenes, digital jukebox, background music for
  business, home), and every venue page gets one chosen for that kind of room
  (`feature_video:` in front matter, rendered by `venue.html`).
- **Two new pages, as Marc asked.** /music-channels/ - the music itself: the four channels,
  how they are programmed and refreshed, dayparting, the sound, clean and licensed, staff
  control - with the channels, sound and licensing videos. /song-previews/ - hear it before
  you request it, with AI Song Search alongside, because guests use the two together.
- **/playing-across-the-country/ rebuilt** in the house style around its video. Its song
  previews half moved to /song-previews/.
- **/in-venue-screens/** lost its last two old-style sections (Photo Slideshow Display,
  Interactive Request Screen); both now sit beside their videos.
- **VideoObject schema, generated.** `schema.html` finds every `data-vid` marker in the page
  and writes a VideoObject from `pricing.yml`, and the WebPage lists them. Switch:
  `video_schema` in `pricing.yml` - on, because the videos already play on public pages; Ben
  (ITV Systems) asked in June to keep how-to videos unindexed, so it is one line to turn off.
- **Menus:** Our Music Channels under Music for Your Venue; Song Previews and Playing Across
  the Country under Jukebox Features (`features.yml`), so the footer and phone menu follow.
- **Fixed on the way:** /products.html scrolled sideways on a 375px phone - the long hardware
  tag on the add-on cards would not wrap and held the column 61px too wide. That bug was
  already live; it had nothing to do with the videos.
- **Videos checked against their scripts** (speaker notes in `Marketing/eJukebox/2026/v4`).
  Two need Marc - see `open-items.md`: the Licensed and Family-Friendly voiceover's stale
  OneMusic figure, and the Guest Photo Wall slide's request screen line.

---

## 2026-10-19 - llms.txt rebuilt; YouTube and the agile line on the site

`llms.txt` replaced with the version built on 19 Oct (`Claude Project/llms.txt` in the eJukebox
library): checked edits of the live file - 49 questions in four groups, a Channels section
(Channels with a capital C), banned tracks and volume caps, OneMusic's supplier listing, the
Ryde location and brand variants, and the OneMusic collection wording cut back to OneMusic's
Mar 2026 terms (authorised representative for pubs; nothing for clubs).

- **Diffed first.** The repo matched the live file, so nothing unpublished was at risk. Every
  15 Oct edit carried over; only two repo lines went, both deliberately - the full-package.html
  link (back once that page sells Core and Complete) and the old WhisperScape note (now the
  supplier listing). All 40 ejukebox.com.au links in the file resolve.
- **The site now says what llms.txt says:** /licensing.html names YouTube with Spotify, Apple
  Music and Amazon Music, and /why-us.html carries the agile-and-Australian line.
- **Still to align** (tracker): the site's "collect and pay for pubs and clubs" wording against
  the file's narrower OneMusic terms, and /why-us.html's "Why Not Spotify?" section. That page
  is still noindex pending Marc's review.

---

## 2026-10-15 - Demo streams: show the two that play

Tested Thu 15 Oct: `listen2.ejukebox.net/one` (Hits) and `/four` (Country) stream;
`/two` (Smooth) and `/three` (Rock) return 404. /stream-us.html showed Smooth as a dead
player and hid Hits, which is streaming again. It now shows Hits and Country; Smooth joins
Rock behind a comment, with a note on how to bring each back. The description no longer
names channels, and llms.txt lists only the two live streams. Marc to fix `/two` and
`/three` on the stream server (A-List).

---

## 2026-10-15 - Top menu: Jukebox Features, and the buttons beside the logo

Marc's call. The menu now reads **Music for Your Venue · Jukebox Features · Pricing · Music
Licensing · eJukebox Apps**. "Jukebox" is the product's identity and the big search term
(~3,600/mo); it now heads the features menu on every page, and the label links to the
Digital Jukebox page.

- **Jukebox Features** lists Digital Jukebox, Song Requests, Jukebox for Functions & Events,
  Photo Wall & Screens, Voice & Announcements, Live Microphone, Spotify Integration and
  Behind the Scenes. The footer column follows ("Jukebox features").
- **Why eJukebox** left the top row. Why Choose Us, Testimonials, Listen to Demos and Contact
  keep their links in the footer and the mobile menu.
- **Contact and Free Trial close the menu row**, where Free Trial always sat. A first try put
  them, with a Download Apps button, on the logo row; Marc preferred them in line with the
  menu, and Download Apps went - the eJukebox Apps menu already covers it. Below 1240px the
  menu tightens so it stays on one line on small laptops, and the eJukebox Apps dropdown
  opens leftwards so it never hangs off the edge of the screen.
- **The functions page is "Jukebox Your Event"** - new title, H1 and lead; the photo wall,
  logo branding and sharing to Instagram and Facebook in the first lines.
- **"Jukebox hire" is not in the menu.** ~1,300/mo search it, but they want a machine
  delivered to a party. Marc wants a one-off hire service; it gets a page once its price and
  inclusions are decided, not before.
- **ejukebox.com.au owns functions and the photo wall** (Marc's decision, closing the open
  question in open-items.md). ejukebox.tv's matching pages should point here.

---

## 2026-10-15 - New venue page: RSL and community clubs

/music-for-rsl-clubs/ - RSL, leagues, bowling, golf, tennis, sailing, surf and workers clubs.
Search volume is small ("music for rsl club" registers nothing), so the page earns its keep as
the place club customers' own write-ups and AV partners link to, and as the answer AI
assistants give for club music. Two clubs signed in Sep-Oct 2026, both multi-zone.

- **Not "music for clubs".** That 210/mo term is dance-club intent and stays with
  /music-for-nightclubs/, which now carries a spotlight pointing registered clubs here. Title,
  H1 and slug lead with RSL; leagues and bowling are in the title, the rest in the copy.
- **Zones and the AV contractor up front:** bistro, bar, gaming room, function room, deck
  and greens; one player drives up to four zones; the club's AV contractor runs one audio lead
  per zone. "Gaming room", never "pokies", and no gaming machines in any photo.
- **Licensing is exact.** Registered clubs pay OneMusic per member with Digital Copy/Delivery
  already included, so switching saves a club nothing - and a club on ClubMUSIC or radio only
  is on a reduced rate a full commercial service would end (strategy doc 3.6, verified against
  OneMusic's clubs card 2 Sep 2026; no OneMusic figures published). The venue layout gained a
  `licensing_note:` override so the pub-and-shop saving paragraph never shows on this page.
- **Linked from:** the venue menus, footer and every venue page's list (via venues.yml), the
  nightclubs spotlight, the custom radio card on /products.html, the Registered clubs card on
  /licensing.html, llms.txt (venue list and the RSL answer) and the sitemap.
- **Schema:** Service + FAQPage (8 questions) from the venue layout; about RSL, lawn bowls,
  community clubs and the Ode of Remembrance (new topics.yml entries, each checked).
- **The 6pm Ode, two ways** (confirmed Thu 15 Oct): scheduled every evening with Scheduled
  Announcements, or built into the club's own custom station with the minute's silence.
- **Photos** from Alysia's set (Website/Images/eJukeboxImages): 20, the glass-walled bistro, as
  the banner (AVIF 81KB, JPG fallback); 18, 10 and 22 - the greens, a function table, the
  bistro buffet - as a photo strip, which the venue layout now offers as `photo_band:`. Every
  crop clears the eJukebox watermark in the originals. 17 (slouch hat with the Rising Sun
  badge) was left out: it is a protected Defence emblem and advertising use needs permission.

---

## 2026-10-15 - Spotify no longer singled out; clubs licensing made exact

Marc wasn't comfortable with copy that singles Spotify out ("why personal Spotify costs a
business twice"). Search Console backs the change: 32 Spotify queries in six months gave
about 200 impressions and no clicks.

- **The rule now:** a warning about personal streaming names the category - "a personal
  streaming account". Where a question mirrors what people search, Spotify sits alongside
  Apple Music ("Can I play Spotify or Apple Music in my business?"), never alone. The Spotify
  Integration feature is untouched.
- **Licensing page:** new description; the lead; "The Spotify question" section is now
  "Can a business use a personal streaming account?"; "It breaks Spotify's own terms" is now
  "It breaks the service's own terms"; the before/after examples. The FAQ and HowTo name
  Spotify, Apple Music and Amazon Music together.
- **Pricing menu** (/products.html, /pricing/, /wholesale/): the licensing table and notes
  say "personal streaming" throughout, and "Soundtrack Your Brand - Spotify's commercial arm"
  lost its unverified tail. OneMusic's quoted line already talks about streaming services in
  general, so it stays word for word.
- **Homepage, venue pages, the business page and llms.txt** follow the same rule.
- **Accuracy:** registered clubs pay OneMusic per member with Digital Copy/Delivery included,
  so switching supplier saves a club nothing. llms.txt now says so where it describes the
  saving, the homepage answer says the saving applies to "most shops, pubs and cafes", and the
  nightclub FAQ asks about "a nightclub" so it can't be read as covering registered clubs.

---

## 2026-10-15 - llms.txt named in robots.txt; the three-companions rule

- **robots.txt** now gives the full address of `llms.txt` in its own labelled section and
  explicitly allows the file for every crawler. robots.txt has no official llms.txt record
  (the way it has `Sitemap:`), so the address is a comment - read by people and by AI
  agents, ignored safely by every parser. AI crawlers find the file at `/llms.txt` anyway.
- **llms.txt** gains two answers from the new FAQs: working with existing speakers, TVs and
  AV installers, and who installs and looks after the player.
- **Standing rule (Marc):** every significant website change also updates `llms.txt` and the
  page's schema, and interlinks the page with its related pages. Written into
  `README.md`, `structured-data.md` and `Customers/CLAUDE.md`.
- `README.md`'s OneMusic ground rule corrected the same way as `llms.txt` (a lower tier is
  retail; hospitality drops the Digital Copy/Delivery add-on). `structured-data.md` now
  documents topics.yml, apps.yml, the new front-matter keys and the FAQ/HowTo includes.

---

## 2026-10-15 - Site-wide structured data: apps, topics, all of Australia, FAQ and HowTo

Marc asked for the most comprehensive schema on every page. Everything is still generated by
`_includes/schema.html` from `_data` and front matter - there is no hand-written JSON.

- **The three apps** are `MobileApplication` nodes from the new `_data/apps.yml` - eJukebox
  Request, eJukebox Admin and eJukebox Music - with both store links, iOS 15.1+ / Android,
  free, feature lists and the cleaned screenshots. A page lists the apps it shows with
  `schema_apps:`; the homepage and /ejukebox-apps.html carry all three. No ratings: Google
  does not allow ratings copied from the stores.
- **knowsAbout** grew from 44 strings to 107 topics. 64 of them are pinned to the Wikipedia
  article that defines them through the new `_data/topics.yml` (Jukebox, Background music,
  Playlist, Pub rock (Australia), Audiovisual, Digital signage, Music licensing, APRA AMCOS,
  PPCA...), plus jukebox hire, photo walls, functions, AV installation and the rest in plain
  text. Every sameAs was checked to resolve. "Search engine optimisation" was dropped - off
  topic for a music company, and it diluted the signal.
- **areaServed** is now Country > 8 states and territories > 64 cities and regions, each
  place pinned to its state by @id. Service nodes point at the Country rather than repeating
  the list. `llms.txt` "Coverage across Australia" now names the same places.
- **Organization** gained the App Store and Google Play developer pages and the ABN Lookup
  record as sameAs, the ACN, taxID, a Brand node and a catalogue of every service page.
  WebSite has alternateName (feeds the site name Google shows). WebPage `about` now names
  the page's topics (`schema_about:`), and pages can declare a `mainEntity`.
- **FAQ and HowTo render from front matter.** Nine pages' hand-written FAQ HTML and six
  pages' step HTML moved into `faqs:` / `howto:` and render through `_includes/faq-list.html`
  and `_includes/howto-steps.html` - the visible text is word-for-word unchanged (diffed against the previous build), and
  page and schema can no longer drift. Prices in answers are tokens (`${core}`) filled from
  `pricing.yml` by `_includes/price-tokens.html`.
- **New FAQs (visible and in schema):** homepage (8), Plans & Pricing (7), In-venue screens
  (6), Behind the Scenes (6), and every venue page - cafes, gyms, hotels, medical,
  nightclubs, restaurants, retail, salons (4-5 each), pubs (+3). Venue FAQ headings are now
  search phrases ("Café music questions, answered").
- **New HowTos:** digital jukebox, setup, functions, guest photos, live mic, Spotify.
- **Add-ons** on /products.html each got an @id and an itemOffered Service linking to the
  feature page that explains it. Checked: the add-on prices in the schema are the ones shown
  on the page, so nothing confidential leaks.
- **Licensing accuracy:** `llms.txt` told answer engines a pub's OneMusic tier drops on
  eJukebox. It does not - hospitality tiers are set by TV screens; what drops is the Digital
  Copy/Delivery add-on. Retail is the tier drop. Five lines corrected.
- **Sitemap:** new lastmod on the 14 pages whose copy changed, and the app screenshots as
  image entries on the three app pages.
- Expect no FAQ or HowTo rich results in Google (restricted 2023); Bing and AI assistants
  read both. Each page's JSON-LD is now ~27-43KB raw, ~3KB more after compression.

---

## 2026-10-15 - Automated Jukebox page retuned for "jukebox" and "digital jukebox"

Keyword file (Website/Corporate Website/Keywords): "jukebox" 3,600/mo with us at #42,
"digital jukebox" 70, "jukebox purchase australia" 70 (us #36, KD 5), plus small tails -
"pub jukebox", "jukebox system", "touchscreen jukebox", "jukebox app".

- **Title** "Digital Jukebox for Pubs, Clubs & Bars", **H1** "The Digital Jukebox That Runs
  Itself", new description; the URL stays `/automated-jukebox-system.html`.
- **New section "What is a digital jukebox?"** - a jukebox machine vs a playlist on a phone
  vs eJukebox, written in generic terms (no competitor names or prices).
- **FAQ** adds "What is a digital jukebox?" and "Do we need to buy or hire a jukebox
  machine?". The visible FAQ is now rendered from the `faqs:` front matter, so the page and
  its FAQPage schema can never drift apart.
- **Link text** pointing at the page now says "Digital Jukebox" - desktop and mobile menus,
  footer, every venue page, `llms.txt`.
- Images unchanged - Marc is replacing the body photos.

---

## 2026-10-15 - Homepage icons out; setup section; a new trial offer and pre-footer band

- **Icons removed** from the three venue sections and the time-of-day section (Marc will
  supply photos for Morning, Afternoon and Evening).
- **New homepage section: "Works with your speakers, your screens and your AV team"** -
  existing amplifier and speakers, the TVs already on the wall, working with their AV
  installer, and illustrated step-by-step install instructions with one-on-one video call
  support. Behind the Scenes step 2 now says the same.
- **"Two ways to try eJukebox free"** redesigned: two side-by-side options in a gradient-edged
  panel, no gift or rocket icons.
- **The band before the footer (every page)** is typographic now - no icons, no stock-photo
  "video" tile: the trial as one highlighted panel, then "See how it works" and "Talk to us".

---

## 2026-10-15 - Navigation tidy-up and an app strip on the homepage

- **Top navigation, six items instead of seven:** "How It Works" and "Features" overlapped
  (both were lists of product pages), so they are one **Features** menu - Song Requests and
  Automated Jukebox first, Behind the Scenes last. The apps get their own **eJukebox Apps**
  menu (Download the Apps, the Request app, the Admin app), and "Plans & Pricing" is now
  **Pricing**. Every page is still in the menus; the mobile menu matches.
- **App strip on the homepage**, between the hero and the photo band: the official App Store
  and Google Play badges for eJukebox Request, with links to both apps. On a 900px-tall
  desktop screen it sits inside the first screen. It also separates the two photos.
- **Homepage headings** are now plain search phrases ("Background music for pubs and
  cafes", "Licensed music for pubs, bars and retail stores" and so on).

---

## 2026-10-15 - Homepage photos; forms on the shared contact function

- **Research banner is now a full-width photo band** - Marc's own pub image behind a dark
  fade, with the 48.2% message as a heading over it. The bar chart and pulse dot are gone.
- **The four statistic boxes carry Marc's four photos** behind white text, with contextual
  headings that match the image names. Their icons and exclamation badges are gone, as is
  the icon above "Music for your business".
- **Images:** WebP in two or three widths so phones download the small one, lazy-loaded,
  12-153KB each; descriptive file names and alt text; listed in the sitemap for Google Images.
- **Contact and refer-a-venue forms** now post to the shared contact function used by
  ejukebox.tv and ejukebox.music (ejukebox-contact-fn), which emails info@ejukebox.com.au.

---

## 2026-10-13 - Real app screens across the site

Marc's own grabs of eJukebox Request and of the Admin app's Voice menu, taken at Club
Buffalo (our demo venue), now illustrate the pages they belong to.

- **Fanned, not flat:** `_includes/app-fan.html` shows three phones like a hand of cards -
  one in front, two tilted and dimmed behind - so customers get the feel of the apps without
  a full-size blueprint. Files in `assets/images/apps/` (WebP, 500px wide, 23-45 KB); keys,
  paths and alt text in `_data/app_screens.yml`.
- **Where:** Song Requests (hero), the homepage (a new, clearly optional song requests
  section), Download the Apps (a fan for each app), Voice & Announcements, Live
  Microphone, Admin app, Why Choose Us, Spotify Integration, Functions & Events.
- **Cleaned before use:** stray window edges, a staff member's name, the build stamp and
  some technical audio detail removed. The live-mic screen joins two grabs of the same page.
- **Copy matched to the apps:** a dedication plays right before the song and blends into
  its intro, like a radio DJ (Marc: both, not one or the other); the type-a-message button
  is "Hear it first"; Live Microphone starts from Voice, then Talk to the room now.
- **Screen menu, added the same evening:** guest photo uploads, a branded guest photo with
  its show, schedule, hide and delete controls, instant slides and message on the screen - on
  In-Venue Screens and the Admin app page. Guests' own photos are swapped for CC0 stock,
  another customer's slide is blurred and QR codes are scrambled. Other Screen menu grabs
  are held back for now.
- **Music menu, last of the evening:** the music remote, what's queued, the plan for tonight,
  the music right now and the news on the hour - in the Admin app hero (replacing the drawn
  phone), on Song Requests, Automated Jukebox and Functions & Events, and in the Download
  the Apps fan. Channel song counts are taken out of the remote.
- **Song requests are optional.** The homepage section says so - requests come with Core
  and Complete, and not every venue wants them.
- **Functions & Events** shows the Request screens too: guests use the same screens,
  opened with the function's own code.

---

## 2026-10-13 - Site-wide sweep: rebuilds, photos, licensing, menu clean-up

Driven by a page-by-page audit. Each change is its own commit on gh-pages.

- **Rebuilt on the house pattern:** Download the Apps (both apps, own links), Licensing,
  Behind the Scenes, Song Requests (URL kept, retitled for "song requests" searches),
  Voice & Announcements, Live Microphone, Spotify Integration, Why Choose Us, Automated
  Jukebox System, Custom Branded Radio, 404. Shared pieces: `_includes/feature-styles.html`,
  `feature-video.html`, `photo-band.html`, `request-phone.html`, `admin-phone.html`.
- **OneMusic:** no OneMusic dollar figures, rate tables or calculators anywhere; their PDFs
  are excluded from the build; "cheaper OneMusic tier" only where true (shops and service
  businesses) - hospitality loses the Digital Copy/Delivery fee instead; clubs pay per
  member.
- **Photos:** 20 CC0 photos in `assets/images/stock/` (credits in `image-credits.md`);
  new venue headers for seven venue pages.
- **Menus:** Core & Complete, Benefits of Music and Playing Across the Country out of the
  menus; Custom Radio under Plans only; one dropdown arrow. `controller-app`, `why-us`,
  `stream-bells-hotel` and `full-package` are noindex and out of the sitemap - not deleted.
- **Retired copy:** music sped up 3%, Kiis FM / Kyle Sandilands, dedicated Irish and St
  Patrick's Day channels, "approvals, banned tracks, volume caps", soundscapes, cuisine and
  training channels, "every voice feature is built in", undated Soundtrack prices.
- **Incident:** a "word: word" colon in front matter took /music-for-pubs-bars/ down for
  about ten minutes; `build-website.sh` now refuses to build if any front matter fails.
- **Privacy Policy:** rewritten on the Australian Privacy Principles - it still carried a
  template note, an old NPP reference and a broken OAIC link. Awaiting Marc's review.
- **Open:** the Hits and Rock demo streams (listen2 /one and /three) return 404 - hidden
  on Listen to Demos until fixed.

---

## 2026-10-09 - eJukebox Admin app page, and the dead Controller app links replaced

**New page: `/admin-app/`** (`admin-app.html`, `ap-` prefix, built on the
`functions-events.html` pattern). A customer-facing page selling the new staff
app, with both store links in the hero and again in a download band.

**The old eJukebox Controller app is gone from both stores** (checked Fri 9
October 2026: the Play listing for `au.com.ejukebox.ejukeboxcontrollerv2` 404s and
an App Store lookup of id978645792 returns nothing). So:

- `/ejukebox-apps.html` is rebuilt from scratch around eJukebox Admin (`dl-`
  prefix): phone hero with both store badges, "Up and running in three steps"
  (download, find your venue, sign in), what the team can do, a note that
  customers need no app, and a "Trouble getting in?" FAQ. The steps use the app's
  own screen wording ("Search venues", "Venue code", "Continue with Google",
  "Ask to be added"). The old promo photo showed the retired app and the old
  logo, so it went.
- The nav, mobile menu and footer now link "eJukebox Admin App" where they
  linked "Controller App". `_layouts/venue.html` does the same on every venue page.
- `/controller-app.html` stays live, but its closing panel no longer claims the
  app is available and points to `/admin-app/` instead. Whether to retire that
  page into the new one (with a redirect) is Marc's call.
- `llms.txt`: the app lines and the staff-control answer now name eJukebox Admin.

**Store links.** iPhone: `apps.apple.com/au/app/ejukebox-admin/id6804389405`.
Android: `play.google.com/store/apps/details?id=au.com.ejukebox.media`. The iPhone
app is **unlisted** - App Store search for "ejukebox" does not return it - so both
pages say so and tell people to use the button. Never write "search the App Store".

**What the page claims, and where it comes from.** Every feature is from the two
public store listings (identical wording), so nothing here is news to a
competitor. The listing's "Platform tools" line is for eJukebox operators and is
left off. The plain-English examples ("Skip this song", "Switch to the Rock
channel", "What's on next?", "Turn automation back on") map to what Ask eJukebox
can actually do; the last one is the app's own help text.

**Add-ons are tagged, not priced.** Type a Message, Live Microphone, Scheduled
Announcements and both screen features carry an "Add-on" tag, per
`_data/pricing.yml`; recorded announcements, requests and reordering come with
Core. No prices on the page, so nothing can drift.

**The phone in both heroes is an illustration**, built in CSS like the live feed
on `/functions-events/`, not a screenshot. It lives once in
`_includes/admin-phone.html` (`aph-` prefix, styles emitted once per page) and
both pages include it. Swap in real App Store screenshots if wanted.

**App Store badge.** `blobs/AppleAppStoreLogo.png` has its lettering and outline
as transparent cut-outs, so on a dark page they show the background and the
badge looks dim. Both new pages put a white backing behind it, clipped to the
badge's corners.

**Theme gotchas, again.** `#main-content h1/h2/h3` set size, colour and margins
with `!important` and an id selector, and `p` colour is `!important`. The page's
heading overrides are written as `#main-content .ap-... h3 {... !important}`,
and the phone illustration uses `div`s, not `p`s. On phones the theme also gives
every `img` a 15px top and bottom margin, which framed the App Store badge in
white until `#main-content .ap-badges img { margin:0 !important }` (and `dl-`).

**Built and checked locally for the first time.** Marc's PC already had Ruby 3.3
and the `github-pages` gem (232), the same one GitHub's legacy Pages builder
uses. `Tools/jekyll-pages/` (outside this repo) holds a Gemfile pinned to it and
`build-website.sh`, so a local build matches production: Jekyll 3.10, not the
Jekyll 4 this repo's own Gemfile asks for, which GitHub ignores. Every changed
page was checked in a browser at desktop and phone sizes.
`content-inventory.md` was regenerated from a build that left out the parked
`tv-on-your-screens.html`: 37 indexable pages, 0 issues.

---

## 2026-10-06 - First named customer testimonial: Peak Health & Fitness

Samantha Morton, owner of Peak Health & Fitness (a family-owned gym in Walkerston
QLD), emailed Marc about moving to eJukebox and said yes to it going on the site
(Tue 6 October 2026). The Testimonials page had no customer quotes at all; this is
the first named one.

**Where it shows.** In full at the top of `/people-love-ejukebox.html` (why they
switched, how the changeover went, what the members think). As a short card on
`/music-for-gyms/`, under the benefits, and at the foot of the homepage. Both cards
link to the full story at `#peak-health-fitness`, and the story links back to the
gyms page.

**One source.** The wording lives in `_data/testimonials.yml` and renders through
`_includes/testimonial.html`, whose `tm-` styles are emitted once per page. A venue
page gets a card by adding `testimonial: <id>` to its front matter. The homepage's
existing "Diana F." quote moved into the same file so the two cards match; the old
`.testimonial-card-home` styles went with it.

**Her words, trimmed only.** Excerpts are whole sentences as she wrote them. The
only edits are her long dash set as a hyphen and one misplaced comma. Australian
Consumer Law expects a testimonial to be genuine, so never reword one.

**Nightlife is not named.** She spoke well of them and moved purely on cost, so the
sentences about Nightlife are left out and our intro says "another provider".
Naming them is Marc's call, and worth checking with her first.

**No `Review` markup,** as before (see `structured-data.md`).

---

## 2026-09-15 - Licensing page: headings, outline, OneMusic box, rate tables

A review of `/licensing.html`, the page behind more than half of the site's
search impressions. Five changes, all on that page.

**Every heading now says the thing.** The old ones were brochure style: "The
Short Version: What You Need to Know", "Understanding OneMusic Licensing - In
Plain English", "The Spotify Trap", "The Bottom Line", "It Costs More - Here's
Why It's Worth Every Cent". They now use the words people search with, several
as questions from Search Console: "How much is a music licence for a shop or
salon?", and "Do I need a licence to play Spotify at work?", which already ranked
6.5 for that query. The Spotify H2 is now followed by a one-sentence answer.
Sentence case throughout, matching the hub page. H1 is "Music licensing for
Australian businesses"; the title tag is unchanged.

**Outline fixed.** Card, callout and FAQ headings sat as H4s straight under H2s,
and the OneMusic box nested a second H2 under a near-empty one. It now runs
H1 > H2 > H3 > H4 with no level skipped, and the FAQ questions are H3s inside
`<summary>`. Demoted headings keep their old look through `#main-content .lic-h3`,
because the theme's global `#main-content h3` rule is `!important`. The visible
FAQ questions now match the `faqs:` front matter word for word, so the FAQPage
schema and the page agree.

**"What is OneMusic Australia?"** was a centred block with a bullet list. Now left
aligned: logo and intro, APRA AMCOS and PPCA as two cards side by side (stacked
on mobile), then the one-licence line and the button. `.onemusic-info` and
`.package-intro` are left aligned as well; both are used only on this page.

**Retail rate tables collapse to three rows** (1 to 500 m²) with a "Show all N
floor areas" button. Every row stays in the HTML, so crawlers, AI answer engines
and visitors without JavaScript get the full table, and print shows it all. While
the cards sit side by side the four open together, which keeps the same floor
area level for comparison; on a phone each opens alone. Two tables deliberately
stay open: the pub packages (listed Sapphire first, so three rows would hide Gold,
Silver and Bronze, the tiers small venues need) and the add-on fees (hiding a row
could hide a fee a venue owes).

**Pub scenarios list the current features.** Both callouts add AI Song Search,
voice announcements and Playing Across the Country (all in Core), plus a second
list of add-ons: photo displays and Guest Photo Wall, voice dedications, live
microphone, typed and scheduled announcements, request screen, Spotify
integration and functions mode. They are labelled as add-ons to Core that come
included in Complete, worded from `_data/pricing.yml`, and link to their feature
pages. "100% legal - zero compliance risk" became "Made for commercial use - with
your OneMusic licence in place, your music is fully above board", since the venue
always holds its own licence.

Still open: the same scenarios price a "Full Package" at $130 and $170/mo that
matches no current plan (see `open-items.md`).

---

## 2026-09-15 - New hub page for "background music provider"

Marc flagged that we rank nowhere for "background music providers". No page was
about it: the phrase appeared only in passing on `/licensing.html` and the venue
pages, and the homepage was moved to "jukebox" on 31 Aug. Search Console showed
Google testing us for the cluster anyway (`music for businesses` 125 impressions
at position 51, `background music for business australia` at 29,
`commercial background music supplier` at 8 via the licensing page).

New page: `/background-music-for-business/`. Decisions worth keeping:

**Slug on the head term, "provider" in the title.** Each exact phrase is ~10/mo;
provider, supplier, service and "for business" together are a few hundred, and
Google treats them as one intent. Title "Australian Background Music Provider
for Business" (60 with the suffix).

**Written to be chosen from, not to sell.** Page one for the query is OneMusic's
supplier directory, APRA's supplier guide, Moov and Evolved Sound: comparison
intent. So the centrepiece is a "what to compare between providers" table, with
question-shaped H2s (Spotify, OneMusic, cost). No competitors are named.

**It is now the parent of the venue pages.** The "Music for Your Venue" menu
pointed at `#`; it now points here, with the page as the first dropdown item, in
the mobile menu and at the top of the footer venue column. Contextual links
added from the homepage licensing paragraph and the licensing Silver/Gold
callout, both anchored on "background music provider".

Prices and zone figures render from `pricing.yml`. Licence claims follow the
rules: tier reduction only, collect-and-remit named for pubs and clubs only.
Added to `sitemap.xml` and `llms.txt`.

Biggest lever is still off-site: OneMusic's directory ranks #1 for this query and
lists us as Whisperscape. Getting that listing renamed is still an open action.

---

## 2026-09-04 - The $1/Day plan is gone from the site

Marc spotted the retired `$1/Day` plan still being sold on `/licensing.html`.
It is now removed everywhere. A sweep of the whole repo for `$1/day`, `$365`,
`dollar a day` and `dollar-a-day` returns only the `permalink` in
`dollar-a-day.markdown`, which stays so old inbound links keep redirecting.

Twelve places changed, and two of them needed a decision rather than a
find-and-replace:

**The tier cards no longer map plans to OneMusic tiers.** They tagged Silver as
"eJukebox $1/Day Plan" and Silver Lite as "eJukebox Full Package". By OneMusic's
own definitions, quoted on the same page, the only difference between the two is
device count: Silver is unlimited devices, Silver Lite is one. So the tags are now
"eJukebox - Multiple Devices" and "eJukebox - Single Device". This is worth
keeping: it is true straight from the source document, and it does not go stale
the next time the plan line-up changes.

**The retail scenarios lead on the licence saving, not the total.** They priced
the eJukebox route at $365/yr and claimed "save up to $262/yr vs Spotify". Solo
is $49/mo ex GST, so on the same arithmetic the total-cost saving collapses to
about $39/yr and the old headline could not survive. Marc chose to price the
scenarios honestly at Solo and move the headline onto the licence tier itself:
a small shop's OneMusic bill drops from $642/yr on Gold to $183/yr on Silver, a
$459/yr saving, and $745 to $287 on the 100 m² example. That is the page's actual
thesis anyway, and it is the number the rest of the page already claims.

The two "On a Tight Budget? The $1/Day Plan Saves You Money" callouts in the pub
scenarios now point at Solo as the smaller starting point, with no price claim.
The Bottom Line stat card went from "From Just $1/Day" to "Plans From $49/mo".

Still open: the same two pub scenarios quote a "Full Package" at $130 and $170/mo
that does not match `pricing.yml`. Logged in `open-items.md`.

---

## 2026-09-03 - Functions & events keyword research filed

New `functions-events.md` in this folder: the keyword brief for the area of the
business about to be built out. Distilled from the 1 Sep Keyword Planner drop
(600 AU keywords, 8 clusters) plus the 28 Aug Search Console export. Raw files
stay in OneDrive `Keywords/Data Drops/`, never in this repo, since this repo is
the live public site.

Three things worth carrying forward:

**The cluster is greenfield.** Six months of Search Console holds nine
impressions across every functions-shaped query the domain surfaced for, and
`/functions-events/` and `/in-venue-screens/` have zero clicks between them.
Nothing to protect, so no reason to be cautious about restructuring.

**Photo booth is the target, attacked sideways.** `photo booths` is 22,200/mo at
competition index 19 and grew 21% over the year. Intent is hire-a-booth for a
night, so it will not convert on a product page; it converts on the comparison
against a guest photo wall on the screen the venue already owns.

**The wedding speech and toast clusters are dead, do not write for them.**
539 keywords, down 45% and 36% in twelve months, near-uniformly. That decline
shape is a cluster being absorbed by AI answers. It would have been the obvious
content play and it is now a trap.

Also logged in `open-items.md`: which of the three domains owns functions, events
and screens. `ejukebox.tv/functions/` duplicates `/functions-events/`, all three
domains are self-canonical, and the main site links to neither satellite. That
decision blocks writing anything for this cluster.

## 2026-08-31 - Homepage retargeted from "music for business" to "jukebox"

**Homepage `title` and hero `h1` both led on "music for business".** Semrush AU
volume for that phrase is 70/mo at KD 33, and `/licensing.html` already ranks for
it at position 42, so the homepage was competing with our own page for a term
neither ranks well for.

The homepage's only real traction is the jukebox cluster: `jukebox` (2,400-3,600
/mo) at position 42, `the jukebox` (170-320/mo) at 38, and `jukebox purchase
australia` (70/mo) at 36. All three land on `/`. Every other ranking the domain
holds is on `/licensing.html`.

- `title`: "Music for Business Australia, Pubs to Retail" -> "Jukebox Music for
  Pubs, Clubs, Cafes & Retail" (56 chars with the appended brand).
- `h1`: "Music for Business: Pubs, Clubs, Cafes & Retail" -> "Jukebox &
  Background Music for Pubs, Clubs, Cafes & Retail".

"Background music" stays in the H1 because "jukebox" alone reads as
interactive-only, when half the product is the curated daytime playlist. The
venue list stays because it is the vocabulary AU operators use. "Licensed" and
"Australian" are deliberately absent from both: the hero eyebrow directly above
the H1 already says "Licensed music for Australian venues".

Caveat to revisit: bare `jukebox` is tagged informational and a good share of it
is people after physical machines, party hire and the Jukebox app. The venue
qualifiers are what make the term worth holding.

**Not yet verified visually.** The H1 is 58 characters against the old 47 and
likely takes an extra wrapped line. Chrome headless would not screenshot the page
locally, cause not established. If the wrap is poor, the fallback is "Jukebox &
Background Music for Your Venue" (41 chars); the title tag and eyebrow carry the
venue keywords regardless.

**Removed the html5shiv.** `_layouts/default.html` loaded
`https://oss.maxcdn.com/html5shiv/3.7.3/html5shiv.min.js`, which taught IE8 to
style HTML5 elements. Two reasons it is gone: IE8 is long dead, and MaxCDN's
open-source CDN was retired years ago, so the URL would fail even for the
browser it targeted.

Worth recording precisely, because it was first written up here as a
performance bug and it was not one: the tag sat inside
`<!--[if lt IE 9]>...<![endif]-->`. Conditional comments are inert in every
browser except old IE, so no modern browser ever requested it and no page load
was ever delayed by it. It was dead weight in the markup, not a hanging request.

---

## 2026-08-29 - Locale, metadata audit, SEO folder

**Australian English locale.** `og:locale` was `en_US` and `<html lang>` was
hardcoded `en-US`. `jekyll-seo-tag` defaults `og:locale` to `en_US` whenever
`lang:` is unset in `_config.yml`, and the layout never read it. Set
`lang: en-AU`; the layout now reads it and seo-tag converts the BCP 47 hyphen to
`en_AU` for Open Graph on its own.

**Stale `$115/month` in `site.description`.** Matched no current tier
(`pricing.yml`: Solo 49, Core 169, Complete 299). It reached further than a
normal stale fallback because `schema.html` uses `site.description` for the
`WebSite` node, so the wrong price was in structured data on every page.
Rewritten to "from $49/month", trimmed 239 -> 153 characters.

**`404.html` had no title or description**, so seo-tag fell back to the site
title plus that 239-char description, producing a 250-character `<title>`. It was
also indexable and emitting a full JSON-LD graph. Now titled, described and
`noindex`, which suppresses the graph too.

**Missing H1** on `/stream-bells-hotel.html` - the page opened at H2. Added.
Found by `audit.py` on its first run.

**Added this folder** plus `audit.py`.

State after: 35 indexable pages, all with schema, all titles <= 60 chars, all
descriptions <= 160, no duplicate titles/descriptions/H1s, canonical and Open
Graph everywhere.

---

## 2026-08-28 - Structured data layer

Built the whole JSON-LD layer from scratch; the site previously had none beyond
`jekyll-seo-tag`'s thin `WebSite` block. See `structured-data.md` for how it
works.

- **`_data/org.yml`** - entity source of truth. Musicbot Pty Ltd, ABN
  44 163 918 054, 218 Buffalo Road Ryde NSW 2112, founded 2013, phone, email.
- **21 `areaServed` regions** - Australia, all 8 states and territories, all
  capitals, plus Kalgoorlie WA, Bundaberg QLD, Central Coast NSW and Sydney CBD,
  each nested inside its state inside Australia. Applied to the `Organization`
  node *and* all 25 `Service` nodes, not just the homepage.
- **40 `knowsAbout` topics** - music programming, curation, dayparting, audio
  processing, multiband AGC, music levels, sound mixing, PA and venue sound
  design, AV installation, OneMusic/APRA AMCOS/PPCA, radio DJ announcing,
  voiceovers, party and function hosting, wedding music, SEO.
- **`_includes/schema.html`** - the generator. 20 pages given schema front
  matter; venue and product pages generate with no per-page work at all.
- **3 HowTos** - licensing (6 steps), free trial (5), request portal (4).
- **Licensing page** - its 6 real on-page Q&As as `FAQPage`, plus `mentions`
  entity links to OneMusic Australia, APRA AMCOS and PPCA.
- **Product offers written inline** rather than referenced by `@id`. Valid JSON-LD
  either way, but Google's parser does not resolve cross-node offer references
  reliably and an unresolved one makes the Product ineligible for a rich result.

**OneMusic logo** - rendered as two nested white boxes with the wordmark against
the border. Two causes: the theme's global `#main-content img` rule put a
border-radius and box-shadow on the logo's *opaque* white PNG, drawing a second
card inside the first; and the PNG itself (300x120) has an ink bounding box of
`x 0..299`, so the artwork runs to the literal pixel edge with zero horizontal
margin. Fixed with an ID-qualified override plus asymmetric padding
(`12px 30px`) that lands at an even ~30px optical margin.

---

## Earlier

- **2026-08-28** - IndexNow key file plus a workflow submitting changed pages on
  deploy.
- **2026-08-28** - `robots.txt`: allow all, point at the sitemap, welcome AI
  crawlers.
- **2026-08-28** - Shortened `site.title`; rewrote over-long titles and
  descriptions.
- **2026-08-28** - `llms.txt` published: a structured summary of eJukebox for AI
  assistants and answer engines.
- Sitemap first submitted **2026-08-28**.
