# Animal Kingdom: Spec

> **Status:** Animal Kingdom spec proposed by Charlie Wilson and agreed by Caleb Chandler on 2026-12-03. Caleb then added location tracking, the "Mark your territory" flow, the Feed, a welcome screen, and a phone-first layout, and fixed marker drift and accidental map-click marks.

## Purpose
A location game in the style of check-in map apps: every time you pee somewhere, you drop a mark on a map, like an animal marking its territory. Three marks claim a territory, the smallest shape that encloses all your marks, and you give it a name. Each mark can have its own name, a description and a photo, and players can comment on each other's marks. Mark over another player's land and you take it from them. Play against everyone at once (Global) or in a party with only the people you pick. A Stats screen shows your records, every capture, and the landmarks you've claimed. The app turns the geometry behind surveying and land parcels (convex hulls, polygon area and perimeter, polygon clipping, point-in-polygon tests) into a game.

**First version in two sentences:** Drop marks on a map; once you have three, the app draws your named territory, reports its area in acres, and cuts it out of any other player's land it covers. You can make parties that only include certain players, and a Stats screen shows records, capture history, and landmark achievements.

## Users
College students playing with friends, on a phone or laptop. They know how to use a map app; they know nothing about geometry and don't need to.

## Inputs
| Input | Type | Units / allowed values |
|---|---|---|
| Location | tracked continuously by the browser (watch position) once you allow it; the Locate button re-centers the map and follows you again | latitude, longitude, accuracy in ft |
| Mark your territory | big button. Puts a draft pin at your tracked location, or at the map center if location is off. Drag the pin, or tap the map, to move it anywhere (no distance limit). Save creates the mark; Cancel discards it. Tapping the map never creates a mark | latitude, longitude; time = when you press Save |
| Remove mark | click one of your marks → "Remove mark" | — |
| Territory name | asked on the welcome screen at first start; editable any time from the ✎ next to it in the card | 1–30 characters, trimmed; blank means "Your territory" |
| Board | dropdown in the card, and Open in Parties | "Global" or one of your parties |
| New party | Parties screen: name plus checkboxes of players | name 1–30 characters; at least 1 other player |
| Delete party | Parties screen, with a confirm dialog | — |
| Mark name | text box in the mark popup, optional | 0–40 characters, trimmed; blank shows "Unnamed spot" |
| Mark description | text box in the mark popup, optional | 0–280 characters |
| Mark photo | "Add photo" in the mark popup, optional; one photo per mark | JPEG, PNG, WebP or HEIC image up to 10 MB; anything else is rejected with a message. HEIC works only in browsers that can open it (Safari); elsewhere the message suggests a JPEG |
| Comment | text box under any mark (yours or another player's) | 1–280 characters, trimmed; posted as you |
| Delete comment | ✕ on one of your own comments | — |
| Feed item | tap an item in the Feed | — |
| Reset game | "Reset" link, with a confirm dialog | — |

## Calculations / rules
*Changed 2026-12-03 by Caleb Chandler, with Charlie Wilson's agreement: the overlap-and-battle rules were replaced by the capture rule.*
*Proposed 2026-12-03 by Charlie Wilson and agreed by Caleb Chandler: boards and replay, the new remove rule, perimeter, records, capture history, landmarks, five simulated players, photo resizing, and simulated comments.*

All constants are named at the top of the script with their units.

**Projection.** Convert latitude/longitude to flat feet east (x) and north (y) of the starting point, so distances and areas are correct at city scale:
`y = (lat − start lat) × 362,664 ft/°`, `x = (lng − start lng) × 365,223 ft/° × cos(start latitude)`.

**Hull.** With fewer than 3 marks, or when all marks fall on one line (hull area under 1 ft²), a player has no hull. Otherwise the hull is the convex hull of all the player's marks (Andrew's monotone chain).

**Boards.** A board is a set of players who compete for land. Global contains every player. Each party is a board containing you and the players you picked. A mark is one real event, so it counts on every board its player belongs to. Territories, captures and records are separate on each board.

**Capture.** Each board is built by replaying its members' marks in the order they were made. At each mark, if that player has a hull:
1. **Claimed land.** On the player's first hull, the whole hull. After that: the land the hull grew by (new hull minus the hull before this mark), plus the part of the new hull within 600 ft of the new mark. "Within 600 ft" uses a regular 64-sided polygon of radius 600 ft centered on the mark.
2. The claimed land is added to the player's territory on that board.
3. The claimed land is cut out of every other member's territory on that board (polygon difference). The land cut out is the amount captured from each player.

Territories on a board never overlap. A cut territory can be concave, have holes, or be split into pieces. Land someone cuts out of yours stays theirs until you mark within 600 ft of it or your hull grows over it; a new mark far away doesn't bring it back. Players who aren't members of a board can't take land on it.

**Rounding.** Before and after each clipping step, polygon corners are rounded to a 0.5 ft grid and pieces or holes under 25 ft² are dropped. Without this, the clipping library fails on long games. Rounding can leave overlaps under 0.05 acres along shared borders, which is below the 0.1 acre the app displays.

*Proposed 2026-12-03 by Caleb Chandler and approved by Charlie Wilson: claimed land is only the hull's growth plus land within 600 ft of the new mark (previously the player's whole hull), with rounding.*

**Remove a mark.** Every board the player belongs to is rebuilt by replay as if that mark had never been made. *(Replaces the previous rule, which kept your remaining land and gave the rest to no one.)*

**Area.** Shoelace formula on each outer ring minus its holes, in ft², divided by 43,560 ft²/acre. Shown to 0.1 acre.

**Perimeter.** Sum of the lengths of every ring (outer edges and holes) of your territory, in ft. Shown to the nearest 10 ft.

**Records (per board, computed during replay).** Current acres; largest territory ever, in acres; acres won (total captured from others); acres lost (total captured from you); number of your marks.

**Capture history (per board).** Every capture that involves you, as it happens in the replay: time of the mark, who took how many acres from whom. Captures under 0.05 acres are left out.

**Territory names.** You name your territory. Simulated players have fixed names (e.g. "Jake's Backyard"). Names are shown as text, never as HTML.

**Landmarks.** At the start of a game, 8 landmarks are placed at random points within 5,280 ft (1 mile) of the start. Each gets a unique name drawn at random from a list of 30 made-up names (e.g. "The Lonely Bench", "Squirrel HQ"). A landmark is captured when it lies inside your Global territory (ray-casting point-in-polygon test, on every ring). The first capture unlocks it as an achievement and records the time. It stays unlocked even if you later lose that land, but the Stats screen also shows whether you hold it now.

**Simulated players.** Jake, Maria, Tyler, Priya and Sam. On a new game, each gets 3–5 marks within 2,000 ft east and north of a point 2,600 ft from the start (spread evenly around it), made in that order. Every 25 seconds, one random simulated player adds a mark: 40% of the time within 1,000 ft east and north of one of your marks, otherwise within 2,500 ft of the center of their own marks. Each simulated mark gets a name drawn at random from a list of made-up spot names (e.g. "Behind the Library") and no photo.

**Simulated comments.** On each 25-second tick, after the mark, there is a 30% chance that a random simulated player comments on one of your marks, picked at random. The comment is drawn from a list of canned lines (e.g. "Bold choice of spot."). Comments from a player who isn't in the selected party are still shown, since a mark belongs to every board.

**Photos.** Before saving, a photo is resized so its longest side is at most 1,024 px (keeping its proportions) and saved as a JPEG at quality 0.8 (on a 0–1 scale). Smaller photos are not enlarged.

**Mark details and the game.** Names, descriptions, photos and comments never affect territory, capture or records. Removing a mark also deletes its photo and comments.

## Outputs
- Full-screen map of the selected board. Each member's territory is a shaded polygon in their color, with a hover tooltip showing the territory name, the player, and the area in acres. Marks are dots; a mark with a photo has a small camera badge, and one with comments shows a comment count. Landmarks are small flags, filled in once you've unlocked them. Your live location is a blue dot with a pale circle showing its accuracy; the card shows the accuracy in ft, or "Location off".
- Card: app name, board selector, your territory name with ✎, your acres, marks, acres taken, location status, the "Mark your territory" button, and links to Feed, Stats and Parties. On wide screens the card also shows the leaderboard for that board, ranked by acres.
- A short message after each mark about that mark only, for the selected board: "You took 8.6 acres from Jake.", "Jake took 2.3 acres from you.", "Landmark unlocked: Squirrel HQ!", "Marked. 1 more to claim land.", or a warning that your marks are in a line.
- Stats screen, personal and always for the Global board (whatever board the map shows): your records, your capture history, and landmarks (unlocked count out of 8, each with its unlock time and whether you hold it now). No other players' rankings.
- Leaderboards in the Parties screen: one for Global and one under each party, ranked by acres.
- Feed for the selected board, newest first, up to 100 items: marks made by its members (with the mark's name and photo thumbnail), comments, every capture between any two members of 0.05 acres or more (e.g. "Maria took 3.2 acres from Jake"), and your landmark unlocks. Each item shows its time.

## Screens
Designed for phones first (one hand, buttons at least 44 px tall); on wide screens the same screens appear as side panels.
1. **Welcome (first start only).** Explains the game in two lines, asks you to name your territory, and has a Start button. Start asks for location permission and starts the game at your location (BYU campus if it's unavailable).
2. **Map (main screen).** A light, minimal full-screen map that follows your blue location dot until you drag it. On phones the card sits at the bottom; on wide screens it floats at the top left. A round Locate button sits above the card at the right.
3. **New mark.** After "Mark your territory": a draggable pin appears and a sheet slides up from the bottom (half the screen on phones, so the pin stays visible) with Name, Description, Add photo, Save and Cancel, plus the hint "Drag the pin or tap the map to adjust." The map zooms in on the pin.
4. **Mark details.** Tap any mark to open its sheet: name, player, date and time, description, photo (tap for full size), comments oldest first with author and time, and a comment box with Post. Your own marks also have Edit and Remove mark; removing asks for confirmation if the mark has a photo or comments.
5. **Feed.** A sheet listing what's happening on the selected board. Tapping an item closes the sheet, flies the map to that mark and opens its details.
6. **Stats.** A personal sheet with three sections, always for Global: Records, Capture history (newest first), Landmarks. No board selector and no leaderboard.
7. **Parties.** A sheet that starts with the Global leaderboard (with Open), then lists your parties, each with its members, its own leaderboard, Open and Delete, then a "New party" form (name plus player checkboxes). Creating a party switches the map to it.

## Platform and structure
Web app: one `index.html` file (HTML, CSS, JavaScript) published with GitHub Pages. Libraries load from a CDN: Leaflet for the map, with OpenStreetMap tiles (no API key) shown in light gray, and polygon-clipping for cutting territories. Game state (marks and their names, descriptions and comments, territory names, parties, landmarks) is saved in the browser's localStorage. Photos are saved in the browser's IndexedDB, which holds far more than localStorage's roughly 5 MB, so photos can't crowd out the game. All user text is shown as plain text, never as HTML. Territories are rebuilt from marks by replay and cached until marks or parties change. If location is unavailable, the game starts at BYU campus. Location tracking needs HTTPS, which GitHub Pages provides, and only runs while the page is open.
```
marked/
  index.html
  spec.md
  README.md                 what it is, how to use and run it, contribution report
  AGENTS.md
  docs/screenshots/*.png    phone screenshots used in the README
  prompt-logs/<github-username>.md
```

## Out of scope
- Real multiplayer, accounts, or a server. Other players are simulated in the browser, and parties exist only on your device.
- Checking that a mark was really made at the user's location.
- Battles or other ways to win land back except by marking.
- Real-world landmarks from map data (landmarks are made-up names at random points).
- Landmarks on party boards (Global only).
- Parties that include other parties, or parties without you in them.
- Real people commenting, or anyone else seeing your photos: comments from others are simulated, and everything stays on your device.
- More than one photo per mark, video, or editing photos (crop, filters).
- Editing or deleting other players' marks or comments, replying to comments, or likes.
- Tracking location in the background or while the app is closed, and push notifications.
- Moving a mark after it's saved (only its name, description and photo can be edited).
- Limiting how far the pin can be dragged (the team chose no limit).

## Validation plan
Use the browser console (F12). `blankGame()` clears all marks, parties and landmarks, and pauses simulated players. `addMarkFeet(player, east, north)` places a mark that many feet east and north of the start point; player is `'you'`, `'jake'`, `'maria'`, `'tyler'`, `'priya'` or `'sam'`. `addLandmarkFeet(name, east, north)` places a landmark. `simulateComment()` makes a random simulated player comment on one of your marks right away. `pauseFriends(false)` turns simulated players back on. Read acres from the card, the leaderboard, the tooltips and the Stats screen. Unless a case names a party, read the Global board.

### Geometry (known answers)
Start each group with `blankGame()`.
| # | Marks (ft east, ft north) | Expected |
|---|---|---|
| G1 | you: (0,0), (0,1000) | no territory; "Marked. 1 more to claim land." |
| G2 | add you: (1000,0) | right triangle, 11.5 acres (500,000 ft²); perimeter 3,410 ft |
| G3 | add you: (200,200) | inside the triangle; still 11.5 acres |
| G4 | add you: (1000,1000) | square, 23.0 acres (1,000,000 ft²); perimeter 4,000 ft |
| G5 | new game; you: (0,0), (500,500), (1000,1000) | in a line: no territory, line warning, no crash |
| G6 | new game; you: (0,0) three times | no territory, no crash |
| G7 | new game; you: (0,0), (1000,0), (0,1000), then remove one | territory disappears; 0.0 acres |

### Capture and replay (known answers)
Run in order after `blankGame()`.
| # | Action | Expected |
|---|---|---|
| C1 | jake: (0,0), (1000,0), (1000,1000), (0,1000) | Jake 23.0 acres |
| C2 | you: (500,0), (1500,0), (1500,1000), (500,1000) | You 23.0 acres; Jake 11.5; acres won 11.5. The 3rd mark takes 2.9 acres and the 4th shows "You took 8.6 acres from Jake." |
| C3 | jake: (2000,500) | Jake claims only his new wedge: Jake 23.0 acres (2 pieces); you 14.3 (3 pieces touching at corners); "Jake took 8.6 acres from you."; acres lost 8.6 |
| C4 | you: (1000,500) | the wedge is within 600 ft of this mark, so you take it back: "You took 8.6 acres from Jake."; you 23.0 acres; Jake 14.3 |
| C5 | check no overlap | You + Jake = 37.3 acres, the area of the two hulls combined |
| C6 | remove your mark at (1500,1000) | replayed without it: You 11.5 acres (triangle); Jake 23.9 |
| C7 | Stats after C6 | largest ever 11.5 (the 23.0 square never happened in the replay); capture history, oldest first: you took 8.6 acres from Jake, Jake took 1.9 from you, you took 1.9 from Jake |

### Rejoining cut-off land (known answers)
Run in order after `blankGame()`.
| # | Action | Expected |
|---|---|---|
| R1 | you: (0,0), (1000,0), (1000,1000), (0,1000); then jake: (700,700), (1400,700), (1400,1200), (700,1200) | your dot at (1000,1000) is inside Jake's land; you 20.9 acres; Jake 8.0 |
| R2 | you: (−2000,0) (far from the cut-off dot) | your hull grows: you 43.8 acres; Jake still 8.0; no capture message |
| R3 | you: (900,900) (141 ft from the cut-off dot) | "You took 2.1 acres from Jake."; you 45.9; Jake 6.0; the dot is back inside your land |

### Records and names
- N1: After G4, Stats shows current 23.0 acres, perimeter 4,000 ft, largest ever 23.0 acres, and 5 marks.
- N5: Switch the map to a party, then open Stats → it still shows your Global records; there's no board selector and no leaderboard.
- N2: Name your territory "North Campus" → the tooltip, leaderboard and Stats all show "North Campus".
- N3: Name it `<b>hi</b>` → shown as the literal text, not bold.
- N4: A 40-character name is cut to 30; a blank name shows "Your territory".

### Parties
Run in order after `blankGame()`.
| # | Action | Expected |
|---|---|---|
| P1 | jake: (0,0), (1000,0), (1000,1000), (0,1000); maria: (500,0), (1500,0), (1500,1000), (500,1000) | Global: Jake 11.5 acres, Maria 23.0 |
| P2 | create party "Roommates" with Jake only | map switches to Roommates; only you and Jake appear; Jake 23.0 (Maria can't take land here) |
| P3 | you: (900,0), (1100,0), (1100,1000), (900,1000) | Roommates: you 4.6, Jake 20.7 (you only cover 100 ft of his square). Global: you 4.6, Jake 11.5, Maria 18.4 |
| P4 | maria: (3000,0), (3000,500), (3500,0) | Roommates unchanged; Global shows Maria's new land |
| P5 | delete Roommates | the party is gone, the map returns to Global, and Global is unchanged |
| P6 | try to create a party with no other players checked, or no name | blocked, with a message saying why |
| P7 | open Parties with one party | Global leaderboard (all 6 players) at the top; the party shows only its members, ranked by that party's acres |

### Landmarks
Run in order after `blankGame()`.
| # | Action | Expected |
|---|---|---|
| L1 | `addLandmarkFeet('Test Rock', 700, 300)`; you: (0,0), (1000,0), (1000,1000) | "Landmark unlocked: Test Rock!"; Stats: 1 of 1 unlocked, held now |
| L2 | jake: (0,0), (1000,0), (1000,1000), (0,1000) | Test Rock still unlocked, but not held now |
| L3 | new game (Reset) | exactly 8 landmarks, all names different, all within 1 mile of the start |
| L4 | a landmark inside a hole in your territory | not held |

### Mark details, photos and comments
| # | Action | Expected |
|---|---|---|
| M1 | Drop a mark | its popup opens with empty name, description and photo fields |
| M2 | Name it "Old Oak", description "Shady spot", Save; reopen | both shown; Stats and territory unchanged |
| M3 | Save with a blank name | shows "Unnamed spot" |
| M4 | Name `<img src=x onerror=alert(1)>`, then the same as a comment | shown as literal text; no alert, no broken image |
| M5 | 41-character name; 281-character description or comment | cut to 40 / 280 characters, or the counter blocks typing past the limit |
| M6 | Add a 4,000 × 3,000 px photo | saved at 1,024 × 768 px; thumbnail in the popup; camera badge on the mark |
| M7 | Add a 600 × 400 px photo | saved at 600 × 400 px (not enlarged) |
| M8 | Add a 12 MB photo, or a PDF renamed to .jpg | rejected with a message; the mark is unchanged |
| M9 | Replace a mark's photo with another | only the new photo remains |
| M10 | Post a comment on Jake's mark | appears with "You" and the time; comment count shows 1 |
| M11 | Post an empty or all-spaces comment | Post does nothing |
| M12 | Delete your own comment | it's gone; there's no ✕ on other players' comments |
| M13 | Run `simulateComment()` | a canned comment from a simulated player appears on one of your marks, with a message. (Over 5 minutes of normal play, at least one should appear; by chance this misses about 1 time in 70.) |
| M14 | Remove a mark with a photo and 2 comments | confirm dialog; the photo and comments are gone after reload too |
| M15 | Reload | names, descriptions, photos and comments all still there |
| M16 | Add photos to 30 marks, then reload | all 30 still load; the game still saves new marks (no storage-full error) |
| M17 | Switch to a party that doesn't include Jake, then open your mark that Jake commented on | Jake's comment is still shown |

### Welcome, location and marking
Test on a phone with the live site, plus a laptop.
| # | Action | Expected |
|---|---|---|
| W1 | First visit | welcome screen asks for a territory name; after Start, the name shows on the card |
| W2 | Start with a blank name | the card shows "Your territory" |
| W3 | Tap ✎ next to the name, change it | new name shows on the card, tooltips, leaderboard and Stats |
| T1 | Allow location | blue dot at your position with an accuracy circle; the card shows "±N ft" |
| T2 | Walk (or use devtools Sensors to move the location) | the dot moves and the map follows |
| T3 | Drag the map, then tap Locate | following stops when you drag; Locate re-centers on you and follows again |
| T4 | Deny location | card shows "Location off"; Mark your territory puts the pin at the map center |
| D1 | Tap Mark your territory | draft pin at your location, New mark sheet open, pin visible above the sheet; no mark or capture yet |
| D2 | Drag the pin 1,000 ft, Save | mark saved where the pin was dropped; capture message as usual |
| D3 | During a draft, tap the map | the pin moves there; no mark is created |
| D4 | Cancel | no mark; the pin disappears |
| D5 | Save with a name, description and photo | the mark has all three; camera badge shows |
| D6 | Tap the map with no draft open | nothing happens |
| D7 | Tap Mark your territory twice | still one draft pin |
| D8 | Save with a photo over 10 MB | message shown; the draft stays open so you can fix it |
| Z1 | Zoom all the way in and out | every dot stays exactly on its spot and on its territory's corners |

### Feed
Run after `blankGame()`.
| # | Action | Expected |
|---|---|---|
| F1 | jake square (0,0)–(1000,1000); maria square (500,0)–(1500,1000) | Feed has 10 items, newest first: Maria took 8.6 acres from Jake; Maria's 4th mark; Maria took 2.9 acres from Jake; Maria's 3rd, 2nd and 1st marks; Jake's 4 marks. Each capture is listed just above the mark that caused it |
| F2 | Post a comment on one of Jake's marks; run `simulateComment()` | both comments appear at the top |
| F3 | Unlock a landmark | "You unlocked …" appears |
| F4 | Tap a feed item | sheet closes, map flies to that mark and opens its details |
| F5 | Switch to a party without Maria | Maria's marks, comments and captures aren't in that party's feed |

### Behavior
- B1: Reload the page; all marks, names, parties, landmarks and the selected board are still there.
- B2: Reset clears everything and starts a new game with fresh simulated players and landmarks.
- B3: Within 30 seconds of play, a simulated player adds a mark and a message appears.
- B4: The leaderboard order and acres match the tooltip on each territory, on every board.
- B5: No two colors ever overlap on any board.

### Trying to break it
- X1: Click one of your own marks → its popup opens; no new mark is added.
- X2: Click on another player's territory → a mark is added there.
- X3: Location permission denied → game starts at BYU campus; map clicks still work.
- X4: Click the map before the game has finished loading → no error.
- X5: Add 200 marks, alternating between you and Jake → each new mark appears in under 1 second, and areas never go negative.
- X6: Remove one of 200 marks → the replay finishes in under 2 seconds.
- X7: On an iPhone (Safari) and an Android phone (Chrome): every screen is usable one-handed, nothing is cut off, pinch zoom works, and no tap ever creates a mark by accident.
- X8: Create 10 parties → the board selector lists them all, and switching is instant.
- X9: 8 random games of 200 marks among 3 players, then remove one mark → no clipping errors in the console, and overlap between any two territories under 0.05 acres.

### Validation results, near-reclaim rule (2026-12-03, Caleb Chandler; approved by Charlie Wilson and merged into main)
- **Automated, 100 checks passed,** including the new R1–R3 and the changed C3, C4 and C7.
- **X9:** 0 clipping errors in 8 random games; overlaps 0.007–0.024 acres. Before rounding was added, the same test hit 4–60 errors per game, real overlaps up to 1.5 acres, and one 11-second replay.
- **X5/X6 are slower under this rule:** on a laptop, 200 marks take about 6 ms each, and replay after a removal takes about 1.1 s. That is within the 2 s limit, but phones are typically 2–4 times slower, so X6 may fail on a phone with a 200-mark game. Not yet measured on a phone.

### Validation results (2026-12-03, Caleb Chandler)
- **Automated, 83 checks passed:** all G, C, N, P and L cases; M2, M5, M10–M14; W1; F1–F3 and F5; B1; X5 (slowest mark 2 ms) and X6 (replay after removal under 50 ms). These run the app's real code in Node with the known answers above.
- **In a browser engine (Edge, 390 × 844 phone frame), passed:** D1 (pin stays visible above the sheet), D6 (map tap adds no mark), tapping a mark opens its details without adding a mark, Z1 (all 23 dots exactly on their spots at zoom 12, 15 and 18), Feed and welcome layout.
- **Still to check by hand on real phones:** T1–T4 (GPS), D2–D5, D7–D8, F4, M1, M3–M4, M6–M9, M15–M17, W2–W3, B2–B5, X1–X4 and X7.

## Team workflow
| Person | Spec sections | Features |
|---|---|---|
| Charlie Wilson (zoo2451, repo owner) | Purpose, Users, Platform and structure, Calculations (projection, hull, area, perimeter, boards and replay) | Repo setup, map and marks, convex hull, area, territory names, parties, mark details (name, description, photo) and comments, GitHub Pages deploy |
| Caleb Chandler (cjchand11) | Inputs, Outputs, Screens, Calculations (capture, records, landmarks, simulated players), Out of scope, Validation plan | Capture rule and polygon clipping, mark removal, simulated players, leaderboard, map design, Stats screen, landmarks, location tracking, Mark your territory flow, Feed, welcome screen, phone layout, running validation and recording results |

*Split confirmed by Caleb on 2026-12-03. Caleb's marking-flow change also replaced the mark popup from Charlie's mark-details feature with the Mark details sheet.*

**How we work together**
- Each person writes and commits their own spec sections and features from their own GitHub account.
- Pull before starting; push as soon as a change passes validation.
- Only one of us edits spec.md at a time. Say so in our team chat before starting, and push when done.
- Changes to the Calculations section need both of us to agree first.
- Before each submission, both of us rerun the full validation plan and record the results.
