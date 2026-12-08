# Animal Kingdom: Spec

> **Status:** Animal Kingdom spec proposed by Charlie Wilson and agreed by Caleb Chandler on 2026-12-03. Caleb then added location tracking, the "Mark your territory" flow, the Feed, a welcome screen, and a phone-first layout, and fixed marker drift and accidental map-click marks.
>
> **Scent circles, 2026-12-07:** proposed by Charlie Wilson and **agreed by Caleb Chandler on 2026-12-07** (Caleb gave his agreement in a prompt typed on Charlie's computer; it is in prompt-logs/cjchand11.md). Scent circles replace the convex hull; circles that touch merge, up to a half-mile cap; the olfactory bowl bonus; marks fade after 7 days; parties are renamed ecosystems and each runs a weekly challenge, with weekly wins in Stats; dark mode. The known answers below were computed with a script that applies these rules using the same polygon-clipping library and rounding as the app.
>
> **Built and merged into `main` on 2026-12-08:** scent circles, merging and the cap, the olfactory bowl, last-mark-wins capture, ecosystems, the weekly challenge with weekly wins in Stats, scent fade with fading and hollow mark styles, and dark mode. Caleb's assigned code is complete; real-device checks remain, including X6 timing on a phone and the hand checks below.

## Purpose
A location game in the style of check-in map apps, built on **olfactory territoriality**: animals hold a range by scent-marking it, and the range lasts only as long as the scent is fresh. Every time you pee somewhere, you drop a mark on a map. Each mark gives off a scent circle; circles that touch merge into one bigger circle, and a closed ring of scent (the olfactory bowl) claims everything inside it. Marks fade after 7 days, so land has to be kept up, not just taken once. Marks are the game's **semiochemical communication**: they are the signal other players read to know who holds the ground, and they also carry a name, a description, a photo and comments. Mark over another player's land and you take it from them. Play against everyone at once (Global) or in an ecosystem with only the players you pick; each ecosystem crowns a winner every week. A Stats screen shows your records, every capture, your weekly wins and the landmarks you've claimed. The app turns the geometry behind surveying and land parcels (circles, smallest enclosing circles, polygon area and perimeter, polygon clipping, point-in-polygon tests) into a game.

**First version in two sentences:** Each mark claims a 1,000 ft scent circle, touching circles merge into bigger ones up to a half-mile radius, and a closed ring of circles claims the land inside; the app shows your named territory in acres and cuts it out of any other player's land it covers. Marks fade after a week, and each ecosystem (a group of players you pick) holds a weekly challenge whose wins go into your Stats.

## Users
College students playing with friends, on a phone or laptop. They know how to use a map app; they know nothing about geometry and don't need to.

## Inputs
| Input | Type | Units / allowed values |
|---|---|---|
| Location | tracked continuously by the browser (watch position) once you allow it; the Locate button re-centers the map and follows you again | latitude, longitude, accuracy in ft |
| Mark your territory | big button. Puts a draft pin at your tracked location, or at the map center if location is off. Drag the pin, or tap the map, to move it anywhere (no distance limit). Save creates the mark; Cancel discards it. Tapping the map never creates a mark | latitude, longitude; time = when you press Save |
| Remove mark | click one of your marks → "Remove mark" | — |
| Territory name | asked on the welcome screen at first start; editable any time from the ✎ next to it in the card | 1–30 characters, trimmed; blank means "Your territory" |
| Board | dropdown in the card, and Open in Ecosystems | "Global" or one of your ecosystems |
| New ecosystem | Ecosystems screen: name plus checkboxes of players | name 1–30 characters; at least 1 other player |
| Delete ecosystem | Ecosystems screen, with a confirm dialog | — |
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

*Proposed 2026-12-07 by Charlie Wilson and agreed by Caleb Chandler on 2026-12-07: scent circles, merging, the olfactory bowl, scent fade, ecosystems and weekly challenges replace the hull and the hull-based capture rule. Removed rules, for the record: the convex hull (3 marks needed for any land) and "claimed land = hull growth plus the part of the hull within 600 ft of the new mark".*

**Scent circle.** Each active mark gives off a scent circle of radius 1,000 ft (`SCENT_RADIUS_FT`), which is 72.0 acres on its own. One mark is enough to hold land. Every circle is drawn and measured as a regular 64-sided polygon (`CIRCLE_SIDES`) with its corners on the circle, so its area is 0.16% less than a true circle's.

**Merging.** Two circles touch when the distance between their centers is at most the sum of their radii. A player's circles are built by going through their active marks in the order they were made. Each new mark starts as its own circle, then:
1. Find every circle of that player that the new circle touches.
2. Try merging it with all of them at once: the merged circle is the smallest circle that encloses every circle involved. All base circles have the same radius, so this is the smallest circle around their marks (smallest enclosing circle of points) with 1,000 ft added to its radius. For two single marks, its diameter runs from the far edge of one circle to the far edge of the other.
3. If the merged radius is at most 2,640 ft (half a mile, `MERGE_CAP_FT`; 502.7 acres), the merge happens. If not, try merging with each touched circle alone and take the smallest result that fits the cap. If none fits, the new circle stays separate. Separate circles can still touch and overlap.
4. If the merged circle now touches more circles, repeat from step 1.

Merging rewards keeping your marks together, and the cap stops a line of marks from snowballing into one giant circle: three marks 2,000 ft apart in a line give one 2,000 ft circle plus a separate 1,000 ft circle (360.1 acres), not one 3,000 ft circle.

**Olfactory bowl bonus.** The land a player's circles cover is the union of their circles. If that union fully surrounds an area (a hole in the union) of at least 1.0 acre (`BOWL_MIN_ACRES`), the player has a scent ring around it, and the hole is added to their land unless it is contested. A hole is contested when any other board member has an active mark inside it. A contested hole stays outside the player's land. Bowls are checked only when the player marks (see Capture), so if the blocking mark fades or is removed, the bowl fills at the player's next mark.

**Scent fade.** A mark is active for 7 days (`SCENT_FADE_DAYS` × 24 h) after it was made, then it fades: it stops counting for circles, merging, bowls and contested holes. Like a real scent, the signal decays. Faded marks stay on the map, drawn hollow, with their name, photo and comments; they still count toward "marks made" in records. On the map, a mark's dot gets lighter over its last 2 days (`SCENT_WARN_DAYS`) to warn that its land is about to go.

**Boards.** A board is a set of players who compete for land. Global contains every player. Each ecosystem is a board containing you and the players you picked. A mark is one real event, so it counts on every board its player belongs to. Territories, captures, records and weekly challenges are separate on each board.

**Capture (last mark wins).** Each board is built by replaying, in time order, its members' marks and the moments their marks fade. At each mark, for the player who made it:
1. **Scent area.** Rebuild that player's circles from their active marks (Merging), take the union, and add uncontested bowls.
2. **Claimed land.** The scent area minus the scent area the player had after their previous mark or fade (new land), plus the part of the scent area inside the circle that now contains the new mark (so a fresh mark always reasserts its own circle, merged or not).
3. The player's territory becomes (their territory ∩ their scent area) ∪ the claimed land.
4. The claimed land is cut out of every other member's territory on that board (polygon difference). The land cut out is the amount captured from each player.

At each fade, the owner's scent area is rebuilt without that mark, and their territory becomes their territory ∩ the new scent area. The land they lose goes to no one; nobody captures it.

Territories on a board never overlap. A cut territory can be concave, have holes, or be split into pieces. Land someone cuts out of yours stays theirs until one of your marks claims it again under step 2, or until the scent that holds it fades. Players who aren't members of a board can't take land on it.

**Rounding.** Before and after each clipping step, polygon corners are rounded to a 0.5 ft grid and pieces or holes under 25 ft² are dropped. Without this, the clipping library fails on long games. Rounding can leave overlaps under 0.05 acres along shared borders, which is below the 0.1 acre the app displays.

**Remove a mark.** Every board the player belongs to is rebuilt by replay as if that mark had never been made.

**Weekly challenge.** Every board (Global and each ecosystem) runs a challenge each week, from Monday 12:00 am to Sunday 11:59:59 pm local time. The winner is the member holding the most acres on that board at the moment the week ends; ties share the win. A week counts if the board exists when the week ends and at least one member holds land then. Results are found by replaying the board up to each week's end, so removing a mark can change a past week's result, the same way it changes records.

**Area.** Shoelace formula on each outer ring minus its holes, in ft², divided by 43,560 ft²/acre. Shown to 0.1 acre.

**Perimeter.** Sum of the lengths of every ring (outer edges and holes) of your territory, in ft. Shown to the nearest 10 ft.

**Records (per board, computed during replay).** Current acres; largest territory ever, in acres; acres won (total captured from others); acres lost (total captured from you); number of your marks (made, and active now); bowls closed.

**Weekly wins.** Every week you won on any board: the week (e.g. "Week of Dec 7"), the board's name, and your acres at the end of the week. The total number of weekly wins is also shown.

**Capture history (per board).** Every capture that involves you, as it happens in the replay: time of the mark, who took how many acres from whom. Captures under 0.05 acres are left out.

**Territory names.** You name your territory. Simulated players have fixed names (e.g. "Jake's Backyard"). Names are shown as text, never as HTML.

**Landmarks.** At the start of a game, 8 landmarks are placed at random points within 5,280 ft (1 mile) of the start. Each gets a unique name drawn at random from a list of 30 made-up names (e.g. "The Lonely Bench", "Squirrel HQ"). A landmark is captured when it lies inside your Global territory (ray-casting point-in-polygon test, on every ring). The first capture unlocks it as an achievement and records the time. It stays unlocked even if you later lose that land, but the Stats screen also shows whether you hold it now.

**Simulated players.** Jake, Maria, Tyler, Priya and Sam. On a new game, each gets 3–5 marks within 2,000 ft east and north of a point 2,600 ft from the start (spread evenly around it), made in that order. Every 25 seconds, one random simulated player adds a mark: 40% of the time within 1,000 ft east and north of one of your marks, otherwise within 2,500 ft of the center of their own marks. Each simulated mark gets a name drawn at random from a list of made-up spot names (e.g. "Behind the Library") and no photo.

**Simulated comments.** On each 25-second tick, after the mark, there is a 30% chance that a random simulated player comments on one of your marks, picked at random. The comment is drawn from a list of canned lines (e.g. "Bold choice of spot."). Comments from a player who isn't in the selected ecosystem are still shown, since a mark belongs to every board.

**Photos.** Before saving, a photo is resized so its longest side is at most 1,024 px (keeping its proportions) and saved as a JPEG at quality 0.8 (on a 0–1 scale). Smaller photos are not enlarged.

**Mark details and the game.** Names, descriptions, photos and comments never affect territory, capture or records. Removing a mark also deletes its photo and comments.

## Outputs
- Full-screen dark map of the selected board. Each member's territory is a shaded polygon in their color, with a hover tooltip showing the territory name, the player, and the area in acres. Marks are dots; active marks are solid and get lighter in their last 2 days, faded marks are hollow; a mark with a photo has a small camera badge, and one with comments shows a comment count. The mark details sheet shows "Fades in N days" or "Faded". Landmarks are small flags, filled in once you've unlocked them. Your live location is a blue dot with a pale circle showing its accuracy; the card shows the accuracy in ft, or "Location off".
- Card: app name, board selector, your territory name with ✎, your acres, marks, acres taken, location status, the "Mark your territory" button, and links to Feed, Stats and Ecosystems. On wide screens the card also shows the leaderboard for that board, ranked by acres.
- A short message after each mark about that mark only, for the selected board: "You took 8.6 acres from Jake.", "Jake took 2.3 acres from you.", "Your scent circles merged.", "Olfactory bowl closed: +348.0 acres!", "Bowl blocked: Jake has a mark inside.", "Landmark unlocked: Squirrel HQ!", or "Marked."
- A message when one of your marks fades and you lose land: "Your scent faded at Behind the Library: −72.0 acres."
- A message when a week ends: "You won the week of Dec 7 in Roommates with 288.0 acres!" or "Maria won the week of Dec 7 in Global."
- Stats screen, personal and always for the Global board (whatever board the map shows): your records, a "Similar to" comparison using the closest area in a curated reference-place list, your capture history, your weekly wins (from every board), and landmarks (unlocked count out of 8, each with its unlock time and whether you hold it now). The reference size is shown in acres; with no land, the section prompts you to mark some. No other players' rankings.
- Leaderboards in the Ecosystems screen: one for Global and one under each ecosystem, ranked by acres, each with a countdown to the end of the week and last week's winner.
- Feed for the selected board, newest first, up to 100 items: marks made by its members (with the mark's name and photo thumbnail), comments, every capture between any two members of 0.05 acres or more (e.g. "Maria took 3.2 acres from Jake"), bowls closed, weekly winners, and your landmark unlocks. Each item shows its time.

## Screens
Designed for phones first (one hand, buttons at least 44 px tall); on wide screens the same screens appear as side panels.
1. **Welcome (first start only).** Explains the game in two lines, asks you to name your territory, and has a Start button. Start asks for location permission and starts the game at your location (BYU campus if it's unavailable).
2. **Map (main screen).** A dark, minimal full-screen map that follows your blue location dot until you drag it. On phones the card sits at the bottom; on wide screens it floats at the top left. A round Locate button sits above the card at the right.
3. **New mark.** After "Mark your territory": a draggable pin appears and a sheet slides up from the bottom (half the screen on phones, so the pin stays visible) with Name, Description, Add photo, Save and Cancel, plus the hint "Drag the pin or tap the map to adjust." The map zooms in on the pin.
4. **Mark details.** Tap any mark to open its sheet: name, player, date and time, description, photo (tap for full size), comments oldest first with author and time, and a comment box with Post. Your own marks also have Edit and Remove mark; removing asks for confirmation if the mark has a photo or comments.
5. **Feed.** A sheet listing what's happening on the selected board. Tapping an item closes the sheet, flies the map to that mark and opens its details.
6. **Stats.** A personal sheet with five sections, always for Global: Records, Similar to, Weekly wins (newest first), Capture history (newest first), Landmarks. Similar to shows the curated reference place with the closest area to your current Global territory, or a prompt to mark land when your territory is empty. No board selector and no leaderboard.
7. **Ecosystems.** A sheet that starts with the Global leaderboard (with Open), then lists your ecosystems, each with its members, its own leaderboard, the week's countdown, last week's winner, Open and Delete, then a "New ecosystem" form (name plus player checkboxes). Creating an ecosystem switches the map to it.

**Dark mode.** Every screen uses a dark theme: near-black panels and sheets (#111827-style), light text, and the map tiles shown dark. Player colors stay bright so territories stand out, and text keeps a contrast ratio of at least 4.5:1.

## Platform and structure
Web app: one `index.html` file (HTML, CSS, JavaScript) published with GitHub Pages. Libraries load from a CDN: Leaflet for the map, with OpenStreetMap tiles (no API key) turned dark with a CSS filter (invert, hue-rotate 180°, grayscale), and polygon-clipping for circles and cutting territories. (CARTO's dark tiles were not used: CARTO now needs an API key, which is why the app moved to OpenStreetMap.) Game state (marks and their names, descriptions and comments, territory names, ecosystems, landmarks) is saved in the browser's localStorage. Photos are saved in the browser's IndexedDB, which holds far more than localStorage's roughly 5 MB, so photos can't crowd out the game. All user text is shown as plain text, never as HTML. Territories are rebuilt from marks by replay and cached until marks or ecosystems change, or a mark fades or a week ends (checked once a minute while the page is open, and on load). If location is unavailable, the game starts at BYU campus. Location tracking needs HTTPS, which GitHub Pages provides, and only runs while the page is open.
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
- Real multiplayer, accounts, or a server. Other players are simulated in the browser, and ecosystems exist only on your device.
- Territory grids based on hexagons or real property lines (both considered on 2026-12-07 and dropped in favor of scent circles).
- Refreshing a mark's scent without making a new mark, or changing the 7-day fade per mark.
- Prizes or rewards for weekly wins beyond the Stats record.
- Checking that a mark was really made at the user's location.
- Battles or other ways to win land back except by marking.
- Real-world landmarks from map data (landmarks are made-up names at random points).
- Landmarks on ecosystem boards (Global only).
- Ecosystems that include other ecosystems, or ecosystems without you in them.
- Real people commenting, or anyone else seeing your photos: comments from others are simulated, and everything stays on your device.
- More than one photo per mark, video, or editing photos (crop, filters).
- Editing or deleting other players' marks or comments, replying to comments, or likes.
- Tracking location in the background or while the app is closed, and push notifications.
- Moving a mark after it's saved (only its name, description and photo can be edited).
- Limiting how far the pin can be dragged (the team chose no limit).

## Validation plan
Use the browser console (F12). `blankGame()` clears all marks, ecosystems, weekly wins and landmarks, resets the game clock, and pauses simulated players. `addMarkFeet(player, east, north, daysAgo)` places a mark that many feet east and north of the start point, made `daysAgo` days ago (default 0, now); player is `'you'`, `'jake'`, `'maria'`, `'tyler'`, `'priya'` or `'sam'`. `advanceDays(n)` moves the game clock forward n days, so marks fade and weeks end as if that time had passed. `resetClock()` puts the game clock back to the real time. `addLandmarkFeet(name, east, north)` places a landmark. `simulateComment()` makes a random simulated player comment on one of your marks right away. `pauseFriends(false)` turns simulated players back on. Read acres from the card, the leaderboard, the tooltips and the Stats screen. Unless a case names an ecosystem, read the Global board.

### Scent circles and merging (known answers)
Start each case with `blankGame()`. Areas are for 64-sided circles, as the app draws them.
| # | Marks (ft east, ft north) | Expected |
|---|---|---|
| S1 | you: (0,0) | one circle, 72.0 acres; perimeter 6,280 ft; "Marked." |
| S2 | you: (0,0), (3000,0) | circles don't touch (3,000 ft > 2,000 ft): two circles, 144.0 acres, 2 pieces |
| S3 | you: (0,0), (2000,0) | circles just touch: one merged circle centered at (1000,0), radius 2,000 ft, 288.0 acres; "Your scent circles merged." |
| S4 | you: (0,0), (1000,0) | overlapping: one merged circle, radius 1,500 ft, 162.0 acres |
| S5 | you: (0,0), (2000,0), (4000,0) | merging the third would make a 3,000 ft radius, over the 2,640 ft cap: the 2,000 ft circle plus a separate 1,000 ft circle touching it, 360.1 acres, 2 pieces |
| S6 | you: (0,0), (0,1000), (1000,0), (200,200), (1000,1000) | all five merge into one circle of radius 1,707 ft around (500,500): 209.8 acres after the 3rd mark, still 209.8 after the 4th and 5th |
| S7 | you: (0,0) three times | one circle, 72.0 acres, no crash |
| S8 | you: (0,0), (2000,0), then remove (2000,0) | back to one circle, 72.0 acres |

### Olfactory bowl (known answers)
Run after `blankGame()`. The ring is 14 marks spaced evenly on a circle of radius 4,000 ft around (0,0): (4000,0), (3604,1736), (2494,3127), (890,3900), (−890,3900), (−2494,3127), (−3604,1736), (−4000,0), (−3604,−1736), (−2494,−3127), (−890,−3900), (890,−3900), (2494,−3127), (3604,−1736).
| # | Action | Expected |
|---|---|---|
| B1 | you: the 14 ring marks in that order | 1,559.5 acres after the 13th mark (the ring is still open); the 14th closes it: "Olfactory bowl closed: +348.0 acres!", you 2,077.2 acres, 1 piece with no hole; bowls closed 1 |
| B2 | new game; jake: (0,0); then you: the 14 ring marks | Jake's mark is inside the ring, so the bowl is blocked: "Bowl blocked: Jake has a mark inside."; you 1,729.2 acres with a hole; Jake keeps 72.0 |
| B3 | after B2, `advanceDays(8)` | all marks fade, so everyone has 0.0 acres |
| B4 | new game; jake: (0,0) made 6 days ago; you: the 14 ring marks; `advanceDays(1.5)` | Jake's mark fades and his land goes to no one; you still 1,729.2 acres (a fade never gives anyone land) |
| B5 | after B4, you: (4000,0) again | the hole is no longer contested, so this mark closes the bowl: "Olfactory bowl closed: +348.0 acres!"; you 2,077.2 acres |

### Capture, last mark wins (known answers)
Run in order after `blankGame()`.
| # | Action | Expected |
|---|---|---|
| K1 | jake: (0,0) | Jake 72.0 acres |
| K2 | you: (1500,0) | your circle overlaps his: "You took 10.4 acres from Jake."; you 72.0; Jake 61.7 |
| K3 | jake: (−200,0) | his marks merge into a 1,100 ft circle, which contains his new mark, so he takes the overlap back: "Jake took 10.6 acres from you."; Jake 87.1; you 61.4 |
| K4 | check no overlap | you + Jake = 148.5 acres, the area of the two circles combined |
| K5 | remove Jake's mark at (−200,0) | replayed without it: back to K2, you 72.0, Jake 61.7 |
| K6 | Stats after K5 | largest ever 72.0; capture history: you took 10.4 acres from Jake |

### Scent fade (known answers)
Run each after `blankGame()`.
| # | Action | Expected |
|---|---|---|
| SF1 | you: (0,0) made 8 days ago | the mark is drawn hollow; you 0.0 acres; its sheet says "Faded" |
| SF2 | you: (0,0) made 6 days ago, (3000,0) now; then `advanceDays(1.5)` | 144.0 acres, then 72.0; "Your scent faded at Unnamed spot: −72.0 acres." |
| SF3 | you: (0,0) made 6 days ago, (2000,0) now; then `advanceDays(1.5)` | 288.0 acres (merged), then the merged circle breaks up and only the (2000,0) circle stays: 72.0 |
| SF4 | jake: (0,0) made 6 days ago; you: (1500,0) now; then `advanceDays(1.5)` | Jake 61.7 and you 72.0, then Jake 0.0 and you 72.0 (faded land goes to no one; you don't gain) |
| SF5 | you: (0,0) made 5.5 days ago | the dot is lighter than a fresh mark's; the sheet says "Fades in 1 day" |

### Weekly challenge
Run after `blankGame()`.
| # | Action | Expected |
|---|---|---|
| WK1 | you: (0,0), (2000,0); jake: (6000,0); `advanceDays(7)` | exactly one week ends: "You won the week of … in Global with 288.0 acres!"; Stats → Weekly wins lists it, total 1; the Feed shows the winner |
| WK2 | create ecosystem "Roommates" with Jake; jake: (6000,1000), (6000,−1000); `advanceDays(7)` | in Roommates Jake wins with his merged circle (288.0 acres, more than your 0.0 after your marks faded); Global's winner is also Jake |
| WK3 | two players tie on acres at the week's end | both are listed as winners |
| WK4 | a board where nobody holds land when the week ends | no winner recorded for that week |

### Records and names
- N1: After S6, Stats shows current 209.8 acres, perimeter 10,720 ft, largest ever 209.8 acres, and 5 marks.
- N5: Switch the map to an ecosystem, then open Stats → it still shows your Global records; there's no board selector and no leaderboard.
- N2: Name your territory "North Campus" → the tooltip, leaderboard and Stats all show "North Campus".
- N3: Name it `<b>hi</b>` → shown as the literal text, not bold.
- N4: A 40-character name is cut to 30; a blank name shows "Your territory".
- N6: `closestSizePlace(100)` returns the Vatican City reference (109 acres); with no territory Stats prompts you to mark land, and with land it shows the closest reference.

### Ecosystems
Run in order after `blankGame()`.
| # | Action | Expected |
|---|---|---|
| P1 | jake: (0,0), (1000,0), (1000,1000), (0,1000); maria: (500,0), (1500,0), (1500,1000), (500,1000) | Global: Jake 35.4 acres, Maria 209.8 (each square of marks merges into a 1,707 ft circle) |
| P2 | create ecosystem "Roommates" with Jake only | map switches to Roommates; only you and Jake appear; Jake 209.8 (Maria can't take land here) |
| P3 | you: (900,0), (1100,0), (1100,1000), (900,1000) | Roommates: you 164.2, Jake 60.9. Global: you 164.2, Jake 35.4, Maria 43.5 |
| P4 | maria: (3000,0), (3000,500), (3500,0) | Roommates unchanged. Global: her (3000,0) mark merges with her circle, and the bigger circle covers all your land: "Maria took 164.2 acres from you."; Maria 479.7, Jake 32.2, you 0.0 |
| P5 | delete Roommates | the ecosystem is gone, the map returns to Global, and Global is unchanged |
| P6 | try to create an ecosystem with no other players checked, or no name | blocked, with a message saying why |
| P7 | open Ecosystems with one ecosystem | Global leaderboard (all 6 players) at the top; the ecosystem shows only its members, ranked by that ecosystem's acres, with the week's countdown |

### Landmarks
Run in order after `blankGame()`.
| # | Action | Expected |
|---|---|---|
| L1 | `addLandmarkFeet('Test Rock', 700, 300)`; you: (0,0), (1000,0), (1000,1000) | the first mark's circle already reaches Test Rock (762 ft away): "Landmark unlocked: Test Rock!" after the first mark; Stats: 1 of 1 unlocked, held now |
| L2 | jake: (0,0), (1000,0), (1000,1000), (0,1000) | Jake's merged circle covers Test Rock: still unlocked, but not held now |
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
| M17 | Switch to an ecosystem that doesn't include Jake, then open your mark that Jake commented on | Jake's comment is still shown |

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
| F1 | jake square (0,0)–(1000,1000); maria square (500,0)–(1500,1000) | Feed has 11 items, newest first: Maria's 4th mark; Maria took 42.4 acres from Jake; Maria's 3rd mark; Maria took 60.0 acres from Jake; Maria's 2nd mark; Maria took 72.0 acres from Jake; Maria's 1st mark; Jake's 4 marks. Each capture is listed just above the mark that caused it |
| F2 | Post a comment on one of Jake's marks; run `simulateComment()` | both comments appear at the top |
| F3 | Unlock a landmark | "You unlocked …" appears |
| F4 | Tap a feed item | sheet closes, map flies to that mark and opens its details |
| F5 | Switch to an ecosystem without Maria | Maria's marks, comments and captures aren't in that ecosystem's feed |

### Behavior
- B1: Reload the page; all marks, names, ecosystems, weekly wins, landmarks and the selected board are still there.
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
- X8: Create 10 ecosystems → the board selector lists them all, and switching is instant.
- X10: Dark mode: every screen and sheet is dark, map labels are readable, and text contrast is at least 4.5:1 (checked with the browser's accessibility tools).
- X11: 200 marks in one cluster (all trying to merge) → each new mark appears in under 1 second; no circle is ever larger than 2,640 ft in radius.
- X9: 8 random games of 200 marks among 3 players, spread over 3 weeks so marks fade, then remove one mark → no clipping errors in the console, and overlap between any two territories under 0.05 acres.

### Validation results, scent circles (2026-12-07; built on branch `scent-circles` from Charlie Wilson's computer, at Caleb Chandler's request)
- **Automated, 52 checks passed.** They run the app's real code in Node against the known answers: S1–S8, B1, B2, K1–K6, P1–P6, F1, L1–L4, N1, WK1, WK3, WK4, the saved state (B1 of Behavior), X5, X6, X9 and X11.
- **Failed, then fixed:** the first run had 3 failures. X6 was a real problem: replay after a removal took 2.2 s, over the 2 s limit, because every mark re-clipped the player's whole territory. The fix adds the new circle to the old union and skips the clipping steps when nothing but the new circle changed; replay is now about 1.9 s. S5 (the right value is 360.05 acres, shown as 360.1) and L1 (the first mark's circle already reaches Test Rock) were mistakes in the spec's expected values, corrected above.
- **X9:** 0 clipping errors in 8 random games of 200 marks; overlaps up to 0.002 acres. **X5:** slowest mark about 50 ms. **X11:** 200 marks in one cluster, slowest mark about 10 ms, no circle over 2,640 ft.
- **In a browser engine (Edge, 1280 × 900):** a 14-mark ring closes into one bowl on the map; Stats, Ecosystems (week countdown and last week's winner) and Feed (weekly winner, bowl, captures) show the expected items, with no script errors.

### Validation results, scent fade and dark mode (2026-12-08, Caleb Chandler)
- **Browser checks passed:** S1–S8, B1–B5, K1–K6, P1–P6, F1, L1–L4, N1, WK1–WK4, SF1–SF5, X5, X6, X9, X10 and X11. The fade tests verified land expiration, the bowl opening after a blocker fades, the fading dot and mark-sheet status, and that faded land goes to no one.
- **X5/X6:** slowest mark was 1.3 ms; removing one of 200 marks replayed in 78 ms.
- **X9:** 8 random games of 200 marks among 3 players over 3 weeks; 0 clipping warnings, maximum overlap 0.002 acres, and the slowest removal replay was 560 ms.
- **X11:** 200 clustered marks, slowest mark 2.5 ms, largest merged radius 2,577 ft (below the 2,640 ft cap).
- **X10:** all 7 sheets used the dark background; representative text/background pairs, including button hover, had a minimum contrast of 4.82:1. Map labels were readable in a 390 × 844 phone-frame screenshot.
- **iPhone Safari report (2026-12-08):** Caleb reports that the live app seemed to work as expected on iPhone Safari. The specific cases were not itemized and no X6 timing was measured, so this is a general smoke-test report, not a recorded pass for every phone case.
- **Still to check:** X6 timing on a real phone, Android Chrome, and itemized results for the hand checks on real phones listed below.

### Validation results, Similar to Stats (2026-12-08, Caleb Chandler)
- **N6 passed in the browser:** `closestSizePlace(100)` returned the Vatican City reference (109 acres); Stats showed the empty-territory prompt at 0.0 acres and displayed "the Vatican City (109 acres)" after adding one mark.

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
| Charlie Wilson (zoo2451, repo owner) | Purpose, Users, Platform and structure, Calculations (projection, scent circles and merging, olfactory bowl, area, perimeter, boards and replay, weekly challenge) | Repo setup, map and marks, scent circles and merging, olfactory bowl, area, territory names, ecosystems and weekly challenges, mark details (name, description, photo) and comments, GitHub Pages deploy |
| Caleb Chandler (cjchand11) | Inputs, Outputs, Screens, Calculations (capture, scent fade, records, landmarks, simulated players), Out of scope, Validation plan | Capture rule and polygon clipping, scent fade, mark removal, simulated players, leaderboard, map design and dark mode, Stats screen, landmarks, location tracking, Mark your territory flow, Feed, welcome screen, phone layout, running validation and recording results |

*Agreed 2026-12-07 by Charlie and Caleb: Charlie takes scent circles, the bowl, ecosystems and weekly challenges; Caleb takes the fade and dark mode.*
*Split confirmed by Caleb on 2026-12-03. Caleb's marking-flow change also replaced the mark popup from Charlie's mark-details feature with the Mark details sheet.*

**How we work together**
- Each person writes and commits their own spec sections and features from their own GitHub account.
- Pull before starting; push as soon as a change passes validation.
- Only one of us edits spec.md at a time. Say so in our team chat before starting, and push when done.
- Changes to the Calculations section need both of us to agree first.
- Before each submission, both of us rerun the full validation plan and record the results.
