# Muhammad Talha – Portfolio Notes (master guide)

Give this file to Claude whenever you want changes to the portfolio. It explains what the site is, how it is built, where every piece of content lives, and how to add new things.

---

## 1. How to ask for changes (for Talha)

**Best way (no files needed):**
1. Open a new chat in the Claude project **"my"** (these notes are saved there too).
2. Keep GitHub connected (repo `talhaareef/talhaareef.github.io`).
3. Attach this notes file plus any NEW material (logos, photos, decks, screenshots, numbers).
4. Write what you want, for example:

> Read PORTFOLIO_NOTES.md. Clone talhaareef/talhaareef.github.io, make these changes, check it on desktop and mobile, then push:
> 1. Add the Silk Arena Instagram handle: @...
> 2. Add these 2 photos to the AHDRML open house event card
> 3. Add this new deck: [file] for [client], title "...", category Healthcare
> Also update the CV / PPT / PDF if needed.

**If GitHub is not connected:** download the site from GitHub (green **Code** button, then **Download ZIP**) and attach that ZIP with these notes. Only `index.html` is not enough when images change; for text-only changes `index.html` alone is fine.

**Small text edits yourself:** GitHub, open `index.html`, click the pencil, Ctrl+F the text, change it, **Commit changes**. Only change words between quotes; do not touch `< > ' { } [ ]` around them. Site updates in 1–2 minutes.

---

## 2. Live links and copies

| What | Where |
|---|---|
| Live website (public, main version) | https://talhaareef.github.io |
| CV PDF on the website | https://talhaareef.github.io/Muhammad_Talha_CV.pdf |
| GitHub repo (source of truth) | https://github.com/talhaareef/talhaareef.github.io |
| Claude artifact copy (private unless shared) | https://claude.ai/artifact/1bnJUD4CCWk6ybCoHuN2bA |
| CV source doc on Claude (edit CV here, export PDF/Word) | https://claude.ai/artifact/UjiDnoZrVNBRhyfCqVkZoS |
| Other deliverables (keep in Google Drive) | Muhammad_Talha_Portfolio.pdf (11 pages), Muhammad_Talha_Portfolio.pptx (15 slides), Muhammad_Talha_CV.pdf (2 pages) |

The only difference between the GitHub and Claude copies of `index.html`: on GitHub, "View CV" links to `Muhammad_Talha_CV.pdf` and there are SEO/link-preview meta tags in `<head>`. On the Claude artifact, "View CV" links to the CV doc.

After changing the site, remember to also refresh, when relevant: the CV (doc → export PDF → replace `Muhammad_Talha_CV.pdf` in the repo), the PPT and the PDF.

---

## 3. Repo / folder structure

```
index.html                 the whole site (HTML + CSS + JS in one file)
showreel.mp4               work reel (hero card + "Selected Work & Highlights")
Muhammad_Talha_CV.pdf      2-page CV
.nojekyll                  tells GitHub Pages to serve files as-is (keep it)
img/
  clients/   21  logo wall: transparent PNG, 600x300, logo centred      (e.g. tabba-heart.png)
  logos/     12  round avatars for Facebook/Instagram cards, 432x432 PNG
  fb/         9  Facebook page screenshots (name = same key as logos)
  events/    11  event photos, 800x500 JPG (16:10)
  albums/<key>/  event photo albums: 01.jpg ... (864x1080, 4:5) + t01.jpg ... thumbs (160x200). Keys: trew, sea, openhouse, meetup, rec, battle
  reels/      4  Instagram reel screenshots, 420x757 JPG (status bar cropped)
  lib/<key>/     deck library: cover.jpg (640x360) + g-1.jpg, g-2.jpg ... strips
  th/        22  Tabba Heart WHD 2025 case-study slides (s1.jpg, s2.jpg, ... selected numbers)
  ps/        26  PropertyShare case-study slides (s-01.jpg ... s-26.jpg)
  decks/palmsc/ 16 The Palms case-study slides (s-01.jpg ... s-16.jpg)
  pf/        23  "More work" gallery images (p6.jpg, p12.jpg ..., ads-sg1.jpg, ads-sg2.jpg)
  featured-strip.jpg       banner on top of "More work"
  showreel-poster.jpg      still frame used before the video plays
```

**Deck strips (important):** to stay under file limits, every deck in the library is stored as strips of 10 slides stacked vertically, each slide 1280x720. `g-1.jpg` = slides 1–10, `g-2.jpg` = 11–20, etc. (last strip may hold fewer). The JS picks the right strip and position from the slide number. When adding a deck: render slides at 1280x720, pack 10 per strip, save `cover.jpg` (640x360), and add one line to the `decks` array with the exact slide count `n`.

GitHub web upload takes max 100 files per upload and 25 MB per file; pushing with git (or Claude) has no such issue.

---

## 4. Page sections (top to bottom) and where the content lives in `index.html`

| # | Section (id) | Content source |
|---|---|---|
| 1 | Hero `#top` | HTML: kicker "Digital Marketing & Brand Communications", name ("Talha" in animated gradient, no dot), rotating words line (`#rw`), intro paragraph, buttons (Explore My Work / View My CV / Let's Connect), reel card + spinning circular-text badge (`.badge`), glowing arc behind the stats (`.arc`), 4 stats, logo marquee (`#marq`). No pills, no floating chips (removed on purpose) |
| 2 | Brands `#clients` | JS array `clients` = [file key, brand name]; 21 logos, 7 per row; counts 20+ brands / 6 industries / 3 countries in HTML |
| 3 | About `#about` | HTML: heading "I build brands. / I shape strategies. / I make things happen.", bio, quick-facts list (`<dl class="facts">`), toolkit chips (`.tools`, includes CapCut), 8 numbered service cards (`.svc`) |
| 4 | Experience `#experience` | JS array `jobs` = {when, t (title), co (company), now (current), pts (bullets)} |
| 5 | Case studies `#work` | JS array `cases` = {id, t, s (subtitle), d, chips, k (KPIs: [value, label, highlight]), slides (image paths)}; Tabba Heart WHD 2025 uses `thS` list of slide numbers |
| 6 | Events & launches `#events` | JS object `albums` = {key: {n, t, c}} and array `evs` = [image key, type, title, description, album key or '', wide (1 = spans 2 columns)]. Cards with an album open it in the viewer (portrait mode) |
| 7 | Deck library `#decks` | JS array `decks` = {k (folder in img/lib), n (slides), c (client), cat (filter), t (title), d (description), cv (cover slide)}; filters built from `cat` |
| 8 | Selected Work & Highlights `#reel` | HTML: video + paragraph |
| 9 | Facebook pages `#pages` | JS array `fb` = [key, name, category, followers, page URL, 1 if no screenshot (shows logo instead)] + a gradient summary tile (230K+) |
| 10 | Instagram `#instagram` | JS arrays `ig` = [key, handle, name, followers ('' if unknown)] (+ summary tile) and `reels` = [image key, big number, caption, Instagram URL or '']; creator stats row in HTML (`.infl`) |
| 11 | More work `#gallery` | JS object `gal` = { tab name: {d: description, p: [image numbers or names in img/pf], nat: 1 to show images uncropped} } |
| 12 | What people say | JS array `quotes` = [quote, name] |
| 13 | Contact `#contact` | HTML: email, WhatsApp, LinkedIn, CV |

Navigation: floating glass pill header in `<nav>` (`.nbar`): MT monogram, links in `#navlinks` with a sliding highlight, "Let's talk" button, and a menu button that opens the links as a dropdown under 980px. Add a link there when adding a section.

Also in the page: deck viewer (`#dv`, full-screen, arrows/keys/swipe, thumbnails) and image lightbox (`#lb`). No download buttons anywhere (removed on purpose).

---

## 5. Design system

- **Look:** premium dark, one visual world (does not switch to light mode).
- **Font:** Plus Jakarta Sans (Google Fonts), 800 for headings, 400–600 for text. PPT uses Arial + Calibri.
- **Colours (CSS variables in `:root`):**
  - `--bg #0c0c10` page, `--dk #111116` alternate bands, `--card #16161c`, `--line #25252d`
  - `--ink #f5f3ef` text, `--mute #a19fab` secondary text
  - `--or #ff5a36` coral, `--or2 #ff2e7e` pink, `--li #c3b2ff` lilac (numbers)
  - `--grad` = coral → red → pink gradient (buttons, highlighted KPI, current tag, heading underline, `.or` gradient text)
  - green `#2ed573` only for "Open to new roles"
- **Motifs:** short gradient line under every section heading, rounded cards with thin borders, soft glows in the hero, light film grain, logo tiles on off-white `#f7f6f3`.
- **Layout rules:** grids are chosen so rows end evenly (logos 6/row, events 4/row, decks 4/row, Facebook and Instagram 3/row, quotes 3/row). If you add items, keep counts that fill rows or adjust columns.
- Must work at phone width (390px) with no sideways scroll; print styles exist for the PDF version.
- **Motion (v2):** hero aurora blobs + grid + mouse spotlight, name reveal, rotating words, reel-card 3D tilt, logo marquee, scroll progress bar, active nav link, scroll-reveal on sections/cards (class `rv` added by JS, removed after it plays), count-up numbers (any `.stats b`, `.kpis b`, `.infl b`, `.cl-count b`, follower numbers). With the phone's Reduce Motion setting on, count-ups, fades and the rotating words still run (fade only, no sliding); blobs, arc swing, badge spin and the name shine stop, and the marquee slows down. Everything is static in print.

---

## 6. Facts and numbers used (keep consistent everywhere)

**Profile:** Muhammad Talha · Karachi · talhaarif990@gmail.com · +92 336 6870338 · linkedin.com/in/muhammadtalha990
**Current role:** Account Manager, Switch Studios, March 2025 – present (joined as Associate Manager, Client Services & Social Media; promoted; month not stated).
**Earlier:** BBPR (Oct 2024 – Mar 2025), Carpe Diem (Aug – Oct 2024), The Projotex Technologies part-time (May – Aug 2024), RGS Digitals (Feb 2022 – Jul 2024). BBA Marketing, Iqra University 2020–2025, CGPA 3.05.

**Clients on the logo wall (21):** Tabba Heart Institute, Tabba Pharmacy, Usman Memorial Hospital, Unilever, Arif Habib Limited, Arif Habib Dolmen REIT, AGP, CDC, HRSG, PropertyShare, Silk Gardens, The Palms at Silk Gardens, Silk Arena, IKMA Logistics, WorkFuel, ICS Logistics, Trew Insights, Pak Ghiza, MAJ Jewellers, Mahyra, Power Plus.

**Key results**
- The Palms at Silk Gardens launch (May–Oct 2026): 37.1M Meta impressions, 12.7M reach, 5,253 leads (12 Jun–31 Oct) at PKR 212 CPL, Meta CTR 0.53% → 1.12%, GDN lead-ads CTR 2.76%, 22 creators / 1.16M views / 11,742 likes, 5 PR placements in 7 days, 7 TV news channels.
- Silk Gardens always-on Meta ads (Aug–Nov 2026, from Ads Manager rows shown): 1,800+ form leads (~PKR 204 each), ~2,000 WhatsApp conversations (~PKR 120 each), 90 calls, 5.3M impressions.
- Tabba Heart WHD 2025: 6.48M impressions vs 3.73M committed (174%), 3.72M reach, 1.52M PR views, 495.9K influencer reach, 2,000+ screened, 893 free radio spots (160% of paid).
- Tabba Heart Pharmacy / Cardiac Surgery / EP campaigns (Jan–Apr 2026): 15M+ impressions, 8.3M+ people, +45% website visits, 48% over committed deliverables.
- PropertyShare × Irfan Junejo reel: 1.1M views, 7,995 likes, 1,113 shares.

**Events (11):** The Palms at Silk Gardens launch, Trew Insights launch (album 21), Sales Excellence Awards 2026 (PropertyShare/AHDRML, album 12), Naya Nazimabad Open House 2026 (album 7), Client meetup at The Palms (album 13), REC's meetup at Naya Nazimabad Gymkhana (album 8), Battle of the Best at Silk Arena (album 8), Silk Arena launch, World Heart Day Cycle Ride 2025, Ride for Every Heart 2026, Health Asia 2025.

**Deck library (16):** Content calendars: AHDRML Nov 2026 (23), HRSG Nov 2026 (24), PropertyShare Oct 2026 (36), The Palms Oct 2026 (34). Plus WHD 2025 creative (21 slides), NCDR directions (31), WHD 2026 report (36), THI Pharmacy/Surgery/EP review (49), Annual report FY2025–26 (38), The Palms collateral (82), Naya Nazimabad strategy (22), HRSG social proposal (36), HRSG archetype & visuals (33), CDC presentation directions (24), The Editorial Lookbook, Vol. 01 – fashion photography deck designed by Talha (77), EBM Annual Conference 2026 (18).

**Facebook pages (11) followers:** Tabba Heart 129K, Usman Memorial Hospital 42K, HRSG 26K, AHDRML 14K, Silk Gardens 11K, Silk Arena 10K, PropertyShare 987, Pak Ghiza 759, Mahyra 143, AGP 22K, Power Plus Pakistan 45K (household products). Summary tile: 300K+. Every card links to the page.
**Instagram (11):** @tabbaheartinstitute (9.7K), @usmanmemorialhospital, @hrsgonline, @arifhabibdolmenreit (3.6K), @thesilkgardensofficial, @propertyshareofficial, @thesilkarena, @agplimited, @powerpluspk, @pakghiza.official, @mahyra.official.
**Reels (4, all linked):** PropertyShare × Irfan Junejo DVC (1.1M views, link /p/DcEEFRuI1Um/), Sana Faysal, Faysal Quraishi, Osamah Nasir. The Irfan Junejo key visual is in More work → Social creatives.

**Testimonials (6):** Fahad Malik, Jasiya (Game Storm Studios), Dawar Hasnain, Tooba (Client), Fatima (Client), Ali Ahmed.

Rule: never invent numbers, dates or claims. If something is unknown, leave it out or ask Talha.

---

## 7. Still to do

- Follower counts for the Instagram accounts that show "View profile".
- "More work → Social creatives" tab holds brand feed grids in img/pf/*-grid.jpg; add new brands there.

## 8. Checklist for Claude after any change

1. Edit `index.html` / add images following the sizes above.
2. Check desktop (1440px) and phone (390px): no JS errors, no sideways scroll, rows end evenly.
3. Keep facts consistent with section 6; update this notes file if anything changes.
4. Commit and push to `main` of `talhaareef/talhaareef.github.io`, then check https://talhaareef.github.io.
5. If relevant, also update the Claude artifact copy, the CV doc + `Muhammad_Talha_CV.pdf`, the PPT and the PDF.
