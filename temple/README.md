# Atziri's Temple — GIGA 53-room single-chain build manual

**English** · [Tiếng Việt](README.vi.md)

English translation of `PoE2-GIGA-53.pdf`, titled "GIGA 神庙 · 53 格单链施工手册" ("GIGA Temple · 53-room single-chain construction manual"). It is a 17-page Chinese guide for building a **53-room, single-chain [Atziri's Temple](https://poe2db.tw/us/Atziris_Temple)** layout in Path of Exile 2 1.0.

- **Planner:** [Sulozor's temple planner](https://sulozor.github.io/#/atziri-temple?t=AjlhOmE6YTphOjIAEioSKhIqYWgAKWlweQASOjEiEjEAmAAqYQBIInGAAAASOgAAMWl6cGkpYAAAAAAAADESOQAAAAAIQXAAYAAAAAAIAGkyOv75AwYMGAAAAIAA). Every board below links to its planner state.
- **Video:** the layout comes from RsFearless, "Explaining GIGA temple layout" ([Twitch VOD](https://www.twitch.tv/videos/2966215006)).
- **Original PDF:** [`PoE2-GIGA-53.pdf`](PoE2-GIGA-53.pdf).

The original assumes **you have already beaten the Queen** (Atziri). If you are converting an older temple, start at [page 4: align the old board](#4--you-have-beaten-the-queen-align-the-old-board-first).

## Contents

| Section | PDF pages |
| --- | --- |
| [Reading the board and the old board](#1--overview) | 01–04 |
| [Step-by-step construction (A → F)](#step-a--lay-a-16-tile-path-and-leave-a-door-for-every-workshop) | 05–13 |
| [Retreating paths and upgrades](#14--before-removing-a-path-confirm-there-is-a-second-route) | 14–15 |
| [Room-by-room checklist](#16--53-room-checklist) | 16 |
| [Video timestamps and scope](#17--video-timestamps) | 17 |

## Coordinates

- Coordinates are written **xy**, meaning (x, y), counted from 0.
- The **top corner is 00**.
- One step **down-right** adds 1 to x, so 00 → **10**.
- One step **down-left** adds 1 to y, so 00 → **01**.
- The fixed **entrance is 48**. The **Architect is at 53**.
- A number in an empty tile is **how many room types are possible there**.
- The numbered gold circles in the original refer to the coordinates beside each board.

## Room types

Each Chinese short name is the one-character label used in the build steps. The English names are the **tier 1 room names** in the 1.0 client, checked on poe2db.

| Short | Chinese | Room (tier 1 name) | Room type | Count | Role in this layout |
| --- | --- | --- | --- | --- | --- |
| 路 | 道路 | **Path** | Path | 1 | 47 stays as path. Another 15 tiles are temporary path |
| 电 | 发电机 | **Dynamo** | Generator | 1 | Touches 47; its other side connects to Thaumaturge 67 |
| 魔 | 魔像工坊 | **Workshop** | Golem Works | 8 | Boosts Garrison, Commander and other rooms |
| 铁 | 铁匠铺 | **Bronzeworks** | Smithy | 9 | Chains the Workshops and can also connect Armouries |
| 械 | 军械库 | **Depot** | Armoury | 6 | Connects Smithy, Alchemy and Garrison |
| 兵 | 普通兵营 | **Guardhouse** | Garrison | 7 | More monster packs; alternates with Commanders |
| 团 | 军团兵营 | **Legion Barracks** | Legion Barracks | 2 | A Guardhouse next to the Spymaster turns into this; more rare packs |
| 谍 | 间谍 | **Spymaster's Study** | Spymaster | 1 | Turns adjacent Guardhouses into Legion Barracks |
| 将 | 指挥官 | **Commander's Chamber** | Commander | 6 | Rare monster effectiveness |
| 炼 | 炼金室 | **Chamber of Souls** | Alchemy Lab | 5 | Rarity of items dropped by monsters |
| 奇 | 奇术室 | **Thaumaturge's Laboratory** | Thaumaturge | 4 | Can connect Alchemy, Corruption, Sacrifice and Generator |
| 献 | 献祭室 | **Altar of Sacrifice** | Sacrificial Chamber | 1 | On the main chain at 44 only; keep this connection |
| 腐 | 腐化室 | **Crimson Hall** | Corruption Chamber | 2 | 45 is mid-chain; 52 is the chain's end |

Counts do not include temporary paths.

### Three easy counting mistakes

- **Entrance and Architect are not counted.** The fixed entrance 48 and the Architect 53 are not part of the planner's "53 rooms". The count includes the path at 47, so it is **52 function rooms + 1 path**.
- **Nine Guardhouses in total.** 13 and 24 both start as Guardhouses. With the 7 normal Guardhouses, you place **9 Guardhouse cards** successfully.
- **Smithy vs Golem Works:**
  - **Bronzeworks** (Smithy) is the **grey square anvil**.
  - **Workshop** (Golem Works) is the **upright metal hand**.
  - The two on the left wall of your old board are a Smithy and a Golem Works. In the new board they all move to the **top edge and the right edge**, in a different order.

### Medallions

- **Juatalotli's Medallion** protects against the next destabilisation.
- **Quipolatl's Medallion** upgrades a room.
- **Uromoti's Medallion** adds a room you choose.
- **Puhuarte's Medallion** rerolls room cards.

Use the room-adding Medallions during **planning**. Once inside the temple, don't count on them to patch a door.

---

## 1 — Overview

[![Final 53-room board](assets/board-53-final.jpg)](https://sulozor.github.io/#/atziri-temple?t=AjlhOmE6YTphOjIAEioSKhIqYWgAKWlweQASOjEiEjEAmAAqYQBIInGAAAASOgAAMWl6cGkpYAAAAAAAADESOQAAAAAIQXAAYAAAAAAIAGkyOv75AwYMGAAAAIAA)

**53 rooms / 1 chain / 22 upgrade markers.** Click the board to open Sulozor's original.

**Leave room for the workshops first, then join both sides with Smithies.**

- If you build straight along the final board from the entrance, you get **stuck at 85**.
- Instead:
  1. Lay a temporary path to **10**.
  2. Build the outer wall from the top corner down the right side to **85**.
  3. Build from the entrance to **87**.
  4. Join the two halves with the **Smithy at 86**.

## 2 — Version comparison: leave the video's two extra rooms empty

| Target — 53 rooms | Streamer's alternative — 55 rooms |
| --- | --- |
| 1 chain · **04 and 15 left empty** · [planner](https://sulozor.github.io/#/atziri-temple?t=AjlhOmE6YTphOjIAEioSKhIqYWgAKWlweQASOjEiEjEAmAAqYQBIInGAAAASOgAAMWl6cGkpYAAAAAAAADESOQAAAAAIQXAAYAAAAAAIAGkyOv75AwYMGAAAAIAA) | 2 chains · **one more Legion Barracks each at 04 and 15** · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAESkRKREpYGgAKWlweQAROTEiEjEAmAApYCJIInGAAAAROQAiMWl6cGkpYAAAAAAAADESOQAAAAAIQXAAYAAAAAAIAGkyOg) |
| ![](assets/board-53-final.jpg) | ![](assets/board-55-alt.jpg) |

Both close-ups in the original centre on the Spymaster at **14**.

1. **The 53-room version keeps two of the Spymaster's doors.**
   - 14 connects to 13 and 24.
   - 13 is held up by Armoury 03, and 24 connects on to Armoury 25.
   - 04 and 15 both stay empty.
   - 23 is a plain inner Guardhouse. It does not count as a third Legion Barracks.
2. **The 55-room version adds a Legion Barracks at both 04 and 15.**
   - Both touch 14.
   - That share code shows **two chains** in the planner, and 14 shows a branch hint.
   - It also lacks some of the upgrade tiers on your board, so you can't compare the two pages' rewards directly.
3. **This manual uses a build order tested in the planner.**
   - The video shows a Smithy at 11 and an Armoury at 12 at roughly **05:38–05:44**. It changes the left wall after about **10:10**.
   - This manual instead pulls the temporary path back to 31 first and builds straight from 00 to 03. That skips those two transition rooms.

> **Scope check:** the author sampled the video frames and the chat share codes by timestamp. The player had no usable subtitles, so the streamer's spoken explanation was not verified. The text below separates three kinds of claim: what the screen shows, what was tested in the planner, and actions you still have to confirm in game.

## 3 — Card names

When picking a card, read the **English name first, then the icon**. The icons come from Sulozor's card bar and the final board. The construction pages use the one-character short names from the [room types table](#room-types). Counts do not include temporary paths.

## 4 — You have beaten the Queen: align the old board first

[![Old board, reconstructed](assets/board-old.jpg)](https://sulozor.github.io/#/atziri-temple?t=ABmQAAAAAAAAAFEIaAAAAAAAAEAIAAAAAAAAAGEICAgAAACYADkAAAgAAAAAAAAAAAgAAAAAAAAAAAgIAAAAAAAAAAAIAAAAAAAAAAAIAAAAAA)

- This Sulozor board rebuilds the old board from your last enlarged screenshot.
- If the board has changed after you closed the temple, go by **the rooms that exist now**.
- In the screenshot the Architect is at **73**. 53 is the target tile, and you can't move him there with a card.

**Counting from the entrance:**

| Tile | Meaning |
| --- | --- |
| 48 | Fixed entrance |
| ① 47 | Reused, together with 46 |
| ② 36 | The old path turns left here |
| 45 | The new path turns here from 46 |
| ③ 73 | Where the Architect is in the screenshot |
| 53 | Where the Architect is in the original share code |

1. **Stop adding rooms to the left from the Golem Works at 03 and the Smithy at 04.**
   - If your board still looks like the screenshot, stop putting new locks or upgrade Medallions on those two rooms.
   - In the end 03 becomes an Armoury and 04 stays empty.
   - The old rooms at 00, 01, 02, 10 and 21 also conflict with the new board.
2. **Deal with 73 first, because it is a hard conflict.**
   - 73 is both a construction path and a future Commander tile.
   - If the Architect is still here, deal with him during the preparation phase by a reachable route. After closing the temple, check where he lands.
   - Killing him adds to collapse (destabilisation), and you can't choose 53 for his next position.
3. **Retreat the old branch completely, then join 46 to 45.**
   - If 47 and 46 are still there, reuse them.
   - If old paths like 36 and 35 still touch the target area, don't lay a new path around them at the same time.
   - First check which end tiles can be removed. Make sure the old vault and other branches stay connected.

> **If the Architect is at neither 73 nor 53:** compare his tile with the temporary path on page 5 and the final board on page 16. If he is on a tile you need to build on, solve that conflict first. If he is in an empty area that blocks nothing, carry on, but check for extra doors. Don't assume the board matches the original exactly.

---

## Step A — Lay a 16-tile path and leave a door for every workshop

**16 rooms / 1 chain** · [planner](https://sulozor.github.io/#/atziri-temple?t=AAAAAAAAAAAAAAAICAgICAgIAAAAAAAAAAAIAAAAAAAAmAAIAAAAAAAAAAAIAAAAAAAICAgIAAAAAAAIAAAAAAAAAAAIAAAAAAAAAAAIAAAAAA)

![](assets/step-a-path.jpg)

| Mark | Tile | Note |
| --- | --- | --- |
| ① | 47 — permanent path | From the green entrance, up-right |
| ② | 75 — turn | From here the path heads up-right |
| ③ | 11 — path end | Leaves a connection for the Golem Works at 10 |

1. **48 entrance → 47 → 46 → 45 → 55 → 65 → 75.**
   - From the entrance, go up-right three steps to 45, then down-right three steps to 75.
   - 47 is the only permanent path.
   - Leave 57 empty for now; the Dynamo goes there later.
2. **75 → 74 → 73 → 72 → 71 → 61 → 51 → 41 → 31 → 21 → 11.**
   - Go up from 75 to 71, then turn up-left to 11.
   - 11 gives the Golem Works at 10 a connection.
   - **Never lay path on the outer-wall tiles 00, 10 and 20.**
3. **If one hand of cards doesn't finish the path, remember the last tile.**
   - Each round, first check that the last path end is still there.
   - Count the continuous tiles from the entrance, then place the next Path card after the last one.
   - If you lack a Path card, **don't use a Garrison or Smithy instead**.

> **Difference from the video:** at about 05:07 the video's inner path passes near the entrance. This manual moves that stretch to 46, 45, 55 and 65 on purpose, so 57 and 67 stay free for the end. Apart from 47, all 15 path tiles are removed later.

## Step B — Start from the top corner and build the two Legion Barracks first

**25 rooms / 1 chain** · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWAAAAAAADIAAAgICAgIAGgAAAAAAAAIADEiAAAAmAAIAABIIgAAAAAIAAAAMQAICAgIAAAAAAAIAAAAAAAAAAAIAAAAAAAAAAAIAAAAAA) · [board before 11 and 21 are removed](https://sulozor.github.io/#/atziri-temple?t=ADlgOWAAAAAAAAAICAgICAgIAAAAAAAAAAAIAAAAAAAAmAAIAAAAAAAAAAAIAAAAAAAICAgIAAAAAAAIAAAAAAAAAAAIAAAAAAAAAAAIAAAAAA)

![](assets/step-b-legion.jpg)

This page shows the board after 11 and 21 have been removed. The next path tile that leads back to the entrance is 31.

| Mark | Tile | Note |
| --- | --- | --- |
| ① | 30 — Golem Works | Connects to the entrance through 31 |
| ② | 14 — Spymaster | One Legion Barracks on each side |
| ③ | 25 — Armoury | Stop here for now; don't connect 35 |

1. **10 Golem Works → 00 Smithy → 20 Smithy → 30 Golem Works.**
   - 10 lands using path 11. 00 and 20 each touch 10.
   - Path 31 should still be next to 30.
   - Each time you place a room, check the actual door connections. Don't remove 11 first.
2. **Confirm that 30 can reach 31, then wait for 11 and 21 to clear.**
   - In the planner, clear the path in the order 11 then 21.
   - In game, you must keep a continuous route from 31 to the entrance.
   - The two tiles may clear in either order, as long as 00, 10, 20 and 30 can still be reached from the entrance.
3. **01 Armoury → 02 Alchemy → 03 Armoury → 13 Garrison → 14 Spymaster → 24 Garrison → 25 Armoury.**
   - Place a Guardhouse at 13 first, then put the Spymaster at 14 next to it, then another Guardhouse at 24.
   - Check that both turn into Legion Barracks.
   - Stop at 25 for now: 35 touches temporary path 45.

> **Don't place the first Commander yet.** Finish the conversion at 14 first, then build the Commander chain. If 13 or 24 is still a plain Guardhouse, sort that out first. Leave 04 and 15 empty, and don't add the video's transition rooms at 11 and 12.

## Step C1 — Each time the top edge grows by two rooms, check the old path

Start from the Golem Works at 30. Both close-ups show the board after this group's old path has been removed.

### Group 1 — build 40 and 50 first (25 rooms / 1 chain) · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YAAAADIAAAAACAgIAGgAAAAAAAAIADEiAAAAmAAIAABIIgAAAAAIAAAAMQAICAgIAAAAAAAIAAAAAAAAAAAIAAAAAAAAAAAIAAAAAA)

![](assets/step-c1-40-50.jpg)

1. **40 — Smithy:** place Bronzeworks down-right of 30.
2. **50 — Golem Works:** then place a Workshop. Make sure 50 and 51 share a door.
3. **51 — kept path:** confirm that 51 still leads to the entrance, then wait for 31 and 41 to clear.

### Group 2 — then build 60 and 70 (25 rooms / 1 chain) · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgADIAAAAAAAAIAGgAAAAAAAAIADEiAAAAmAAIAABIIgAAAAAIAAAAMQAICAgIAAAAAAAIAAAAAAAAAAAIAAAAAAAAAAAIAAAAAA)

![](assets/step-c1-60-70.jpg)

1. **60 — Smithy:** keep going along the same outer wall, next to 50.
2. **70 — Golem Works:** use the empty tile beside 71. Leave the right corner, 80, empty for now.
3. **71 — kept path:** check that 70 reaches 71, then remove 51 and 61. The next group turns the corner, so 71 is still needed.

> **Both stopping points are 25 rooms.** Each time you add two rooms, two old path tiles retreat. The room count stays the same, but the workshop on the right moves two tiles forward. If a target room is lost, go back to the last board that still matches.

## Step C2 — After turning the right corner, don't remove 71 yet

**29 rooms / 2 chains** · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAAAAAAAAIYGgAAAAAAAAIOTEiAAAAmAAIYABIIgAAAAAIAAAAMQAICAgIAAAAAAAIAAAAAAAAAAAIAAAAAAAAAAAIAAAAAA) · [previous stage, Golem Works at 70](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgADIAAAAAAAAIAGgAAAAAAAAIADEiAAAAmAAIAABIIgAAAAAIAAAAMQAICAgIAAAAAAAIAAAAAAAAAAAIAAAAAAAAAAAIAAAAAA)

![](assets/step-c2-corner.jpg)

The board keeps the temporary connection after the turn. Start clearing only once 83 can reach the entrance through 73.

| Mark | Tile | Note |
| --- | --- | --- |
| ① | 71 — inner path | Touches both 70 and 81 |
| ② | 80 — Smithy | Right corner; connects 70 and 81 |
| ③ | 83 — Golem Works | Check its door to 73 |

1. **First, add the Smithy at 80 on the lower right.**
   - Find the Golem Works at 70, above the corner.
   - The outermost tile on the right is 80. Pick the grey anvil, Bronzeworks.
   - Don't put a function room on the inner tile 71.
2. **Then turn down-left and add 81 Golem Works → 82 Smithy → 83 Golem Works.**
   - 81 touches 71. Carry on down-left: a Smithy at 82, then a Golem Works at 83.
   - Check that 73 is still a plain path and still leads to the entrance.
3. **Confirm that 83 can be reached from 73, then let 71 and 72 clear.**
   - The board shows the two-chain state before the path retreats.
   - Confirm the new door first. Once it is clear, carry on to 84 and 85.
   - The game has no button to choose which tile collapses.

> **If 83 can't be placed:** check whether 73 is taken by the Architect, a Garrison or a Commander. In this phase 73 must stay a path until the outer ring has reached 75.

## Step C3 — Build the outer wall to 85 and keep the route through 75

**27 rooms / 1 chain** · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAAAAAAAAAYGgAAAAAAAAAOTEiAAAAmAAAYABIIgAAAAAAOQAAMQAICAgIYAAAAAAIAAAAAAAAAAAIAAAAAAAAAAAIAAAAAA)

![](assets/step-c3-85.jpg)

This checks the result of the first three groups. On the board, 73 and 74 have already cleared; next you build another stretch from the entrance.

| Mark | Tile | Note |
| --- | --- | --- |
| ① | 80 — Smithy | Turns at the right corner |
| ② | 85 — Golem Works | The right wall stops here for now |
| ③ | 75 — old path | Keep it until 86 is connected |

1. **40 Smithy → 50 Golem Works, then remove 31 and 41. Then 60 Smithy → 70 Golem Works, then remove 51 and 61.**
   - 50 sits on path 51, and 70 sits on path 71.
   - Before placing a workshop card, check that the target tile accepts it.
   - The route from the entrance to the new workshop must stay open. If an old path is lost early, rebuild a working connection first.
2. **80 Smithy → 81 Golem Works → 82 Smithy → 83 Golem Works, and only then remove 71 and 72.**
   - 80 is the right corner. 70 and 81 both touch 71, so the corner needs one extra group.
   - Connect the outer ring to 73, next to 83, before removing anything. Don't remove 71 as soon as 81 lands.
3. **84 Smithy → 85 Golem Works; remove 73 and 74; keep 75.**
   - 75, next to 85, is the last link between the whole outer wall and the entrance.
   - You should now be able to walk from 47 along 46, 45, 55, 65 and 75 to 85, and on all the way to 25.

> **Leave 86 empty; don't cut 75 early.** If the only option for 85 is an Armoury, check that 75 is still a Path. Even if you draw a spare Smithy, don't put it at 86. The next step builds another workshop from the 88 side first.

## Step D1 — In the bottom-right corner, add only one Smithy at 86

Both close-ups show the same area. First connect **47 → 57 Generator → 67 Thaumaturge → 68 Alchemy → 78 Armoury → 88 Smithy → 87 Golem Works**.

### Before connecting — one empty tile in the middle (33 rooms / 2 chains) · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAAAAAAAAAYGgAAAAAAAAAOTEiAAAAmAAAYABIIgAAAAAAOQAAMQAICAgIYAAAAAAIAAAAAAAAAAAIQXAAYAAAAAAIAGkyOg)

![](assets/step-d1-before.jpg)

1. **85 — existing Golem Works:** build it from the top corner first. 75 on the inside must still be a path.
2. **87 — new Golem Works:** connect it up-right from the Smithy at 88, at the very bottom.
3. **86 — empty:** the tile between the two hands. The number 1 there is how many room types are possible.

### After connecting — check the doors on both sides (34 rooms / 2 chains) · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAAAAAAAAAYGgAAAAAAAAAOTEiAAAAmAAAYABIIgAAAAAAOQAAMQAICAgIYAAAAAAIAAAAOQAAAAAIQXAAYAAAAAAIAGkyOg)

![](assets/step-d1-after.jpg)

1. **85 — existing Golem Works:** check its short link to the new Smithy.
2. **87 — new Golem Works:** its other side should still lead to 88.
3. **86 — Smithy:** place Bronzeworks. Confirm that 87 → 86 → 85 is connected before dealing with the old path.

> **Two chains still show.** After inserting 86 there are 34 rooms. Only once the five temporary path tiles 75, 65, 55, 45 and 46 have all retreated do you reach the 29-room single chain on the next page. 47 stays as the permanent path on the entrance side.

## Step D2 — After connecting, remove five path tiles and get back to 29 rooms

**29 rooms / 1 chain** · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAAAAAAAAAYGgAAAAAAAAAOTEiAAAAmAAAYABIIgAAAAAAOQAAMQAAAAAAYAAAAAAAAAAAOQAAAAAIQXAAYAAAAAAIAGkyOg) · [86 connected, old path not yet removed](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAAAAAAAAAYGgAAAAAAAAAOTEiAAAAmAAAYABIIgAAAAAAOQAAMQAICAgIYAAAAAAIAAAAOQAAAAAIQXAAYAAAAAAIAGkyOg)

![](assets/step-d2-29.jpg)

This is the checkpoint after the path retreat. The planner shows 29 rooms and 1 chain, and 47 is the only plain path on the entrance side.

| Mark | Tile | Note |
| --- | --- | --- |
| ① | 57 — Generator | Right next to 47, the only path left |
| ② | 86 — Smithy | Golem Works on both sides |
| ③ | 25 — Armoury | Next step: connect Alchemy from here |

1. **Start a new branch from 47: 57 Generator → 67 Thaumaturge → 68 Alchemy → 78 Armoury.**
   - Keep the old path at 75 for now.
   - The Generator at 57 connects straight to path 47.
   - 67 is the Thaumaturge. From 68, go one step down-left for the Alchemy, then the Armoury at 78.
   - Don't build 67 → 77 by mistake.
2. **88 Smithy → 87 Golem Works → 86 Smithy.**
   - 88 is the bottom corner. Go back along the right wall and place the workshop at 87. Now only 86 is empty between 85 and 87.
   - In the planner the only option for this empty tile was Smithy. Fill it with Bronzeworks.
3. **Confirm that 47 reaches 88 through 57, and then 85 through 87 and 86. Only then deal with the old path.**
   - In the planner, remove 75, 65, 55, 45 and 46 in that order.
   - In game, first see where the return route breaks. Then clear the remaining old path from the exposed end.
   - Keep 47. Confirm that 25 is still the far end.

> **Why you can't just build the finished board straight from the entrance:** in a dry run on an empty board, building directly from 47 to 87 and then placing the Smithy at 86 leaves no temporary path at 75, so 85 only offers an Armoury. If you have already done this, stop at 86 and see [page 14](#14--before-removing-a-path-confirm-there-is-a-second-route) to restore 75.

## Step E — Fold into the middle from 25 and switch to the Garrison chain

**42 rooms / 1 chain** · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAAAAAAAApYGgAAAAAAAAROTEiAAAAmAApYABIInGAAAAROQAAMWl6cGkpYAAAAAAAADESOQAAAAAIQXAAYAAAAAAIAGkyOg) · [36-room board before the first Garrison](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAAAAAAAAAYGgAAAAAAAAAOTEiAAAAmAAAYABIInGAAAAAOQAAMWl6cGkAYAAAAAAAADEAOQAAAAAIQXAAYAAAAAAIAGkyOg)

![](assets/step-e-42.jpg)

After this stage you should have 42 rooms and 1 chain. All temporary path should be gone.

| Mark | Tile | Note |
| --- | --- | --- |
| ① | 44 — Altar of Sacrifice | Connects Thaumaturge 34 and Corruption 45 |
| ② | 66 — Armoury | Leads to the Garrison at 76 |
| ③ | 71 — Commander | Next, turn up-left |

1. **25 Armoury → 35 Alchemy → 34 Thaumaturge → 44 Sacrifice → 45 Corruption.**
   - First confirm that 45 is no longer old path.
   - 35 connects to the Thaumaturge at 34, and 44 connects 34 and 45.
   - 35 and 45 are adjacent, but they are not a direct passage.
2. **45 Corruption → 55 Thaumaturge → 65 Alchemy → 66 Armoury → 76 Garrison.**
   - 45 has the Sacrifice and a Thaumaturge on its two sides. The target tier on the original board is III.
   - Don't put an Alchemy at 55 by mistake.
   - The Armoury at 66 switches from Alchemy back to plain Garrisons; 76 should not turn into a Legion Barracks.
3. **76 Garrison → 75 Commander → 74 Garrison → 73 Commander → 72 Garrison → 71 Commander.**
   - Go up along the inside of the outer wall, alternating Garrison and Commander.
   - 75 only now changes from the old path to a Commander.
   - Check that 73 is not taken by the Architect or old path.

> **44 is a main-chain room. Don't use it as a tool to clear paths.** In this dry run, 44 was placed only after all temporary path had retreated. If the game asks you to pick a sacrifice target, pick only a branch end you can clearly afford to lose. If there is no safe target, stop; above all, don't sacrifice 25 or 47.

## Step F — Fold back along the inside of the top edge and finish at Corruption 52

**53 rooms / 1 chain** · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAESkRKREpYGgAKWlweQAROTEiEjEAmAApYABIInGAAAAROQAAMWl6cGkpYAAAAAAAADESOQAAAAAIQXAAYAAAAAAIAGkyOg) · [50-room board before the finish](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAESkRKREpYGgAKQAAAAAROTEiEjEAmAApYABIInGAAAAROQAAMWl6cGkpYAAAAAAAADESOQAAAAAIQXAAYAAAAAAIAGkyOg)

![](assets/step-f-53.jpg)

The final structure is 53 rooms and 1 chain. Check room types and doors now, then correct the tiers using [page 15](#15--22-upgrade-markers-are-not-the-same-as-protection-locks).

| Mark | Tile | Note |
| --- | --- | --- |
| ① | 21 — Garrison | Down-left to the Commander at 22 |
| ② | 23 — Garrison | No door to 13 or 24 |
| ③ | 52 — Corruption Chamber | Next to the Architect at 53 |

1. **71 Commander → 61 Garrison → 51 Commander → 41 Garrison → 31 Commander → 21 Garrison.**
   - From 71, go five steps up-left.
   - Stop with a Garrison at 21; don't extend to 11.
   - The Golem Works and Smithies on the outer wall next to this stretch are not part of the Garrison chain.
2. **21 Garrison → 22 Commander → 23 Garrison → 33 Armoury.**
   - 22 turns down-left, and 23 is one more step.
   - 23 borders 13 and 24 but does **not** touch the Spymaster at 14. It should be a plain Garrison; the Commander at 22 and the Armoury at 33 supply its upgrade conditions.
3. **33 Armoury → 32 Alchemy → 42 Thaumaturge → 52 Corruption.**
   - 32 is the Alchemy, 42 the Thaumaturge, and 52 the Corruption Chamber, right next to the Architect at 53.
   - Finally check that 11, 12, 04, 15, 43, 54 and 77 are all empty, and that the entrance keeps only path 47.

> **After finishing, check "53 rooms" and "1 chain" separately.** The total can be right and still have one extra connection. First check that 14 has no extra Legion Barracks around it, then look for path tiles that haven't retreated. The Architect has his own tile; reaching 52 does not mean you have to kill him every run.

---

## 14 — Before removing a path, confirm there is a second route

In the planner you can right-click to delete a tile. In game, the card draws, the collapse target and the timing are **not** decided by this guide.

### Path retreat table

| Built up to | Must still connect to the entrance | Path that can retreat now | Tiles you must not touch |
| --- | --- | --- | --- |
| 30 Golem Works | 30 connects to 31 | 11, 21 | 31 and the path behind it |
| 50 Golem Works | 50 connects to 51 | 31, 41 | 51 and the path behind it |
| 70 Golem Works | 70 connects to 71 | 51, 61 | 71: the turn isn't finished |
| 83 Golem Works | 83 connects to 73 | 71, 72 | 73 and the path behind it |
| 85 Golem Works | 85 connects to 75 | 73, 74 | 75: wait until 86 is connected |
| 86 Smithy | 85 returns to 88 through 86 and 87 | 75, 65, 55, 45, 46 | Entrance path 47 and both outer walls |

### How to judge before and after closing the temple

1. **Before the next destabilisation, walk the remaining route from 48 to the end of the old chain.**
   - Cover the tiles that are due to retreat on the board.
   - If any kept room becomes unreachable, you can't delete as planned.
   - If the game offers a sacrifice, first check whether the target can be chosen; if no option is shown, do nothing.
2. **The old path didn't go, or another room went first.**
   - Look at the real board after closing the temple.
   - If the path is still there, don't force a new room on top of it.
   - If a target room was lost, rebuild back to the last checkpoint.
   - If only Path remains, the earlier rooms' effects are gone, so you can't keep counting them as before.
3. **85 only offers an Armoury, and you have already placed 86.**
   - In a dry run, after adding 46, 56, 66, 76 and 75 from 47, 85 allowed a Golem Works again.
   - This rescue path may touch 57, 67 and 86 in several places. Try it in a copy of the board first, and identify every extra door. Don't make it your first choice.
4. **You have a lock in hand, or you're still one card short.**
   - Once a temporary path has served its purpose, don't put locks on it any more. Use locks first on target ends that are hard to replace and exposed.
   - If you're short a card, wait a round, or use the room-adding or card-reroll Medallions during planning.
   - If a device on the main chain warns that it destabilises after use, skip it.

> **A single chain can still lose rooms.** PoE2DB notes that rooms that keep a connection can turn back into paths. Killing the Architect or the Queen adds to destabilisation. A lock only covers the **next** destabilisation; don't treat the planner's estimated room loss or one protection as a long-term guarantee. See [PoE2DB — Temple Destabilisation](https://poe2db.tw/us/Temple_Destabilisation).

## 15 — 22 upgrade markers are not the same as protection locks

The share code has 22 tiles with a Medallion icon. They are the planner's **upgrade settings**. They do not mean every tile needs another Medallion.

| Room type | Marked coordinates | Count | Target tier on the shared board |
| --- | --- | --- | --- |
| Golem Works | 10, 30, 50, 70, 81, 83 | 6 | II |
| Smithy | 20, 40, 60, 80, 82, 84 | 6 | III |
| Garrison | 21, 41, 61, 72, 74 | 5 | III |
| Commander | 31, 51, 71, 73 | 4 | III |
| Armoury | 78 | 1 | III |

### First look at what tier the neighbouring rooms already give

1. **Finish both sides first, then decide whether to use Quipolatl's Medallion.**
   - 23 and 76 both touch an Armoury and a Commander, and both are III on the original board.
   - 13 and 24 both touch the Spymaster and an Armoury, and are also III.
   - Let both sides take shape first, then compare the marked Garrisons and Commanders. Upgrade Medallions don't stack on the same room.
2. **Check 78 first, then 88. Don't place Medallions blindly by the icons.**
   - 78 has a marker, but its two neighbours are already the Alchemy at 68 and the Smithy at 88. If the panel already shows III, you don't need to upgrade again to match the board.
   - 57 Generator → 67 → 68 → 78 → 88 is four steps. You can't conclude that the planner's tier-II Generator powers the whole row.
3. **Keep the original's low-tier rooms; don't chase max tier yet.**
   - The Smithies at 00 and 86 only reach II. The Golem Works at 85 and 87 are only I.
   - The Thaumaturge at 34 is II on the original, and the Sacrifice at 44 is I.
   - PoE2DB and the planner describe Thaumaturge upgrades differently. Check the in-game tooltip first, and don't break the main chain to chase a tier.
4. **Know the four common Medallions:** see the [Medallions list](#medallions) at the top.

> **If resources are limited:** first protect the connections that let construction continue. Once the structure is stable, compare the upgrade previews for Golem Works and Commanders. Golem Works affect a batch of rooms; Commanders raise rare monster effectiveness. The tiers here are copied from the share code; the author does not assume an upgrade always gives a fixed benefit. See [PoE2DB — Room Upgrades](https://poe2db.tw/us/Room_Upgrades) and [Sulozor — power and connections](https://sulozor.github.io/#/mechanics).

## 16 — 53-room checklist

Read the left column, then the right, in the finished board's walking order. The order is only for checking. For the real build order, see steps A–F.

"+" is an upgrade marker in the share code. The fixed entrance 48 comes before #01, and the Architect at 53 is right next to the last tile, 52.

| # | Tile | Room | Tier | Upgrade | | # | Tile | Room | Tier | Upgrade |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 01 | **47** | Path | — | | | 28 | **24** | Legion Barracks | III | |
| 02 | **57** | Generator (Dynamo) | II | | | 29 | **25** | Armoury | II | |
| 03 | **67** | Thaumaturge | I | | | 30 | **35** | Alchemy | II | |
| 04 | **68** | Alchemy | II | | | 31 | **34** | Thaumaturge | II | |
| 05 | **78** | Armoury | III | + | | 32 | **44** | Sacrifice | I | |
| 06 | **88** | Smithy | III | | | 33 | **45** | Corruption | III | |
| 07 | **87** | Golem Works | I | | | 34 | **55** | Thaumaturge | I | |
| 08 | **86** | Smithy | II | | | 35 | **65** | Alchemy | II | |
| 09 | **85** | Golem Works | I | | | 36 | **66** | Armoury | II | |
| 10 | **84** | Smithy | III | + | | 37 | **76** | Garrison | III | |
| 11 | **83** | Golem Works | II | + | | 38 | **75** | Commander | II | |
| 12 | **82** | Smithy | III | + | | 39 | **74** | Garrison | III | + |
| 13 | **81** | Golem Works | II | + | | 40 | **73** | Commander | III | + |
| 14 | **80** | Smithy | III | + | | 41 | **72** | Garrison | III | + |
| 15 | **70** | Golem Works | II | + | | 42 | **71** | Commander | III | + |
| 16 | **60** | Smithy | III | + | | 43 | **61** | Garrison | III | + |
| 17 | **50** | Golem Works | II | + | | 44 | **51** | Commander | III | + |
| 18 | **40** | Smithy | III | + | | 45 | **41** | Garrison | III | + |
| 19 | **30** | Golem Works | II | + | | 46 | **31** | Commander | III | + |
| 20 | **20** | Smithy | III | + | | 47 | **21** | Garrison | III | + |
| 21 | **10** | Golem Works | II | + | | 48 | **22** | Commander | II | |
| 22 | **00** | Smithy | II | | | 49 | **23** | Garrison | III | |
| 23 | **01** | Armoury | III | | | 50 | **33** | Armoury | II | |
| 24 | **02** | Alchemy | I | | | 51 | **32** | Alchemy | II | |
| 25 | **03** | Armoury | II | | | 52 | **42** | Thaumaturge | I | |
| 26 | **13** | Legion Barracks | III | | | 53 | **52** | Corruption | II | |
| 27 | **14** | Spymaster | I | | | | | | | |

## 17 — Video timestamps

RsFearless, *Explaining GIGA temple layout*. Each time links to that point in the Twitch VOD.

| Time | What to look at | Note |
| --- | --- | --- |
| [02:00](https://www.twitch.tv/videos/2966215006?t=02m00s) | The finished board | Where the outer workshops, inner Commanders and Spymaster 14 sit relative to each other |
| [04:38](https://www.twitch.tv/videos/2966215006?t=04m38s) | Path sketch | The inner path is drawn first. Many of the blue tiles are not final rooms yet |
| [05:07](https://www.twitch.tv/videos/2966215006?t=05m07s) | Temporary path formed | Compare with page 5. The temporary path runs along the planned workshop tiles; the entrance stretch differs |
| [05:38](https://www.twitch.tv/videos/2966215006?t=05m38s) | Transition rooms at the top corner | A Smithy at 11 is visible. Around 05:44 the video points to an Armoury at 12 |
| [06:16](https://www.twitch.tv/videos/2966215006?t=06m16s) | Outer ring and middle | The top edge has advanced; the left Legion Barracks and middle rooms start to take shape |
| [06:42](https://www.twitch.tv/videos/2966215006?t=06m42s) | Outer wall reconnects to the entrance | The old temporary path retreats; the outer ring wraps from the top corner to the bottom corner |
| [08:08](https://www.twitch.tv/videos/2966215006?t=08m08s) | Garrison start | Watch the direction the inside advances, around 66 and 76 |
| [08:55](https://www.twitch.tv/videos/2966215006?t=08m55s) | Inner fold-back | Commanders and Garrisons have advanced along the inner wall; next it turns into the centre |
| [10:10](https://www.twitch.tv/videos/2966215006?t=10m10s) | Left wall redone | How 01, 02 and 03 connect back to 13. Don't keep the interim 11 and 12 in the finished board |
| [12:00](https://www.twitch.tv/videos/2966215006?t=12m00s) | Four-Legion-Barracks version | Another share code appears in chat. With Legion Barracks added at 04 and 15, the chain count changes |

### How this was checked, and what it covers

- **Method:** Sulozor's In-Game mode, starting from an empty board with the Architect preset at 53.
  - Rooms were placed following steps A–F, and temporary paths were deleted by hand in the planner.
  - The final 55 tiles, including the fixed entrance and the Architect, match the share code tile by tile in coordinates and room types.
  - Tiers and upgrade markers were checked separately against the share code.
- **Not tested in game:** per-round card draws, path-retreat odds, the Architect moving, and the final reward.
  - The video was summarised from key frames; the spoken commentary was not checked.
  - The old board is only used to locate conflicts.
- **When to stop:** if your client doesn't light a tile, shows a different room name, or opens extra doors, stop at the previous checkpoint.

**Links:** [53-room share code](https://sulozor.github.io/#/atziri-temple?t=AjlhOmE6YTphOjIAEioSKhIqYWgAKWlweQASOjEiEjEAmAAqYQBIInGAAAASOgAAMWl6cGkpYAAAAAAAADESOQAAAAAIQXAAYAAAAAAIAGkyOv75AwYMGAAAAIAA) · [55-room comparison code](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAESkRKREpYGgAKWlweQAROTEiEjEAmAApYCJIInGAAAAROQAiMWl6cGkpYAAAAAAAADESOQAAAAAIQXAAYAAAAAAIAGkyOg) · [planner rules](https://sulozor.github.io/#/mechanics) · [video](https://www.twitch.tv/videos/2966215006) · [PoE2DB — rooms and Medallions](https://poe2db.tw/us/Atziris_Temple) · [Room Upgrades](https://poe2db.tw/us/Room_Upgrades) · [Temple Destabilisation](https://poe2db.tw/us/Temple_Destabilisation)
