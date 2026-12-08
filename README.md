# Animal Kingdom

**Play it:** https://zoo2451.github.io/marked/ (best on a phone)

Animal Kingdom is a map game for college students playing with friends. It's built on olfactory territoriality: animals hold ground by scent-marking it. Every time you pee somewhere, you drop a mark on the map, and the mark gives off a 1,000 ft scent circle. Circles that touch merge into one bigger circle (up to half a mile across in radius), and a closed ring of circles, the olfactory bowl, claims everything inside it. You name your territory, and the app shows its area in acres. Mark over a friend's land and you take that land from them (last mark wins). You can play against everyone (Global) or in an ecosystem with only the people you pick, and every week the player holding the most land in each ecosystem wins the week.

Behind the joke is the geometry used to survey land parcels: circles and smallest enclosing circles, polygon area and perimeter, polygon clipping, and point-in-polygon tests. Players never need to know any of it.

CCE 270 final project by Charlie Wilson and Caleb Chandler. The full design, rules and validation plan are in [spec.md](spec.md).

## How to use it

1. **Start.** On first launch, name your territory and tap Start. The app asks for your location and starts the game where you are. If you say no, it starts at BYU campus.
2. **Mark your territory.** Tap the big button. A pin drops at your location (or at the map center if location is off). Drag the pin if you need to, add an optional name, description and photo, and tap Save. Tapping the map never creates a mark by accident.
3. **Claim and capture land.** Every mark claims a 1,000 ft scent circle (72.0 acres). Keep your marks close: touching circles merge into one bigger circle. Ring an area with your circles and, if no rival has a mark inside, you claim the whole inside (the olfactory bowl). Any of a friend's land under your new circle becomes yours, and they can take it back the same way.
4. **Talk about it.** Tap any mark to see its details and photo, and to comment.
5. **Follow along.** Feed shows what everyone is doing. Stats shows your records, a real-world size comparison, your weekly wins, every capture, and the landmarks you've claimed. Ecosystems lets you make a smaller game with just certain friends, with its own leaderboard and weekly winner.

| Map | New mark | Mark details |
|---|---|---|
| ![Map with your territory in purple, a captured piece of Jake's land, and the card showing 34.4 acres](docs/screenshots/map.png) | ![New mark sheet with the draggable pin above it](docs/screenshots/draft.png) | ![A mark's details with a description and three comments](docs/screenshots/mark.png) |

| Feed | Stats | Parties |
|---|---|---|
| ![Feed listing comments, a landmark unlock, captures and marks](docs/screenshots/feed.png) | ![Stats: records, capture history and landmarks](docs/screenshots/stats.png) | ![Parties: Global leaderboard and the Roommates party](docs/screenshots/parties.png) |

*Screenshots are from a 390 × 844 px phone frame with a sample game. The other players (Jake, Maria, Tyler, Priya and Sam) are simulated in the browser.*

## How to run it

- **Online:** open https://zoo2451.github.io/marked/. Nothing to install and no account needed.
- **Location** needs HTTPS (GitHub Pages provides it) and only runs while the page is open.
- **Locally:** the app is one file, `index.html`. Serve the folder, for example with `python -m http.server`, and open `http://localhost:8000`. Location works on `localhost` too. It needs internet access for the map tiles and the two libraries.
- Everything is saved in your browser: the game in localStorage and photos in IndexedDB. "Reset game" in the card starts over.

## How it works

All the rules are in [spec.md, "Calculations / rules"](spec.md#calculations--rules), and every number is a named constant with its units near the top of the script in `index.html`.

- **Flat map in feet.** Each mark's latitude and longitude become feet east and north of the start point: 362,664 ft per degree of latitude, and 365,223 ft × cos(start latitude) per degree of longitude.
- **Scent circles.** Each mark is a 1,000 ft circle, drawn and measured as a 64-sided polygon.
- **Merging.** When a new circle touches others, they merge into the smallest circle that encloses them all (found with Welzl's smallest-enclosing-circle algorithm on the marks, plus 1,000 ft). A merge that would pass a 2,640 ft radius doesn't happen, so a long line of marks can't snowball into one giant circle.
- **Olfactory bowl.** Holes of at least 1 acre in the union of your circles are filled in, unless another player has a mark inside (ray-casting point-in-polygon test).
- **Capture (last mark wins).** Each mark claims the new part of your scent area plus the whole circle that now holds the mark. That claim is added to your land and cut out of everyone else's using polygon clipping.
- **Weekly challenge.** At Monday 12:00 am each week, whoever holds the most acres on each board wins that week; ties share it.
- **Area and perimeter.** Area uses the shoelace formula (outer rings minus holes), divided by 43,560 ft² per acre. Perimeter is the total length of every edge.
- **Replay.** Each board (Global and each ecosystem) is rebuilt by replaying its members' marks in time order. Removing a mark replays the whole board, so the result is always the same as if that mark had never existed.
- **Rounding.** Corners snap to a 0.5 ft grid and slivers under 25 ft² are dropped. This keeps the clipping library from failing on nearly identical edges.
- **Landmarks** are made-up spots near the start. You claim one when it's inside your territory on the Global board.

## Validation

The spec's [validation plan](spec.md#validation-plan) has known-answer cases for scent circles and merging, the olfactory bowl, captures, records, ecosystems, the weekly challenge, landmarks, mark details, the marking flow and the Feed, plus attempts to break the app. You can run the geometry and capture cases yourself in the browser console (F12):

```js
blankGame();                 // clear everything and pause the simulated players
addMarkFeet('you', 0, 0);       // card shows 72.0 acres: one 1,000 ft scent circle
addMarkFeet('you', 2000, 0);    // 288.0 acres: the two circles touch and merge into one 2,000 ft circle
addMarkFeet('you', 4000, 0);    // 360.1 acres: merging again would pass the half-mile cap, so this circle stays separate
advanceDays(7);                 // the week ends: "You won the week of … in Global with 360.1 acres!"
```

Other helpers: `addMarkFeet(player, east, north, daysAgo)`, `advanceDays(n)` and `resetClock()` for the game clock, `addLandmarkFeet(name, east, north)`, `simulateComment()`, and `pauseFriends(false)` to turn the simulated players back on.

**Results so far** (details in spec.md):
- Scent circles (2026-12-07): 52 automated checks pass, covering every known-answer case for circles, merging, the bowl, last-mark-wins capture, ecosystems, the Feed, landmarks and the weekly challenge. They run the app's real code.
- 8 random games of 200 marks each finished with 0 clipping errors. The largest overlap between two territories was 0.002 acres.
- On a laptop, a new mark takes at most about 50 ms, and replaying a 200-mark game after a removal takes about 1.9 s (the limit is 2 s). Phone timing is still to be measured and may be over the limit.
- Scent fade and dark mode (2026-12-08): SF1–SF5, B1–B5, WK1–WK4 and X10 passed in the browser; all 7 sheets are dark, representative text contrast including button hover was at least 4.82:1, and map labels were readable in a 390 × 844 phone frame.
- In the 2026-12-08 browser run, 8 random games of 200 marks over 3 weeks had 0 clipping warnings and overlap under 0.002 acres. The slowest removal replay was 560 ms; X5's slowest mark was 1.3 ms; X11's largest merged radius was 2,577 ft.
- Checked in a 390 × 844 phone frame in Edge: the pin stays visible above the sheet, map taps add no marks, and the dots stay on their spots at every zoom.
- Still to check by hand on real phones: X6 timing, GPS tracking, the full marking flow, photos, and the iPhone and Android layout. The list is in spec.md.

## Roadmap: making it a real app

Today every other player is simulated and the whole game lives in one browser. Turning it into a real app is mostly about making it shared:

| Phase | What changes | Why |
|---|---|---|
| 1. Play it with real friends | Installable web app (PWA); accounts and a shared database (e.g. Supabase); invite friends to ecosystems by link; photos in cloud storage | Find out whether it's fun with real people, while keeping the current code |
| 2. One source of truth | Move the capture replay (`stepBoard`, `addScent`, `fillBowls`) to the server, storing each board's state instead of replaying from the start; fades and week endings run on a server timer; push notifications ("Jake took 12.8 acres from you") | With real players, one server has to decide who owns what, and a city's worth of marks is far more than our 200-mark tests |
| 3. Fair play | Marks only at your real GPS position, with an accuracy limit; limits on how often you can mark; checks for fake-GPS apps and impossible jumps | Right now you can drag the pin anywhere |
| 4. App stores | Reporting, blocking and moderation for photos and comments; a privacy policy; friends-only marks by default; 17+ rating; wrap the web app with Capacitor for the App Store and Google Play | The stores require moderation and a privacy policy, and marks reveal where people go |

**Risks to plan for:** location data is sensitive (marks show someone's routine); app reviewers may reject the theme, and public urination is illegal in most places, so the real version would present marks as a joke ("drop a scent mark wherever you go"); OpenStreetMap's free tile server isn't for heavy app traffic, so a real app needs a paid tile provider once it grows.

**Rough costs:** Apple developer account $99/year, Google Play $25 once, hosting free to about $25/month for a small group of players.

## Outside resources

- [Leaflet 1.9.4](https://leafletjs.com/) for the map, loaded from unpkg.
- [OpenStreetMap](https://www.openstreetmap.org/copyright) map tiles, shown in gray with a CSS filter. We first used CARTO's light tiles, but CARTO now requires an API key, so we switched.
- [polygon-clipping 0.15.7](https://github.com/mfogel/polygon-clipping) for union, difference and intersection of territories, loaded from unpkg.
- Similar-to reference areas: [Vatican City](https://www.britannica.com/facts/Vatican-City), [Monaco](https://www.britannica.com/facts/Monaco), [Central Park](https://www.centralparknyc.org/about), and [Yellowstone National Park](https://www.britannica.com/facts/Yellowstone-National-Park). Approximate areas are stored in acres.
- The CCE 270 course pages for Part 1 and Part 2.
- Claude Code (Claude Opus 5.5) as our coding agent. Every prompt is in [prompt-logs/](prompt-logs/).

## Contribution report

### Charlie Wilson (zoo2451)
- Set up the repository, GitHub Pages and the team rules in AGENTS.md.
- Wrote the original Part 1 spec, and proposed and specified the Animal Kingdom redesign: territory names, parties, the Stats screen, landmarks, and mark names, descriptions, photos and comments.
- Built the map and marks, convex hull, area and perimeter, territory names, parties, mark details with photos (IndexedDB) and comments.
- Fixed the blank map when CARTO began requiring an API key, by switching to OpenStreetMap tiles.
- Reviewed and approved Caleb's near-reclaim capture rule and merged it into main.
- Wrote this README and took the screenshots.

### Caleb Chandler (cjchand11)
- Implemented the last-mark-wins capture rule, polygon clipping, mark removal and replay, and scent fade.
- Built dark mode, the personal Stats screen, Feed, landmarks, location tracking, the welcome and marking flows, and the phone-first layout.
- Wrote the Caleb-assigned sections of the spec and ran and recorded the documented browser and stress validations for these features.
