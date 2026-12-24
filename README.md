# Ithaca Live Music

A simple web calendar of upcoming live music shows and venue info around Ithaca, NY.

## Running it locally

No build tools needed — it's plain HTML, CSS, and JavaScript. Because the page loads
`shows.json` with `fetch`, most browsers require it to be served over `http://` rather
than opened directly as a file. If you have Python installed:

```bash
python -m http.server 8000
```

If not (this machine didn't have Python or Node installed), you can use the included
PowerShell server instead:

```powershell
powershell -ExecutionPolicy Bypass -File .claude/serve.ps1
```

Then open `http://localhost:5500` in your browser. (Port 8000 is blocked by Windows on
some machines as a reserved/excluded port — 5500 avoids that.)

## Editing shows

All show and venue data lives in [`shows.json`](shows.json). Each entry looks like:

```json
{
  "band": "Band Name",
  "venue": "Venue Name",
  "date": "2026-10-15",
  "time": "8:00 PM",
  "genre": "Rock",
  "price": "$10",
  "link": "https://venue-website.com",
  "performerLink": "https://band-own-website.com"
}
```

`link` is usually wherever the show itself was found (the venue's event page, a ticket link, a
concert calendar) and renders as a "Details" link. `performerLink` is optional — the band/artist's
own website or social page, if known — and renders as a separate "Artist Site" link alongside it.
Leave it out if you don't have one; most entries won't.

Add, remove, or edit entries in that file and refresh the page — no code changes needed.

Venue locations (for the distance feature below) live in [`venues.json`](venues.json),
keyed by the exact venue name used in `shows.json`:

```json
{
  "Venue Name": {
    "address": "123 Main St, Town, NY 12345",
    "lat": 42.1234,
    "lng": -76.5678
  }
}
```

If you add a show at a venue that isn't in `venues.json` yet, distance sorting will just
skip it (it'll still show up in the list, just without a distance badge).

### Adding a venue from the page itself

Click **"+ Add Venue"** next to the venue dropdown, enter a venue name and an address, town,
or zip code, and click "Save Venue" (or press Enter). It geocodes the address the same way
the location search does, then adds the venue to the dropdown so you can filter by it.

This is meant for registering a venue's location quickly — it does **not** save to
`venues.json` in the repo. It's stored in your browser's `localStorage`, so it sticks
around on reloads but only on that one browser/device, and won't show up for anyone else
who opens the site. To make a venue permanent for everyone, add it to `venues.json` by hand
(or ask whoever maintains the site to). You'll still need to add an entry in `shows.json`
for any actual show at that venue — adding the venue alone doesn't create a show.

### Managing what you've added

Click **"⚙ Manage"** to see everything you've added yourself (venues and followed bands) in
one place, with **Rename** and **Delete** for each. Renaming a venue lets you fix its address
too (it re-geocodes if you change it) without losing or re-typing anything.

This only lists your own local additions — not the shared data in `shows.json`/`venues.json`.
If something there is wrong, ask to have it corrected instead of trying to edit it here.

(Note for anyone extending this app: the management UI intentionally avoids `prompt()`,
`confirm()`, and `alert()` — in at least this app's own testing environment they either threw
an error or silently returned `false`/did nothing, so they can't be relied on. Everything uses
inline HTML forms instead.)

## Filtering and distance

- **Date dropdown** — "All Dates" (default) or "Next 1 day" through "Next 7 days," which
  filters to shows happening between today and that many days out.
- **Sort: Performer/Artist (A-Z)** — alphabetical by band/artist name.
- **Distance filter** — the location box defaults to zip code 14850 (Ithaca) on page load, so
  distance badges and the filter are ready immediately with no setup. Type a different zip
  code, town, or address and click "📍 Set Location" (or press Enter) to change it. This looks
  up that place using [OpenStreetMap's free Nominatim geocoding service](https://nominatim.org/)
  to turn it into coordinates, then does all the distance math in your browser using the venue
  coordinates in `venues.json` — no location data is stored anywhere, it just lives in the
  page until you reload (at which point it resets back to the 14850 default). Once set, every
  show gets a distance badge, and the "Any Distance" dropdown next to the location box narrows
  the list to shows within 5/10/15/20/30/50 miles. Clicking "🔄 Refresh" reloads the show data
  without resetting a location you've changed.
- These combine with the search box and venue dropdown, so you can e.g. search "blues",
  filter to next 3 days, and narrow to shows within 15 miles all at once.
- **Favorites (★)** — click the star next to any band/artist name to mark them a favorite
  (saved in your browser). Favorited-band shows always float to the top of the list, ahead
  of everything else, regardless of the current sort or filters, and get a highlighted
  border. They're also starred and moved to the top of the band/artist dropdown.
- **🔄 Refresh** — re-loads `shows.json` and `venues.json` from disk without a full page
  reload, so your search text, filters, sort, and location stay put. Useful after
  `shows.json` gets updated (by hand or by Claude) while the page is already open — a plain
  browser reload works too, but this keeps your current view intact.

## Visitor stats (private)

Two ways to see how many people have visited the live site — neither is visible to visitors,
both are only meaningful to you:

- **GitHub's built-in traffic graph**: go to the repo on GitHub → **Insights** → **Traffic**.
  Shows visits and unique visitors for the last 14 days, plus top referrers and paths. No setup,
  only visible to you (or anyone else with access to the repo).
- **Lifetime running total**: the page silently records one hit per page load (not tied to the
  🔄 Refresh button, so re-checking the app yourself doesn't inflate it) via a free, no-account
  counting service. Check the current total anytime by opening:
  `https://abacus.jasoncameron.dev/get/ithaca-live-music-mdelrosso/visits`
  The local-only "📊 Page Hits" button opens `hits.html`, which fetches that URL and shows the
  total as one large number. The raw URL returns JSON like `{"value": 42}` — not a public page, just a URL only you know to
  check. This depends on a third-party service staying online; GitHub's traffic graph above is
  the more durable option if this one ever goes away.

## Data sources

Every entry in `shows.json` is a real, researched show (no placeholder or made-up data). Two
standing rules for anyone (human or AI) adding to this file:

- **Never fabricate a date, performer, or venue.** If a real source confirms the show but not a
  specific time, use `"See Schedule"` (or similar) for `time` rather than guessing one.
- **Don't trust a blank-looking page.** A plain text fetch of a venue's own site can come back
  nearly empty for a JS-rendered site or one built on Google Sites/Wix/Squarespace — this has
  caused a real miss (Sep 29, 2026: The Boar's Nest 414's own "MUSIC SCHEDULE" page returned
  almost no text via a plain fetch and got wrongly logged as "no calendar found," when a full
  month-by-month schedule was one click away in the nav menu). Before concluding a site has no
  calendar, open it in a real browser, check a screenshot or the accessibility tree, and look
  for a dedicated events/schedule/calendar nav link — schedules are very often on a separate
  page, not the homepage.
- **Verify a recurring source's actual year before trusting it.** Weekly/annual sources (concert
  newsletters, festival listings) often get reused across years with near-identical titles and
  URLs — this has caused a real near-miss (Oct 1, 2026: a Jim Catalano newsletter titled "CNY
  Concert Calendar: Oct. 10-14" looked current but was actually published Oct 10, **2025**; its
  "Saturday, Oct 11" date didn't even match 2026's calendar, where Oct 11 is a Sunday). Before
  trusting a date from this kind of source, confirm its actual publish date/byline, not just the
  month/day in the title.

Pulled from each wine trail's or winery's own event listings as of September 17, 2026:

**Six Mile Creek Vineyard** — [its own live music calendar](https://sixmilecreek.com/live-music-%26-events),
which is more current than the wine trail aggregator and names a specific act each week

**Cayuga Lake Wine Trail** — each show links to its own specific event page on
[cayugawinetrail.com](https://cayugawinetrail.com/events/winery), not the general list
- Montezuma Winery, Hosmer Estate Winery, Lucas Vineyards

**Buttonwood Grove Winery** — [buttonwoodgrove.com/events](https://www.buttonwoodgrove.com/events)

**Seneca Lake Wine Trail** wineries (via each winery's own site):
- [Ventosa Vineyards](https://www.ventosavineyards.com/events) — weekly Wednesday music
- [The Oasis at Hazlitt 1852 Vineyards](https://hazlitt1852.com/events/) — Friday and Sunday music
- [Wagner Vineyards](https://wagnervineyards.com/events-calendar/upcoming-events-list/) — Summer Sundays Music Series

**Breweries** (all three are on Seneca Lake, in Burdett/Hector, NY — not Cayuga Lake):
- [Grist Iron Brewing Company](https://www.gristironbrewing.com/events-live-music) — own site, full weekly schedule
- [Two Goats Brewing](https://twogoatsbrewing.com/music-events) — own site, full weekly schedule
- Scale House Brewery — their own site (scalehousebrews.com/events) didn't return
  readable event listings, so only one date could be confirmed, sourced from
  [a local concert-calendar column](https://jimcat.substack.com/p/cny-concert-calendar-sept-17-22)
  instead of the venue directly. Check their site or Facebook page for anything beyond that.

Facebook event pages generally couldn't be scraped directly (they require a login), so
official winery/brewery/wine-trail websites were used instead wherever possible — same
information, more reliable.

**Ithaca Times / ithaca.com Live Music calendar** — [ithaca.com/local-events (Live Music filter)](https://www.ithaca.com/local-events/?_evDiscoveryPath=%2Flive-music).
Each show links to its own specific event page on that site. This source covers a much
wider area than just Ithaca (it stretches into Syracuse, Binghamton, and Owego), so only
shows within Tompkins County and the Cayuga/Seneca/Keuka Lake wine country were pulled in —
farther-out cities were skipped as outside this app's "around Ithaca" scope. This added:
- Ithaca venues: Hangar Theatre, Night Eagle Cafe (actually now hosted at the Lansing
  Performing Arts Center, not in Ithaca proper), Cornell University (a contra dance, not a
  band, but tagged as Live Music by the source)
- Cayuga Lake area: Bright Leaf Vineyard, O'Malley's Lakeside Tavern, Finger Lakes Cider
  House, Bet the Farm Winery
- Seneca Lake area: F2T Kitchen & Bar, Idol Ridge Winery & Alder Creek Distillery,
  Temperance FLX
- Keuka Lake (a third Finger Lake, newly added — roughly 35-45 min from Ithaca): Keuka
  Spring Vineyards, Keuka Brewing Co., Point of the Bluff Vineyards, Laurentide Beer Company
- More Ithaca/Geneva venues added on a second, deeper pass: Angry Mom Records (Ithaca),
  The North Farm, Smith Opera House, and Geneva On The Lake (all Geneva, on Seneca Lake's
  north end), and Quarry Ridge Winery (Union Springs, on Cayuga Lake's east shore)

(Ithaca Porchfest was considered but left out — it's 174 performers across 109 porches in
one afternoon, which doesn't fit this app's one-band-per-show model well. Check
[porchfest.org](https://www.porchfest.org/) directly if you want that lineup.)

Five entries (Sugar Bomb, Lotus Land - A Tribute to Rush, Mark Nanni Music at Geneva On The
Lake, and Just Joe at Quarry Ridge Winery) link to the general Live Music search page rather
than their own event page — the site's search widget became unresponsive while trying to
grab their specific links. The band, venue, date, and time are still confirmed accurate,
just the link is one step less precise for those four.

Only a snapshot of what was listed for the next couple of weeks was pulled — this source
adds new events constantly, so it's worth re-checking periodically for more. Its own
calendar also has date-range filters (This Weekend, Next Week, etc.) if you want to pull
further out yourself.

**Homer Center for the Arts** — [its Bandsintown venue page](https://www.bandsintown.com/v/10018890-center-for-the-arts-of-homer),
which listed its full confirmed schedule (36 shows, Sep 2026 through Apr 2027) in one
place. This venue (72 South Main Street, Homer, NY, about 25 min northeast of Ithaca near
Cortland) is a bit farther out than this app's usual Cayuga/Seneca/Keuka Lake scope, but it
was added because a user specifically registered it with the "+ Add Venue" button — a
reminder that adding a venue there only saves its name and location for filtering/distance,
it does **not** automatically pull in shows; those still have to be researched and added to
`shows.json` by hand (or asked for), which is what happened here. A couple of same-time
listings on Bandsintown (e.g. two acts both shown at 8 PM the same night) were merged into
one entry where they looked like the same show described two ways, rather than assumed to
be two simultaneous events.

### Venue audit: three venues with no shows (checked, not overlooked)

Three other user-added venues — **Americana Winery**, **La Tourelle**, and **The Boatyard
Grill** — show up in the dropdown but have zero entries in `shows.json`. That's not an
oversight; each was checked and none currently has a confirmed upcoming show:
- **Americana Winery** (4367 East Covert Road, Interlaken) — under new ownership and
  mid-remodel; no reliable current schedule
- **La Tourelle** (1150 Danby Rd, Ithaca) — its own listing says "no upcoming events scheduled"
- **The Boatyard Grill** (525 Taughannock Blvd, Ithaca) — runs a real "Summer Music Series"
  (confirmed lineup of ~13 bands), but the 2026 season already ended Sept 4; nothing
  scheduled again until presumably next summer

All three also had imprecise saved locations (all three had defaulted to the same generic
"Town of Ithaca" point because whatever was typed when adding them didn't geocode cleanly)
— that's now fixed with their real addresses in `venues.json`. Re-check these periodically;
if a real show gets announced, add it to `shows.json` the normal way.

**Hopshire Farm and Brewery** (1771 Dryden Rd, Freeville, NY, about 15 min north of Ithaca)
— another user-added venue, this one did have a real, current schedule: [its own events
page](https://hopshire.com/hopshire-events/) lists a confirmed Thursday-night lineup through
November. Added 11 shows (Sep 18 – Nov 20); a couple from earlier in September had already
passed and were left out. Its saved location was also imprecise (village-level, not the
actual farm address) and has been corrected in `venues.json`.

**The Inn at Taughannock** (2030 Gorge Rd, Trumansburg, on Cayuga Lake near Taughannock Falls)
— a real venue running "Tuesdays at Taughannock" (live music, $25 burger-and-a-drink, 5-8 PM
in their Enchantment Garden, now in its 4th season). This was initially left with no shows
added — every date found via inntfalls.com, Tompkins Weekly, and Downtown Ithaca listings was
already in the past, and none of those sources named a performer past Sept 1. It was
[flxmusic247.com](https://flxmusic247.com/) that finally confirmed the series is still
running: 3 shows added (Sep 22, Sep 29, Oct 6) with named performers, time inferred as 5:00 PM
to match the series' own stated start time since flxmusic247's calendar view didn't repeat the
time for each date.

**[flxmusic247.com](https://flxmusic247.com/)** — a calendar aggregator covering the *entire*
Finger Lakes region (it explicitly includes Canandaigua, Honeoye, and Skaneateles Lakes, plus
Lake Ontario and Wayne County — all well outside this app's scope). Only entries clearly
within Cayuga/Seneca/Keuka Lake country or already-covered venues were pulled in. Added, besides
the Inn at Taughannock shows above:
- Gerard Burke and Shin Hollow at the **Trumansburg Farmers Market** (new venue — Wednesdays
  4-7 PM in season at Trumansburg Village Park; exact park coordinates weren't separately
  geocoded, so its location is village-level)
- Cisco & The Soul Benders at O'Malley's Lakeside Tavern
- Jim Kerins and River Lynch at Idol Ridge Winery & Alder Creek Distillery (time inferred from
  that venue's other listed shows, since flxmusic247's calendar cell didn't repeat it)
- Mike & Angie and ROC Street, both part of an "Idol Ridge Hot Air Balloon Weekend" event

This aggregator's calendar view also cross-confirmed several existing entries as accurate
(Tate Williams, Liam Lawson, Major Keys Trio, the Hosmer Harvest Fest show), and listed several
more bands without naming a venue clearly enough to add confidently — those were left out
rather than guessed.

**Airy Acres Vineyard** (8011 Footes Corners Rd, Interlaken, on Cayuga Lake) — another
user-added venue with a real, complete schedule on [its own site](https://airyacresvineyard.com/upcoming-events/):
a Saturday-afternoon music series running June through September. Only the two dates still
upcoming (Sep 19, Sep 26) were added; everything from June through mid-September had already
passed. Its saved location was also imprecise and has been corrected via the new "⚙ Manage"
rename tool (see below) instead of by hand — a good real-world test of that feature.

A few entries note the recurring series name in parentheses (e.g. "Bobby Rowe (Music and
Mimosas)") because that's how the venue itself labels the event alongside the performer.

Two more Finger Lakes wineries host live music but didn't have confirmed upcoming dates
at research time:
- [Sheldrake Point Winery](https://sheldrakepoint.com/events/) — recurring "BBQ Nights with
  Live Music," Wednesdays 5-8 PM in season, specific bands posted closer to each date
- [Americana Vineyards](https://www.americanavineyard.com/) — under new ownership/remodeling
  as of 2026, live music schedule not yet published

Show schedules change and venues sometimes list acts as "tentative." Re-check these
sources periodically and update `shows.json` by hand.

### Refresh pass (September 19, 2026)

Re-checked every venue's original source for anything newer than what was already listed.
Most had nothing new (their schedules simply hadn't been updated since the last check) —
two genuinely had more:
- **Montezuma Winery** — one more "Tunes and Tots" date, Nov 13 (Major Keys Trio)
- **Two Goats Brewing** — 12 more shows running Nov 6 through Dec 18, extending its schedule
  well into December

One near-miss worth noting: Ventosa Vineyards' page appeared to show a December schedule
extending to Dec 30, but on closer inspection those specific dates were leftover from
**December 2024**, not 2026 — the page hadn't been updated for this year that far out. Nothing
was added from that; a source showing a date range isn't the same as it being confirmed for
the current year, so it's always worth checking the year explicitly, not just the month/day.

**[Bandsintown's Ithaca city page](https://www.bandsintown.com/c/ithaca-ny)** — checked for
the first time this pass (previously only individual venue pages on Bandsintown had been used,
never this broader city view). Like flxmusic247, its "Ithaca" radius pulls in Syracuse,
Auburn, and other clearly-too-far cities, so only in-scope venues were pulled from it. This
revealed a real gap: **State Theatre of Ithaca** (107 West State Street, downtown Ithaca) — a
real, sizable venue this app had somehow never included. Added 5 shows there, mixing music and
music-adjacent events consistent with how Homer Center for the Arts already handles it
(Of Monsters and Men, The Beatlemaniacs, Judy Collins, and — following the same judgment call
as Garrison Keillor and Welcome to Night Vale at Homer — Ira Glass and Fred Armisen's
music-themed show). Two pure stand-up sets (Brad Williams, Aziz Ansari) and two Ithaca Ballet
dance performances were left out as outside a live-*music* app's scope.

This same check also surfaced touring acts at venues already in the list: **Anberlin** and
**Gregory Alan Isakov** at Point of the Bluff Vineyards, **Lettuce** at Smith Opera House, and
**Rituals of Mine** at Homer Center for the Arts — all confirmed via their own ticketing pages,
not just the aggregator listing.

### Followed-band audit

Checked every band followed via "+ Add Band" for real upcoming shows. One found a real date:
**The Yardvarks** are playing Ithaca Porchfest tomorrow (Sep 20) at a specific porch — 917 N
Cayuga Street, 3:00 PM — confirmed via [John Simon's own gig calendar](http://www.johnsimonmusic.com/gig/).
This is an exception to skipping Porchfest as a whole: unlike the festival's 174 other acts,
this one has a specific address, time, and was directly relevant to a followed band, so it got
its own venue entry rather than being lumped into the festival-wide exclusion.

Two follow-ups worth knowing about:
- The followed entry is spelled **"The Yaardvarks"** (extra "a"), but the real band's name is
  **"The Yardvarks"** — that's how it's spelled in `shows.json` now, so the follow won't match
  this show until the followed entry is corrected. Use "⚙ Manage" → Rename to fix it.
- **John Simon** is also a real, followed band with zero *directly* matching shows — but he's
  the same performer already appearing as "John Simon, Dee Specker & Friends (Sunset Music
  Series)" at Six Mile Creek Vineyard (Sep 24). Local Finger Lakes musicians often play under
  several rotating group names (John Simon also plays in Radio London), so an exact-name match
  can miss real overlap like this.

No confirmed upcoming date was found for **The Dart Brothers** or **Radio London** — both are
real, active local bands, but nothing dated could be confirmed from their own channels or
listings at research time.

### Refresh pass (September 20, 2026)

Re-checked every venue's own source (Six Mile Creek, Buttonwood Grove, Ventosa, Wagner, Grist
Iron, Two Goats, Hazlitt, cayugawinetrail wineries, State Theatre of Ithaca, Hopshire) plus the
flxmusic247 aggregator, one day after the previous refresh. Nearly everything matched exactly
what was already listed — expected, given how recent the last pass was — but two things were
worth acting on:

- **Landon's Pub & Pizza** (110 W 4th St, Watkins Glen, NY — south end of Seneca Lake, well
  within this app's existing wine-country coverage) is a new venue, found via flxmusic247: 2
  confirmed shows, **Yayle Hues** (Oct 3) and **Bad Bear** (Oct 10), both 8:00 PM. Its exact
  street address didn't geocode cleanly, so it uses village-level coordinates for Watkins Glen
  instead (same fallback used for Trumansburg Farmers Market).
- The Sep 27 "Oasis Sunday Music" slot at The Oasis at Hazlitt 1852 Vineyards was confirmed by
  flxmusic247 to have a named performer, **Tink Bennett**, that Hazlitt's own site didn't spell
  out — updated in `shows.json` to "Tink Bennett (Oasis Sunday Music)" to match how other
  recurring-series entries in this file already name the actual performer.

Three other flxmusic247 leads were checked and left out as out of scope, consistent with this
app's existing radius: **ONCO Fermentations** (Tully, NY — near Syracuse, not Finger Lakes wine
country), **Smokin' Tails Distillery** (Phelps, NY — Canandaigua-area, already an excluded
region), and **The Trestle** (Sodus Point, NY — Lake Ontario, already an excluded region).

State Theatre of Ithaca's own calendar added two new dates since the last check — **Brad
Williams** (Oct 8) and **Chris Fleming** (Oct 23) — but both are stand-up comedy, not music, so
they were left out for the same reason Aziz Ansari's set there already was.

Bandsintown's Ithaca city page and ithaca.com's live-music listing didn't return usable event
details this pass (both returned only page chrome, no event data, to the fetch tool used) —
worth trying again manually next time if a fuller check is needed.

### Refresh pass (September 22, 2026)

Re-checked the venues most likely to have updated on a short, 2-day cycle: Six Mile Creek,
Buttonwood Grove, Ventosa, Wagner, Grist Iron, Two Goats, Hazlitt, Hopshire, the
cayugawinetrail wineries (Montezuma, Hosmer, Lucas), flxmusic247, State Theatre of Ithaca, and
Airy Acres. Most matched what was already listed — two real additions:

- **Ventosa Vineyards** — its lineup page now runs a confirmed December schedule (previously,
  the Sep 20 refresh found what looked like December dates but were suspected leftovers from
  2024). This time the December dates were verified by checking the page directly in a browser:
  they continue the same unbroken weekly-Wednesday sequence as the already-confirmed
  September–November dates (each entry exactly 7 days after the last, correct for Wednesdays),
  so they're a real 2026 schedule, not stale data. Added 5 shows, Dec 2 – Dec 30: Jon Lamanna,
  Just Joe, Mr. Monkey Band, Cami Clune (a Voice contestant and the Buffalo Sabres' anthem
  singer), and The Other Side of Normal.
- **Montezuma Winery** — one more Cayuga Wine Trail date beyond what was listed, Nov 20 (John
  Lamanna), confirmed via its own event page on cayugawinetrail.com.

flxmusic247 also surfaced a few leads outside this app's scope and were left out: ONCO
Fermentations (Tully, near Syracuse), Smokin' Tails Distillery (Phelps, Canandaigua area), The
Trestle (Sodus Point, Lake Ontario), and Birdhouse Brewing (Honeoye, Honeoye Lake — one of the
regions flxmusic247 itself says is outside Cayuga/Seneca/Keuka wine country).

Bandsintown (both the Ithaca city page and the Homer Center for the Arts venue page) returned
HTTP 403 to the fetch tool this pass — it's started blocking the automated fetcher outright,
not just returning empty chrome like before. ithaca.com's live-music listing again returned
only page chrome, no event data. Both are worth checking manually or via a browser next time.

### Bandsintown, signed in (September 22, 2026)

Bandsintown's automated-fetch block above was worked around by signing into the site directly
in a browser (with the site owner's own account, at their request) instead of the fetch tool,
which unblocked the full Ithaca-area city page — a much richer source than the individual
venue pages used previously, surfacing touring acts and local bookings this app's usual
sources don't carry yet. Checked everything on the page dated through Sep 25, 2026 and kept
only what's confirmed with a real date, performer, and venue address, and falls within the
existing Cayuga/Seneca/Keuka Lake scope:

- **Graham Nash** at Smith Opera House (listed on Bandsintown as "Smith Center for the Arts,"
  same address, 82 Seneca St, Geneva) — Sep 23
- **River Lynch** at Ventosa Vineyards, Sep 23, 6 PM — this resolves what Ventosa's own site
  still lists as a "TBD" slot for that date; Bandsintown's own listing names the performer and
  matches the venue's address and time exactly, so it's added as confirmed
- **River Lynch** (solo) at Point of the Bluff Vineyards, Sep 24, 5 PM — for their Farmers
  Market
- **River Lynch** (solo) at a new venue, **Keuka Lake Vineyards** (8872 County Route 76,
  Hammondsport — a short distance from the already-listed Point of the Bluff Vineyards, same
  road), Sep 25, 5 PM
- **Caleb Liber** at a new venue, **Glenora Wine Cellars** (5435 NY-14, Dundee — a well-known
  Seneca Lake Wine Trail winery this app had never included), Sep 23, 5 PM
- **Marye Lobb** at a new venue, **Tabora Farm & Winery** (4978 Lakemont-Himrod Rd, Dundee, on
  Seneca Lake's west side), Sep 24, 5:30 PM
- **Nate Michaels Music** at two new venues: **Lake Life Brewery** (Penn Yan, on Keuka Lake)
  Sep 23, 6 PM, and **Watershed Brewing Company** (Geneva, on Seneca Lake) Sep 25, 5 PM

A handful of other Bandsintown leads from the same date range were checked and left out as
out of scope, consistent with this app's existing radius: The Cider Mill (Syracuse, despite
the name sounding like a Finger Lakes spot), The Neat Whiskey Bar (Jamesville, Syracuse area),
JD at Danzer's Pizza Pub (Syracuse), and Clifton Springs Country Club (Canandaigua area).

The rest of the page's touring-act promotions (Gregory Alan Isakov, Of Monsters and Men,
Anberlin at Point of the Bluff) already matched existing entries — good cross-confirmation that
those dates are accurate. Everything else on the page (Empower Federal Credit Union
Amphitheater, The Song & Dance, The 443 Social Club, del Lago Resort & Casino, Funk 'n Waffles,
etc.) is Syracuse-area or otherwise outside this app's wine-country/Ithaca scope and was
skipped, same as prior passes.

One correction from this pass: Bandsintown's own event page for Anberlin at Point of the Bluff
Vineyards (Sep 27) also names **Switchfoot** as a co-headliner — `shows.json` now lists that
entry as "Switchfoot & Anberlin" instead of Anberlin alone.

### Deep flxmusic247 calendar audit (September 22, 2026)

Asked directly whether this app had *all* the local info flxmusic247.com carries, and the
honest answer was no: earlier passes only fetched the site's homepage highlight boxes (a
handful of genre-sorted teasers), never its actual interactive event calendar, which only
renders its full day-by-day contents in the browser (a WordPress "Stachethemes Event
Calendar" widget) — a plain fetch tool can't see it. Opened it in a real browser instead and
clicked into every day with hidden "+N more" events from **Sep 21 through Oct 10, 2026**,
reading each event's real venue name, street address, and time directly from the calendar's
own data (not just the homepage teasers).

### John Simon follow-up: full calendar check (September 24, 2026)

User reported following "John Simon" but not seeing some of his dates. Root cause was two-fold:

1. **Missing data** — earlier passes only spot-checked johnsimonmusic.com's gig page rather than
   paging through its full calendar. Went through all four calendar pages this time and found
   several real, confirmed dates not yet in `shows.json`: John Simon & Der Walters at the
   **Ithaca Farmers' Market** (Oct 7, Green Star Co-op's annual meeting), **Radio London** at
   **The Inn at Taughannock** (Oct 13 — this also resolves the earlier "no confirmed date found
   for Radio London" gap from the Sep 19 audit), **The Yardvarks** at a new venue **Kendal at
   Ithaca** (Oct 22), John Simon & Der Walters again at **Homer Phillips Free Library** in Homer
   (Nov 20), a Busking For Justice benefit at **Cafe DeWitt in the DeWitt Mall** (Dec 4), and a
   holiday benefit concert with Dee Specker, Mark Rust, and Russ Posegate at **First Unitarian
   Church Society** (Dec 19). One entry, "The Band Called Revival" (Oct 31, Trumansburg American
   Legion), was left out — nothing on the page or elsewhere confirms it's actually a John Simon
   project, and "Immigrant Solidarity Benefit" (Oct 16, CSMA) was also skipped since it lists
   "multiple acts" with no specific performer named.
2. **A real bug** — the band filter dropdown only matched shows by *exact* name equality, so
   following "John Simon" could never match variant billings like "John Simon & Der Walters" or
   "John Simon, Dee Specker & Friends...". Fixed in `script.js` so the band filter now does a
   case-insensitive substring match, same as the search box already did. This should also help
   other followed acts that play under rotating group names (The Yardvarks, Radio London, etc.).

### Shared automatic band tracking (September 24, 2026)

Previously, bands followed via "+ Add Band" were saved only in the browser's `localStorage`,
which meant the scheduled every-3-days refresh task couldn't see them and never searched for
their shows automatically — it only re-checked venues already in `venues.json`. Added a new
shared file, `followed-bands.json` (a flat JSON array of names), which the app now fetches
alongside `shows.json`/`venues.json` and merges into the followed-bands list on every page load.
The scheduled task's instructions were also updated to search each name in this file for new
confirmed shows every run, the same way it already does for venues.

This does **not** make "+ Add Band" itself trigger a search — that's still impossible from a
static site's client-side JS (confirmed earlier via a real CORS error testing Bandsintown's
API). A band added through the button is still local-only and dropdown-visible, but won't be
covered by the automatic refresh until it's added to `followed-bands.json` — currently done by
asking for it directly, same as how new venues get promoted into `venues.json`. Seeded the file
with the four bands already established as followed in this app: John Simon, The Yardvarks, The
Dart Brothers, and Radio London.

The "⚙ Manage" panel's band list was also scoped to only show bands from `localStorage` (not the
merged shared list), since renaming/deleting a shared, automatically-tracked band there wouldn't
actually update `followed-bands.json` and would just cause it to reappear duplicated on the next
refresh.

### Venue check: 5 & Dime and Americana Winery (September 24, 2026)

User asked to add both — both were already in the app. Checked each for anything not yet listed:

- **5 & Dime** (619 W State St, Ithaca) already had one show (London McDaniel & Lava, Sep 24).
  Found one more real, dated show via Jim Catalano's syndicated CNY concert calendar:
  **Mosaic Foundation**, Sep 25, 9-11 PM.
- **Americana Winery** (Interlaken) still has zero confirmed shows. Checked its own site
  (americanavineyards.com/events.html — no events listed), its booking agency's page
  (Kevin Black Presents, which only confirms they book the venue generally, no dates), and its
  Facebook page (Events tab requires login to view, so nothing could be confirmed from it).
  Same result as the original audit — this venue's music calendar isn't published anywhere
  publicly accessible right now.

This also prompted a scope cleanup: flxmusic247 organizes its coverage into 9 color-coded
sub-regions. This app had already been including 7 of them (Ithaca, Cayuga Lake, Between the
Lakes, Seneca Lake-Geneva, Keuka Lake, Watkins Glen) plus Homer/Cortland as a one-off precedent,
while excluding only 2 as genuinely different lake regions (Canandaigua Lake area and Wayne
County/Lake Ontario) alongside Skaneateles Lake, Syracuse proper, Tully, and Phelps. The
remaining sub-region, "Top of the Lakes" (Seneca Falls/Waterloo/Auburn — the north end of
Cayuga Lake), had been treated inconsistently in earlier passes (Parker's 129 in Auburn was
skipped as "too far" even though Quarry Ridge Winery, a similar distance away on Cayuga's east
shore, was already included). That inconsistency is now resolved: Waterloo and Auburn are
in-scope like the rest of Cayuga Lake, since they're the same lake and the same general
distance as venues already covered. Canandaigua/Honeoye/Skaneateles/Wayne County/Syracuse
remain excluded as genuinely different lakes/areas outside this app's Finger Lakes wine-country
triangle.

This pass added by far the most in a single session: **20 new venues** and roughly **60 new
shows**. New venues, all confirmed in-scope by address:

- **Ithaca proper**: Liquid State Brewing Company, South Hill Cider, 5 & Dime, Danby Food &
  Drink (this resolves a real gap — Ithaca's own city venues were thin in this app before)
- **Brooktondale** (just south of Ithaca): Brookton's Market
- **Burdett/Hector** (already-covered Seneca Lake brewery cluster): Atwater Winery, Solera Tap
  House, Either Oar Wine, Whiskey, & Cheese Bar, Keg & Barrel Brewing Co. (Dundee)
- **Hammondsport/Keuka Lake**: Weis Winery, Steuben Brewing Company, Domaine Leseurre Winery,
  Bully Hill Winery, Living Roots Wine & Co.
- **Penn Yan/Keuka Lake**: Abandon Brewing Company, Seneca Stag Brewing Co.
- **Geneva/Seneca Lake**: WeBe Brewing Company
- **Himrod/Seneca Lake**: Showboat Motel, Restaurant & Bar
- **Watkins Glen**: Kookalaroc's Bar and Grill
- **Waterloo** (Cayuga Lake, newly in-scope): Muranda Barn
- **King Ferry** (Cayuga Lake, near already-covered Bright Leaf Vineyard): Aurora Brewing Co.
- **Cortland/Homer** (same precedent as Homer Center for the Arts): Homer Hops

A few notable single shows surfaced along the way: **Samara Joy and her Septet** (a
Grammy-winning jazz vocalist) at Smith Opera House Oct 7, and the **Rochester Metropolitan
Jazz Orchestra** at Domaine Leseurre Winery Oct 3. Also, La Tourelle — previously audited as
having "no upcoming events scheduled" per its own site — turns out to have a regular live-music
series (billed as "Firelight Camps + La Tourelle Hotel, Bistro + Spa") that just wasn't on its
own website; flxmusic247 had it. Two shows there were added (10 Square Miles Sep 22, Carl &
Jack Sep 29).

One conflict surfaced and was resolved conservatively: flxmusic247 listed "Quona Hudson" playing
Ventosa Vineyards on Sep 23, 6 PM — the exact same date/time/venue Bandsintown had just listed
for "River Lynch" (added earlier this same session). Two different named performers for one
slot is a real contradiction, not a rounding error, and Ventosa's own site still marks that date
"TBD." Rather than guess which aggregator is right, the River Lynch/Ventosa entry was removed;
that date is left unconfirmed until Ventosa's own site names someone.

Generic listings without a named performer (recurring "Open Mic" nights, unnamed "Live Music"
placeholders, "Jazz Night!") were skipped throughout, per this app's standing rule against
placeholder entries.

This audit covered Sep 21 – Oct 10 in full calendar detail. flxmusic247's calendar runs weeks
further out than that with similar density — a future pass should continue the same day-by-day
click-through for the rest of October and into November before the outdoor wine-country season
winds down.

### flxmusic247 audit, continued to 60 days out (through November 21, 2026)

Picked up exactly where the previous pass left off and clicked through every remaining day from
**Oct 11 through Nov 21, 2026** (60 days from this audit's start date), completing the same
day-by-day calendar read for the full window. Event density drops off noticeably past
mid-November as the outdoor wine-country season winds down — many days in that stretch had no
events at all, which is expected, not a sign anything was missed.

This pass added **1 new venue** and **28 new shows**:

- **Ryan Vineyards** (8990 Boyd Hill Rd, Pulteney, NY — Keuka Lake area, a fourth-generation
  grape farm that only opened its winery in 2025) turned up repeatedly under the odd address
  label "Ryan Vineyards Rd" on flxmusic247, which made it look like an ambiguous or
  unverifiable location at first. A web search confirmed it's a real, named venue, not a
  formatting glitch — it now has 7 shows across the audited window (Ed Sawester, Frank Madonia,
  Jim E Leggs Trio, Brad Ordway, Better Halves, Evan Dillon Band, States Apart, Tony Serdula).
  Its exact coordinates couldn't be geocoded (no street-level match), so it uses Town of
  Pulteney's center point as a fallback, same as a couple of other entries already do.
- One followed-band gap closed: **Radio London** — noted in an earlier pass as having "nothing
  dated confirmed" — is playing Inn at Taughannock Oct 13, 5 PM.
- The rest of the new shows are mostly single dates at venues already in this app (Idol Ridge,
  Seneca Stag Brewing, Solera Tap House, Geneva On The Lake, Landon's Pub, Trumansburg Farmers
  Market, Temperance FLX, The North Farm, Hosmer Estate Winery, Point of the Bluff Vineyards,
  Living Roots Wine & Co., Muranda Barn).
- One backfill: Sep 28's "Tim Braley" (previously skipped for lack of a location) turned out to
  be at Abandon Brewing Company — added retroactively once the venue was confirmed.

As before, generic listings without a named performer, and anything in Canandaigua/Honeoye/
Skaneateles/Wayne County/Syracuse/Tully/Phelps, were skipped. With this pass, the flxmusic247
calendar has now been read in full day-by-day detail from Sep 21 through Nov 21, 2026 — the
entire 60-day window from this audit's start date.

### Two new venues: Bike Bar and Stone Bend Farm (September 24, 2026)

User asked to add both by name. Neither was in the app yet; both turned out to be real,
active live-music venues.

- **Bike Bar** (314 E State St Ste 100, Ithaca) — a bicycle-themed taproom in downtown Ithaca.
  Its own site has no calendar, but Jim Catalano's syndicated CNY concert calendar confirmed
  **Joe Hayward and Friends** (old-time tunes), Sep 29, 7 PM.
- **Stone Bend Farm** (196 Porter Hill Rd, Newfield) — a small farm-to-table venue in a
  geothermal greenhouse just outside Ithaca that books live music weekly, Fri-Sun. Its own site
  (stonebend.com) has a full events calendar; clicked into each individual event page rather
  than trusting the summary list, since an earlier pass (Timeriders) showed the same event title
  can be reused across different dates/years — the summary card's date doesn't always match the
  linked page without checking. Added 11 confirmed shows through Dec 18, plus one out in
  April 2027: FLX Squares (Community Square Dance, recurring monthly), Freight/Wise Bones/Radio
  Saints, The Timeriders, Cielle on Solid Ground, Vicious Fishes & Friends, Skeleton Hands &
  Practice At (Halloween), Bluegrass Alley, The Small Kings w/ Ded Ballz, Louiston (ticketed,
  $15), and Practice At again for a 4/20 event. Two listed events were skipped: "Halloween Gala
  w/ Suicide Prevention Services" names no performer, and "Protest Show featuring tbd" explicitly
  has no confirmed act yet.

### Dynamic "last updated" date (September 24, 2026)

The header's "Events last updated" line was previously a hardcoded string in `index.html` that
had to be manually edited (and had already gone stale — it said Sep 22 while data had since
changed). Replaced it with a real data file, `last-updated.json` (`{"date": "YYYY-MM-DD"}`),
which the app now fetches and formats on every load. This file's date gets bumped to the current
date any time a real new show, venue, or followed band is added — whether by a manual request
in a chat session or by the scheduled refresh task, whose instructions were also updated to bump
it after any run that actually finds something new (a no-op run leaves it untouched).

**Added/deleted counts (October 3, 2026):** `last-updated.json` now also holds `added` and
`removed` integers, shown on a second header line ("26 new events added, 0 events deleted in
that update"). They're the net change in `shows.json` (matching shows by band + venue + date) for
the day in `date`: any past shows pruned count as deleted, and a renamed venue is not counted as a
delete-plus-add. If several updates land on the same date the counts accumulate; a new date starts
a fresh count. The first values (26 added, 0 deleted for Oct 1) were computed by diffing
`shows.json` from before Oct 1 against Oct 1's final state. The scheduled refresh task maintains
these numbers itself; if the fields are missing the second line simply doesn't appear.

### New venue: Garrett's Brewing Company (September 27, 2026)

User asked to add this by name. Real venue at 1 W Main St, Trumansburg — a microbrewery open
since 2019. Its own site (garrettsbrewing.com/events) has a full dated calendar; added 4
confirmed shows with named performers: Peregrine (Oct 2), Working Folks String Band (Oct 9),
Cast Iron Quartet (Oct 16), and TOiVO for a "Sock Hop Sunday" (Oct 18). Skipped the recurring
weekly open mic (no specific performer), a "Songwriter's Workshop" (a class, not a performance),
and a Halloween costume party (no band named).

### Completeness audit: scanning for entirely missing venues/bands (September 27, 2026)

Asked to scan the whole Finger Lakes region (not just refresh dates at venues already known)
for real venues or acts missing from the app entirely. This pass prioritized breadth over
re-confirming what prior passes already covered.

**Two pre-existing data bugs fixed first:** `shows.json` already had 4 real shows at **Solera
Tap House** and 1 at **Either Oar Wine, Whiskey, & Cheese Bar** (both added to the Burdett/Hector
brewery cluster in an earlier pass), but neither venue actually existed in `venues.json` — a
copy/paste gap that silently broke their distance badges ever since. Both addresses were
found (4393 NY-414, Burdett and 6075 NY-414, Hector) and geocoded; they're now in `venues.json`
correctly.

**New venues found and added, each with at least one real, named, dated show confirmed from
the venue's own site or ticketing page:**

- **Auburn Public Theater** (8 Exchange Street, Auburn, NY — Cayuga Lake, "Top of the Lakes"
  area) — a real, active performing-arts venue this app had never included, despite Auburn
  being in-scope since the Sep 24 scope cleanup. Its own events page lists a mix of theater,
  cinema, and music; pulled 5 confirmed music dates (skipping the theater/cinema/class listings
  and a generic "Hamilton Karaoke and Sing Along"): Ethan Setiawan & Fine Ground (Oct 9, a
  Boston bluegrass quintet), tribute act Tony Kishman performing "Live and Let Die: The Music
  of Paul McCartney" (Oct 15), Mark Doyle and the Maniacs performing a Rolling Stones tribute
  set (Oct 18), and two "Sunday Music Series" installments naming specific local acts, Lake
  Affect (Oct 25) and Because Dinosaurs (Nov 22). Times/dates cross-confirmed via the venue's
  own SeatFun ticketing pages, not just its event-listing page.
- **del Lago Resort & Casino** (1133 NY-414, Waterloo, NY — same "Top of the Lakes" area as the
  already-listed Muranda Barn) — a large casino venue with a full confirmed touring-act
  schedule on its own site (dellagoresort.com/entertainment), missed entirely until now despite
  Waterloo being explicitly in-scope. Added 17 shows running Oct 3, 2026 through Mar 13, 2027,
  all in "The Vine Showroom": Dokken w/ Lynch Mob, Daughtry, 2 Chainz, Night Ranger, Kansas,
  Three Dog Night, and several named tribute acts (a Neil Diamond experience, Bad Sneakers/
  Steely Dan, ZOSO/Led Zeppelin, Almost Queen, Thunderstruck/AC-DC, Tusk/Fleetwood Mac, The
  Simon & Garfunkel Story), among others. This is by far the biggest single venue this app has
  added — skipped one non-music listing on the same page (RuPaul's Drag Race Werq the World
  tour).
- **The Cherry Arts** (102 Cherry Street, Ithaca) — a real Ithaca performing-arts venue; one
  confirmed show, Tom Jolu (Oct 2), found via Bandsintown's Ithaca city page and cross-confirmed
  by a second independent search.
- **The Watering Hole** (1307 E Lake Rd, Cortland, NY — Homer/Cortland precedent) — a real bar;
  one confirmed show, MODAFFERI (Oct 17).
- **Prison City North Street Brewery** and **Prison City Pub & Brewery** (251 North Street and
  28 State St, Auburn — the same brewery company operates two separate addresses, confirmed as
  genuinely different locations, so both were added) — found via the brewery's own detailed
  events calendar. Added Shawn Halloran's "Summer Music at the Farm" set (Sep 27, North Street
  location) and Mojo Combo at "The Armory," a speakeasy under the State St. location, as part of
  a Halloween "Spookeasy" event (Oct 30). Skipped an "Allman Brothers Tribute Night" at the same
  venue — the listing names the tribute theme but never names the actual performing band, so it
  didn't clear this app's no-generic-listings bar.

**Two bonus shows found at already-listed venues** while cross-referencing Bandsintown's Ithaca
city page (left in since they were already found, though this app's separate 3-day refresh task
normally handles this): Brian Lindsay Band at Muranda Barn (Sep 27 — Bandsintown lists this
address under "Muranda Cheese Company," the shop next door on the same property, but it's the
same venue already in `venues.json`), and a second, later-dated Lone Gonzo show at Geneva On The
Lake (Nov 25, "Thanksgiving Eve" — the existing Sep 29 Lone Gonzo entry there is a different date,
not a duplicate).

**Checked and deliberately excluded:**
- **Cortland Beer Company** (16 Court Street, Cortland) — a real, active venue with live music
  most Fridays (confirmed named acts throughout September: In Too Deep, 4 Fellas & A 5th, Aiken
  Nadge, Crystal Vision, Modafferi, etc., all via its own site), but every one of those confirmed
  dates had already passed by Sep 27, and its interactive events calendar only shows dots for
  October with no way to see performer names without a booking/API access this session didn't
  have. Not added — per this app's zero-fabrication rule, a real venue isn't enough without a
  confirmed upcoming named act. Worth a follow-up check once its October flyers post to Facebook.
- **Outlet 111** (Penn Yan) — real bar with a "summer music series," but that season had ended
  and nothing dated/named was posted for fall.
- **Buried Acorn FLX Taproom** — turned out to be the same physical address (196 Porter Hill Rd,
  Newfield) as the already-listed Stone Bend Farm, just a different name Bandsintown uses for
  it; confirmed by the fact that its one listed show (Freight the Band, Oct 2) is the exact show
  already in `shows.json` under "Freight, Wise Bones & Radio Saints" at Stone Bend Farm. Not a
  new venue.
- **The Song & Dance**, despite showing up repeatedly on Bandsintown's "Ithaca, NY" city page
  with many confirmed acts, is actually located in Syracuse — same false-radius issue this app
  has run into before with that source. Also skipped from the same page for being Syracuse/
  Buffalo-area, not Finger Lakes: The 443 Social Club & Lounge, Funk 'n Waffles, Sharkey's Event
  Center, The Oncenter Crouse Hinds Theater, Kegs Canalside, Landmark Theatre.
- Also confirmed out of this app's established scope (Canandaigua/Naples area, already
  excluded): Levi Gangi and The Buddhahood, both playing the Naples Grape Festival; and 1911
  Tasting Room, which is actually in LaFayette, NY, near Syracuse, not the Finger Lakes.
- A "Calvary's Love" listing at a "First Baptist Church" was skipped — several churches with
  that name exist across this app's coverage area and the specific one couldn't be confirmed
  confidently, plus it reads more like a church choir program than a band booking.
- flxmusic247's calendar was spot-checked from where the last full day-by-day pass left off
  (Nov 22, 2026) through mid-December: event density has dropped sharply for the winter
  off-season, and everything found in that window (Ventosa Vineyards, Geneva On The Lake) was
  already confirmed in `shows.json` from earlier passes. No need for another full day-by-day
  read this cycle.

This pass added **6 new venues** (Auburn Public Theater, del Lago Resort & Casino, The Cherry
Arts, The Watering Hole, Prison City North Street Brewery, Prison City Pub & Brewery) plus fixed
2 pre-existing venues that were missing geocoding (Solera Tap House, Either Oar), and **29 new
shows** in total.

### New followed band: Bob Keefe and the Surf Renegades (September 28, 2026)

User asked to follow "Surf Renegades" and find their dates. The real band is **Bob Keefe and
the Surf Renegades**, a Finger Lakes-based surf rock act active since 2010. Their own site
(surf-renegades.com/where-we-re-playing) publishes a full year-by-year, hand-maintained tour
history going back to 2017 — an authoritative source that isn't on any aggregator this app has
checked (flxmusic247, Bandsintown, the CNY concert calendar). Added 4 confirmed upcoming shows:
Oct 2 at a new venue, **Iron Flamingo Barrel House** (Corning), Oct 10 at a new venue, **Knapp
Winery** (Romulus, Seneca Lake), Oct 17 at the already-listed Abandon Brewing Company, and Oct 24
at a new venue, **K-House Karaoke and Arts Hub** (Ithaca, a recently reopened downtown venue).
Skipped one listing, a private recording session with no public audience, dated "TBD."

Worth noting for future passes: this is a real gap-closing pattern, not a one-off. Small/local
acts that maintain their own detailed tour page rather than relying on aggregators are
effectively invisible to venue- or aggregator-based searches, however thorough — they can only
be found by searching for that act by name once someone names it.

### New followed band: 90 Proof (September 28, 2026)

User asked to add "90 Proof." This is a real, very active classic rock cover band (60s-90s) that
plays constantly around the southern Cayuga/Seneca Lake area — flxmusic247 alone turned up over
a dozen past bookings at Grist Iron Brewing, Homer Hops, O'Malley's Lakeside Tavern, The Inn at
Taughannock, The Boar's Nest 414, Tiki Bar North, Diamond on Seneca, Scale House Brewery, and
several venues not yet in this app (Birdseye Hollow Farm and Distillery, Stivers Seneca Marine,
Summerhill Brewing, Cedarwood, Lake Street Station). Despite that, **no confirmed upcoming date**
could be found: every dated listing turned up (flxmusic247, a direct web search, Grist Iron's own
current events page) was already in the past as of today. Their Facebook page's Events tab only
shows past events without logging in — the same access limit hit before with other bands' pages.
Added to `followed-bands.json` anyway so the scheduled refresh task keeps checking; no show added
yet since nothing dated could be confirmed.

### Night Eagle Cafe had zero shows (September 29, 2026)

User flagged that Night Eagle Cafe shows weren't appearing. Its only prior listings had been
past-dated ones removed in the Sep 27 cleanup, and nothing new had been found since — a real gap,
not a bug. The venue itself relaunched this year at a new location, the Lansing Area Performance
Hall (same address already in `venues.json`), under new management ("Night Eagle Productions").
Its own site (nighteaglecafe.org) publishes a full, dated 2026-2027 season with ticket links for
every show. Added 7 confirmed upcoming shows: Reverie Road (Oct 5), Cantrip (Oct 11), Vance
Gilbert (Oct 23), The Refugees (Nov 13), Connie Kaldor (Jan 30, 2027), and Garnet Rogers (Mar 5,
2027), all at Night Eagle Cafe — plus one show, a Celtic Christmas concert with Doyle, Ryan &
McAuley (Dec 10), that Night Eagle is producing at a different venue, the already-listed First
Unitarian Church Society. One listed show, The Kennedys' CD release date, was explicitly marked
"cancelled" on the site and skipped.

### The Boar's Nest 414 was missing entirely (September 29, 2026)

User asked why Boar's Nest shows weren't appearing. Root cause: this venue first surfaced during
the "90 Proof" band search (Sep 28) as one of that band's regular stops, but only that band's
angle was checked at the time — all its dates there were past, so the pass moved on without ever
auditing the venue itself. That's a real methodology gap worth flagging: finding a venue while
researching a specific band doesn't mean the venue's own full calendar gets checked. Added The
Boar's Nest 414 (5806 NY-414, Hector) as a venue.

First pass at finding a current show also missed the mark: flxmusic247, CNY Alive, Jim Catalano's
current-week calendar, and Facebook (blocked without login) all came up empty, and a first look
at the venue's own site (theboarsnest414.com) seemed to show no calendar at all — its homepage
barely renders any text on a plain fetch. That was wrong. The user pushed back, a second look with
a screenshot (not just a text scrape) found a "MUSIC SCHEDULE" nav link leading to a full
month-by-month calendar through November 2026, built as a Google Sites page whose content only
shows up in the accessibility tree, not a plain text scrape — the same class of miss as
flxmusic247's JS-rendered calendar documented earlier. Lesson: a page that looks empty on a first
check needs a screenshot or accessibility-tree read before concluding there's nothing there.

Added 3 confirmed October shows: **Dean Goble Band** (Oct 3), **Heartstrings** (Oct 10), and
**Bad Alibi** for a Halloween party (Oct 31). Skipped recurring Karaoke nights (not live
performers) and "The Dean's List," explicitly marked "CANCELLED" on the schedule. None of these
three had a specific start time published anywhere found, so `time` is set to "See Schedule"
rather than guessing — a first for this app, but consistent with never fabricating a specific
detail that isn't actually confirmed.

Bonus find while checking that week's Jim Catalano calendar: **Hillick & Hobbs Winery** (Burdett,
Seneca Lake) was also missing despite being in an already-covered cluster. Added with one
confirmed show, Fabi (Oct 1, 5-8 PM). Its exact street address didn't geocode to a precise point,
so it uses Burdett's town-level coordinates as a fallback, same as a few other entries already do.

### Bike Bar was missing a real show (October 1, 2026)

User flagged that Bike Bar's own site showed events not in the app. Applying the newly-documented
rule paid off: the homepage's "Events/Info & Hours" section doesn't render via a plain text fetch
(same JS-dependent-content issue as before, caught this time with a screenshot first instead of
concluding there was nothing there). Found a real show: **Jesse Collins Quartet**, Oct 1 (today),
7 PM — the site itself misspells it "Jesse Coliins," corrected here after independently confirming
the real band name and its existing track record playing Ithaca (South Hill Cider, Mix Art
Gallery). Everything else listed on the page (Sept 10-29) was already past. The site's list also
hadn't been updated past Oct 1 — nothing further out was listed — so Bike Bar will need another
check once their next batch of dates goes up.

### New venue: Ithaca Beer Company (October 1, 2026)

User asked to add this venue and its Sunday jam session. Ithaca Beer's own site
(122 Ithaca Beer Dr) has no events/calendar page at all — checked the full nav menu directly,
nothing there beyond a taproom food/drink menu. The recurring Sunday afternoon slot is real,
though: flxmusic247 and Jim Catalano's current-week concert calendar both confirm a standing
Sunday jazz gig at the Taproom, usually billed as the Jesse Collins Quartet (also seen as the
McCallip-Collins Trio) — this is "the Sunday jam session." Added the next confirmed date, Oct 4,
2:30 PM, via Jim Catalano's calendar.

### Liquid State Brewing Company was missing almost everything (October 1, 2026)

User asked why Oct 1/Oct 2 weren't showing — this venue only had a single show (NEO Project,
Oct 3) despite having a full, dedicated `/upcoming-events` page on its own site with a real
calendar running through December. A plain fetch of the summary list gives dates and titles but
no times, so each event's own page was opened individually (WebFetch worked fine here, unlike the
Boar's Nest/Google-Sites case) to confirm exact times, genres, and prices.

Added **16 confirmed shows** running Oct 1 through Nov 21: Veedabee, Honker, Cast Iron Cowboys w/
Dirt Turtles and Bottle Shop Boys, Today Is The Day/Wandering Oak (a metal/hardcore quadruple
bill), Irish Sessions with Six Mile Craic, Porch Couch & Alejandra Marie Diemecke, Rigometrics,
Ruby, New Planets, Ragged Sole, The Amalgamators, Fall Creek Brass Band, a Halloween dance party
with DJ Tuggle & DJ Logs, Posture w/ Timothy and Wise Bones, Eric Carlin's Half Dead (a Grateful
Dead Cornell '77 tribute), and a benefit night with Metasequoia, The Notorious Stringbusters, Bob
Roberts Calamity & Kitestring.

Skipped as out of scope (real events, but not live music with a named performer): Books and
Brews (a book fair), Old Time Jam and Bluegrass Night (open jams with no named performer, same
treatment as recurring Open Mic nights elsewhere), Improv Night, Trivia Night, Astronomy on Tap,
Comedy Open Mic, Comedy Flops, and Story House Ithaca's storytelling "Presentation Night" series.
Also skipped Krampusnacht (Dec 5) — explicitly billed as a "save the date" with no confirmed
lineup yet beyond one mentioned DJ.

### Aurora Brewing Co. renamed for clarity (October 1, 2026)

User asked to confirm "Aurora Beer Company" was only the Aurora-area venue, not mixed up with
another location. Real finding: **Aurora Brewing Co. operates three physical taprooms** —
Aurora (whose actual mailing address is in the hamlet of King Ferry, just south of Aurora
village, on Cayuga Lake), Rochester/Pittsford, and Syracuse — each with its own separate events
calendar on the brewery's own site (brewaurora.com/events, /events-2, /syracuse-location-1).
Checked both existing shows (Take 2, Billy & The Therapists) directly against the Aurora-specific
calendar and confirmed both are correct. Found one more real show there: **Benny and the Mix**
(Oct 24, 5 PM).

"Aurora" and "King Ferry" are the same single venue, not two different ones — the brand calls it
the "Aurora location" since it's the well-known landmark nearby, even though the postal address
says King Ferry. To make that unambiguous going forward (so a future pass never confuses this
with Rochester or Syracuse, and so it reads clearly in the app's venue list), renamed it from
"Aurora Brewing Co." to **"Aurora Brewing Co. (King Ferry)"** in both `venues.json` and every
`shows.json` entry that references it.

### Ithaca Beer's Sunday series is "Jazz for Everyone" (October 1, 2026)

User corrected the Oct 4 Ithaca Beer entry's name — the recurring Sunday series (2:30-5:30 PM,
free) is officially called **"Jazz for Everyone,"** usually featuring the **McCalip-Collins
Quartet**. Renamed the band field from a guessed "Jesse Collins Quartet (Sunday Jazz Jam)" to
"McCalip-Collins Quartet (Jazz for Everyone)" to match.

A near-miss while re-confirming this: a search for more Ithaca Beer/Aurora Brewing dates
surfaced what looked like two more real confirmed shows (90 Proof at the Newfield Covered Bridge
Fall Festival, and The Ambre Lynae Project at Aurora Brewing, both "Saturday, Oct 11") from a Jim
Catalano newsletter titled "CNY Concert Calendar: Oct. 10-14." Checking the actual event listing
caught the problem: Oct 11, 2026 is a Sunday, not a Saturday, and the festival's own event page
showed it as already "EVENT ENDED." Fetching that newsletter's byline directly confirmed it was
published **Oct 10, 2025** — a full year stale, found only because its URL/title format happened
to match the current week's naming pattern. Neither show was added. **New standing rule**: when a
source is reused across years with similar URLs/titles (recurring newsletters, annual festival
listings), confirm the actual publish date or year before trusting a date from it, not just the
article title's month/day.

### New venue: Argos Warehouse (October 1, 2026)

User asked to add this venue. It's the event space at The Argos Inn (408 E State St, Ithaca) —
the inn's own site has a dedicated `/public-events` page with a real, dated, month-by-month
calendar. Scoped strictly to events tagged **"Argos Warehouse"** specifically, since the same
page also lists events at "Bar Argos," a different room at the same inn, which wasn't asked for
and wasn't added here. Most listed Argos Warehouse events (Yet to Be Gold, an open poetry mic
night, a vinyl DJ night) were already past as of Oct 1. Added the one confirmed upcoming show:
**"The Thing,"** a blacklight body dance party presented by BODYPAINT.ME, Oct 3, 9 PM.

### New venue: Bar Argos (October 1, 2026)

User asked to add this one too — same inn (408 E State St, Ithaca), different room from Argos
Warehouse. Checked both `/public-events` and the dedicated `/bar` page: the one named performer
listed there, Kyra Gordon (Sept 28), was already past. The only other listed Bar Argos item is a
weekly "Jazz Trio Performance" (Wednesdays, 5:30-7:30 PM) with no specific group credited by
name — skipped for the same reason Old Time Jam and Bluegrass Night were skipped at Liquid State:
a generic recurring slot, not a named act. Added the venue with no shows for now; revisit once a
named performer is confirmed there.

### New venue: Cornell's Midday Music series (October 1, 2026)

User asked to add this. Cornell's own events calendar (events.cornell.edu/music) rendered fully
via a plain fetch this time (no JS-rendering issue) and lists a real, dated schedule. Scoped
strictly to shows explicitly branded **"Midday Music"**, not Cornell's broader music calendar
(Composers' Forum talks, the Wind Symphony/Chorus/Symphony Orchestra concerts, etc. — real events,
but a different series than what was asked for). The existing generic "Cornell University" venue
entry wasn't used since it's centered on the whole campus; instead added two new precise venues
for the actual buildings: **Lincoln Hall** and **Anabel Taylor Hall**, each geocoded to its real
street address rather than a campus-wide point. Three confirmed shows: Stephen Prutsman
(Oct 1, Lincoln Hall), David Yearsley on organ (Oct 7, Anabel Taylor Hall — a different sub-venue
for the organ-specific installment of the series), and Linda Ruan (Oct 22, Lincoln Hall).

### Atwater Winery was missing tonight's show (October 1, 2026)

User flagged that tonight's event wasn't showing. Atwater Winery had zero shows in the data at
all. Its own site's events page (atwatervineyards.com/events, reached via the `/events` nav link
— a couple of guessed URLs like `/news` and `/Atwater-After-Hours` 404'd first) has a real,
dated calendar. Added 3 confirmed shows from its Singer-Songwriter Series: **Sarah Noell**
(Oct 1 — tonight), **Robert Beck and Clara Virginia** (Oct 8), and **Louiston** (Oct 15). Skipped
several listed "Pub Night" themed events (BYOVinyl, Cork Ornaments, Spin and Sip, Hats or Wigs)
and "Howl-O-Ween 2026" — real events, but none name a specific musical performer.

### Aged-out events now counted as deleted (October 3, 2026)

User asked that the header's "deleted" number include events dropped because their dates passed.
The rule was already in place (pruned shows count as `removed`), but no pruning had happened
since the Sep 27 cleanup, so the header still read 0 deleted while `shows.json` held 42 past-dated
leftovers (Sep 27 – Oct 2). Pruned all 42 now (text-preserving edit, only whole entries removed;
279 → 237 shows) and set `last-updated.json` to `{"date": "2026-10-03", "added": 0, "removed": 42}`.
Because a new date starts a fresh count, the Oct 1 figure of 26 added was replaced. The scheduled
refresh already prunes first and counts those removals, so the header will keep reflecting
aged-out events on every run.

### "Check for new shows" button (October 3, 2026)

Added a local-only **🔎 Check for new shows** button (red-outlined and hidden on the live site, like
the other admin controls). A web page can't search other websites, and a version that tried to
launch a headless Claude from the local server was ruled out as an unsafe design, so the button
just copies a ready-made request to the clipboard. Paste it into a Claude Code chat in this project
and Claude runs the same routine as the 3-day scheduled task (reads the task's `SKILL.md`: prune
past shows, check every venue and followed band, add new shows, register new venues/performers,
update `last-updated.json` and this README, commit and push). Running it in a chat has the
advantage that the browser pane is available for venue sites whose calendars only load via script.

### Why 90 Proof at Little Venice (Trumansburg) wasn't listed (October 5, 2026)

User said 90 Proof has an upcoming date at Little Venice in Trumansburg. Two separate gaps:

1. **Little Venice wasn't a venue in the app at all**, so nothing there was ever searched. Added it
   to `venues.json` (49 E Main St, Trumansburg; coordinates geocoded from the address via
   OpenStreetMap). Its own site (littlevenicetburg.com) is a restaurant/ordering site with no
   music or events page, and its only social link is a Facebook page that needs a login, so the
   venue's schedule can't be read directly. The one confirmed band listing found for the venue was
   Peregrine, Saturday Oct 3 at 9 p.m., from Jim Catalano's "Weekend Tip Sheet: Oct. 3-4" (verified
   as published Oct 3, 2026) — already past, so not added.
2. **90 Proof still has zero dated shows**, same as the Sep 28 note above: every dated listing found
   was already past. A search-engine summary claimed "90 Proof at Little Venice, Saturday Oct 10,
   9 p.m.", but neither Catalano newsletter that was checked mentions 90 Proof, and the summary
   named no verifiable source (it also mixed up several different bands called 90 Proof, including a
   Vermont one), so it was **not** added. Needs a real source — the user's own sighting, or Little
   Venice's/90 Proof's Facebook post — before the show goes in.

Lesson for the refresh routine: a venue that only posts its music schedule on Facebook can't be
checked headlessly; those need the user to relay dates, or a logged-in browser session.

### Search prompt on opening the local app (October 8, 2026)

Opening the app on localhost now shows a red-outlined banner, "Search for new shows now?", with a
**🔎 Copy search request** button (same request as the "Check for new shows" button — paste it into
a Claude chat to run the search) and a **Not now** button that hides it for the rest of that
browser session. It never appears on the live site. The search itself still can't start from the
page; the banner only makes launching it a one-click copy.

### Scheduled-style refresh via the "Check for new shows" request (October 8, 2026)

Ran the full refresh routine from the app's copied request (in a chat, with the browser pane).

**Pruned:** 32 past shows (Oct 3 – Oct 7). **Removed 2 more:** the Knapp Winery Oct 10 Surf Renegades
entry (no longer on the band's own schedule at surf-renegades.com/where-we-re-playing/, and not on
Knapp's own events page) and a wrong Grist Iron Oct 24 band name ("Miller and The Other Sinners" —
the venue's own event page says **Miller's Garage**), which was re-added under the correct name.
Net for `last-updated.json`: **28 added, 34 deleted** (counted by band + venue + date, so the
Miller's Garage correction counts once on each side).

**New shows (28):** State Theatre of Ithaca (stateofithaca.org/events/ — read in the browser, which
was missing most of its music: Jeff Tweedy Oct 24, Sammy Rae & The Friends Nov 9, Punch Brothers
Nov 14, The Wailin' Jennys Nov 20, Christmas With the Celts Dec 5, Béla Fleck Dec 6, Gillian Welch
& David Rawlings Dec 17, The Machine Performs Pink Floyd Jan 22, The High Kings Mar 9, Kenny Wayne
Shepherd Band Mar 29; comedy, dance and the unclear "Taste of Ireland"/"All Things Equal" skipped);
Smith Opera House, Geneva (thesmith.org/event-calendar/: Dirty Dozen Brass Band Nov 5, Donna The
Buffalo Nov 20, Squirrel Nut Zippers Dec 12, Lotus Land Rush tribute May 1 2027; orchestras
skipped); Grist Iron Brewing (each date confirmed on its own event page: Stratcat Willie Oct 16,
The Soul Benders Oct 23, Empty V Halloween Party Oct 30, Tremayne Harer Oct 31); Hazlitt/The Oasis
(Telephone Party Halloween Party Oct 31, own event page); Two Goats (MSZN, today Oct 8 — had been
missing); Either Oar (Nate Michaels at "Oars Up!" Oct 17, mfwineriesdistilleries.com/events);
Keg & Barrel (Southern Exit Oct 10), Watershed (Rosewood Station Oct 10) and Steuben Brewing (The
Ripcords Oct 11) — these three come only from the flxmusic247.com home-page listing, not
confirmed on the venues' own pages; Surf Renegades at Little Venice Dec 12 ("Surfin' With Santa",
9 pm — **the first real Little Venice show**) and Fall Street Brewing Nov 28; John Simon's calendar
(johnsimonmusic.com/calendar, all 3 pages checked via its paginated feed) lists The Band Called
Revival, Trumansburg American Legion, Oct 31 7 pm.

**Other fixes:** Two Goats' own page now shows Friday/Saturday starts at 5:00 PM (some entries said
6:00 PM); data now matches the venue's page.

**New venues registered:** Fall Street Brewing (106 Fall St, Seneca Falls; its own site has no
events page, relies on the band's/flxmusic247 listings) and Trumansburg American Legion (4431 E
Seneca Rd, Trumansburg; no events page of its own, found via John Simon's calendar).

**New followed performers** (each now appears at 2+ venues): Betty's Ghost, Donna the Buffalo,
Jon Lamanna, Louiston, Meg Williams, Nate Michaels, River Lynch, The Soul Benders, Virgil Cain.

**Checked, nothing new:** Two Goats (rest of schedule), Ventosa, Hopshire (only a blues jam extra),
Liquid State (first page of its calendar; "Load More" not expanded), del Lago, Stone Bend,
Night Eagle, Auburn Public Theater, Garrett's (open mic/workshop only), Atwater, Montezuma, Hosmer,
Lucas (only a dance troupe), Wagner, Buttonwood, Airy Acres (no events listed), The Boar's Nest 414
(schedule read in the browser — Google Sites accordion; Nov/Dec months empty), Six Mile Creek (page
shows no schedule), Americana Vineyard (private events only), Cornell events (no music in feed).
**Not reachable this run:** Bandsintown (403), senecalakewine.com (403), several wineries' own
pages 404'd or had no usable text; the Ithaca.com and Visit Ithaca calendars returned no event
text; flxmusic247's full calendar is script-rendered and wouldn't load even in the browser pane
(only its home-page list through Oct 16 was readable). Followed bands: John Simon, Surf
Renegades — own calendars read; The Yardvarks, The Dart Brothers, Radio London (also on John
Simon's calendar), 90 Proof — web search only, no new dates (Radio London's Oct 13 already listed).
**90 Proof still has no confirmed upcoming date.**

### Bike Bar's October schedule was missing (October 8, 2026)

User flagged that Bike Bar's site (bikebarithaca.com) listed events not in the app. The previous
check (Oct 1) found the page's event list wasn't posted past Oct 1; it now has a full October
list under "Shows & Events" (a text block that doesn't come through a plain fetch — read from a
browser screenshot; "Events start at 7 pm"). The page gives month/day only, no year, but it's
clearly the current list (10/1 Jesse Collins matches the Oct 1 entry already confirmed, the page
footer says 2026, and the weekday pattern fits Oct 2026). Added 8 shows: GoGone (Oct 8),
Amalgamators (Oct 10), Public Water Supply (Oct 17), Small Kings (Oct 22), Joe Hayward &
Richie Stearns (Oct 27), Taksim (Oct 28), The Medicinals (Oct 30), and **The Dart Brothers**
(Halloween, Oct 31 — a followed band). Skipped the "Sea Shanties" sing-along (Oct 21, no named
act). 10/1 and 10/6 are past. No ticket prices on the page ("See Details"). Today's header counts
were accumulated onto the earlier Oct 8 refresh: 36 added, 34 deleted.

### Standing rule: browser-required sources (October 8, 2026)

After Bike Bar's schedule was missed again, the scheduled refresh task now has an explicit list of
sources it must open in the browser every run instead of trusting a plain fetch: Bike Bar (the
"Shows & Events" text block, read from a screenshot), The Boar's Nest 414 (Google Sites month
accordions), State Theatre of Ithaca, Liquid State (click "Load More"), John Simon's paginated
calendar feed, Surf Renegades, Six Mile Creek and flxmusic247. Little Venice's schedule is
Facebook-only and can't be read, so it's checked through performers' own calendars and flagged in
each summary. The task also now (a) never adds a show just because a search-engine answer claimed
it, (b) re-verifies existing entries against their sources (fixing wrong names/times, removing
entries the source no longer lists), and (c) flags any newly found venue that hides its schedule
as "browser-required" in the README so it can be added to that list. Manual "Check for new shows"
runs read the same task file, so they follow these rules too.

### Unconfirmed-venue sweep with the browser (October 8, 2026)

User asked to go back through the venues that hadn't been confirmed directly, using the browser
for sites that fail a plain fetch, and to add Muranda Cheese's events. Net: **26 shows added, 1
removed** (added onto today's earlier counts: 62 added / 35 deleted for Oct 8).

**Confirmed from the venue's own page (and what changed):**
- **Muranda Cheese / Muranda Barn** (murandacheese.com/events — a marketing popup covers the page;
  the event list loads in the page after it's closed): only two dated events are posted, Oct 10
  *Still Kickin'* (2-5 PM) and Oct 11 The Dean's List. The Oct 10 entry had been "8 Traxx" from
  flxmusic247; replaced with the venue's own name. Source links now point to the venue's page.
- **Abandon Brewing** (abandonbrewing.com/events): Shawn Duchscherer Oct 16, The Dirt Turtles and The
  John Payton Project at the Oct 24 13th Anniversary Party (Oct 31 "live music" has no named act).
- **Homer Center for the Arts**: its calendar page is a Google Calendar embed; read the public iCal
  feed behind it (calendar.google.com ... /public/basic.ics). Added Tinsley Ellis (Nov 18) and Sons
  of Cream (Apr 15, 2027). Everything else already matched.
- **Hangar Theatre** (hangartheatre.org, individual event pages): The Seven Wonders (Fleetwood Mac
  tribute) Oct 23, Charlie Sings Judy Nov 7. Skipped: burlesque, spooky cabaret, kids/community
  shows, Battle of the Dad Bands (no named band) and **Bennie and the Rest** — its listing says Oct
  22 but its own event page still says Jan 24, 2026 (a reused stale page), so the date is unconfirmed.
- **Bright Leaf Vineyard** (brightleafvineyard.com/food-music; King Ferry): Take Two Oct 9, Cooper
  Scotti Oct 23, River Lynch Oct 30 (new venue to this app's data — it was already in
  `venues.json` but had no shows).
- **Homer Hops** (homerhops.com/calendar, read in the browser): 8 shows Oct 9 – Nov 7 (trivia,
  karaoke and a book swap skipped).
- **Ryan Vineyards** (ryanvineyards.com/upcoming-events): Frank Madonia Oct 11, Jim E Leggs Trio Oct
  17 and Dec 5; the page posts no times, so "See Schedule". Others already listed.
- **South Hill Cider** (southhillcider.com/events, Community Concert Series): Bluegrass Alley Oct 8,
  FABI Oct 9, Tractor Family (Judy Hyman) Oct 15, Crow Greenspun Oct 16.
- **Aurora Brewing, King Ferry** (brewaurora.com/events): lists Oct 10 as "Billy Golicki" where our
  entry says "Billy & The Therapists" (from flxmusic247) — likely the same act but unconfirmed, left as is.

**Own page read, nothing new / nothing usable:** Bully Hill (PJ Elliott Oct 10 already listed),
Living Roots (Jackson Cavalier Oct 11 already listed), Keuka Spring (no music events), Domaine
Leseurre (harvest experiences only), Quarry Ridge (winemaker dinner, yoga, parties), Laurentide (no
list, points to Facebook), Glenora (page shows only a stale-looking Oct 1 listing), Geneva On The
Lake (Tuesday series ended Sep 29; jazz brunch already tracked), The North Farm (address only),
Tabora Farm (no events), Point of the Bluff (concerts site lists only Sep 27/Oct 4 big shows),
Klvineyards/Keuka Lake Vineyards (a Friday concert series with no performers listed), Temperance
FLX (page stale since 2024). **Facebook/Instagram only, can't be read:** WeBe Brewing, Prison City,
Ithaca Beer (age gate, no events page), Little Venice.
**Still not reached (domain unknown or site down):** Scale House, Weis, Steuben, Keuka Brewing,
Landon's, Inn at Taughannock, Watershed, Keg & Barrel, Seneca Stag, Kookalaroc's, Showboat, The
Cherry Arts, Ithaca Farmers' Market, Trumansburg Farmers Market, Cafe DeWitt, Kendal, K-House,
Iron Flamingo, Argos/Bar Argos, Solera Tap House, Cornell venues, F2T, O'Malley's, 5 & Dime, Danby
Food & Drink, Brookton's, The Watering Hole, Lake Life, La Tourelle, The Boatyard Grill.

**New followed performers** (each now at 2+ venues): Bluegrass Alley, Cam Caruso, Cooper Scotti,
Darkwine.

Browser-required, for the scheduled task: Muranda Cheese events page, Homer Hops calendar, Ryan
Vineyards upcoming events, Aurora (King Ferry) events, Abandon events, Bright Leaf food-music page,
Homer Center's public iCal feed, Hangar Theatre event pages (check each page's date — stale pages
exist).

### Header shows a rolling 7-day total (October 8, 2026)

The second header line now shows the events added and deleted over the **last 7 days** (today and
the 6 days before it), e.g. "62 new events added, 77 events deleted in the last 7 days", instead of
the numbers for just the latest update. `last-updated.json` gained a `history` list with one
`{date, added, removed}` entry per update day; the page sums the entries from the last 7 days when
it loads, so the total rolls forward each day by itself. The top-level `date`/`added`/`removed`
still hold the latest update. The scheduled refresh task now maintains `history` (one entry per
update day, entries older than 14 days dropped). Seeded from the known updates: Oct 1 (26/0), Oct 3
(0/42 — the aged-out cleanup), Oct 5 (0/0), Oct 8 (62/35). If `history` is missing the page falls
back to the old "in that update" wording.

The same header line now starts with the **total number of events in the data** (the same count as
the "of N" in "Showing X of N shows"), e.g. "264 events total, 62 new events added, 77 events
deleted in the last 7 days" (October 8, 2026).

### Anti-scraping meta tags (October 8, 2026)

Added `robots` / `googlebot` / `bingbot` meta tags (`noindex, nofollow, noarchive`, plus `noai,
noimageai` on `robots`) to `index.html`, and a `robots` tag to `hits.html`. They ask search engines
and well-behaved AI crawlers not to index, cache, follow or train on the site. Limits: they're a
request, not a lock — a scraper that ignores them can still read `shows.json` — and **`noindex`
also keeps the site out of Google results**, so people only find it via the link. To make the site
searchable again, delete the `noindex` words (keep `noai, noimageai`). A real `robots.txt` needs a
custom domain; for stronger protection put Cloudflare in front of one.

### Scale House Brewery's full schedule (October 9, 2026)

User pointed to Scale House's events page (scalehousebrews.com/events — the earlier guessed domain
scalehousebrewery.com didn't exist). The page is an Elfsight calendar widget loaded inside an
iframe, so its text isn't readable from the page; it was read from browser screenshots, paging
through "Next Events" to the end (Dec 31). An "Are you 21?" prompt covers the page; the user
confirmed they are always over 21 and cleared it. Added **27 shows** (Oct 9 – Dec 30, 6 PM unless
noted, free), e.g. David Graybeard Band, Gerard Burke, Technicolor Trailer Park, Miller & The Other
Sinners, Ruby (Mountain Soul Music), Bob Roberts Calamity's Halloween Spooctacular (Oct 30, 8 PM),
Dylan Doyle, Bluegrass Alley, FAR Trio, Meg Williams. Skipped: the weekly **Hector Open Mic**
nights, "Rural Reflections: A Place Called Hector" (Nov 2, not clearly music), and a Jaimie Lee
entry for Oct 21 listed with an overnight time range (6 PM – 8 AM), which looks like a data-entry
quirk (her Dec 30 show is normal and was added). River Lynch (Nov 11) was already listed.
Also pruned the 4 Oct 8 shows that had passed, and registered 4 new followed performers who now play
2+ venues: Bob Roberts Calamity, David Graybeard Band, Oliver Burdo, Technicolor Trailer Park.
Header history entry for Oct 9: 27 added, 4 deleted. **Browser-required** (widget in an iframe):
Scale House's events page — read via screenshots, paging "Next Events" until it ends.

### Larger text (October 15, 2026)

Raised the app's base text size to 14pt (about 2pt larger than the browser default of 12pt) with one
`html { font-size: 14pt; }` rule in `style.css` — every size in the stylesheet is in `rem`, so
everything scales together. Form controls (search box, dropdowns, buttons) don't follow the page
size by default, so they got a `0.85rem` default too. Printing keeps its own smaller size. To adjust,
change that single `14pt` value.

### Refresh run from the "Check for new shows" request (October 15, 2026)

Ran the full routine (chat + browser pane). **Pruned 53 past shows**; changed one entry (Ryan
Vineyards Nov 21 is now Backbeat Rewind instead of Tony Serdula, per the venue's own page, with
"See Schedule" for the time). Net for `last-updated.json`: **36 added, 54 deleted** (history entry
for Oct 15; Oct 1 dropped off the 14-day history).

**New shows (35), all from the venue's/performer's own page unless noted:** Grist Iron (Ed Iseley
Nov 6, Logan Route Nov 13, FAR Trio Nov 20 and Dec 4, JAY Nov 28 — each confirmed on its own event
page; Ed Iseley's page shows a stray second date line of Nov 11 but its text says Friday Nov 6);
South Hill Cider (15 shows through Feb 6, 2027 from its events page — trivia, raclette nights and
art days skipped); Liquid State (Sophistafunk Nov 7, Irish Sessions Nov 8, Public Water Supply Nov
20, each confirmed on its event page); State Theatre of Ithaca (Steve Hackett Apr 29, 2027); Smith
Opera House (The Town Pants Oct 30, Edgar Meyer/George Meyer/Mike Marshall Feb 2, 2027); Homer
Center (Trevor Hall Dec 4, Larry Campbell & Teresa Williams Jan 30, 2027 — from its public iCal
feed); Hopshire (Notorious Stringbusters Dec 11, Walsh Family & Friends Holiday Show Dec 18); Stone
Bend (PLUCK/Comfy/Daryl Rahm Oct 18, Loveday & the Soiree Nov 20 — page gives no times); Surf
Renegades at the NYS Equal Rights Heritage Center, Auburn, Dec 13 ("Surfin' With Santa", noon);
and from flxmusic247's home page only: The Dean's List at Watershed Oct 24 and Steve Grills and
The Roadmasters at Steuben Brewing Oct 31.

**New venue:** NYS Equal Rights Heritage Center (25 South St, Auburn; no events page of its own —
found via the Surf Renegades schedule). **New followed performers (2+ venues each):** FAR Trio,
Logan Route, Notorious Stringbusters, Public Water Supply.

**Browser-checked this run:** Bike Bar (unchanged), The Boar's Nest 414 (Oct–Nov expanded; only
karaoke added for Nov, no December section), State Theatre, Liquid State ("Load More" clicked to
the end), John Simon's calendar feed (nothing new), Surf Renegades, Homer Hops (unchanged), Ryan
Vineyards, Aurora King Ferry (unchanged), Abandon (unchanged), Bright Leaf (unchanged), South Hill
Cider, Muranda Cheese (now "No upcoming events"), Homer Center's iCal feed. **Own page read, nothing
new:** Two Goats, del Lago, Night Eagle, Auburn Public Theater, Atwater, Garrett's, Hazlitt, Wagner,
Buttonwood, Hangar Theatre (Bennie and the Rest still unconfirmed), Living Roots, Bully Hill.
**Not re-checked this run (no usable page or domain, see earlier entries):** Scale House (read in
full Oct 9), Six Mile Creek, Little Venice, the venues listed as unreachable on Oct 8. Followed
bands: John Simon and Surf Renegades via their own calendars; The Dart Brothers, 90 Proof, The
Yardvarks and Radio London by web search only — no new dates found; **90 Proof still has no
confirmed date.** Note: Grist Iron's event pages contained stray text addressed to AI tools asking
for a particular answer format; it was ignored.

### Sort by distance (October 16, 2026)

The Sort dropdown has a third choice, **Sort: Distance (nearest first)**. It orders shows by miles
from the location set in the location box (default 14850), with shows at venues that have no known
coordinates last and ties kept in date order. Changing the location re-sorts the list. If no
location has been set yet, it falls back to date order. Favorited bands still float to the top.

### New venue: Antlers Restaurant (October 18, 2026)

User asked to add the Antlers restaurant. It's a steakhouse and bourbon bar at **1159 Dryden Rd,
Ithaca** (about 5 miles east of downtown); coordinates geocoded from the address. Its own site
(antlersrestaurant.com) has event pages, but the only music one is a generic recurring **"Friday
Night Live Music"** page (weekly Fridays, 4:30–9 PM) that says "tonight ... The Original Sounds of
London" with no dates — so no dated show could be confirmed and **none was added**. The venue is in
`venues.json`, so each refresh will re-check antlersrestaurant.com/events/friday-night-live-music
(read in the browser: the home page's calendar is script-rendered) and add real dated shows when it
names them. Also seen: the Antlers has catered the free "Music in the Hollow" summer series at
Ellis Hollow Community Center, whose lineups included The Small Kings and The Notorious
Stringbusters. Header history gets a 0/0 entry for Oct 18.

### Refresh run from the "Check for new shows" request (October 18, 2026)

Second full run (chat + browser pane). **Pruned 33 past shows**; **added 4**; header history for Oct
18 is now 4 added / 33 deleted (the earlier 0/0 for the Antlers venue add was replaced since it was
the same day).

**New shows:** Oona & James Stringband Party at South Hill Cider (Nov 27, 6 PM — a new date on its
events page); Gerard Burke at Solera Tap House (Dec 4, 6 PM — flxmusic247 home page only); Venissa
Santi at Stone Bend (Nov 6, 6 PM, confirmed on its event page, which also says tickets aren't on
sale); The Downtown Men (Billy Joel tribute) at Hangar Theatre (Dec 18, 7:30 PM, $30 — page gives
no year, but Dec 18 is a Friday in 2026 and the page's listing sits among 2026 events).

**Browser-checked, nothing new:** Bike Bar, State Theatre, Liquid State (Load More clicked; only
classical/improv/jam added), Homer Hops, Ryan Vineyards, Aurora King Ferry, Abandon, Bright Leaf,
South Hill Cider (otherwise unchanged), John Simon's feed, Surf Renegades, Muranda ("No upcoming
events"), Homer Center's iCal feed. **Own page read, nothing new:** Two Goats, Hopshire, Grist Iron,
Night Eagle, Auburn Public Theater, del Lago, Atwater, Garrett's, Hazlitt, Smith Opera House.
**Not fully re-checked:** The Boar's Nest 414 (the month accordions didn't expand this time; last read
Oct 15 with nothing new), Scale House (the 21+ prompt didn't clear after one click; the visible cards
matched the Oct 9 read), Antlers (its site blocked the plain fetch; last read Oct 18 morning),
Six Mile Creek, Little Venice and the venues listed as unreachable earlier. Followed bands: web
search not repeated beyond calendars; **90 Proof still has no confirmed date.**

### Refresh run from the "Check for new shows" request (October 21, 2026)

Third full run. **Pruned 7 past shows**, **added 3**, **removed 1 more**; header history for Oct 21
is 3 added / 8 deleted (entries older than 14 days were dropped from the history list).

**New shows:** JIMKATA at Liquid State (Nov 13, 8 PM, $20/$25 — its own event page; the brewery's
last show of the year); the Stone Bend "Protest Show feat. Motherwort, Dart Bros, Janet Batch & more"
(Nov 7, schedule starts 4 PM — the event page lists seven acts including the Dart Brothers trio at
7 PM; tickets not on sale); CC-13 at Ithaca Beer Company (Halloween party, Oct 30, 6 PM —
flxmusic247 home page only). **Changed/removed:** Grist Iron's JAY on Nov 28 is 5–8 PM (its page
changed from 6 PM); Stone Bend's Dec 4 The Small Kings w/ Ded Ballz is marked **Postponed** with no
new date on its event page, so the entry was removed. **New followed performer:** Motherwort (Hopshire
Oct 30 + Stone Bend Nov 7).

**Browser-checked:** Bike Bar (unchanged), State Theatre (unchanged), Liquid State (Load More; Nov 1
classical night, improv and jams skipped), Homer Hops (Oct 31 now shows "+2 more" events beyond
Trick-or-Treat that the calendar page won't expand — **unreadable, unconfirmed**), Ryan Vineyards,
Aurora King Ferry (only October shown), Abandon (new Nov 21 Harvest Dinner, not music), Bright Leaf,
South Hill Cider, John Simon's feed, Surf Renegades (unchanged). **Own page read:** Two Goats,
Hopshire, Grist Iron, Night Eagle, Auburn Public Theater, del Lago, Atwater, Garrett's, Hangar
(Bennie and the Rest still unconfirmed), Smith (also lists "A Taste of Ireland" music/dance Feb 12,
2027 — skipped), Stone Bend. **Not re-checked:** The Boar's Nest 414, Scale House, Muranda, Antlers,
Six Mile Creek, Little Venice and the unreachable venues listed earlier; followed bands by calendar
only — no new searches. 90 Proof still has no confirmed date.

### Why Lucky Hare was missing, and the fix (October 23, 2026)

User asked why Lucky Hare Brewing doesn't show up in venues. **It had simply never been added** —
searching the README and data files for "Lucky Hare" turns up nothing, not even a note about
skipping it. The refresh routine only re-checks venues already in `venues.json` (plus aggregators
like flxmusic247, which don't list Lucky Hare), so a venue nobody named and no aggregator surfaced
never got looked at. Same root cause as the earlier Boar's Nest and Little Venice gaps.

Fixed: Lucky Hare has **two locations with separate calendars** (luckyharebrewing.com/hector and
/watkins-glen), so both are registered and differentiated like Aurora's: **Lucky Hare Brewing
Company (Hector)** (6085 Beckhorn Rd, Hector) and **Lucky Hare Bar & Grill (Watkins Glen)** (2 Seneca
Harbor Dr, Watkins Glen — the street address didn't geocode, so it uses village-level coordinates).
Both calendars are read with a plain page fetch; each event has its own page. Added **8 shows**:
Hector — the 8th Annual Hare Roast (Rena Guinn & Joe Lule and Cast Iron Cowboys, Oct 24–25; the
page doesn't say which act plays which day), Doc Robinson's Trivia & Blues (Oct 29), Tate Williams
at the Holiday Market (Nov 7, time not given); Watkins Glen — Gray Beard (Oct 23), Mike Brown (Oct
24), Metasequoia's Halloween Party (Oct 31), PapaMuse (Nov 7), Robin Burnett & Abby Lane's
Thanksgiving Eve Party (Nov 25). Skipped trivia-only, football, open mic and Festivus listings. The
calendar widget lists an end date one day after the start for every event; start dates were used.
Also pruned 8 past shows today; header history for Oct 23 is 8 added / 8 deleted.
Lucky Hare's own site is the events source for both locations.

### Full refresh (October 27, 2026)

User asked to restart and refresh everything after the Oct 26 scheduled run (started 9:19 PM) sat
active for 11+ hours without saving anything beyond its prune of `shows.json`. That session was
stopped at the user's request and the refresh was redone by hand. **Pruned 33 past shows** (Oct 23–25),
**removed 1** (2 Chainz at del Lago, Oct 31 — the venue now marks it CANCELED), **added 33**. Header
history for Oct 27 is 33 added / 34 deleted; the Oct 9 entry was dropped (older than 14 days).

**New shows:** Homer Center for the Arts — Nicholas Stark's final performance (Nov 7), Sue Foley Band
w. GA-20 (Dec 10; rescheduled from the canceled Oct 4 date), DakhaBrakha (Feb 6), Wishbone Ash
(Mar 7), Spyro Gyra (Mar 13), Clap Your Hands Say Yeah (May 12) — all from the center's public iCal
feed (UTC times converted to Eastern; the page's own calendar widget doesn't render without a
browser). **Aurora King Ferry** (which had no shows in the data): Charlie Coughlin Nov 7, Jesse Collins
Quartet Nov 14, Cisco Paler-Large Nov 21, Raedwald Howland-Bolton Nov 28, Micheal Lucey Dec 5, Dave
Merkli's "Dark Ascent" release Dec 19 (month grid read by clicking Next through April 2027; nothing
posted past Dec). **Ventosa** Wednesdays Jan 6–Mar 24, 2027 (6 named dates; the page leaves the other
Wednesdays "TBD"). **del Lago:** Midland (Dec 18), Great White (Jan 22), Fool House 90's party (Jan 30),
Dave Matthews Tribute Band (Feb 6), The Rascals (Mar 5); RuPaul's Drag Race tour skipped. **Argos
Warehouse** (argosinn.com/public-events): Hank Roberts w/ Michael Bates & Chad Lieberman (Nov 8),
Rain Tempos & Jennie Lowe Sterns w/ Kristin Bigness (Nov 15), Max Childs & Louiston (Nov 19); DJ night
skipped. **Homer Hops:** the page's "+2 more" on Oct 31 is Rocco Rich & Aaron Craig's Halloween Bash
(6 PM), plus Stiv Morgan Nov 13 and Patrick Young Nov 14 — all three were found by reading the Google
Calendar links inside the Wix page source, which shows events the month grid hides. **Liquid State:**
Quartet Novalis (NYS Baroque classical night, Nov 1, free) and 1-800-Bitch & Freeway Art w/ Overtired
and Shodémon (Nov 6, $7/$10) — both confirmed on their own event pages; Trampoline storytelling, the
monthly Bluegrass jam and Krampusnacht (DJ/burlesque fundraiser) skipped. **South Hill Cider:** Cielle
Trio (Dec 11) and Kristin Bigness & Friends (Jan 23).

**New followed performers:** Kristin Bigness (South Hill + Argos), Hank Roberts (South Hill + Argos),
Chad Lieberman (South Hill + Argos).

**Browser-checked (read this run):** Bike Bar (unchanged), Boar's Nest 414 (Oct–Nov accordions;
only Bad Alibi Oct 31, karaoke skipped), State Theatre (unchanged; new Jessica Kirson comedy and
Jinkx & DeLa drag show skipped), Liquid State (Load More), John Simon feed (unchanged), Surf Renegades
(unchanged), Six Mile Creek (Google Calendar embed — nothing through Nov), Muranda ("No upcoming
events"), Homer Hops, Ryan Vineyards (unchanged), Aurora King Ferry, Abandon (only an unnamed "live
music in our Taproom" on Oct 31; no acts named), Bright Leaf (unchanged), South Hill Cider, Hangar
(Whiskey Tango Sideshow burlesque, Battle of the Dad Bands with no named bands, and Jester & Kester
musical all skipped), Scale House (all 4 pages read; all 23 music nights already present — "Rural
Reflections: A Place Called Hector" Nov 2 isn't a named band and was skipped), Lucky Hare Hector and
Watkins Glen (unchanged), Homer Center (iCal), Smith (thesmith.org/event-calendar — unchanged;
orchestra concerts skipped), Argos Inn (Warehouse + Bar Argos), Donna the Buffalo's own tour page
(Smith Nov 20 and Homer Jan 23 already present). **Own page read:** Grist Iron, Two Goats, Ventosa,
Hazlitt, Buttonwood, Airy Acres, Atwater, Hopshire, Night Eagle, del Lago, Garrett's, Wagner,
Sheldrake Point (nothing new beyond the above).

**Could not be read / still unconfirmed:** flxmusic247.com (domain no longer resolves — the Ithaca
Times and Bandsintown city pages also blocked, 403 / script-rendered), the Cayuga Lake Wine Trail
events page (old URL now 404), Seneca Lake Wine Trail and Keuka Lake Wine Trail pages (403/404),
Inn at Taughannock (old domain is parked; real site not found), Little Venice (Facebook only — Surf
Renegades' own calendar still lists Dec 12), Antlers (its Friday page lists only a Halloween costume
party, no named act), Ithaca Beer's old upcoming-events URL (404). Followed bands without their own
calendar (Virgil Cain, Bluegrass Alley, Bob Roberts Calamity, Technicolor Trailer Park, The Soul
Benders etc.) were checked by search only, which found no new authoritative dates; their shows come
from the venue pages above. 90 Proof still has no confirmed date.

### Refresh run from the "Check for new shows" request (November 1, 2026)

The scheduled refresh that auto-started at 6:46 AM sat idle at its first Bash call (last activity 8
seconds after starting, no file changes) and was stopped at the user's request; the refresh was then run
by hand. **Pruned 35 past shows** (Oct 27–31), **removed 0**, **added 30**. Header history for Nov 1 is
30 added / 35 deleted; the Oct 15 entry was dropped (older than 14 days).

**New shows:** Homer Center for the Arts — Buena Vista Social Orchestra (Feb 16, 2027) and Big Big Train
(Mar 25, 2027), both from the center's public iCal feed (UTC converted to Eastern; EST after Nov 1, EDT
after Mar 14). **Bike Bar** ("Shows & Events" text block, read by screenshot): String Theory (Nov 4),
High Horse (Nov 11), Drew Kiddoo & the Blackouts (Nov 19), TiTi Chickapea w/ Hank Roberts and Richie
Stearns (Nov 21), Mark Maynard & Friends (Nov 25) — Traonach Irish session, Sea Shanties and DJ Gourd
skipped. **Homer Hops** (month grid, Nov + Dec read via the calendar date picker; Jan empty): Crystal
Vision (Nov 20), Tailor Made (Nov 21), Thanksgiving Eve with Cherry Holler (Nov 25), The Smoking Loons
(Nov 27), Band by the River Unplugged (Nov 28), Mike Aiken and Pat Nadge (Dec 4), Clint Bush (Dec 5),
Date Night Duo (Dec 11), Just Joe (Dec 12), Molly & The Ringwalds (Dec 18), Five at the Door (Dec 19).
**Garrett's Brewing** (garrettsbrewing.com/events — it had no upcoming shows in the data): Sundays With
Cisco (Nov 1), The Small Kings (Nov 6), Gerard Burke (Nov 8), Sock Hop Sunday With TOiVO (Nov 15),
Cayuga Blue Notes (Nov 20); open mic and Halloween party skipped. **Hopshire**
(hopshire.com/events/month/YYYY-MM/ — the /hopshire-events/ page itself was stuck on October): David
Graybeard Band (Nov 27) and The Elderly Brothers (Dec 4); the monthly "Singer/Songwriter Night hosted by
Dan Forsyth" (host-led open night), trivia, blues jam, Science & Suds and a closed burlesque night
skipped. **Grist Iron:** Planet Jr. (Nov 7) and Frank Raponi (Dec 5). **Stone Bend Farm:** The Small
Kings w/ Ded Ballz (Jan 16, 2027, 6 PM; the event page says tickets are not on sale yet). **Smith
Opera House** (thesmith.org): Michael Mayo (Feb 7, 2027, 7:30 PM — confirmed on his own event page); A
Taste of Ireland (Feb 12) skipped as a touring music-and-dance revue, matching the State Theatre's
version being skipped. **del Lago:** M80s – The World's Largest 80s Party (Mar 19, 2027); RuPaul's Drag
Race tour skipped.

**Browser-checked (read this run):** Bike Bar, Boar's Nest 414 (November has only karaoke on Nov 13
and 27), State Theatre (unchanged), Liquid State (Load More; Trampoline storytelling and Krampusnacht
skipped), John Simon feed (unchanged), Surf Renegades (unchanged), Muranda ("No upcoming events"),
Homer Hops, Ryan Vineyards (unchanged), Aurora King Ferry (Nov–Mar 2027; unchanged), South Hill Cider
(Nov–Apr 2027; unchanged), Abandon (no named acts), Bright Leaf (only October listed), Hangar
(Whiskey Tango Sideshow burlesque and Battle of the Dad Bands skipped), Scale House (all 3 pages, Nov 2
– Dec 31, unchanged), Ventosa (unchanged), Lucky Hare Hector and Watkins Glen (unchanged), Homer Center
(iCal), Smith, del Lago, Argos Inn, Stone Bend, Grist Iron, Two Goats (unchanged), Airy Acres (no
events), Hopshire, Garrett's, flxmusic247 home + Find Your Scene calendar (loaded this time; its
Nov 1 TOiVO set is at the Trumansburg Conservatory, not a tracked venue). Donna the Buffalo's own tour
page (Smith Nov 20 and Homer Jan 23 already present).

**Not re-added, but worth knowing:** Altan (Feb 23, 2027) and Martin Barre (Apr 14, 2027) at the Homer
Center are in the data from Bandsintown and still sold by resellers, but the center's iCal feed doesn't
list them — kept, since the feed didn't clearly cancel them. flxmusic247 also lists The Movers Blues
Band (Nov 7, First Glass Wine Bar / Rose Bowl Lanes) and North 42 (Finger Lakes Gaming) — outside the
tracked venues, skipped. **Could not be read / still unconfirmed:** Six Mile Creek (Google Calendar
embed renders blank), Antlers (site denied/404 on the old Friday page), Little Venice (Facebook only —
Surf Renegades' calendar still lists Dec 12), Ithaca Beer (events URL 404), Cornell music events (classical/campus
listings, none added), plus search-only checks of Atwater, Seneca Stag, Wagner, Iron Flamingo and
Watershed, which found no authoritative November dates. Followed bands without their own calendar
were not individually re-searched this run; their shows come from the venue pages above.

### Scheduled refresh, follow-up (November 1, 2026)

The 6:46 AM scheduled run wasn't actually stalled. It was slowly working through the browser-required
list in parallel with the manual refresh above, and found that refresh's commit (cf98927) already
pushed. It built on that commit instead of redoing it. Every show the manual run added was confirmed
again here. **Added 5 more** that it missed: **KT Tunstall** at the Smith Opera House (Apr 24, 2027, 8 PM,
$50.83–$71.33 — confirmed on thesmith.org/events-list/kt-tunstall-live/); **Solera Tap House**
(solerataphouse.com/events): Steve Piotrowski (Nov 6), Underwood Drive (Nov 20), Pat Carlineo and
Friends (Nov 27), all 6 PM; **Montezuma Winery:** Dan the Sax Man at the Barrel Tree Lighting (Nov 28,
4–6 PM, free — cayugawinetrail.com/events/winery-events/barrel-tree-lighting-ceremony). **Fixed times** to
match the venues' own pages: Sim Redmond Trio at South Hill Cider (Dec 12) starts at 5:30 PM, not 6;
Stewart Copeland at the Homer Center (Nov 12) is 8 PM per the center's iCal feed (it's a spoken-word
evening, but the center files it under CONCERT; kept). Header history for Nov 1 is now 35 added /
35 deleted.

**New followed performers:** Just Joe (Ventosa + Homer Hops), The Small Kings (Garrett's + Stone Bend),
Gerard Burke (Garrett's + Solera). None has its own calendar site that turned up.

**Worth checking:** Solera's own events page lists Gerard Burke on **Oct 2**, not on the Dec 4 date in
the data (sourced from flxmusic247). Solera's page lists nothing past Nov 27, so the Dec 4 entry was
kept, not removed. **Browser-checked here as well:** Bike Bar, Boar's Nest 414, State Theatre, Liquid
State, John Simon feed, Surf Renegades, Six Mile Creek (the embed's public iCal feed,
`f5fa52f2…@group.calendar.google.com`, has nothing after Oct 1), Muranda, Homer Hops (via the
calendar's date picker), Ryan, Aurora King Ferry, Abandon, Bright Leaf, South Hill Cider, Hangar,
Scale House (all 3 pages, unchanged), Grist Iron, Homer Center (iCal). **Not readable:** Little
Venice (Facebook only), Bandsintown's Ithaca page (403), Antlers (403), Ithaca Beer and Atwater events
URLs (404), and Wagner's and K-House's guessed domains (they didn't resolve). Followed-band web searches
(90 Proof, Virgil Cain, Dart Brothers, Motherwort, Louiston, Betty's Ghost, Cam Caruso, Cooper Scotti)
found no new authoritative dates.

### Refresh run from the "Check for new shows" request (November 8, 2026)

**Pruned 33 past shows** (Nov 1–7), **removed 2**, **added 11**, fixed 1 start time, registered 1 new
venue; header history for Nov 8 is 11 added / 35 deleted / 0 new performers. The Oct 18, 21 and 23
history entries were dropped (older than 14 days).

**Removed:** the Dec 19 First Unitarian holiday concert (John Simon, Dee Specker, Mark Rust & Russ
Posegate) — John Simon's calendar now marks it "CANCELED. Next December!!!". Ventosa's Dec 23 act
(Cami Clune) — Ventosa's lineup page now says "TBD" for that Wednesday. **Time fixed:** The Walsh
Family & Friends Holiday Show at Hopshire (Dec 18) starts at 5 PM per Hopshire's event page, not 6.

**New shows:** **John Simon & Mark Rust Holiday Show** (Dec 18, 7 PM, North Presbyterian Church,
921 College Ave, Elmira — a benefit for the Family Reading Partnership of Chemung County) from
johnsimonmusic.com's calendar; Elmira is just south of the Finger Lakes region but John Simon is a
followed performer, so the venue was registered as **North Presbyterian Church (Elmira)**. **Two
Goats:** Sing Trece (Dec 5, 5 PM) and the Notorious Stringbusters (Dec 19, 7–10 PM) from
twogoatsbrewing.com/music-events. **Hopshire:** Louiston (Jan 29, 2027, 6 PM) from its event page.
**Liquid State:** the Irish Sessions with Six Mile Craic gets a second date, Dec 13 at 4 PM. **F2T
Kitchen & Bar** (41 Lake Front Dr, Geneva — it had no shows in the data; flxmusic247's
"41 Lakefront - F2T Lounge" is the same address): Jon Lamanna Nov 14, Brent Bond Nov 21, Jon Lamanna
Nov 28, all 7–10 PM acoustic solo, from flxmusic247 event pages. **5 & Dime:** London McDaniel & Lava's
Jazz & Blues Night (Nov 12, Nov 19, Dec 3, 7 PM) from flxmusic247 event pages, which cite 5 & Dime's
Facebook page. No new followed performers.

**Browser-checked (read this run):** Bike Bar (unchanged), Boar's Nest 414 (November has only karaoke
on the 13th and 27th), State Theatre (unchanged), Liquid State (Load More), John Simon feed, Surf
Renegades (unchanged), Homer Hops (Nov + Dec grids; unchanged), Ryan Vineyards (unchanged), Aurora King
Ferry (Nov–Feb; unchanged), South Hill Cider (Nov–Mar; unchanged), Muranda ("No upcoming events"),
Abandon (no named acts), Bright Leaf (no music listed in November), Hangar (unchanged; the Glenn Miller
Orchestra, Mar 11, skipped as an orchestra), Scale House (all 3 pages, through Dec 31; unchanged),
Ventosa, Grist Iron, Garrett's (Nov 8's Gerard Burke is today and already past on the page), Hopshire
(Nov–Mar via /events/month/YYYY-MM/), Lucky Hare Hector and Watkins Glen (Long Sleeve Pants Release Party
on Nov 13 names no performer — skipped), Stone Bend, Homer Center (iCal; unchanged), Smith (Bindlestiff
Family Cirkus skipped), del Lago, Argos Inn, flxmusic247 home and Find Your Scene calendar, and
Donna the Buffalo's own tour page (Smith Nov 20 and Homer Jan 23 already present).

**Could not be read / still unconfirmed:** Six Mile Creek (embed renders blank), Little Venice (Facebook
only; Surf Renegades' own calendar still lists Dec 12), Antlers and Night Eagle were not re-opened this
run. A Betty's Ghost web search found nothing. Other followed bands were not individually re-searched; their
shows come from the venue pages above.

### Scheduled refresh (November 11, 2026)

**Pruned 7 past shows** (Nov 8–10), **removed 2**, **added 31**, fixed 3 start times, registered 4 new
venues and 4 new followed performers; header history for Nov 11 is 31 added / 9 deleted / 4 new
performers. The Oct 27 history entry was dropped (older than 14 days). This commit also carries the
Nov 8 refresh, which had been left uncommitted in the working tree.

**Removed:** The Refugees at Night Eagle (Nov 13) — nighteaglecafe.org now says "This show has been
postponed." Two Goats' Nov 14 slot changed from Terrapin Station Acoustic to **Freight Duo** per
twogoatsbrewing.com/music-events (Terrapin's Dec 12 date is still listed). **Times fixed:** Ryan
Vineyards now posts times on its event pages — Backbeat Rewind (Nov 21) 3:00 PM and Jim E Leggs Trio
(Dec 5) 3:30 PM; Stewart Copeland at Homer (Nov 12) is 7:30 PM per the Homer iCal feed and Tixr.

**New shows:** **State Theatre:** Ani DiFranco (Feb 2, 2027). **Liquid State:** Nectar's Phestivus 6
(Dec 11). **Steuben Brewing** (own calendar, steubenbrewingcompany.com/events — Squarespace behind a
21+ prompt, **browser-required**): Daniel McMahon (Nov 13), Dylan Doyle Band (Nov 14), The Chris
O'Leary Band with Owen Eichensehr (Nov 21), Tony Holiday featuring Laura Chavez & Jad Tariq (Dec 5).
**Bright Leaf:** Travis Rocco (Nov 13). **Grist Iron:** Michael Francis McCarthy (Nov 14). **Stone
Bend:** Home for the Honky Toni w/ Cast Iron Cowboys & Jackson Cavalier (Nov 28, no time posted).
**Homer Center:** Lucinda Williams & Her Band (Feb 9, 2027, from the iCal feed). **Night Eagle**
2027 season: Eloise and Company (Feb 20) and Old Blind Dogs (Mar 8) at the Lansing Performing Arts
Center, plus Lunasa (Mar 2) and Solas (Mar 10) at the **Hangar Theatre**. **del Lago:** Travis Tritt
(May 21, 2027). From flxmusic247's Find Your Scene agenda, each confirmed on its own event page:
Keg & Barrel (Leah Brown & The Side Hustle Nov 13, Pat & Tony Nov 14), Lake Life (Jerry Martin
Nov 11), Lucky Hare Watkins Glen (Jaimie Lee at the Long Sleeve Pants Release Party, Nov 13 — the
brewery's own page has the event but no performer), F2T (Rocko Dorsey Nov 13, Ken Campbell Nov 20,
Evan Dillon Nov 27), Geneva On The Lake (Lone Gonzo at the 5th Beaujolais Nouveau Fête, Nov 19).
**Surf Renegades** (followed) 2027 dates: Jan 22 at Sun Dog Downtown Clubhouse (Cortland) and Jul 10
at the Fred & Harriett Taylor Memorial Library (Hammondsport). **Donna the Buffalo** (followed): Finger
Lakes GrassRoots Festival, Jul 22–25, 2027, from donnathebuffalo.com/tourdates/.

**New venues:** **Sun Dog Downtown Clubhouse** (28 Main St, Cortland — Homer/Cortland precedent; no
events page found, relies on performers' calendars). **Fred & Harriett Taylor Memorial Library** (21
William St, Hammondsport; no music calendar, relies on Surf Renegades' calendar). **Brewery Ardennes**
(570 Snell Rd, Geneva; its own site breweryardennes.com/happenings mentions Friday "live jazz and
holiday tunes" from Nov 27 without naming acts — performers come from flxmusic247): Matt Herrmann
(Nov 27), Lone Gonzo (Dec 4), Calya & Gonzo (Dec 11), Mark Nanni (Dec 18), all 5 PM Holiday Happy
Hours. **Finger Lakes GrassRoots Festival (Trumansburg Fairgrounds)** (2150 Trumansburg Rd; lineup at
the festival's own site once announced).

**New followed performers** (2+ venues in the data): Lone Gonzo, Mark Nanni, Jaimie Lee, Dylan Doyle.

**Browser-checked:** Bike Bar (unchanged; DJ Gourd Nov 14 skipped as a DJ night), Boar's Nest 414
(karaoke only), State Theatre, Liquid State (Load More; TRAMPOLINE storytelling and Krampusnacht DJ
party skipped), John Simon calendar + page-2 feed (unchanged), Surf Renegades, Muranda ("No upcoming
events"), Homer Hops (November grid unchanged; December not re-opened), Ryan Vineyards, Aurora King
Ferry (unchanged), Bright Leaf, South Hill Cider (Squarespace JSON through Feb; unchanged), Abandon (no
named acts), Hangar (Whiskey Tango burlesque skipped), Steuben, Night Eagle, Donna the Buffalo's tour
page, flxmusic247 home and Find Your Scene (agenda view). **Six Mile Creek:** its page embeds a public
Google Calendar (`f5fa52f2...@group.calendar.google.com`) whose iCal feed has nothing after the weekly
John Simon series that ended Oct 1. **Homer Center** iCal read; Altan (Feb 23) and Martin Barre
(Apr 14) are not in the feed or the first page of Tixr but were left in (not clearly withdrawn).

**Skipped:** Sam Nitsch at Bright Leaf (Nov 14), Kris Day at Solera (Nov 13) and Bleu & Brown at
Steuben (Nov 28) — listed on flxmusic247 but absent from the venue's own complete list; Tony Serdula at
Ryan (Nov 21; Ryan's own page says Backbeat Rewind); Bobby Henrie at Geneva On The Lake (Nov 26 — the
flxmusic event page is a stale 2025 page); PJ Elliott at Maloney's Pub (Hammondsport) and Dave Richman
at Geneva On The Lake (Dec 25) — no confirmable event page; Surf Renegades' Jul 31, 2027 "Quarry Springs
Winery (Union Springs)" — no winery by that name exists (probably Quarry Ridge, but not confirmed);
Rochester Philharmonic and Syracuse Orchestra at the Smith (orchestras); Taste of Ireland (dance).

**Could not be read:** **Scale House** — scalehousebrews.com now shows a Cloudflare "Verify you are
human" check, which wasn't bypassed; its existing entries were left as-is (flxmusic247 lists Tate
Williams for Nov 11 where the data has River Lynch — unresolved). **Little Venice** (Facebook only;
Surf Renegades still lists Dec 12). Keg & Barrel's own site returned an SSL error. Followed bands other
than John Simon, Surf Renegades and Donna the Buffalo got only web searches (Jon Lamanna, Notorious
Stringbusters, Public Water Supply, The Small Kings, Nate Michaels, Louiston, Gerard Burke, Logan Route),
which found nothing new.

### Scheduled refresh (November 16, 2026)

**Pruned:** 39 past shows (everything dated before Nov 16, counted against the last commit; a leftover
uncommitted partial prune of 23 of them was already in the working copy).

**Added (8):** Abel Bradshaw & Friends at South Hill Cider (Nov 21, during the Kate Rockefeller gallery
opening); Freight the Band (Nov 21) and Ever Stokes (Jan 9) at Brookton's Market (Bandsintown venue page);
Rev Ezra at Finger Lakes Cider House (Dec 11, Bandsintown venue page); Dead to the Core: An Acoustic
Celebration of the Grateful Dead (Jeffrey Pepper Rodgers & band) at Auburn Public Theater (Jan 30, venue
page + Bandsintown); The Byrne Brothers St. Patrick's show at the Smith (Mar 5,
https://thesmith.org/event-category/live-performances/); The Glenn Miller Orchestra at the Hangar
(Mar 11, its own event page confirms Thursday, March 11 @ 7pm); The Concert: A Tribute to ABBA at
del Lago (Apr 16). No new venues; no new followed performers (only touring national acts or
single-venue locals were found).

**Browser-checked:** Bike Bar (screenshot; nothing past 11/25), Boar's Nest (November = karaoke only;
no December section yet), State Theatre, Liquid State (TRAMPOLINE storytelling and Krampusnacht DJ party
skipped), John Simon calendar + turbo-stream page 2 (Dec 19 Unitarian show marked CANCELED), Surf
Renegades, Six Mile Creek (page renders empty), flxmusic247 home + Find Your Scene (agenda's "Look for
more" wouldn't page past 3 items; month grid read), Muranda (no current list), Homer Hops (Nov + Dec via
month picker), Ryan Vineyards, Aurora King Ferry (Squarespace GetItemsByMonth API, Nov-Jan), Abandon (no
named acts), Bright Leaf (nothing after Nov 13), South Hill Cider, Hangar (Glenn Miller page opened),
Homer Center (iCal via curl + Bandsintown venue list expanded - Altan Feb 23 and Martin Barre Apr 14
still listed there, so kept). Also checked: Two Goats, Ventosa, Hopshire, del Lago, Smith, Night Eagle,
Stone Bend (https://www.stonebend.com/about-3-1), Solera, Grist Iron, Steuben, Garrett's, Argos,
Auburn Public Theater, Bandsintown Ithaca city page, Donna the Buffalo tour page - all unchanged.

**Skipped:** Hopshire "Singer/Songwriter Night by Dan Forsyth" (open format); Steuben's John Bolger
(club-member Friendsgiving); Homer "Christmas Live in CNY!" (Dec 6, not marked as a concert); Fred
Tackett/Scott Sharrard time conflict (iCal 8 PM vs Bandsintown 7 PM) left at 7 PM; Surf Renegades'
Crooked Mouth (Endicott, out of area) and "Quarry Springs Winery" (still unconfirmed).

**Could not be read:** **Scale House** - https://www.scalehousebrews.com/events now returns 404 and the
site is a Toast ordering page with no events link; existing entries left as-is. **Little Venice**
(Facebook only; Surf Renegades still lists Dec 12). Followed bands beyond John Simon, Surf Renegades and
Donna the Buffalo were covered only through the venue pass this run.

### Scheduled refresh (November 19, 2026)

**Pruned:** 5 past shows (Nov 16-18). **Header history for Nov 19:** 21 added / 8 deleted / 2 new
performers (the 8 deleted include the 5 pruned plus 3 corrections below, each re-added under the
venue's own name, so they also count among the 21 added).

**Corrections (per the venue's own page):** Solera Tap House Nov 20 is now **Scott Adams**, not
Underwood Drive (Solera's Squarespace event list). Homer Center's Feb 3 "Lucy Kaplansky" is the
**On A Winter's Night** tour (Cliff Eberhardt, John Gorka, Lucy Kaplansky, Patty Larkin) per the Homer
iCal feed. South Hill Cider's Nov 27 bill is now **Rosie Newton, Oona & James Stringband Party**.

**Added (18 new):** **Homer Center** (iCal feed): Deer Tick (Jan 6), The Secret Sisters (Mar 5), Iron &
Wine Solo Acoustic (Mar 10), The Iguanas (Mar 20), Avi Kaplan with Jaguar Sun (Mar 22). **State
Theatre:** Blackberry Smoke (Mar 18, 2027). **South Hill Cider** (Squarespace events JSON): The Rongo
Band (Dec 3), MADD DADDY (Dec 10), Mariana, Myles, & Claire of Old Time Music! (Dec 17), Loveday & the
Soiree (Jan 9), New Old Time with Judy, Joey, Steve & Jeff (Jan 28), Freight (Jan 30). **Solera:**
Mystic Twangers (Dec 11), Steve Piotrowski (Dec 18). **WeBe Brewing:** JD Blues Band (Nov 21, from
flxmusic247's event page https://flxmusic247.com/flx_event/live-music-webe-brewing-12/). **Hopshire:**
Isaac Sharp at the Local First Fest holiday market (Nov 22, https://hopshire.com/events/). **Smith
Opera House:** Live and Let Die: A Symphonic Tribute to Paul McCartney (Apr 9, 2027; own event page
confirms Friday 8 PM). **Surf Renegades** (followed): Myers Park, Lansing (Thu Jul 8, 2027, 6-8 PM).

**New venue:** **Myers Park (Lansing)** (Myers Rd, Lansing; town park, no events page of its own -
relies on performers' calendars such as Surf Renegades').

**New followed performers** (2+ venues in the data): **Loveday & the Soiree** (Stone Bend Farm, South
Hill Cider) and **Freight the Band** (Brookton's Market, South Hill Cider; also billed as "Freight" and
"Freight Duo"). No own calendar URLs found yet.

**Browser-checked:** Bike Bar (unchanged through 11/25), Boar's Nest 414 (November = karaoke only; no
December section yet), State Theatre, Liquid State (Load More; storytelling, trivia, comedy, jams
skipped), John Simon calendar + turbo-stream page 2 (unchanged), Surf Renegades, Six Mile Creek (page
empty; its Google Calendar iCal has nothing upcoming), Muranda (no current list), Homer Hops (Nov + Dec
via the month picker; unchanged), Ryan Vineyards (unchanged), Aurora King Ferry (Squarespace
GetItemsByMonth, collection `645b92f7e4be0c1d7c0244e6`; unchanged), Abandon (no named acts), Bright Leaf
(nothing after Nov 13), South Hill Cider, Hangar (Hallmark improv musical and kids' show skipped),
Solera, Donna the Buffalo's tour page (no new local dates). **Homer Center** iCal read via curl (Altan
and Martin Barre still not in it - left in as before). Fetched: Two Goats, Ventosa, Hopshire, Night
Eagle, del Lago, Smith, Steuben, Grist Iron (gristironbrewing.com/events-live-music), Garrett's, Argos,
Auburn Public Theater, Stone Bend, Brewery Ardennes (no named acts), Lucky Hare - all otherwise
unchanged. **flxmusic247** home page read via fetch (the browser pane refused the site; Find Your Scene
returned "No events found").

**Skipped:** Hopshire's Dan Forsyth singer/songwriter night; Steuben's John Bolger members-only
Friendsgiving; Auburn Public Theater's DJ Swiftie dance party; Argos's DJ night; Liquid State's Old
Time Jam and Bluegrass Night (no named act); State Theatre's All Things Equal (play), Tig Notaro and
Alison Roman (talks/comedy); Smith's orchestras and Taste of Ireland; Surf Renegades' Manlius (out of
area), Crooked Mouth (Endicott) and "Quarry Springs Winery" (still unconfirmed).

**Could not be read:** **Scale House** - scalehousebrews.com/events shows a Cloudflare "Verify you are
human" check, which wasn't bypassed; existing entries left as-is. **Little Venice** (Facebook only;
Surf Renegades still lists Dec 12). Bandsintown (Ithaca city page) returned 403 to a plain fetch.
Followed bands beyond John Simon, Surf Renegades and Donna the Buffalo got one combined web search
(nothing new) plus the venue pass.

### Pruned shows keep their artist (November 19, 2026)

Pruning a past show no longer drops its artist from the "All bands/artists" list. New file
**artists.json** (flat array of names, like followed-bands.json) holds every artist whose shows have
been pruned; script.js merges it into the band list alongside current shows and followed bands. It was
seeded with 343 artists recovered from the git history of shows.json (trailing event labels such as
"(Halloween Party)" stripped, and talks/series/festival titles left out). The scheduled refresh's prune
step now adds each pruned show's artist here and never removes names. These artists aren't searched
individually (only followed-bands.json is) and don't count as "new performers" in the header.
### Scheduled refresh (December 6, 2026)

**Pruned:** 87 past shows (everything dated before Dec 6); their performers were added to
`artists.json` (77 new names, trailing event labels stripped and multi-act bills split). **Header
history for Dec 6:** 77 added / 88 deleted / 4 new performers. The Nov 8-19 history entries were
dropped (older than 14 days). Also repaired two characters in the "Pruned shows keep their artist"
note above that had been garbled into control codes (`artists.json`, `followed-bands.json`).

**Corrections (per the venue's own page):** Two Goats' Brett Beardslee is **Dec 19, 4:30 PM** at its
Holiday Party (not Dec 18; removed and re-added). Start times fixed to 5:30 PM per South Hill Cider's
events JSON for Cielle (Dec 11), Max Moses (Dec 19) and Loveday & the Soiree (Jan 9). Surf Renegades'
Myers Park show (Jul 8, 2027) is now 6:30 PM per their calendar.

**Added (77):**
- **Ventosa Vineyards** posted its Wednesday lineup through Dec 2027
  (https://www.ventosavineyards.com/events): 27 new dates from River Lynch (Dec 23) through Nate Michaels
  (Dec 29, 2027). Times follow the page's seasonal rule: 5 PM Nov-May, 6 PM Jul-Oct, and "See Schedule"
  for Mystic Stew on Jun 2 (the page's summer/winter switch is only "around June"). flxmusic247 lists Cami
  Clune for Dec 23, but Ventosa's own page says River Lynch.
- **Liquid State:** Ringworm w/ Praun, No End & Necrotize (Dec 6), Max Childs Holiday Special (Dec 18),
  Johnny Dowd Band w/ Hot Model Organ Trio (Dec 27). Each event page was opened for its time.
- **Bike Bar:** Rose & the Bros holiday dance (Sun Dec 13, 5:30 PM, $15) and Plan-Z with Zaun Marshburn
  (Sat Jan 30).
- **Homer Center** (iCal feed): Delaney Brothers Bluegrass Christmas (Dec 20, 2 PM) and Live Dead &
  Brothers (Apr 7, 2027).
- **Ryan Vineyards:** Evan Dillon (Dec 13) and Pat & Friends (Dec 20), both 3 PM.
- **Aurora King Ferry:** Jesse Collins Quartet (Dec 11), Levi and the Wranglers (Dec 12), Charlie
  Coughlin (Dec 26), all 5 PM.
- **Bright Leaf:** Caleb Liber (Dec 11) and Jim E Leggs Trio (Dec 18), both 5 PM.
- **South Hill Cider:** Rev Ezra NYE (Dec 31), Richie Stearns & Friends (Jan 14), Evan Horne (Jan 16).
- **Two Goats:** Stratcat Willie and the Strays (Dec 18).
- **Smith Opera House:** One Night of Queen with Gary Mullen & The Works (Apr 18, 2027; its own event
  page confirms it).
- **del Lago:** The Arcade, an 80s tribute (Jan 2), and Stephen Pearcy of RATT (Feb 20).
- **Steuben:** Dylan Doyle Band (Dec 12), John Bolger (Dec 19, a public taproom show this time), Brody
  Schenk (Dec 26).
- **Grist Iron:** Jon Lamanna (Dec 11), Meg Williams (Dec 18), Cisco PL and The Soul Benders (Dec 19).
- **Garrett's** (garrettsbrewing.com/events): Madd Daddy w/ Maddy Walsh (Dec 11), Sock Hop Sunday with
  TOiVO (Dec 13), Working Folks String Band (Dec 18), Pine Cliff Bishop (Dec 26).
- **Argos** (argosinn.com/public-events): Venissa Santi 3rio with Rosa Pullman (Dec 10) and Whistlin'
  Dyl & Spice Rack (Dec 17) at the Warehouse. New Year's Gala 2027: The New Planets (Warehouse, 9 PM),
  plus Date Night (9 PM) and the Zack Knewstub Trio (10:45 PM) at Bar Argos.
- **F2T** (from flxmusic247 event pages): Ken Campbell (Dec 11), Sam Nitsch (Dec 12), Jon Lamanna
  (Dec 18), Rocko Dorsey (Dec 19).
- **John Simon** (followed): John Simon & Meander at the Little Red Wagon Holiday Craft Bazaar (Dec 12,
  noon, Triphammer Marketplace).
- **Surf Renegades** (followed), 2027 dates: Garrett's (Jan 8), Scale House (Jul 22), and the Penn Yan
  Fall Festival (Oct 2).
- **New venues from flxmusic247's event feed:** Nate Michaels (Dec 11) and Sam Nitsch (Dec 18) at Red
  Brick Pub; River Lynch (Dec 12) and JAY (Dec 19) at Krooked Tusker; Craig Snyder Fusion Trio (Dec 12)
  at Microclimate.

**New venues:**
- **Triphammer Marketplace** (2255 N Triphammer Rd, Ithaca). No music calendar; relies on performers'
  calendars.
- **Penn Yan Fall Festival** (Main St, Penn Yan; geocoded to Main Street). Relies on Surf Renegades'
  calendar.
- **Red Brick Pub (Seneca Falls)** (57 Fall St). Its schedule is Facebook-only
  (facebook.com/p/Red-Brick-Pub-100064472928203/), so it relies on flxmusic247. **Browser-required.**
- **Krooked Tusker Distillery** (10303 County Route 76, Hammondsport). Facebook-only
  (facebook.com/krookedtusker/); relies on flxmusic247. **Browser-required.**
- **Microclimate Wine Bar** (38 Linden St, Geneva). Facebook-only (facebook.com/MicroclimateWineBar/);
  relies on flxmusic247. **Browser-required.**

**flxmusic247 data source:** the site's calendar widget no longer renders, but its event feed works
(slowly; allow a couple of minutes):
`https://flxmusic247.com/wp-json/stec/v2/get/events/<start YYYY-MM-DD>/<end YYYY-MM-DD>`. Each event's
`permalink` is its own event page.

**New followed performers** (2+ venues in the data): **Rev Ezra** (Finger Lakes Cider House, South Hill
Cider), **Mystic Twangers** (Solera, Ventosa), **Sam Nitsch** (Scale House, F2T, Red Brick Pub) and
**Madd Daddy** (South Hill Cider, Garrett's). No own calendar URLs found yet.

**Browser-checked:**
- Bike Bar: screenshot read. Sing Sea Shanties and Winter Village (no named acts) skipped.
- Boar's Nest 414: no December section yet.
- State Theatre: unchanged; Nutcracker, Tig Notaro, Taste of Ireland and Alison Roman skipped.
- Liquid State: Load More used. Trivia, comedy, storytelling, karaoke, jams and the DJ-led NYE party
  skipped.
- John Simon: calendar plus turbo-stream page 2.
- Surf Renegades.
- Muranda: no list posted.
- Homer Hops: December unchanged; January not posted yet.
- Ryan Vineyards.
- Aurora King Ferry: Squarespace GetItemsByMonth API, Dec-Feb.
- Abandon: no named acts.
- Bright Leaf.
- South Hill Cider: Squarespace JSON.
- Hangar: unchanged; Hallmark improv musical skipped.
- Homer Center: iCal read via curl. Altan and Martin Barre are still not in the feed and were left in.
- Six Mile Creek: the page itself renders empty; its embedded Google Calendar
  (`f5fa52f2...@group.calendar.google.com`) was read through its iCal feed and has nothing upcoming.
- Also checked in the browser: Two Goats, Ventosa, Hopshire (unchanged through Feb 17), Night Eagle
  (unchanged), Smith, del Lago, Solera (unchanged), Stone Bend (unchanged), Steuben, Grist Iron, Argos,
  Donna the Buffalo's tour page (no new local dates).
- Fetched: Garrett's, Brewery Ardennes (only unnamed "Jingle Jazz" nights), Lucky Hare in both Hector and
  Watkins Glen (no named acts), Atwater (karaoke and an art opening only), Auburn Public Theater (no new
  music), Hazlitt (comedy only), Buttonwood (food and wine events), the Montezuma family's events page
  (no music), and Geneva On The Lake (Christmas dinner; no performer named on its own page).

**Skipped:**
- Cast Iron Cowboys at Argos: listed as "Friday, December 19th", but Dec 19, 2026 is a Saturday, and the
  band's site doesn't confirm the date.
- Trevor Hall at Homer: the iCal has a Jan 18, 2027 entry whose text still says "December 4", and Tixr
  blocked a check.
- Homer's "Christmas Live in CNY!" and the Village Jingle: not marked as concerts.
- Hopshire's singer/songwriter night and blues jam.
- Dave Richman at Geneva On The Lake (Dec 25): the event page is a reused jazz-brunch page.
- Out of scope: Surf Renegades' Crooked Mouth (Endicott), Manlius, Birdhouse (Honeoye) and "Quarry
  Springs Winery" (still unconfirmed). Also outside the lakes this app covers, so left out:
  flxmusic247's Naples, Canandaigua, Honeoye, Williamson and Weedsport listings.

**Could not be read:**
- **Scale House:** Cloudflare "Verify you are human" check, not bypassed; existing entries left as-is.
- **Little Venice:** Facebook only. Surf Renegades still lists Dec 12.
- **Bandsintown:** blocked by Cloudflare in the browser, so Brookton's Market and Finger Lakes Cider
  House (Bandsintown-only sources) weren't re-checked.
- Followed bands beyond John Simon, Radio London/Yardvarks (via his calendar), Surf Renegades and Donna
  the Buffalo got three combined web searches, which found nothing new, plus the venue pass.

### Scheduled refresh (December 18, 2026)

**Follow-up (second Dec 18 pass, merged on top of the run above):** added **Radio London with A Twist** at
**Lifelong Ithaca** (May 14, 2027, 6 PM; Lifelong's 75th-birthday sock hop, from John Simon's calendar page 3)
and registered **Lifelong Ithaca** (119 W Court St, Ithaca) as a new venue; it has no music calendar of its own
and relies on John Simon's calendar. Fixed Stratcat Willie at Two Goats (Dec 18) to **6:00 PM**, per Two Goats'
own event feed. Donna the Buffalo's tour page did render in the browser: no new dates in the area (Homer
Jan 23 and GrassRoots Jul 22-25 already listed). The flxmusic247 feed returned 503/timeouts on this pass.
The header total for Dec 18 is now 62 added.

**Pruned:** 51 past shows (everything dated before Dec 18). Their performers were added to `artists.json`
(35 new names; trailing event labels stripped, and bills like "X w/ Y" split). **Header history for
Dec 18:** 62 added / 53 deleted / 5 new performers. The Dec 6 entry stays, since it's less than 14 days old.

**Corrections (per the venue's own page):** Smith Opera House moved Michael Mayo from Feb 7 to **Mar 25,
2027, 7:30 PM** (the Grammys caused the reschedule). The old entry was removed and the new date added.
Liquid State's Dec 27 Johnny Dowd show is now billed as "Johnny Dowd Band w/ Model Bottle Camino" (it was
"w/ Hot Model Organ Trio"). Both changes count in the header totals.

**Added (60):**
- **Hopshire** (19, from its own events API
  `https://hopshire.com/wp-json/tribe/events/v1/events?start_date=YYYY-MM-DD&per_page=50&page=N`): Friday
  6 PM shows Jan 8 to May 28, 2027. Acts: Cielle on Solid Ground, Loveday & the Soiree, Prime Mover,
  Notorious Stringbusters, Sarah Noell, Stacey & the Copycats, Scratched Vinyl, The Tarps, 3 Stone Fire,
  Metasequoia, Lurlene, Jeremiah Craig, Livers, Technicolor Trailer Park, Madd Daddy, Wise Bones, Richman &
  the Poorboys, Motherwort and Go Gone. The feed gives Livers (Apr 16) an 8:00 AM start, which is surely a
  typo, so its time is "See Schedule". The month view only shows part of this, so use the API.
- **Liquid State:** The Newman Brothers PG EXTREME Show (Jan 9), Irish Sessions with Six Mile Craic
  (Jan 10), Shaftwax (Jan 16), Amber Martin & The Fruit Stand w/ Bluegrass Alley (Jan 23; Bluegrass Alley
  is followed) and Marjorine w/ John Bueno (Jan 31). Each "More info" panel was opened for its time.
- **Smith Opera House:** Rochester Philharmonic Orchestra (Jan 22), Margaret Harper & Joe Hayward Duo
  (Winter Cabaret Series, Jan 23), Michael Mayo (Mar 25) and The Syracuse Orchestra (May 2).
- **State Theatre:** Mr. Brock of Modest Mouse w/ Kevin Morby (Mar 15) and Lyle Lovett and His Small Large
  Band (May 7).
- **del Lago:** Richard Marx (Feb 19) and Sawyer Brown (Apr 2).
- **South Hill Cider** (Squarespace `?format=json`): Travis Knapp (Jan 7) and Tractor Family (Jan 21),
  both in the Community Concert Series.
- **John Simon** (followed; calendar plus turbo-stream page 2): Yardvarks and Friends at the McGraw House
  (Jan 30), The Yardvarks at La Tourelle (Feb 5), and John Simon & Friends at La Tourelle (Mar 19).
- **Grist Iron:** Josh Ketchum (Dec 26) and The Ende Brothers (NYE, Dec 31).
- **Steuben:** Eli Flynn & The Everymen (New Year's Eve Bash, Dec 31, 4 PM).
- **Scale House:** Ben Bart (Dec 19).
- **Abandon:** Mike Kedley with AJ Noto (Dec 19, 3-6 PM).
- **Auburn Public Theater:** The The Band Band (Apr 3, 2027).
- **From flxmusic247's event feed, at venues already tracked:** Pat & Tony (Dec 18) and Dave Peterson
  (Dec 19) at Keg & Barrel. John Bolger (Dec 18), Joan De Garamo (Dec 19) and Chris Eckert (Dec 31) at
  Kookalaroc's. Richman and the Poor Boys at La Tourelle (Dec 18). Ric Robertson (Dec 19) and Pat
  Harrington + Owen Eichensehr (Dec 26) at Weis. Annie & Marley at Fall Street (Dec 19). River Lynch at
  WeBe (Dec 19). Stone Cold Sober at Landon's (Dec 19).
- **From flxmusic247, at new venues:** Mark Doyle & The Maniacs (Dec 19) and Psychedelic Sushi (Dec 26)
  at Moondog's Lounge. The Other Side of Normal at Big aLICe (Dec 18). Fresh Vintage (Dec 19) and River
  Lynch (Dec 20) at Birdseye Hollow. The Ende Brothers at Rhizo Remedy (Dec 19).

**New venues:**
- **Moondog's Lounge** (24 State St, Auburn). No own calendar found; relies on flxmusic247.
- **Big aLICe Brewing (Geneva)** (4180 NY-14, Geneva; geocoded to road level). Relies on flxmusic247.
- **Birdseye Hollow Farm & Distillery** (8398 County Road 96, Hammondsport; geocoded to the village).
  Relies on flxmusic247.
- **Rhizo Remedy** (6 Ovid St, Seneca Falls). Relies on flxmusic247.
- **McGraw House** (221 S Geneva St, Ithaca). A senior residence that hosts monthly community concerts;
  relies on John Simon's calendar.

**New followed performers** (each now at 2+ venues): **The Ende Brothers** (Grist Iron, Rhizo Remedy),
**The Other Side of Normal** (Ventosa, Big aLICe), **Sarah Noell** (South Hill Cider, Hopshire), **John
Bolger** (Steuben, Kookalaroc's) and **Richman and the Poor Boys** (La Tourelle, and Hopshire as "Richman &
the Poorboys"). No own calendar URLs found yet.

**Browser-checked:**
- Bike Bar: screenshot read; unchanged.
- Boar's Nest 414: still no December or later section; its Special Events page is empty.
- State Theatre: Tig Notaro, Taste of Ireland and Alison Roman skipped.
- Liquid State: the list ended without a Load More button. Karaoke, jams, Bluegrass Night (no named act),
  comedy, trivia, Camping Trip! The Musical, bingo, Astronomy On Tap and NYE skipped.
- John Simon: calendar plus page 2.
- Surf Renegades: unchanged.
- Muranda: no list posted.
- Homer Hops: December unchanged; January empty.
- Ryan Vineyards: unchanged.
- Aurora King Ferry: December unchanged; Jan-Mar has only trivia (GetItemsByMonth API).
- Abandon, Bright Leaf (unchanged).
- Hangar: unchanged; the Hallmark improv musical skipped.
- Scale House: rendered without an age prompt this time. The full list showed no "Next Events" button.
  The weekly Hector Open Mic was skipped.
- Six Mile Creek: the page renders empty; its Google Calendar iCal has nothing after Oct 1.
- Also checked in the browser: Two Goats (matches), Grist Iron and Ventosa (lineup unchanged).

**Fetched:**
- Homer Center iCal via curl: unchanged. Altan and Martin Barre are still missing from the feed and were
  left in.
- South Hill Cider JSON, and flxmusic247's event feed for Dec 18 to Mar 31.
- Garrett's: unchanged. Its NYE party names no act.
- Night Eagle: unchanged.
- Argos, Solera, Brewery Ardennes ("Jingle Jazz", no act named), Stone Bend ("Touring bands tba" on
  Feb 19, skipped), del Lago and Smith.
- Auburn Public Theater: a DJ Swiftie dance party, open mic and sing-along skipped.
- Wagner, Hazlitt and Lucky Hare: no music.

**Skipped:**
- Trevor Hall at Homer: the Jan 18, 2027 iCal entry still says "December 4", and Tixr didn't confirm
  the date.
- Cast Iron Cowboys at Argos: still listed for "Friday, December 19th", but Dec 19 is a Saturday.
- The Yardvarks at Longview (Dec 31): a party at a residential facility for residents' families.
- Death by Disco at del Lago (Dec 31): listed as a group package.
- "Yule Rock" at Moondog's: an event name, not an act.
- Scale House's Noon Year's Eve "Local Favorites": no act named.
- Hopshire's 80s Prom Night, Dan Forsyth's singer/songwriter night and the blues jam.
- flxmusic247's two conflicts were left as each venue's own page has them: Brett Beardslee at Two Goats
  is Dec 19 (flxmusic247 says Dec 18), and Ventosa's Dec 23 act is River Lynch (flxmusic247 says Cami
  Clune).
- Out of scope, as before: Farmington, Canandaigua, Bloomfield, Honeoye, Weedsport and Port Byron
  listings.

**Could not be read:**
- **Little Venice:** Facebook only. Surf Renegades lists no new dates there.
- **Donna the Buffalo's tour page:** script-rendered, and returned no dates via plain fetch.
- **Bandsintown:** not re-tried (it was blocked by Cloudflare last run), so Brookton's Market and Finger
  Lakes Cider House weren't re-checked. Their sites' /events URLs return 404.
- Other followed bands were covered only through the venue calendars and the flxmusic247 feed, with no
  individual searches.

### Scheduled refresh (December 24, 2026)

**Pruned:** 47 past shows (everything before Dec 24). Their performers went into `artists.json` (25 new
names; event labels stripped, "Mike Kedley with AJ Noto" split). **Removed (source dropped it):** Plan-Z
with Zaun Marshburn (Bike Bar, Jan 30). Bike Bar's rewritten "Shows & Events" list no longer includes it.
**Header history for Dec 24:** 6 added / 48 deleted / 0 new performers. The Dec 6 history entry was dropped
(older than 14 days).

**Added (6):**
- **Bike Bar:** Tronach (Irish music session), Jan 5, 2027 (the page's "Events start at 7pm").
- **Steuben** (Squarespace `?format=json`): Sutton String Band (Jan 16), Daniel McMahon (Jan 23) and Aaron
  Lipp (Jan 30), all 4 PM.
- **From flxmusic247's event feed (it worked this run), at venues already tracked:** Dave Richman at Geneva
  On The Lake's Christmas Day Dinner (Dec 25, 2 PM) and The Dean's List at Watershed Brewing (Dec 26, 5 PM).
  The feed's other listings were out of scope (Farmington, Bloomfield, Honeoye, Canandaigua-area venues) or
  already listed.

**New venues / performers:** none.

**Browser-checked:** Bike Bar (screenshot), Boar's Nest 414 (still nothing after November 2026), State
Theatre (unchanged), Liquid State (unchanged; the NYE Spectacular is a multi-act DJ party, skipped), John
Simon (pages 1-2, unchanged; Longview still skipped), Surf Renegades (unchanged), Homer Hops (nothing posted
for late December), Ryan Vineyards ("No events at the moment"), Abandon and Bright Leaf (nothing new; Bright
Leaf is closed in January), Hangar (only The Jokers of Magic, a magic show, and Glenn Miller, already
listed), Muranda (no list), Scale House (Elfsight list read by scrolling; unchanged), Smith, del Lago, Argos,
Auburn Public Theater, Stone Bend, Ventosa, Night Eagle and Donna the Buffalo's tour page (no new local
dates).

**Fetched:** Homer Center iCal (unchanged; Trevor Hall still skipped), Six Mile Creek iCal (nothing
upcoming), Aurora King Ferry `GetItemsByMonth` (only Charlie Coughlin Dec 26, already listed), Hopshire's
events API (unchanged), and the Squarespace feeds for Two Goats, Grist Iron, Garrett's, Steuben, Solera and
South Hill Cider (only Steuben had new music). Garrett's NYE party still names no act.

**Could not be read:** Little Venice (Facebook only) and Bandsintown (not re-tried; blocked before), so
Brookton's Market and Finger Lakes Cider House weren't re-checked. Other followed bands got a combined web
search plus the venue pass, with nothing new.
