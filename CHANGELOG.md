# Changelog

## Round 37 — MVP share images: the name no longer runs into the line below it

On the month MVP image for Edgars Krūmiņš the comma under Ņ touched
"2 SPĒLES NOVEMBRĪ · VIDĒJI SPĒLĒ" on both sizes. The same would happen with any
last name holding Ņ, Ķ, Ļ or Ģ, on round and month images alike.

- The player's name is a little smaller: at most 134 px on the feed image (was 150)
  and 158 px on the story image (was 176). Long names still shrink to fit the width.
- When the name's last line has a comma below a letter, the grey line under the name
  (and the numbers and rings under it) moves down just enough to leave a clear gap.
  The smaller name gains back that room, so the rest of the image sits where it did.
- If a name has marks above and below on both lines, it shrinks a little further so
  the 2PT / 3PT / FT labels stay clear of the light sponsor band.

## Round 36 — "Par mums" page; menu "Sponsori un atbalstītāji"

(Round 35 was the GitLab + Netlify standby plan; it never went into this repository.)

- New page **Par mums** (`/par-mums/`, menu item after the sponsors; shared by both cups,
  in the colours of the cup the visitor came from):
  - **Top band** like the cup home pages: the all-teams group photo (its own phone
    version) under a dark veil, the title, **Mūsu misija** and the mission text, a
    jagged edge into the page. The header is see-through over the photo and turns
    solid once the page is scrolled; the active cup shows as a dark see-through pill.
  - **Organizers:** Artūrs Turiks and Gustavs Zandersons, large square photos with a
    thin gold frame; Gustavs also "„Dobeles basketbols” dibinātājs". No quotes for now
    (`quote` in `ABOUT.organizers` brings them back).
  - **Gallery:** 18 photos in a two-row mosaic that loops sideways (drag, swipe,
    trackpad); a tap opens a full-screen viewer (arrows, swipe, ← → keys, counter,
    Esc). Small copies load once the strip is near; the large one when opened.
  - **Sasniegumi:** 2025 Dobeles novada „Labākais atklātais sporta čempionāts”,
    2024 Dobeles novada „Populārākais tautas sporta pasākums”.
  - **Mūsu komanda:** one group photo, with Juris Brūveris (galvenais tiesnesis),
    Nadīna Pahmurkina and Žaklīna Frīdrihsone (sekretariāts) and Gatis Kobzars
    (organizatoriskā palīdzība) beside it.
  - **Pievienojies mums:** a band in the other cup colour (yellow / black on Čempionu
    kauss, blue / white on Izaicinājuma kauss) running into the footer: the invitation
    for teams, towns and supporters; Facebook, Instagram, YouTube (the footer's links)
    and dobelesbasketbols@gmail.com; the thanks line with "Mūsu atbalstītāji ›".
- Menu and sponsors page: **Sponsori un atbalstītāji** (the address stays `/sponsori/`).
- Looping slider (previous-round cards and the gallery): only keyboard focus scrolls a
  card into view, so a tap or click no longer makes the row jump and miss.
- Shared pages (`/kalendars/`, `/par-mums/`) are saved in the Dobele colours they open
  with, so they no longer flash burgundy first (`tools/prerender.py` order).
- Tools: `tools/prepare_assets.py gallery …` and `about …` make the page's photo sizes;
  `tools/share_page.py` makes a one-file copy of a page to send for checking.

## Round 34 — the season sheet starts the data refresh; one lighter run updates and publishes

GitHub's own timer started only 14 and 13 of the 37 Sunday runs on 1 and 8 Nov
and skipped the rest without an error (so no emails); the weekday 12:00 run came
28–56 minutes late. Runs started on request begin within seconds.

- New `apps-script/site.gs`, a second file in the season sheet's Apps Script
  project. A Google timer checks every 15 minutes and starts **Atjaunot datus no
  tabulas** through GitHub's API: Sundays every 15 minutes 09:00–18:00, other
  days once after 12:00, in Riga time (no summer-time change needed). Times in
  `SITE` at the top of the file.
- Sheet menu **Mājaslapa**: Atjaunot mājaslapu tagad (any organiser), Ieslēgt /
  Izslēgt automātisko atjaunošanu, Iestatīt GitHub atslēgu… (checked with GitHub
  before saving), Statuss.
- Uses a fine-grained GitHub token limited to this repository with Actions: Read
  and write, kept in the script's properties. If GitHub refuses a start (expired
  token, no permission), the account that switched it on gets an email at once
  (a GitHub outage after 45 minutes), at most every 6 hours, and one more when it
  works again.
- `sync.yml`: GitHub's own timer is now a once-a-day backup at 20:47 Riga winter
  time (18:47 UTC).
- `youtube.gs`: `onOpen` also adds the Mājaslapa menu. Install steps in
  `apps-script/README.md`; the season template's "Kā lietot" tab mentions the menu.
- After the account suspension (9–10 Nov), the update does less on GitHub:
  - `sync.yml` now builds, checks and publishes to Pages itself, and only when the
    inputs changed (`tools/site_version.py`: a fingerprint of `src/`, `assets/` and
    `tools/` against the live `/version.json`; Netlify's copy has none, so the
    first run publishes).
  - **No more "Dati no tabulas" commits.** The sheet and basket.lv are read
    afresh every run; basket.lv's box scores are kept in the Actions cache.
  - It also runs on every push to `main`, so code goes live with fresh data.
    `pages.yml` ("Build and check") only checks pull requests.
  - Run by hand with "force" to publish without changes.
  - `tools/obs_page.py`: the OBS ZIPs get a fixed file date, so a rebuild with the
    same pictures gives the same files.

## Round 33 — MVP share images

- Kopvērtējums: every row in the **Kārtas MVP** and **Mēneša MVP** lists has a
  small share icon on the right (not on the home page). It opens a pop-up like the
  round posters with two images, **Ieraksts** (4:5, 1080×1350) and **Stāsts / Reels**
  (9:16, 1080×1920), each with Lejupielādēt (and Dalīties where the phone can share
  files). Files: `<cup>-<date>-kartas-mvp-<player>-ieraksts.jpg`, `…-menesa-mvp-…`.
- The image: a solid ground in the award sponsor's colours, the cup logo with the
  award and round / month top left, the team logo large and see-through in the
  top-right corner, the player's name as the headline (the gap between the lines
  is measured so Ā / Ņ marks never touch), one line with the opponent and score
  (round) or the games that month, six numbers (points, rebounds, assists, steals,
  blocks, efficiency), rings for 2PT / 3PT / FT with the percentage and made/attempted
  (a type with 0 % is left out), and "Balvu pasniedz" with **only** the award's
  sponsor on a light band. `src/poster.js` (`renderMvp`).
- Round MVP: that game's box score. Month MVP: the player's averages over that
  month's games, shooting rings from the month's totals (`monthStats`).
- Sponsor colours by the sponsor's id (`MVP_THEMES` in `src/app.js`: Tērvete,
  Jaunpils Pienotava); any other sponsor gets the cup's colours. The MVP sponsor
  now also carries a logo for light backgrounds: `assets/sponsors/mvp-<id>-dark.webp`,
  else `mvp-<id>.webp`, else `<id>.webp` (`tools/build.py`, `mvp_sponsor`).

## Round 32 — scene transitions to choose from, admin Settings

- Four more transitions between what is on screen, next to the logo spin: **Slash**
  (slanted bands in the cup colours sweep across), **Iris** (discs grow from the
  centre, then the picture opens from the middle), **Stripes** (six bars slide in
  from alternate sides) and **Split** (top and bottom halves slam shut around a
  logo badge). They cover the whole picture and swap the graphics underneath, so
  the cut between a full-screen image and the camera doesn't show. All use the
  cup's colours and logo. `src/live/render.js` (`STINGERS`), `src/live/live.css`.
- Admin: a settings button (gear) next to **Game setup** opens **Settings**, a white
  pop-up like Game setup. **Scene transitions**: a transition for each scene
  (Pre-game, Scorebug, Break, Nothing), played when the stream switches to it;
  switching Bottom bar ↔ Corner uses the Scorebug one. Saved in the live state
  (`transitions`), so OBS follows straight away; kept when loading a game or
  starting a new one. Default: logo spin everywhere.

## Round 31 — only operators get into the scoreboard admin

- Google sign-in accepts any account, so `/live/admin/` now checks every
  sign-in (and every visit while signed in) against the database rules before
  the controls show: a write that changes nothing (`live/state/v`, always 2)
  goes through for the accounts in the rules and is refused for others. The
  database rules stay the only list of operators.
- An account that isn't in the rules sees "This Google account (…) is not on
  the list of scoreboard operators" and is removed from Firebase Authentication
  again (or just signed out, when Firebase wants a fresh sign-in for that).
- An operator taken out of the rules while signed in is signed out at their
  next tap. With no connection the check lets the operator in after 8 s; the
  rules still guard every change.
  `src/live/sync.js` (`canWrite`, `removeUser`), `src/live/admin.js` (`checkAccess`).

## Round 30 — scoreboard admin layout, scene transition

Organisers' fixes after the first games, 3 Nov 2026.

- **Admin layout.** Computer: the stream preview as large as possible with the
  on-screen buttons in a column on its right; below, the score on the left, the
  Clock and Quarter cards stacked on the right. Phone: score, clock, quarter.
  Sign out top right; **Game setup** opens as a white pop-up from the header
  (game from the schedule, teams, swap sides, new game, OBS address).
- **Score:** solid +1/+2/+3 in the team's colour; a dark header like the bottom
  bar (logo on the outer side, name, score box towards the middle, mirrored for
  the right team); the −1 fix outlined in the team's colour. No undo, no score by
  quarter on the admin.
- **Clock card:** −1/−5/−15 s and +1/+5/+15 s (between 0 and the quarter's
  length; a running clock keeps running), Set time. **Space** starts and stops
  the clock on a computer (not while typing a time or with Game setup open; it
  never presses the last tapped button).
- **Quarter card:** the current quarter large, **Previous** and **Next**. Both
  ask for a second tap; Previous straight after Next undoes it in one (quarter,
  clock and screen put back).
- **Game setup** lists this week's games (Monday to Sunday, by the device's
  date) and later ones. Loading a game sets its cup's colours (the cup switch
  is gone) and the bottom bar as the scorebug (Corner stays one tap away).
- **Overlay:** the pre-game countdown in the colour of "SPĒLE SĀKSIES PĒC:"
  (yellow on Dobele Cup, white on Jelgava's). Changing what is on screen goes
  through the cup's logo: the old graphic fades, the logo spins in at the centre
  with two rings in the cup's colours, then zooms away as the new graphic comes
  in (1.5 s). `src/live/render.js` (`switchTo`), `src/live/live.css` (`.sting`).

## Round 29 — score roll on the scorebug

- When a team scores, its name panel on the scorebug (corner and bottom bar)
  animates: logo and name fade out, the team's logo at the panel's full width
  rolls up through the panel and out of the top, then logo and name fade back
  in (about 1.6 s). The score box keeps its white flash and the +N tab.
  `src/live/render.js` (`roll`), `src/live/live.css` (`.tm`, `tm-fade`, `tm-roll`).

## Round 28 — live scoreboard for the streams

- **`/live/overlay/`** — one OBS browser source (1920 × 1080, transparent) for the
  whole stream, in place of a PNG per game plus the OBS timer. It shows what the
  operator picks:
  - **Pre-game:** the game's pre-game screen (`/obs/<game id>.png`) with a live
    countdown under "SPĒLE SĀKSIES PĒC:".
  - **Scorebug:** the stacked corner scorebug or the bottom-centre bar, in the
    cup's colours, with the quarter and game clock; a "+2 / +3" tab when a team scores.
  - **Break:** the cup's PĀRTRAUKUMS screen with the score by quarter between
    the title and the sponsors (Q1–Q2 at half-time, every quarter so far at other breaks).
  - **Nothing.**
- **`/live/admin/`** — the operator's controls, built for a phone (tablet too):
  pick the game from the schedule, +1/+2/+3, −1 fix, undo, start/stop clock
  (10-minute quarters, 5-minute overtimes, tenths in the last minute), ±1 s,
  set time, next quarter, the countdown (schedule time or in 5/10/15/30 min),
  layout, swap sides. The screen stays awake. Starting the clock switches to the
  scorebug; the Break button lights up when a quarter ends.
- The two are linked through Firebase's Realtime Database; only Google accounts
  allowed in the database rules can change the score. Settings in
  `src/live/config.js` — until they are filled in, the admin runs in test mode on
  its device and the overlay shows a sample scorebug.
- Both pages are kept out of the menu, the sitemap and search results, like
  `/obs/`. Checks: `tools/check.js` section 11.

## Round 27 — YouTube stream on finished games

- **Result cards** ("Iepriekšējās kārtas rezultāti"): a YouTube mark top right,
  in line with the stage name and the scores, when the game has a stream. Only a
  sign — the card still opens the game page.
- **Game page:** white **Spēles tiešraide** button under the date and hall; opens
  the stream on YouTube in a new tab. Shown on both cups' colours.
- The link comes from Kalendārs → **YouTube saite** (filled by the sheet script).
  The importer reads it (`yt` in `src/sheet.json`); a link that isn't a YouTube
  link is reported as a warning and not shown. The season template has the column
  last, where the script keeps it.

## Round 26 — new update times

- Automatic "Atjaunot datus no tabulas" runs: Monday–Saturday once at 12:00,
  Sundays every 15 minutes from 09:00 to 18:00 (Riga winter time; GitHub's
  schedule is in UTC, so in summer time each run is an hour later).

## Round 25 — automatic data updates switched on

- "Atjaunot datus no tabulas" now also runs on its own: every 3 hours every
  day, and every 30 minutes on Sundays 09:00–19:30 UTC (11:00–21:30 Riga winter
  time). The manual button still works for an instant update. A run with no
  changes publishes nothing; a run that finds sheet errors changes nothing and
  GitHub emails about it.

## Round 24 — YouTube streams: auto-start off

- Sheet script (`apps-script/youtube.gs`): new streams are created with
  **auto-start off** (auto-stop stays on), as the organisers asked on 30 Oct —
  OBS streaming puts the stream in preview, the operator clicks **Go Live**.
  Upcoming streams that already exist are switched on the next run (their other
  settings — DVR, latency, embedding — are sent back unchanged). Live or finished
  streams are never touched. Settings in `CONFIG.AUTO_START` / `AUTO_STOP`.

## Round 23 — OBS half-time screens

- `Poster.renderBreak`: last season's "PĀRTRAUKUMS" screen, one per cup —
  frame darkened like the pre-game overlay (60 %), the cup's round logo top left,
  PĀRTRAUKUMS top right (positions from last season's image), and the same
  sponsor band as the pre-game overlay (shared `sponsorBand`, so switching
  screens in OBS doesn't make the band jump).
- `/obs/` lists both at the bottom ("Pārtraukums", always there):
  `/obs/partraukums-dobele.png`, `/obs/partraukums-jelgava.png`. Rebuilt with
  every site update, so a sponsor change reaches them too.

## Round 22 — OBS pre-game overlays + the operator's page; new Jelgava vertical logo

- **Overlay:** `Poster.renderOverlay` (src/poster.js) — the organisers' Photoshop
  "Pregame overlay" (positions, sizes, colours read from the PSD): 1920×1080 PNG,
  the frame darkened with #020202 at 60 % (Photoshop had 90 %; organisers chose
  60 % on 29 Oct) so the camera shows through, the cup's vertical logo, TIEŠRAIDE
  top right, team logos with PRET, "SPĒLE SĀKSIES PĒC:" (yellow / white for
  Jelgava) with room for OBS's own countdown, sponsors on the thumbnails' jagged
  white band. Anton stands in for Impact.
- **Operator's page `/obs/`** (tools/obs_page.py): not in the menu, sitemap or
  search (noindex). Shows the coming game day (picked in the browser by date,
  plus any other game day within 6 days) with each game's overlay, a PNG
  download (`2026-11-01_11-00_lietus-spriditis.png`) and a ZIP per game day;
  "Rādīt visas nākamās spēles" shows the rest. Overlays and ZIPs are made by
  every build for each upcoming game whose teams are known (`dist/obs/`).
- **Jelgava vertical logo** replaced (round court emblem; original in
  `design/youtube/jssc-vertikals.png`) — used by thumbnails and overlays.
- `check.js`: /obs/ kept out of search and the sitemap, its links exist, one
  1920×1080 transparent PNG per game with known teams.

## Round 21 — season years in YouTube titles

- YouTube titles and descriptions name the season as in the rules: "2026./2027. gada
  Dobeles basketbola čempionu kauss" / "2026./2027. gada JSSC Izaicinājuma kauss"
  (was "2026. gada"). Longest real title 89 characters; all stages still fit within
  YouTube's 100 with the game number. Streams already created are updated on the
  sheet script's next run (no manual edits).

## Round 20 — YouTube streams (feed + thumbnails + sheet script)

- **YouTube feed:** every build writes `dist/youtube/speles.json` — each game not
  played yet with its start time (UTC), YouTube title and description (rules agreed
  28 Oct: `home short - away short | 2026. gada <cup> - <stage>`, game number for
  two-game ties and best-of-3 only while ≤ 100 characters; Jelgava cup as "JSSC
  Izaicinājuma kauss"; "Dobeles čempionu kauss" if still too long), playlist,
  whether both teams are known (slot codes resolved by the engine) and whether a
  "Ja vajag" game is needed. Built by `tools/youtube_feed.js` inside the
  pre-render browser, so it matches the site.
- **Thumbnails:** `dist/youtube/<game id>.jpg`, 1920×1080 (laid out at 1280×720),
  for every game whose teams are known — `Poster.renderThumb` in `src/poster.js`,
  last season's "TIEŠRAIDE" card reworked with the organisers: dark concrete
  background (`assets/youtube/fons.jpg`), the cup's vertical logo on the left
  (`assets/youtube/<cup>-vertikals.webp`, originals in `design/youtube/`),
  TIEŠRAIDE in wide grey letters with the top of the Š level with the panel,
  both crests (sized by area) with a white "PRET" between them, and the sponsors
  on the posters' jagged white band at the bottom, clear of YouTube's
  bottom-right badge.
- **Team logos from the originals (whole site):** Buki, Doks, Īle, Jaunpils,
  Skandijs, Sprīdītis, Valauto and Vilki now have their original files in
  `design/teams/` (1000–3000 px; were 160 px copies from last season). The site's
  copies (`assets/teams/`, 256 px) are remade from them, so logos are sharp
  everywhere (pages, posters). `prepare_assets.py youtube` makes 600 px copies for
  the thumbnails (`assets/youtube/teams/`); crests there are sized by area, so a
  wide logo looks as big as a round one.
- **Season sheet script:** `apps-script/youtube.gs` (+ `appsscript.json`, install
  steps in `apps-script/README.md`). Creates or updates one scheduled stream per
  game for the next 7 days, sets the thumbnail and playlist, writes the link into
  Kalendārs → "YouTube saite", emails a report; menu "YouTube" in the sheet;
  Mondays 09:00 once switched on. The importer ignores the extra column.
- `check.js`: YouTube limits for every feed entry (title 1–100 characters,
  description ≤ 5000 bytes, no < or >) and a thumbnail under 2 MB for every game
  with known teams.

## Round 19 — released 28 Oct 2026: Garage Barber logo readable on white

- Garage Barber's logo keeps its white disc and transparent outside, but the
  text, garage, chair and barber poles are now black, so it shows on the white
  sponsor strip and sponsor pop-up. Same path, no sheet change.

## Round 18 — released 28 Oct 2026: new Garage Barber logo

- Garage Barber's logo replaced with the white version they sent, at the same
  path (`assets/sponsors/garage-barber.webp`), so the sheet needs no change.
  Note: it is white on transparent, so on the white sponsor strip and sponsor
  pop-up it does not show.

## Round 17 — released 27 Oct 2026: smaller cookie button

- The cookie button is 30 px (was 44 px) on every screen, with a smaller icon;
  the tappable area still reaches 44 px. On phones it sits lower: 8 px from the
  bottom and 10 px from the right edge (computers: 14 px).

## Round 16 — released 27 Oct 2026: floating cookie button

- **Cookie settings:** a small round button (44 px) with a cookie icon in the
  bottom-right corner replaces the "Sīkdatnes" footer link. It appears once the
  visitor has chosen ("Piekrist" or "Atteikties"), opens the cookie banner again
  to change the choice, hides while the banner is open, and comes back after the
  new choice (keyboard focus returns to it). Label "Sīkdatņu iestatījumi".
- `check.js`: the button is never saved in a pre-rendered page.

## Round 15 — released 27 Oct 2026: Google Analytics with a cookie banner

- **Google Analytics** (`G-G9W635957K`) on dobelesbasketbols.lv, only after
  the visitor agrees. Banner text: "Mēs izmantojam Google Analytics sīkdatnes,
  lai veidotu statistiku par tīmekļvietnes apmeklējumu. Tās saglabāsim tikai
  tad, ja piekritīsiet." Buttons "Atteikties" / "Piekrist", the same size.
- Before "Piekrist" nothing is sent to Google and no cookies are set. The
  choice is kept in the browser. **"Sīkdatnes"** in the footer opens the
  banner again; "Atteikties" switches tracking off and deletes the `_ga` cookies.
- Analytics only (ads storage denied). One page view per address, sent by the
  site itself after the page title is set — Google's own "page changes based
  on browser history events" must be off in the stream's enhanced measurement.
- Not loaded in previews, local builds or the pre-renderer; `check.js` makes
  sure no page is saved with the Google tag or the banner in it.

## Round 14 — released 27 Oct 2026: new sponsor Spēka Stacija

- **Spēka Stacija** (fitnesa studija, Dobele) joins the sponsors as
  Atbalstītājs, 15th in the order: footer, Sponsori page (with its description
  and Instagram link from the sheet) and the poster sponsor bands.
- Logo `assets/sponsors/speka-stacija.webp` (259×200, transparent), made with
  the sheet importer's own processing; original in `design/sponsors/`. The
  sheet's Sponsori row links `https://dobelesbasketbols.lv/assets/sponsors/speka-stacija.webp`
  (ID `speka-stacija`), which the importer keeps as the site's own logo.
- Sponsor data from the sheet ("Atjaunot datus no tabulas" run on this branch).

## Round 13 — released 26 Oct 2026: new Brocēni logo

- **Brocēni:** new logo — the Brocēni coat of arms (blue and silver shield
  with a white water lily), without the "BROCĒNI" lettering of the old one.
  Original in `design/teams/broceni.png`, web copy made with
  `tools/prepare_assets.py teams broceni` (256 px square, like the other
  newer logos). Shows everywhere a team logo appears: team pages, tables,
  games, calendar and posters.

## Round 12 — released 26 Oct 2026: new poster photos, Latvian accents, calendar

- **New poster photos:** 6 for the next-round posters (photo strip) and 12 for
  the results posters (full photo), shared by both cups; each with its own crop.
  Last season's photo strip and the three earlier results photos are gone.
- **Latvian accents sit on the letter again:** headings showed the bar of Ā, Ē,
  Ī, Ū pushed to the right (e.g. "IZAICINĀJUMA KAUSS"). The site now serves its
  own fonts (`assets/fonts/*.woff2`, made by `tools/prepare_assets.py fonts`)
  instead of Google Fonts: one file per weight with every Latvian letter.
  No requests to Google any more.
- **Calendar:** the cup switch is gone; the calendar always shows both cups. The
  team picker starts on "Visas komandas" every time the calendar is opened (no
  longer remembered between visits).
- **Calendar day pop-up:** logo + short team name on every screen, nothing cut
  off with "…"; places not decided yet ("A grupas 3. vieta") wrap.
- **Home page, next round:** full team names on phones too; long names wrap.
  Home – away on one line from 960px; tablets stack the two teams.

## Round 11 — released 25 Oct 2026: real addresses, open to Google

- **Every page has its own address:** `/`, `/jelgava/`, `/kalendars/`,
  `/dobele/kopvertejums/`, `/dobele/komandas/` and `/dobele/komandas/<team>/`,
  `/dobele/lideri/`, `/dobele/statistika/` and `…/statistika/komandas/`,
  `/dobele/speletaji/<team>/<player>/`, `/dobele/sponsori/`, the same under
  `/jelgava/`, and game pages `/speles/2026-27/<game id>/` (the season is in the
  address because game IDs start again every season). Old `#…` links forward.
- **Readable by search engines:** each address is a real page with its content
  already in the HTML (pre-rendered in a headless browser at build time), its own
  title and description, a canonical address, and schema.org match data on game
  pages. `sitemap.xml` (player pages once the player has played in that cup, game
  pages once played), `robots.txt`, a 404 page; the "noindex" block is gone.
- **Link previews** (Facebook, WhatsApp, Messenger): page title and description
  with one image per cup (`assets/og/dobele.png`, `jelgava.png`).
- In the browser nothing changes: the app moves between pages without reloading,
  the back button works. Previews keep one file, addresses after `#`.
- Shared styles, scripts and data are cache-busted files under `assets/`.
- Checks cover every page (title, description, canonical, preview tags, heading),
  the sitemap, robots.txt and every link between pages.

## Round 10 — released 25 Oct 2026: the real season goes live

- **Real data on the live site; test mode off.** No "Testa versija" notice, no
  made-up games or players, no fixed test date: the site uses today's date in
  Latvia. Previews keep the demo season and its stage bar.
- **Games** come from the sheet's "Kalendārs" (76 games: IDs, stages, rounds,
  pairs, slot codes) together with basket.lv. A basket.lv game is tied to its
  calendar row by cup + the two teams (slot codes such as A1, K4, W:SF1 resolved
  from the results so far) + the nearest date. basket.lv wins on date, time,
  hall, home/away, score, quarters and box scores; "Lēmumi" always win
  (no-shows 20:0, annulled results, corrections, drawing lots).
- **Players:** each cup's registered players from basket.lv (names and teams
  only — no birth dates, sizes, nationality or photos). Team pages list them
  before the first game; shirt numbers are shown per game in box scores only.
- **MVPs and monthly MVPs** from the sheet's "MVP" / "Mēneša MVP" tabs, with the
  stats from the box scores.
- **basket.lv reader** (`tools/basket_sync.py`): games, results and box scores,
  both of basket.lv's lists (Kalendārs and Rezultāti), the 2026/27 one-season
  pages, registered players.
- **Sheet importer** reads Kalendārs, MVP, Mēneša MVP and Lēmumi with Latvian
  errors per row; the template (`tools/season_sheet.py`) writes them back.
- **Update button** ("Atjaunot datus no tabulas"): reads the sheet and basket.lv
  and builds the season (`tools/real-season.js`, report in the job summary).
  Manual only for now. It can also be started on a test branch, where it saves
  the data to that branch and does not publish.
- **Game addresses** use the sheet's IDs: `#spele-dbck-gr-01`.
- Team rebounds are part of team totals (game pages, team and stats pages), as on
  basket.lv. A drawn lot ("Izloze") decides a tie that the rules leave level.

## Round 9 — released 22 Oct 2026 (PR #13)

- **New page "Statistika"** (menu, after Līderi; `#dobele-statistika`,
  `#dobele-statistika-komandas`, same for Jelgava):
  - Spēlētāji / Komandas switch; "No" / "Līdz" dates filter both views;
  - players: every player of the cup with per-game averages and shooting
    percentages, sortable by any column (starts by points per game), team filter
    and name search; the chosen sort stays when the dates change;
  - teams: record, points scored / allowed and team averages, sortable;
  - points, rebounds and assists in bold; rows open the player / team page.
- **Player pages** (`#<cup>-speletajs-<team>-<name>`): header with games, points,
  rebounds, assists and efficiency for the season; "No" / "Līdz" dates (opens on
  the whole season); 11 tiles in three groups (attack and efficiency, precision,
  defence) with a sparkline and a trend icon (zigzag up / down, green good / red
  bad, turnovers the other way round; nothing when about the same or under 3
  games); a per-game chart with the cup average for the period; the player's
  games (bold rebounds and assists, rows open the game).
- **Player names link** to the player page on Līderi, team pages (leaders,
  roster), game pages (leaders, box scores) and Statistika; not in the MVP blocks.
- **Līderi:** new "Sezonas rekordi" — best single-game points, rebounds, assists,
  3-pointers made, steals and efficiency (top 5, date links to the game).
- **Kopvērtējums:** lists of all round MVPs and monthly MVPs this season, with the
  award's sponsor (Tērvete / Jaunpils), below the running stage and above
  "Iepriekšējie posmi"; a list with no MVPs yet is not shown.
- **Menu:** white background, black text on both cups.
- **Sponsor logo:** `assets/sponsors/sporta-punkts.webp` (Sporta Punkts / PEAK,
  400×122), ready for the sheet's Sponsori tab (ID `sporta-punkts`).

## Round 8 — released 20 Oct 2026 (PR #12)

- **New page "Līderi"** (menu, after Komandas; `#dobele-lideri` / `#jelgava-lideri`):
  top five players of the whole cup, cards like the team-page leaders with team
  logo and short name. The header logos switch the cup; the cup's name is above
  the title.
  - Uzbrukums un efektivitāte: points, assists, efficiency per game.
  - Precizitāte: field goal, 2-point, 3-point and free throw percentages with
    made/attempted; at least 5 / 3 / 2 / 2 attempts per game.
  - Aizsardzība: rebounds, steals, blocks per game.
  - Dzelzs vīri: games played (with total minutes; ties by minutes) and minutes
    per game.
  - Averages and percentages count players with at least half of their team's games.
- **Category band on cards:** round MVP, team-page leaders and Līderi cards show
  the category in a band across the top — black with yellow text (Dobele), white
  with blue text (Jelgava), larger text, more room above the name.
- **Monthly MVP** (presented by Jaunpils Pienotava, each cup its own):
  - shown with the first round of a new month (after the cup's last round: the
    last month's), next to the round MVP;
  - with both MVPs, two blocks side by side on desktop (stacked on phones), each
    in the phone layout;
  - inverted colours: band in the card colour, body black + yellow (Dobele) or
    white + blue (Jelgava);
  - month averages (points, rebounds, assists) and games, from the box scores.
  - Sheet: settings "DBČK/JSSC mēneša MVP sponsors" and a "Mēneša MVP" tab (read
    from sync step 2). Demo season has a monthly MVP per cup per month.

## Round 7 — released 20 Oct 2026 (PR #11)

- **Home header:**
  - the cup logo is sized to the text: its top lines up with the top of
    "Sezona 2026/27", its bottom with the bottom of the title's last line;
  - the title size adapts so its longest line fits, the same for both cups
    (phones: three lines; wider screens: two);
  - the season bar runs the full width under the logo and the titles.
- **Season bar:** a rocket badge at the start, matching the trophy at the end.
  The rocket fills with the cup colour once the first game is played; the
  trophy once the final is played.

## Round 6 — released 20 Oct 2026 (PR #10)

- **Cup titles (home):** both cups break the same way, with the cup type on
  the second line ("Čempionu kauss" / "Izaicinājuma kauss"). They share one size
  that keeps the longer first line on one line (phones: the first line may
  wrap). There is more space between the lines for Č, Ē, Ā.
- **Previous round on phones:** cards about 83% wide, so about a fifth of the
  next card shows; thinner edge fade.
- **Calendar:**
  - opens on the current month (within the season);
  - team and cup filters keep the chosen month;
  - phones: the month grid shows logos only (no win/loss tag or score);
  - with a team selected, the month list shows date · own logo · time or score
    · opponent logo (short names below) · cup logo, without stage, round or
    win/loss tags;
  - the cup switch reads Visi · Čempionu kauss · Izaicinājuma kauss in three
    equal boxes (names wrap on phones);
  - Safari on iPhone: the team list closes after picking.
- **Results poster:**
  - cup logo in the top-right corner, 40% see-through;
  - title and date centred (lower on the 4:5);
  - darker photo;
  - team logos and scores about 1.5× larger;
  - 4:5: team logos next to the score.
- **Next-round poster:** the stage + round line and the Hope Cup label are as
  big as the date + hall line, with a little more room below.
- **Story posters (both):** sponsor logos kept 190 px from the sides, because
  Reels previews crop the edges.

## Results slider — released 20 Oct 2026 (PR #9)

- **Previous round as score cards** on both cups' home pages: stage tag, both
  teams with scores, two-leg total where it applies, time and "Statistika ›".
- **One row for the whole round.** All cards side by side when they fit (computers);
  otherwise a looping slider (phones, tablets) that drifts slowly, can be
  swiped / dragged / scrolled sideways, pauses on touch, hover and keyboard
  focus and drifts again 3 s later. No drift when the device asks for reduced motion.
- **Qualification group rounds:** no section headings; group games and the
  Hope Cup game share the row, by time. Card tags "Kvalifikācijas grupa" and
  "Cerību kauss · 1. pusfināls" (the full name stays everywhere else).
- Short team names on the cards.

## Own domain — released 20 Oct 2026 (PR #8)

- The site is at https://dobelesbasketbols.lv/ (registered at SigmaNet, DNS with
  DNSSEC there; HTTPS from GitHub Pages). The old github.io address forwards.

## Season sheet sync, step 1 — released 19 Oct 2026 (PR #7)

- **Real 2026/27 teams and sponsors from the organisers' sheet:** Lietus,
  Jelgava BJSS U19 and U17 join (new logos); Līvbērze, Auce and Bēne leave.
  Sponsor names, descriptions and links, the tournament's Facebook / Instagram /
  YouTube in the footer, short names as the organisers set them.
- **The site reads the season Google Sheet:** tabs "Iestatījumi", "Komandas",
  "Zāles" and "Sponsori" (`tools/sheet_sync.py` → `src/sheet.json`). Calendar,
  MVP and Lēmumi are not read yet.
- **Demo games for the real teams:** generated for the sheet's teams and halls;
  the real groups are used once the draw (6 + 6) is in the sheet.
- **From the settings tab:** season, full cup names (title, standings, page
  description), MVP sponsor per cup (its white logo if there is one, else the
  name), sponsors page text, footer text, and the tournament's own Facebook /
  Instagram / YouTube / TikTok icons in the footer (empty = no icon; the
  placeholder icons are gone).
- **Logos from the sheet:** a Google Drive link in "Logo (saite)" (teams and
  sponsors) is downloaded, trimmed and resized; an empty cell keeps the current
  logo. Sponsors added or removed in the sheet appear in / disappear from the
  sponsors page, footer and posters.
- **"Atjaunot datus no tabulas"** (GitHub Actions, run by hand): sheet → checks
  → build → commit → publish. Errors stop it with a Latvian list of tab, row and
  what to fix; the site stays as it was.
- **Template:** logo link columns, a check column in "Komandas", new settings
  rows, "Kā lietot" rewritten for this step (logos, publishing, the update
  button). `src/sponsor-info.json` is replaced by `src/sheet.json`.

## Round 5 — released 19 Oct 2026 (PR #6)

- **Komandas** (menu): all teams as logo tiles, alphabetical, no groups and
  no cup switch. Each tile opens the team page.
- **Team page:** back link and cup switch (Čempionu / Izaicinājuma kauss) on
  top; a highlighted block styled like the round MVP card (logo, name, group,
  table position, games / wins / losses, last five games) for the selected
  cup; then, in order: team averages as a table (value, cup average, rank;
  points, shooting, other), leaders as MVP-style
  cards with the top three per category (per game, at least half of the
  team's games), roster (name, games, points, rebounds, assists, FG %, 2P %,
  3P %, steals, blocks, efficiency per game; no shirt numbers), next three
  games in the selected cup, all results. Forfeits count in the record only.
- **Win / loss chips everywhere:** green "U", red "Z" (team pages, calendar
  with a team filter).
- **Team averages table:** columns "Komanda", "Kausa vidējais", "Vieta kausā"
  (pill "2. no 12"); no bars.
- **Leaders:** sixth card, Efektivitāte (per game).
- **Sortable player tables:** click a column in the team roster or in a game's
  box score to sort (high → low, again for low → high; names A → Ž). Totals and
  "did not play" rows stay at the bottom. The roster starts sorted by points.
- **Calendar list:** the next game day is filled gold with dark text, like
  its square in the month grid.
- **Menu:** only built pages (Sākums, Kalendārs, Kopvērtējums, Komandas,
  Sponsori); the "Drīzumā" items are gone.
- **Next-round posters:** the stage + round line moved from the header to
  just above the games, styled and spaced like the Hope Cup label.
- **Next-round card:** inside a step lighter again (blue / red).
- **Next-round Story poster:** more space between the header (cup, date +
  hall) and the stage label, and the games sit lower, using the spare height
  above the sponsors.
- **Links:** team names in the standings tables and on game pages open the
  team page.
- **Season sheet:** optional team fields in "Komandas" (town, description,
  website, Facebook, Instagram, TikTok), shown on the team page when filled.

## Round 4 — released 19 Oct 2026 (PR #5)

- **K group renamed** to "Playoff kvalifikācijas grupa" everywhere it shows:
  stage heading, legend, notes, game tags, game page, calendar, both poster
  types, demo bar. Its places show as PK1…PK8 (semifinal seeds, note); the
  slot codes in the data stay K1…K8. The table card no longer repeats the name.
- **Page titles:** more room between the small line and the big title
  (Kopvērtējums, Kalendārs, Sponsori), so Ā, Ē, Ī, Ū clear the line above.
- **Season progress bar** under the title on both cup home pages: first game
  date, final date with a trophy, filled by date, dot for today, ticks where each
  stage starts. Empty before the season, full with the trophy lit after the final.
- **Sponsori page** (menu, both cups): thank-you text, Ģenerālsponsori (3) and
  Atbalstītāji (10) as large logo tiles; a tile opens a pop-up with the logo,
  level, description and website / Facebook / Instagram / TikTok buttons (only
  the filled ones). Content from the sheet's new "Sponsori" tab
  (`src/sponsor-info.json`). Footer logos unchanged.
- **Phones:** "Dalīties" moved under the previous-round results (right) and
  under the next-round card (right, with "Viss kalendārs" on the left).
- **Next-round card:** inside is a lighter shade of the page colour (blue on
  Dobele, red on Jelgava), so it stands out from the page.
- **Season sheet template:** "Sponsori" tab, renamed stage, single-game
  Challenge Cup semifinals; the builder now lives in `tools/season_sheet.py`.

## Round 3 — released 15 Oct 2026 (PR #4)

- **Challenge Cup format.** Semifinals are one game (were two-game aggregate).
  1/8 and 1/4 finals stay two-game aggregate; the final is one game. Engine,
  bracket labels and the mock season follow.
- **Results posters ("Dalīties" on the previous-round block).** Same pop-up and
  two formats as the next-round posters, for every round of both cups. Full
  photo under a dark see-through tint (gold for Dobele, red for Jelgava), cup
  logo centred about 10% from the top on both formats, "Rezultāti" and the
  date of the games, then home logo · score · away logo per game (winner's
  score brighter), a small line under the score for series standings,
  aggregates, overtime and forfeits, the sponsor band and the notice bar.
  Every round's games sit under a stage label in a cup-coloured pill ("Grupu turnīrs · 3. kārta", "K grupa · 2.
  kārta", "Cerību kauss · 1. pusfināls", "Pusfināli · 2. spēle",
  "Astotdaļfināls · 1. spēle", "Pusfināls", "Fināls"); on Dobele finals day
  each game gets its own ("Bronzas fināls", "Zelta fināls"). The photo fills
  only the area above the sponsor band, so it is zoomed out as far as possible.
- **Photo pools.** Separate pools for next-round posters and results posters
  (`use` in `src/poster-photos.json`); photos are kept up to 2000 px, and the
  results Story prefers upright photos. Results pool: three upright photos from
  last season.

## Test site date — 15 Oct 2026

- The test site now shows 5 January 2027: Dobele K group after round 1 (next:
  K group round 2 + the first Hope Cup semifinal) and the Challenge Cup after
  the first leg of the 1/8 finals (next: second leg). Previously 10 March 2027
  (both cups in the semifinals).

## Round 2 — released 15 Oct 2026 (PR #2)

Everything requested after PR #1 was merged (14 Oct 2026). Ships together as the
next deployment.

- **Round posters ("Dalīties").** A share button on the next-round block opens two
  posters for that round: a 4:5 feed post and a 9:16 Story/Reel. They follow
  last season's Dobele poster: action photo, jagged edge, coloured panel with the
  cup name, date and hall, stage, the games (home · time · away), sponsor
  logos and the photo/video notice. The Jelgava cup uses its own colours; the
  three header lines are black (Dobele) / white (Jelgava). Hope Cup games in a
  K group round get a label. Team names use one size for the whole season (set
  by the longest names); the time box is deliberately smaller. Font: DIN
  Condensed where available (iPhone, Mac), otherwise Barlow Condensed. Phones
  share directly to Instagram/Facebook; computers download the JPG.
- **Where the posters apply.** Dobele group stage and K group (incl. Hope Cup
  games), Jelgava 1/8 and 1/4 finals. Semifinals and finals of both cups get a
  separate template later; no share button there for now.
- **Poster details (review 15 Oct).** Story poster: header sits lower under the
  photo and closer to the games. The Hope Cup game is always last, in its own
  section with extra space above it and its label right on top of it (no line).
  Pop-up shows only the title, the two previews with their platform/ratio line
  and the buttons; the bottom note now says "social networks".
- **Home page tidy-up (both cups, desktop and phone).** Header shows only the
  logo with the season and cup name centred next to it (stage and next-round
  date removed). No line of stage/date/hall under "Iepriekšējās kārtas
  rezultāti" and "Nākamās kārtas spēles". The round MVP follows the results
  without its own heading. On phones "Dalīties" sits above the schedule card and
  "Viss kalendārs ›" below it, both on the right.
- **Second review (15 Oct).**
  - Posters: a bit more space between the "Cerību kauss" label and its game.
  - K group table on phones: no A1/B2… tags next to the (short) team names.
  - Jelgava bracket: teams that go straight to the quarterfinal get a box the
    same size as the game boxes, without the "Brīvs" label, saying
    "Automātiski kvalificējas ceturtdaļfinālam" with their quarterfinal dates.
  - Calendar with a team selected: desktop shows "VS" + the opponent's logo;
    phones show a small cup logo in the corner of the day.
  - Game page header centred: cup, stage + game, result, date/time/hall,
    status line, series game buttons (no extra "Sērija"/"Summā" block).
  - Team comparison: the better team's bar gets the cup colour, the other is white
    (fewer is better for turnovers and fouls).
  - Game leaders on phones: centred tiles — category, number, logo + first name
    and surname on two lines.
  - Box score: total rebounds (AB) and assists (RP) in bold like points.
  - Next-round schedule card: thicker outline.
- **Photo pool.** One shared pool for both cups; the system picks the photo
  per round, cycling through the pool. Stand-in photo from last season until
  the new photos arrive.
- **Sponsors 2026/27.** 13 sponsors in the footer and on the posters: Dobeles
  novada pašvaldība, Jelgava, Jelgavas Sporta servisa centrs, Tērvetes alus
  darītava, Jaunpils pienotava, Dobeles dzirnavnieks, Nākotne, Nordcrunch,
  Ozols Pub, Garage Barber, Sporta bode (sportabode.eu), Balevich Media,
  Kebabmix. Perwoll removed. Logos are web-optimised and sized to the same
  visual weight.

## Round 1 — first release (PR #1, 14 Oct 2026)

Home pages for both cups, game pages with box scores, calendar, Kopvērtējums,
tournament engine, mock 2026/27 season, GitHub Pages deployment.
