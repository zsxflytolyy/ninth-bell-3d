# THE NINTH BELL 3D — 4 Rooms, 18 Puzzles, 3 Endings

An original offline **first-person 3D** escape-room game for make.fun's "Make the best escape room game" bounty (best-escape-room-game-20261221-1600).

Eight bells rang to lock the house. You are inside it: walk four connected 3D rooms — the Vestry, the Clock Library, the Flooded Conservatory and the Bell Vault — in first person, searching real modelled furniture and objects (portrait safe, candles, bookshelves, telescope, star globe, valve machine, moon mirror, seed safe, bell machine, the great bell itself) to solve 18 chained puzzles across six families: search, keypad codes, order sequences, dials, a Caesar cipher, and inventory item-use.

- Hand-written WebGL engine in a single file: real 3D geometry, dynamic point lights, procedural materials, animated doors / candle flames / draining water / rotating globe / swinging bell, dust motes
- WASD walk with collision, mouse-drag or pointer-lock look, E / click to examine the object you are looking at, Shift to run, touch controls on mobile
- 3-tier hint ladder, journal of clues (J), 42 searchable corners, 3 hidden relics, timer, S/A/B/C grade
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

## Stability and feedback pass 2026-12-22 (gugu, own implementation)
- Render scale is capped by device ratio and a hard pixel budget, then a frame-time governor only ever steps it down; a lost WebGL context reports itself and reloads on restore instead of leaving a grey screen. Shader grain and water terms are slimmed, and sphere/torus/lathe/cylinder tessellation is lighter.
- Alignment details: inner brass rings concentric with the honest clock face, a screwed brass plate on the bench end, rim rings seated on the fountain basins, south-wall lining in each room's trim tone, segmented north window frames, and a hanger rope plus guide ring that follow the ninth bell's swing. Vestry candle light follows the flames.
- Feedback: nine-bell progress in the HUD, room title cards, green/red solve/wrong flashes, WebAudio synth tones (no audio files), and a brief four-point star glint plus star crosshair instead of a gold box around clues. Interaction reach is tightened and cannot trigger through a wall.

## Requirements pass 2026-12-22 evening (gugu, own implementation)
- Render scale is hard-capped at the 0.6 tier under the 650k pixel budget, and the governor only steps down from there; static geometry is trimmed to roughly 480k vertices through lighter tessellation, and the built-in diagnostic now builds the dynamic scene 1800 frames back to back.
- Searchable corners reach 42 (5 / 9 / 13 / 15 across the four rooms), with five new modelled objects: a card catalogue, a glass cloche, a copper still, an assay balance and a casting crucible.
- Borrowed scenery in the north windows (moon, rooftops, lit windows, the bell tower from the vault), floor-to-ceiling pilasters and coffered ceiling bands make each room read larger and more real; density rises room by room and the vault is the fullest. A wider field of view stands in for a larger scene footprint, which would have meant re-laying every coordinate, collider and puzzle spot.

[![make.fun bounty](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/zsxflytolyy/ninth-bell-3d/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/zsxflytolyy/ninth-bell-3d/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
