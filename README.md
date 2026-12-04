# Animal Kingdom

**Play it:** https://zoo2451.github.io/marked/ (best on a phone)

Animal Kingdom is a map game for college students playing with friends. Every time you pee somewhere, you drop a mark on the map, the way an animal marks its territory. Three marks claim a territory: the smallest shape that encloses all your marks. You name it, and the app shows its area in acres. Mark over a friend's land and you take that land from them. You can play against everyone (Global) or in a party with only the people you pick.

Behind the joke is the geometry used to survey land parcels: convex hulls, polygon area and perimeter, polygon clipping, and point-in-polygon tests. Players never need to know any of it.

CCE 270 final project by Charlie Wilson and Caleb Chandler. The full design, rules and validation plan are in [spec.md](spec.md).

## How to use it

1. **Start.** On first launch, name your territory and tap Start. The app asks for your location and starts the game where you are. If you say no, it starts at BYU campus.
2. **Mark your territory.** Tap the big button. A pin drops at your location (or at the map center if location is off). Drag the pin if you need to, add an optional name, description and photo, and tap Save. Tapping the map never creates a mark by accident.
3. **Claim and capture land.** With 3 marks you own the shape around them. Any of a friend's land inside your new shape becomes yours. If a friend cuts part of your territory off, that land comes back only when you mark again within 600 ft of it.
4. **Talk about it.** Tap any mark to see its details and photo, and to comment.
5. **Follow along.** Feed shows what everyone is doing. Stats shows your records, every capture, and the landmarks you've claimed. Parties lets you make a smaller game with just certain friends.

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
- **Territory = convex hull** of your marks (Andrew's monotone chain), once you have 3 marks that aren't in a line.
- **Capture.** Your first territory claims the whole hull. After that, each new mark claims the part of the hull that is new, plus the part of the hull within 600 ft of the new mark. That claim is added to your land and cut out of everyone else's using polygon clipping. The 600 ft rule is how you win back land that someone cut off.
- **Area and perimeter.** Area uses the shoelace formula (outer rings minus holes), divided by 43,560 ft² per acre. Perimeter is the total length of every edge.
- **Replay.** Each board (Global and each party) is rebuilt by replaying its members' marks in the order they were made. Removing a mark replays the whole board, so the result is always the same as if that mark had never existed.
- **Rounding.** Corners snap to a 0.5 ft grid and slivers under 25 ft² are dropped. This keeps the clipping library from failing on nearly identical edges.
- **Landmarks** are made-up spots near the start. You claim one when it's inside your territory on the Global board.

## Validation

The spec's [validation plan](spec.md#validation-plan) has known-answer cases for geometry, captures, reclaiming land, records, parties, landmarks, mark details, the marking flow and the Feed, plus attempts to break the app. You can run the geometry and capture cases yourself in the browser console (F12):

```js
blankGame();                 // clear everything and pause the simulated players
addMarkFeet('you', 0, 0);
addMarkFeet('you', 1000, 0);
addMarkFeet('you', 0, 1000); // card shows 11.5 acres: a right triangle with 1,000 ft legs
addMarkFeet('you', 1000, 1000); // 23.0 acres: a 1,000 ft square
```

Other helpers: `addLandmarkFeet(name, east, north)`, `simulateComment()`, and `pauseFriends(false)` to turn the simulated players back on.

**Results so far** (details in spec.md):
- 100 automated checks pass. They run the app's real code against the spec's known answers.
- 8 random games of 200 marks each finished with 0 clipping errors. The largest overlap between two territories was 0.024 acres.
- On a laptop, a new mark takes about 6 ms, and replaying after a removal takes about 1.1 s (the limit is 2 s). Phone timing is still to be measured.
- Checked in a 390 × 844 phone frame in Edge: the pin stays visible above the sheet, map taps add no marks, and the dots stay on their spots at every zoom.
- Still to check by hand on real phones: GPS tracking, the full marking flow, photos, and the iPhone and Android layout. The list is in spec.md.

## Outside resources

- [Leaflet 1.9.4](https://leafletjs.com/) for the map, loaded from unpkg.
- [OpenStreetMap](https://www.openstreetmap.org/copyright) map tiles, shown in gray with a CSS filter. We first used CARTO's light tiles, but CARTO now requires an API key, so we switched.
- [polygon-clipping 0.15.7](https://github.com/mfogel/polygon-clipping) for union, difference and intersection of territories, loaded from unpkg.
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
*To be written by Caleb.*
