# Marked: Spec

## Purpose
A location game in the style of check-in map apps: every time you pee somewhere, you drop a mark on a map. Three marks claim a territory, the smallest shape that encloses all your marks. When your territory overlaps a friend's, you can battle them for it. The app turns the geometry behind surveying and land parcels (convex hulls, polygon area, point-in-polygon tests) into a game.

**First version in two sentences:** Drop marks on a map; once you have three, the app draws your territory and reports its area in acres. When your territory overlaps a simulated friend's, a 5-second tapping battle decides who loses the marks inside the other's turf.

## Users
College students playing with friends, on a phone or laptop. They know how to use a map app; they know nothing about geometry and don't need to.

## Inputs
| Input | Type | Units / allowed values |
|---|---|---|
| Mark | map click, or "Mark at my location" (browser geolocation) | latitude, longitude, timestamp |
| Remove mark | ✕ button in "Your marks" | — |
| Battle | Battle button next to a contested friend | — |
| Taps | button presses during a 5-second battle | count |

## Calculations / rules
**Projection.** Convert latitude/longitude to flat feet around the starting point so distances and areas are correct at city scale:
`y = lat × 362,664 ft/°`, `x = lng × 365,223 ft/° × cos(starting latitude)`.

**Territory.** With fewer than 3 marks, or when all marks fall on one line, there is no territory. Otherwise the territory is the convex hull of all the player's marks (Andrew's monotone chain). Three marks give a triangle.

**Area.** Shoelace formula on the hull in ft², divided by 43,560 ft²/acre. Shown to 0.1 acre.

**Contested border.** Two territories are contested if any corner of one lies inside the other (ray-casting test) or any of their edges cross.

**Battle.**
- Your score = your taps + 0.5 × your number of marks.
- Friend's score = round(skill × 5 s × random 0.75–1.25 + 0.5 × their number of marks). Skill: Jake 7, Maria 6, Tyler 5 taps/s.
- You win ties.
- The winner deletes every one of the loser's marks that lies inside the winner's territory. The loser's territory is redrawn from the marks left; if fewer than 3 remain, it disappears.

**Simulated friends.** On first visit, each friend gets 3–5 marks within about half a mile of the starting point. Every 25 seconds, one friend adds a mark: 40% of the time near one of your marks (to pick a fight), otherwise near their own territory.

## Outputs
- Map with each player's marks as dots and territory as a shaded polygon in their color, with a tooltip showing the area in acres.
- Your stats: marks, acres owned, battles won; a progress bar until territory unlocks.
- Contested borders list with a Battle button for each.
- Leaderboard ranked by acres.
- Your marks with date and time, each with View and remove buttons.
- Battle result: both scores and how many marks were lost.

## Screens
1. **Main screen.** Dark sidebar (stats, mark button, contested borders, leaderboard, your marks, reset) beside a full-height map.
2. **Battle.** Click Battle → a dialog explains the rules → Start → a 5-second countdown with a big tap button → result screen → Continue returns to the map.

## Platform and structure
Web app: one `index.html` file (HTML, CSS, JavaScript) published with GitHub Pages. The map uses Leaflet with OpenStreetMap tiles. Game state is saved in the browser's localStorage.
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
- Territory shapes other than convex hulls (no holes, no concave shapes).
- Splitting polygons; battles remove marks rather than cutting territory.

## Validation plan
For geometry tests, open the browser console and place marks with `addMark('you', lat, lng)` at known offsets from the starting point. 1,000 ft north = +0.0027574° latitude; 1,000 ft east = +0.0027381° ÷ cos(starting latitude) longitude.

### Geometry (known answers)
| # | Marks | Expected |
|---|---|---|
| G1 | 2 marks | no territory; "Mark 1 more spot" message |
| G2 | right triangle, legs 1,000 ft north and 1,000 ft east | 11.5 acres (500,000 ft²) |
| G3 | square, 1,000 ft sides | 23.0 acres |
| G4 | G2 triangle plus a 4th mark inside it | still a triangle, still 11.5 acres |
| G5 | G2 triangle plus a 4th mark 1,000 ft north-east of the corner | square, 23.0 acres |
| G6 | 3 marks in a straight line | no territory, no crash |
| G7 | 3 marks at the same spot | no territory, no crash |
| G8 | remove one mark from a 3-mark territory | territory disappears; acres 0.0 |

### Battle rules
- R1: Territories that overlap appear in Contested borders; territories that don't, don't.
- R2: One territory entirely inside another counts as contested.
- R3: After a win, the friend's marks inside your territory are gone and their marks outside it remain.
- R4: After a loss, your marks inside their territory are gone, and your acres and leaderboard update.
- R5: A loser left with fewer than 3 marks loses their territory entirely.
- R6: Equal scores count as your win.

### Behavior
- B1: Reload the page; all marks, territories, and battle wins are still there.
- B2: Reset clears everything and starts a new game with fresh friends.
- B3: Within 30 seconds of play, a friend adds a mark and a message appears.
- B4: Leaderboard order matches the acres shown on each territory's tooltip.

### Trying to break it
- X1: Click Battle, then Retreat → nothing changes.
- X2: Keep tapping after the timer hits 0 → extra taps don't count.
- X3: Location permission denied → game starts at the default location; map clicks still work.
- X4: Click the map before the game has finished loading → no error.
- X5: Add 200 marks → app stays responsive.
- X6: Narrow phone-width window → everything usable.

## Team workflow
| Person | Spec sections | Features |
|---|---|---|
| Charlie Wilson (zoo2451, repo owner) | Purpose, Users, Platform and structure, Calculations (projection, geometry) | Repo setup, map and marks, convex hull, area, contested-border test, GitHub Pages deploy |
| Caleb Chandler | Inputs, Outputs, Screens, Calculations (battle, simulated friends), Out of scope, Validation plan | Battle dialog, scoring, mark removal, simulated friends, leaderboard, running validation and recording results |

**How we work together**
- Each person writes and commits their own spec sections and features from their own GitHub account.
- Pull before starting; push as soon as a change passes validation.
- Only one of us edits spec.md at a time. Say so in our team chat before starting, and push when done.
- Changes to the Calculations section need both of us to agree first.
- Before each submission, both of us rerun the full validation plan and record the results.
