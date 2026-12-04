# Animal Kingdom: Spec

> **Status: proposal (2026-12-03, Charlie Wilson).** This version adds the Animal Kingdom name, territory names, parties, a Stats screen, landmarks, and mark names, descriptions, photos and comments, and changes the Calculations section. Per AGENTS.md, Caleb must agree to the Calculations changes before any of it is built. Built on the `animal-kingdom` branch; the live site (main) still runs the previous version until Caleb agrees and the branch is merged.

## Purpose
A location game in the style of check-in map apps: every time you pee somewhere, you drop a mark on a map, like an animal marking its territory. Three marks claim a territory, the smallest shape that encloses all your marks, and you give it a name. Each mark can have its own name, a description and a photo, and players can comment on each other's marks. Mark over another player's land and you take it from them. Play against everyone at once (Global) or in a party with only the people you pick. A Stats screen shows your records, every capture, and the landmarks you've claimed. The app turns the geometry behind surveying and land parcels (convex hulls, polygon area and perimeter, polygon clipping, point-in-polygon tests) into a game.

**First version in two sentences:** Drop marks on a map; once you have three, the app draws your named territory, reports its area in acres, and cuts it out of any other player's land it covers. You can make parties that only include certain players, and a Stats screen shows records, capture history, and landmark achievements.

## Users
College students playing with friends, on a phone or laptop. They know how to use a map app; they know nothing about geometry and don't need to.

## Inputs
| Input | Type | Units / allowed values |
|---|---|---|
| Mark | map click, or "Mark my location" (browser geolocation) | latitude, longitude, timestamp |
| Remove mark | click one of your marks → "Remove mark" | — |
| Territory name | text box in the card | 1–30 characters, trimmed; blank means "Your territory" |
| Board | dropdown in the card and on the Stats screen | "Global" or one of your parties |
| New party | Parties screen: name plus checkboxes of players | name 1–30 characters; at least 1 other player |
| Delete party | Parties screen, with a confirm dialog | — |
| Mark name | text box in the mark popup, optional | 0–40 characters, trimmed; blank shows "Unnamed spot" |
| Mark description | text box in the mark popup, optional | 0–280 characters |
| Mark photo | "Add photo" in the mark popup, optional; one photo per mark | JPEG, PNG, WebP or HEIC image up to 10 MB; anything else is rejected with a message. HEIC works only in browsers that can open it (Safari); elsewhere the message suggests a JPEG |
| Comment | text box under any mark (yours or another player's) | 1–280 characters, trimmed; posted as you |
| Delete comment | ✕ on one of your own comments | — |
| Reset game | "Reset" link, with a confirm dialog | — |

## Calculations / rules
*Changed 2026-12-03 by Caleb Chandler, with Charlie Wilson's agreement: the overlap-and-battle rules were replaced by the capture rule.*
*Proposed 2026-12-03 by Charlie Wilson, waiting on Caleb: boards and replay, the new remove rule, perimeter, records, capture history, landmarks, five simulated players, photo resizing, and simulated comments.*

All constants are named at the top of the script with their units.

**Projection.** Convert latitude/longitude to flat feet east (x) and north (y) of the starting point, so distances and areas are correct at city scale:
`y = (lat − start lat) × 362,664 ft/°`, `x = (lng − start lng) × 365,223 ft/° × cos(start latitude)`.

**Hull.** With fewer than 3 marks, or when all marks fall on one line (hull area under 1 ft²), a player has no hull. Otherwise the hull is the convex hull of all the player's marks (Andrew's monotone chain).

**Boards.** A board is a set of players who compete for land. Global contains every player. Each party is a board containing you and the players you picked. A mark is one real event, so it counts on every board its player belongs to. Territories, captures and records are separate on each board.

**Capture.** Each board is built by replaying its members' marks in the order they were made. At each mark, if that player has a hull:
1. The player's territory on that board becomes their whole hull.
2. That hull is cut out of every other member's territory on that board (polygon difference). The land cut out is the amount captured from each player.

Territories on a board never overlap. A cut territory can be concave, have holes, or be split into pieces. Whoever marked most recently owns the land where hulls overlap. Players who aren't members of a board can't take land on it.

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
- Full-screen map of the selected board. Each member's territory is a shaded polygon in their color, with a hover tooltip showing the territory name, the player, and the area in acres. Marks are dots; a mark with a photo has a small camera badge, and one with comments shows a comment count. Landmarks are small flags, filled in once you've unlocked them.
- Floating card: app name, board selector, your territory name (editable), your acres, marks, acres taken, the "Mark my location" button, and the leaderboard for that board, ranked by acres.
- A short message after each mark about that mark only, for the selected board: "You took 8.6 acres from Jake.", "Jake took 2.3 acres from you.", "Landmark unlocked: Squirrel HQ!", "Marked. 1 more to claim land.", or a warning that your marks are in a line.
- Stats screen for the selected board: records, capture history, and landmarks (unlocked count out of 8, each with its unlock time and whether you hold it now).

## Screens
1. **Map (main screen).** A light, minimal full-screen map. A white card floats at the top left with the name "Animal Kingdom", the board selector, your territory name, your acres and stats line, the "Mark my location" button, the leaderboard, and small links: Stats · Parties · Reset. Zoom buttons are at the bottom right. On a phone-width screen, the card moves to the bottom.
2. **Stats.** A panel over the map with its own board selector and three sections: Records, Capture history (newest first), Landmarks. A close button returns to the map.
3. **Parties.** A panel listing your parties, each with its members and a Delete button, plus a "New party" form (name plus player checkboxes). Creating a party switches the map to it.
4. **Mark popup.** Right after you drop a mark, its popup opens so you can add a name, description and photo, then Save; you can also close it and add them later. Clicking any mark opens its popup, showing the mark's name, player, date and time, description and photo (click the photo to see it full size), and its comments, oldest first, each with author and time. A comment box with a Post button sits at the bottom. On your own marks the popup also has Edit and "Remove mark" buttons. Removing a mark asks for confirmation if it has a photo or comments.

## Platform and structure
Web app: one `index.html` file (HTML, CSS, JavaScript) published with GitHub Pages. Libraries load from a CDN: Leaflet for the map, with OpenStreetMap tiles (no API key) shown in light gray, and polygon-clipping for cutting territories. Game state (marks and their names, descriptions and comments, territory names, parties, landmarks) is saved in the browser's localStorage. Photos are saved in the browser's IndexedDB, which holds far more than localStorage's roughly 5 MB, so photos can't crowd out the game. All user text is shown as plain text, never as HTML. Territories are rebuilt from marks by replay and cached until marks or parties change. If location is unavailable, the game starts at BYU campus.
```
marked/
  index.html
  spec.md
  AGENTS.md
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
| C3 | jake: (2000,500) | Jake 34.4 acres; you 2.9, in two separate pieces; "Jake took 20.1 acres from you."; acres lost 20.1 |
| C4 | you: (1000,500) | You 23.0 acres again; Jake 14.3 |
| C5 | check no overlap | You + Jake = 37.3 acres, the area of the two hulls combined |
| C6 | remove your mark at (1500,1000) | replayed without it: You 11.5 acres (triangle); Jake 23.9 |
| C7 | Stats after C6 | largest ever 11.5 (the 23.0 square never happened in the replay); capture history, oldest first: you took 8.6 acres from Jake, Jake took 10.5 from you, you took 10.5 from Jake |

### Records and names
- N1: After G4, Stats shows current 23.0 acres, perimeter 4,000 ft, largest ever 23.0 acres, and 5 marks.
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
- X7: Narrow phone-width window → card at the bottom; Stats and Parties panels fit the screen.
- X8: Create 10 parties → the board selector lists them all, and switching is instant.

## Team workflow
| Person | Spec sections | Features |
|---|---|---|
| Charlie Wilson (zoo2451, repo owner) | Purpose, Users, Platform and structure, Calculations (projection, hull, area, perimeter, boards and replay) | Repo setup, map and marks, convex hull, area, territory names, parties, mark details (name, description, photo) and comments, GitHub Pages deploy |
| Caleb Chandler (cjchand11) | Inputs, Outputs, Screens, Calculations (capture, records, landmarks, simulated players), Out of scope, Validation plan | Capture rule and polygon clipping, mark removal, simulated players, leaderboard, map design, Stats screen, landmarks, running validation and recording results |

*Proposed split for the new features; Caleb to confirm.*

**How we work together**
- Each person writes and commits their own spec sections and features from their own GitHub account.
- Pull before starting; push as soon as a change passes validation.
- Only one of us edits spec.md at a time. Say so in our team chat before starting, and push when done.
- Changes to the Calculations section need both of us to agree first.
- Before each submission, both of us rerun the full validation plan and record the results.
