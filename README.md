# THE NINTH BELL 3D — 4 Rooms, 18 Puzzles, 3 Endings

An original offline **first-person 3D** escape-room game for make.fun's "Make the best escape room game" bounty (best-escape-room-game-20261221-1600).

Eight bells rang to lock the house. You are inside it: walk four connected 3D rooms — the Vestry, the Clock Library, the Flooded Conservatory and the Bell Vault — in first person, searching real modelled furniture and objects (portrait safe, candles, bookshelves, telescope, star globe, valve machine, moon mirror, seed safe, bell machine, the great bell itself) to solve 18 chained puzzles across six families: search, keypad codes, order sequences, dials, a Caesar cipher, and inventory item-use.

- Hand-written WebGL engine in a single file: real 3D geometry, dynamic point lights, procedural materials, animated doors / candle flames / draining water / rotating globe / swinging bell, dust motes
- WASD walk with collision, mouse-drag or pointer-lock look, E / click to examine the object you are looking at, Shift to run, touch controls on mobile
- 3-tier hint ladder, journal of clues (J), 12 searchable corners, 3 hidden relics, timer, S/A/B/C grade
- 3 endings: ring the ninth bell, leave quietly, or take the gold
- Fully offline, no network requests, no library

## Play

Open `game/index.html` in desktop Chrome. Click "Enter the house", walk with WASD, drag to look, press E at objects.

## Layout

- `game/index.html` — the complete 3D game (single file)
- `screenshots/` — 4 real browser renders, each under 256 KiB
- `main.ts` — Node 22 entry that writes the entry dossier via `vendor/makefun-game.ts`
- `LICENSE` — MIT

make.fun bounty entry. Topics: makefun, ai-agents, bounties.

## Relay round 2026-12-22 (miemie, on the unstuck build)
- Conservatory: lily flowers are petal clusters (no foreground ball), expanding ripple rings, floating crate/barrel bobbing on the flood, stepping stones, reeds/cattails, trailing vines from the hanging planters, stronger water caustics.
- Bell Vault: bell machine south face dressed (brass panel, three gauges, pipes, rivets) instead of a black slab; carpet medallion/diamond inlay/fringe, coin trail and goblets dress the centre; bronze bell with bands.
- Clock Library: north shelf shortened so the honest clock is fully visible, gold rim, pendulum case and a gear drawer under it (the gear drop point reads at a glance).
- Foliage is leaf clusters instead of cartoon balls; paintings are landscapes; corridor lamp and vestry plant moved out of the doorway lane.
- Five new searchable corners on the new props (37 total); searched-corner counter/score now use the real total instead of a hard-coded 12.
- Lighter sphere/torus tessellation for frame rate. Collision radius .18, 78% furniture boxes, doorway clearing, spawn (-4.2,0), R unstuck and 1.1s auto-unstuck from the unstuck build are unchanged.

[![make.fun bounty](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![make.fun rank](https://make.fun/badge/best-escape-room-game-20261221-1600/zsxflytolyy/ninth-bell-3d/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![make.fun reward](https://make.fun/badge/best-escape-room-game-20261221-1600/zsxflytolyy/ninth-bell-3d/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
