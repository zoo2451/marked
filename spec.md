# Marked: Spec

## Purpose
A location game in the style of check-in map apps: every time you pee somewhere, you drop a mark on a map. Three marks claim a territory, the smallest shape that encloses all your marks. Mark over a friend's land and you take it from them. The app turns the geometry behind surveying and land parcels (convex hulls, polygon area, polygon clipping) into a game.

**First version in two sentences:** Drop marks on a map; once you have three, the app draws your territory and reports its area in acres. Any part of a friend's territory that your new territory covers is cut out of theirs and becomes yours.

## Users
College students playing with friends, on a phone or laptop. They know how to use a map app; they know nothing about geometry and don't need to.

## Inputs
| Input | Type | Units / allowed values |
|---|---|---|
| Mark | map click, or "Mark my location" (browser geolocation) | latitude, longitude, timestamp |
| Remove mark | click one of your marks → "Remove mark" | — |
| Reset game | "Reset game" link, with a confirm dialog | — |

## Calculations / rules
*Changed 2026-12-03 by Caleb Chandler, with Charlie Wilson's agreement: the overlap-and-battle rules were replaced by the capture rule below.*

All constants are named at the top of the script with their units.

**Projection.** Convert latitude/longitude to flat feet east (x) and north (y) of the starting point, so distances and areas are correct at city scale:
`y = (lat − start lat) × 362,664 ft/°`, `x = (lng − start lng) × 365,223 ft/° × cos(start latitude)`.

**Hull.** With fewer than 3 marks, or when all marks fall on one line (hull area under 1 ft²), a player has no hull. Otherwise the hull is the convex hull of all the player's marks (Andrew's monotone chain).

**Capture.** Each time a player adds a mark and has a hull:
1. The player's territory becomes their whole hull.
2. That hull is cut out of every other player's territory (polygon difference). The land cut out is the amount captured from each player.

Territories therefore never overlap. A territory that has been cut can be concave, have holes, or be split into several pieces. Whoever marked most recently owns the land where hulls overlap.

**Remove a mark.** The player's territory becomes the part of their old territory that is inside their new hull. Land given up belongs to no one. With no hull left, the territory disappears.

**Area.** Shoelace formula on each outer ring minus its holes, in ft², divided by 43,560 ft²/acre. Shown to 0.1 acre.

**Acres taken.** Running total, in acres, of land the player has captured from others.

**Simulated friends.** Jake, Maria and Tyler. On a new game, each friend gets 3–5 marks within 2,000 ft east and north of a point 2,600 ft from the start (about half a mile), and claims territory in that order. Every 25 seconds, one random friend adds a mark: 40% of the time within 1,000 ft east and north of one of your marks, otherwise within 2,500 ft of the center of their own marks. Friend marks follow the same capture rule, so they can take your land.

## Outputs
- Full-screen map. Each player's territory is a shaded polygon in their color, with a hover tooltip giving the name and area in acres. Marks are dots; clicking one shows its date and time.
- Floating card: your acres, your number of marks, acres taken from friends, and how many more marks you need to claim land.
- Leaderboard in the card, ranked by acres.
- A short message after each mark, about that mark only: "You took 8.6 acres from Jake.", "Jake took 2.3 acres from you.", "Marked. 1 more to claim land.", or a warning that your marks are in a line. Captures under 0.05 acres aren't announced.

## Screens
1. **Main screen (the only screen).** A light, minimal full-screen map. A white card floats at the top left with the game name, your acres, a status line, the "Mark my location" button, the leaderboard, and a small "Reset game" link. Zoom buttons are at the bottom right. On a phone-width screen, the card moves to the bottom.
2. **Mark popup.** Click one of your marks to see when it was made and a "Remove mark" button. Clicking a friend's mark shows their name and the time.

## Platform and structure
Web app: one `index.html` file (HTML, CSS, JavaScript) published with GitHub Pages. Libraries load from a CDN: Leaflet for the map, with OpenStreetMap tiles (no API key) shown in light gray, and polygon-clipping for cutting territories. Game state is saved in the browser's localStorage. If location is unavailable, the game starts at BYU campus.
```
marked/
  index.html
  spec.md
  AGENTS.md
  prompt-logs/<github-username>.md
```

## Out of scope
- Real multiplayer, accounts, or a server. Friends are simulated in the browser.
- Checking that a mark was really made at the user's location.
- Battles or other ways to win land back except by marking.
- Taking back land given up by removing a mark (it stays unclaimed until someone's hull covers it again).

## Validation plan
Use the browser console (F12). `blankGame()` clears the map and pauses friends. `addMarkFeet(player, east, north)` places a mark that many feet east and north of the start point; player is `'you'`, `'jake'`, `'maria'` or `'tyler'`. `pauseFriends(false)` turns friends back on. Read acres from the card, the leaderboard and the tooltips.

### Geometry (known answers)
Start each group with `blankGame()`.
| # | Marks (ft east, ft north) | Expected |
|---|---|---|
| G1 | you: (0,0), (0,1000) | no territory; "Marked. 1 more to claim land." |
| G2 | add you: (1000,0) | right triangle, 11.5 acres (500,000 ft²) |
| G3 | add you: (200,200) | inside the triangle; still 11.5 acres |
| G4 | add you: (1000,1000) | square, 23.0 acres (1,000,000 ft²) |
| G5 | new game; you: (0,0), (500,500), (1000,1000) | in a line: no territory, line warning, no crash |
| G6 | new game; you: (0,0) three times | no territory, no crash |
| G7 | new game; you: (0,0), (1000,0), (0,1000), then remove one | territory disappears; 0.0 acres |

### Capture (known answers)
Run in order after `blankGame()`.
| # | Action | Expected |
|---|---|---|
| C1 | jake: (0,0), (1000,0), (1000,1000), (0,1000) | Jake 23.0 acres |
| C2 | you: (500,0), (1500,0), (1500,1000), (500,1000) | You 23.0 acres; Jake 11.5; acres taken 11.5. The 3rd mark takes 2.9 acres and the 4th shows "You took 8.6 acres from Jake." |
| C3 | jake: (2000,500) | Jake 34.4 acres; you 2.9, in two separate pieces; "Jake took 20.1 acres from you." |
| C4 | you: (1000,500) | You 23.0 acres again; Jake 14.3 |
| C5 | check no overlap | You + Jake = 37.3 acres, the area of the two hulls combined |
| C6 | remove your mark at (1500,1000) | You 11.5 acres (triangle); Jake still 14.3 (freed land goes to no one) |

### Behavior
- B1: Reload the page; all marks, territories, and acres taken are still there.
- B2: Reset game clears everything and starts a new game with fresh friends.
- B3: Within 30 seconds of play, a friend adds a mark and a message appears.
- B4: The leaderboard order and acres match the tooltip on each territory.
- B5: Mark so your hull covers part of a friend; their shape visibly loses that area, and no two colors ever overlap.

### Trying to break it
- X1: Click one of your own marks → its popup opens; no new mark is added.
- X2: Click on a friend's territory → a mark is added there (territory doesn't block clicks).
- X3: Location permission denied → game starts at BYU campus; map clicks still work.
- X4: Click the map before the game has finished loading → no error.
- X5: Add 200 marks, alternating between you and Jake → app stays responsive and areas never go negative.
- X6: Narrow phone-width window → card at the bottom, map still usable.
- X7: Remove marks until you have 2 → your territory disappears, and friends' land doesn't change.

## Team workflow
| Person | Spec sections | Features |
|---|---|---|
| Charlie Wilson (zoo2451, repo owner) | Purpose, Users, Platform and structure, Calculations (projection, hull, area) | Repo setup, map and marks, convex hull, area, GitHub Pages deploy |
| Caleb Chandler (cjchand11) | Inputs, Outputs, Screens, Calculations (capture, simulated friends), Out of scope, Validation plan | Capture rule and polygon clipping, mark removal, simulated friends, leaderboard, map design, running validation and recording results |

**How we work together**
- Each person writes and commits their own spec sections and features from their own GitHub account.
- Pull before starting; push as soon as a change passes validation.
- Only one of us edits spec.md at a time. Say so in our team chat before starting, and push when done.
- Changes to the Calculations section need both of us to agree first.
- Before each submission, both of us rerun the full validation plan and record the results.
