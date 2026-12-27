# DUNGEON ZERO one-shot — 200k context — Benchmark Summary

[model used: opencode/deepseek-v4.1-flash-free]

- **Task:** one-shot "DUNGEON ZERO" single-file HTML5 canvas roguelike (prompt: `dungeon_zero_prompt.txt`, ~263 Glimmer / ~131 Qwen4 tokens)
- **Date:** 2026-12-27, 15:59–17:27 local
- **Machine:** local bench host — RTX 3060 12 GB (sm_86), i7-13650HX, 45 GiB RAM; desktop session logged out (41 MiB baseline GPU)
- **Context:** 200,704 tokens, int8 KV cache
- **Limits:** **none** — `max_tokens=-1` (whole remaining context, no output cap) and `reasoning_budget_tokens=0` (no thinking cap, no answer reserve; server logs show no `thinking budget` lines). Every run ended on its own (`finish_reason=stop`).
- **Sampling:** temperature 1.0, top_p 0.95, distinct seed per run
- **Loop design (2 loops):** Glimmer xhigh → Qwen4 xhigh xhigh → Glimmer xhigh → Qwen4 xhigh max

## Models & configs

| | Glimmer | Qwen4 |
|---|---|---|
| Model / quant | Muse-Glimmer-1.5-30B-STQ-2.50bpw-Attn3.00 | Qwen4-35B-A3B-UD-Q4_K_M + DFlash2 drafter |
| Engine | basalt sm_86 fork, spec **0** | basalt sm_86 fork, DFlash2 **spec 8** |
| Load | 9.0 GiB VRAM in 3.1 s | 24.0 GiB (8.8 VRAM + 15.2 RAM) in 7.4 s; kv-resident 20480, prefill 8192, reserve 1024 MiB |
| Sampling extra | top_k 64 | top_k 20, min_p 0.0, presence_penalty 0.0, repetition_penalty 1.0 |
| Effort run | xhigh (template strength 512) | xhigh |

## Run results (client-measured)

| # | Model | Effort | Seed | Window (local) | Elapsed (s) | Prompt tok | Completion tok | Reasoning tok | Answer tok | Decode tok/s | Total tok/s | TTFT first tok (s) | TTFT first answer (s) | % of window | Finish | HTML | HTML bytes |
|---|---|---|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|---:|
| 1 | Glimmer 1.5 30B | xhigh | 42 | 15:59:22–16:37:22 | 2279.71 | 263 | 43973 | 26585 | 17388 | 19.32 | 19.29 | 3.68 | 1368.69 | 21.9% | stop | [dz_glimmer_xhigh_l1_s42.html](dz_glimmer_xhigh_l1_s42.html) | 48816 |
| 2 | Qwen4-35B-A3B | xhigh | 43 | 16:37:24–16:43:04 | 339.49 | 131 | 31932 | 10545 | 21387 | 96.92 | 94.06 | 10.01 | 152.36 | 15.9% | stop | [dz_qwen4_xhigh_l1_s43.html](dz_qwen4_xhigh_l1_s43.html) | 52180 |
| 3 | Glimmer 1.5 30B | xhigh | 44 | 16:43:08–17:14:37 | 1889.09 | 263 | 36560 | 19001 | 17559 | 19.39 | 19.35 | 3.63 | 975.16 | 18.2% | stop | [dz_glimmer_xhigh_l2_s44.html](dz_glimmer_xhigh_l2_s44.html) | 49772 |
| 4 | Qwen4-35B-A3B | xhigh | 45 | 17:14:40–17:26:43 | 723.24 | 131 | 73260 | 30051 | 43209 | 102.74 | 101.29 | 10.14 | 392.78 | 36.5% | stop | [dz_qwen4_xhigh_l2_s45.html](dz_qwen4_xhigh_l2_s45.html) | 50567 |

Notes:
- **Decode tok/s** = completion tokens ÷ (last token time − first token time). **Total tok/s** = completion tokens ÷ whole request elapsed.
- **Answer tok** = completion_tokens − reasoning_tokens (server usage details). **TTFT first answer** = time until first content token (includes thinking phase; Glimmer writes whole thinking before any content).
- **% of window** = completion_tokens ÷ available tokens (Glimmer 200,433; Qwen4 200,565).
- All 4 runs: `http_status=200`, `finish_reason=stop`, no truncation, no cap reached.

## Server-side engine metrics (from serve logs)

| # | Run | Prompt read (`pp`) | Engine tg | Draft acc | Mean draft len | Expert cache hit | PCIe routed | Engine TTFT | Reasoning chars | Content chars |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Glimmer xhigh s42 | 263 tok, 0 cached, 1.2 s | 43973 @ 19.3 t/s | – (spec 0) | – | – | – | 1.3 s | 102128 | 49275 |
| 2 | Qwen4 xhigh s43 | 131 tok, 0 cached, 0.4 s | 31932 @ 96.9 t/s | 64% | 3.0 | 87.6% | 0.0% | 0.4 s | 37170 | 53521 |
| 3 | Glimmer xhigh s44 | 263 tok, 0 cached, 1.2 s | 36560 @ 19.4 t/s | – (spec 0) | – | – | – | 1.3 s | 73165 | 49734 |
| 4 | Qwen4 xhigh s45 | 131 tok, 0 cached, 0.4 s | 73260 @ 102.7 t/s | 69% | 3.2 | 87.1% | 0.0% | 0.4 s | 95241 | 101613 |

Server `s1 done` lines (verbatim):
- G L1: `pp=263/0c 1.2s  tg=43973 19.3t/s  ttft=1.3s  end=stop`
- Q L1: `pp=131/0c 0.4s  tg=31932 96.9t/s  acc=64% dl=3.0  ttft=0.4s  end=stop  hit=87.6%  pcie=0.0%`
- G L2: `pp=263/0c 1.2s  tg=36560 19.4t/s  ttft=1.3s  end=stop`
- Q L2: `pp=131/0c 0.4s  tg=73260 102.7t/s  acc=69% dl=3.2  ttft=0.4s  end=stop  hit=87.1%  pcie=0.0%`

## Totals

| Phase | Runs | Sum of run elapsed |
|---|---:|---:|
| Glimmer xhigh (2 runs) | 2 | 4168.8 s (69.5 min) |
| Qwen4 xhigh (2 runs) | 2 | 1062.7 s (17.7 min) |
| **Sweep total wall clock** (15:59:20 → 17:26:44) | 4 | **5244 s (87 min 24 s)** |

## Observations

- **Qwen4 xhigh decode is ~5× faster than Glimmer xhigh** (96.9–102.7 vs 19.3–19.4 tok/s), with DFlash2 acceptance 64–69%, mean draft length 3.0–3.2, expert cache hit ~87%, PCIe expert routing 0.0%.
- **Glimmer xhigh is slow but steady** at ~19.3–19.4 tok/s; most of its wall time is thinking (975 s / 1369 s before first content char) and its answers are compact: 48.8–49.8 KB HTML, 17.4–17.6k answer tokens, very consistent across seeds.
- **Qwen4 `xhigh` varies widely by seed at temp 1.0**: L1 used 31.9k tokens / 5.7 min; L2 used 73.3k tokens / 12.1 min (30.1k reasoning) and produced a 101.6k-char content stream (50.6 KB extracted HTML). Both still only ~16–37% of the unlimited window.
- **No run hit any limit** — not `max_tokens` (whole remaining context available) and not a thinking budget (explicitly disabled). Every run finished with `end=stop`.
- **Output size**: all four HTMLs are ~48.8–52.2 KB, larger than Flappy Bird's ~21–24 KB (same models) — the roguelike prompt is a much bigger build.
- Both models were loaded fresh per phase (Glimmer 2 loads, Qwen4 2 loads); load/swap overhead (~2–7 s each) is not included in run elapsed.
- Reports per run: `report-<run>.txt` in this folder. HTML files: `dz_<model>_<effort>_<loop>_s<seed>.html`.

---

# Qualitative evaluation of the generated code

Method: each HTML was read end-to-end by an independent static reviewer (4 reviewers, one file each), plus automated checks and a **headless runtime harness** (Node `vm` with DOM/canvas stubs): run 5 frames on the menu, simulate a click, invoke the game's start function, then run 600 frames (~10 s of game time) with W+D held, probing state and recording any thrown exception. **Artifacts were never modified** — the headless run reads the downloaded files as-is; local SHA-256 hashes match the untouched originals on the bench host byte-for-byte for all four HTMLs. Line numbers refer to lines in the full HTML file. This is still not a real browser: the canvas is a stub, so "no exception" means the draw/update path executes, not that pixels were inspected; the black screen was identified by the exception thrown on the very first menu frame.

Automated checks (all 4 files): JS parses cleanly (`node --check`, exit 0 on extracted script); **0 external URL/CDN/import/fetch/XHR/WebSocket references**; single `<script>` + single `<style>` block; `localStorage` get+set present; `AudioContext`/`requestAnimationFrame` present; no `eval`.

### Runtime check results (unmodified files, headless harness)

| File | Menu frames | Start/play | 10 s gameplay (W+D held) | Verdict |
|---|---|---|---|---|
| `dz_glimmer_xhigh_l1_s42.html` | no error | `startRun()` OK → `gameState='playing'`, 9 rooms, 14 enemies | no error; player moved (1360,1072 → 1456,1009), hp 100 | **Runs** |
| `dz_glimmer_xhigh_l2_s44.html` | no error | `startGame()` OK → `state='playing'`, 6 rooms, 12 enemies | no error; player moved (816,816 → 914,686), hp 100→36 (enemies/traps hit an idle bot) | **Runs** |
| `dz_qwen4_xhigh_l1_s43.html` | no error | `newRun()` / click OK → `state='play'`, 8 rooms, 20 enemies, **`doors=0`** | no error; player moved inside start room only (371,2655 → 721,2319); doors array stays empty | **Runs, but sealed in start room** |
| `dz_qwen4_xhigh_l2_s45.html` | **`ReferenceError: renderMenu is not defined`** (L697) on frame 1 | click sets `state='play'`, then **`TypeError` in `drawTiles`** (L723: `G.map.tiles` undefined) | **`TypeError` in `solidAt`** (L311); player never moves (500,300 constant) | **Dead — black screen** |

## Scorecard

| Criterion | Glimmer L1 s42 (371 JS lines) | Glimmer L2 s44 (744 JS lines) | Qwen4 L1 s43 (1,383 JS lines) | Qwen4 L2 s45 (1,173 JS lines) |
|---|---|---|---|---|
| Requirements covered | All; weapon upgrade tier logic buggy | All | On paper all; in practice broken | On paper all; in practice broken |
| **Runs at all?** | **Yes** (clean 10 s headless run) | **Yes** (clean 10 s headless run) | **Yes** (renders/updates; no doors spawned) | **No — black screen** — frame 1 throws `renderMenu is not defined` (L697) |
| **Playable past floor 1?** | **Yes** | **Yes** | **No** — `doors=0`, walls enclose every room (L226–236, L267) | **No** — 3 independent showstoppers (menu crash, tile-map crash, door lock) |
| Code organization | Good, high feature density; some long one-liners, global state | Good, banner sections, small functions; copy-pasted wall-move code | Good architecture/data tables; dead code artifacts & undefined fns in geometry | Fragmented; leftover generation artifacts (duplicate `M_offX0` L1044/1046, top-level `G.map=null` L1045, unused `bindMapOffsets`) |
| Robustness | 3 concrete bugs (weapon downgrade, best-floor save at load, boss instant aggro) | 1 real logic bug (pierce multi-hit) + spawn/edge cases | Showstopper data-loss bug + broken chests/lock/best-floor | **Multi-layer fatal**: wrong function name, missing `G.map.tiles`/`tint`, door lock, dead boss charge |
| Polish / feel (code-visible) | High: juice, audio cues, minimap, cards, boss bar | High: 10 weapons w/ specials, 18 upgrades, particles, SFX | Very high presentation layer; unreachable in play | Presentation code exists but the game never draws a frame |
| **Overall grade** | **B** | **A−** | **D** | **F** |

**Ranking: Glimmer L2 (A−) > Glimmer L1 (B) > Qwen4 L1 (D) > Qwen4 L2 (F).**

## Per-file findings

### Glimmer L1 — `dz_glimmer_xhigh_l1_s42.html` — Grade B
- **Met:** title, top-down roguelike (56×42 tile grid, camera, minimap), WASD+arrows, mouse aim, click attack, procedural 8–10 rooms + L-corridors, 6 enemy kinds, chests/gold/XP gems, health pickups, traps, boss every 5th floor (radial/summon/charge), health+XP, 3-card level-up choices (11 stat upgrades + weapon candidate), death→restart, `dungeonZeroBestFloor` in localStorage, single file. Feels complete: hit flash, knockback, damage numbers, crits, dash with i-frames, XP magnet, boss bar, death stats, 13 synthesized sound cues.
- **Bugs:** weapon upgrade can *downgrade* — at tier 5 the `tier>=5` filter (L233) is empty and the fallback offers any tier 1–4 weapon (same path for chests L338); `saveBest()` called from `generateFloor(1)` at page load (L228/L448) writes best floor 1 before play; boss `aggro:9999` (L131) exceeds map diagonal so the boss wakes on floor entry (L300); unguarded `localStorage` (L135/L145) throws at load if storage blocked, killing the Start button; big enemies (brute r=19, boss r=30) can't fit 1-tile corridors (no pathfinding); cultists shoot through walls within 420 px (L304); doors are only tinted floor tiles (L158–160) — never lock or animate.
- **Thin spots/dead code:** unused `pts` in `connectRooms` (L166–168); boss template hp/dmg always overwritten (L187); keys/mouse not reset on focus loss; effects freeze during level-up; traps/pickups can overlap; no telegraphs, no reroll on weapon offers; difficulty is flat HP×1.22/floor.
- **Runtime check:** `startRun()` → playing; 600 frames with W+D: no exceptions, player moves, 14 enemies, 9 rooms.
- **Verdict:** strong, feature-complete one-shot with real feel; held back by a handful of concrete logic bugs.

### Glimmer L2 — `dz_glimmer_xhigh_l2_s44.html` — Grade A−
- **Met:** all requirements; 54×40 tile map, 10 weapons with specials (burn/slow/explosive/pierce/lifesteal), 18 upgrades in 3-card selection (keys 1/2/3 or click), 6 enemy types, boss every 3rd floor (radial/summon/charge), spike/flame traps (proximity-triggered), chests+gold, hearts, health/XP, death→restart, best floor in localStorage, synth SFX, minimap, dash with trail+i-frames, screen shake, torch glow, pulsing low-HP vignette, stat-rich death screen. Playable and cohesive.
- **Bugs:** **pierce is broken** (L500–504): after a pierce hit the projectile survives but doesn't skip the already-hit enemy, so it re-hits the same enemy every frame until `pierceLeft` runs out (Void Cannon/Piercing Rounds become multi-hit on one target); traps can spawn on the start-room spawn tile (L398 iterates all rooms incl. `startRoom`; L400 excludes it for hearts) → possible instant 12–15 damage; no enemy pathfinding/LOS — ranged enemies fire through walls (L477+); enemy separation only resolves x (vertical stacking); stale "DEFEAT THE BOSS" HUD after boss dies (L661); boss minions/drops can spawn in walls (L456); no `blur` handler → stuck keys on alt-tab; cards (730 px) overflow narrow windows; per-gem `ceil` inflates XP; `special:'lightning'` declared (L117) but never used.
- **Thin spots:** gold is score-only; upgrades unbounded (no caps); traps invisible until triggered; no weapon choice/pickup comparison; no LOS makes ranged AI look dumb.
- **Runtime check:** `startGame()` → playing; 600 frames with W+D: no exceptions, player moves, 6 rooms, 12 enemies, took damage while idle.
- **Verdict:** the best of the four — complete, genuinely playable, polished; deduction mainly for the pierce bug and shallow enemy navigation.

### Qwen4 L1 — `dz_qwen4_xhigh_l1_s43.html` — Grade D
- **Showstopper (verified):** `linkCells` (L222–231) writes `u/d/l/r` flags onto **map cells**, but the room objects built at L199–212 never copy them. `buildGeometry` (L236) reads `room.u/d/l/r` → all false → every room gets solid walls, `doors` stays empty; the player is sealed in the start room from frame 1. L240–243 (inside the never-true branch) also call undefined `addSplitWall`/`splitWallH`, which would throw if links had worked. Even if reachable, the door-lock rule `d.open = d.a.cleared && d.b.cleared` (L581) deadlocks (unvisited rooms are uncleared), and right-side doors are placed at room centre (L267).
- **Other bugs/artifacts:** chest pickup skipped by `if(pk.type==='chest') continue` (L724) with `opened` never set; enemy-free rooms auto-"cleared" on frame 1 (L613–620), spawning remote loot; `nextFloor` updates `bestFloor` before death (L554) so the new-best banner (L515) rarely fires; transition callback fires even if state became `dead` (L569); menu hides the OS cursor but draw returns before `drawCursor` (L831) → invisible pointer; boss aggro 460 < room diagonal (~507) → corner cheesing; empty loop in `nearDoor` (L346), dead wrong `aim` (L416), never-reset `pendingLevels`/`trans`/`shake`/`keys` on restart.
- **Strengths:** compact, readable 1,398-line single file with clean data tables (`WEAPONS`/`ETYPES`/`UPGRADES`), generic circle-rect collision (L369–392), dt clamp, and a genuinely polished feel layer visible in code: radial torch lighting with flicker (L1130–1150), vignette/hurt flash (L1152–1161), screen shake, particles, toasts, boss bar/compass, cards, synthesized SFX, death screen, varied enemy behaviours and telegraphed boss attacks — none reachable as shipped.
- **Runtime check:** renders and updates without exceptions; `newRun()` → `state='play'`, 8 rooms, 20 enemies, **`doors` length 0**; player can move inside the start room only (371,2655 → 721,2319) — confirms the sealed-start-room diagnosis empirically.
- **Verdict:** impressive architecture and presentation wrapped around a broken core: room connectivity data is discarded between generation and geometry, so the dungeon does not exist in playable form.

### Qwen4 L2 — `dz_qwen4_xhigh_l2_s45.html` — Grade F (completely unplayable — black screen)
- **Showstopper 1 — black screen (verified in headless run):** `render()` at L697 calls **`renderMenu()`**, but no such function exists — the menu function is **`drawMenu()`** (L1129). The very first animation frame throws `ReferenceError: renderMenu is not defined` before any drawing happens; `frame()` has already re-queued itself (L1171), so the same throw repeats every frame and the canvas stays black forever. (Confirmed: `ReferenceError: renderMenu is not defined` on menu frame 0 in the harness.)
- **Showstopper 2 — tile map missing from `G.map`:** `genFloor()` ends with `G.map={tw,th,offX,offY}` (L240) while the tile arrays live on `G.tiles`/`G.tint`. Yet `drawTiles` (L723, L726, L730, L734) and `solidAt` (L311) read `M.tiles[...]` / `M.tint[...]`. So even if the menu crash were fixed, the first play frame throws `TypeError: Cannot read properties of undefined` in `drawTiles` and then in `solidAt` during `update()` (both reproduced in the harness; player position never changes: 500,300). Related debris: a stray top-level `G.map=null;` (L1045) right before a duplicate `M_offX0()` (L1044/L1046), and `bindMapOffsets()` (L1048) which is never called.
- **Showstopper 3 — door lock (latent, if 1+2 were fixed):** `updDoors` (L686): `lock = (P.room===d.a||P.room===d.b) && (aliveIn(d.a)||aliveIn(d.b))`. The entry room has no enemies while every adjacent room is populated (L271–283), and door tiles are solid while `d.closed` (L313), so every exit locks on the first update; the "player on door tile" escape (L688) can't trigger because tiles are solid before entry. A cleared room also re-locks doors toward uncleared rooms.
- **Other bugs (static):** `moveCircle` (L325–329) returns early on an X block, skipping Y → diagonal wall-sliding broken and vertical door bumps never fire (`bx===2` unreachable at L493); Warden's charge deals no displacement — velocity is only set in the telegraph branch, the `charge` branch (L600–604) returns `{0,0}`; `startRun` never clears `G.desc` (L529–531) → dying mid stair-fade then restarting can skip floor 1; unguarded localStorage (L139/L158/L429); boss kills never set `room.cleared` (L389–395) so the minimap "B" persists; bosses skip the leash check (L552) → kiteable; enemy separation pushes bodies into walls (L583–585); `G.pending` not reset on restart; held mouse keeps firing after keyboard-picked upgrades (L84–86/L503); HUD rate omits `rateMul` (L1008); card hover transform scales around the wrong pivot (L1074–1076).
- **Strengths (not creditable at runtime):** the source contains a rich presentation layer — torch/player light punch-outs, particles, damage numbers, screen shake, boss hitstop, procedural audio, HUD, minimap, toasts, level-up cards, death stats, 5 weapons, 6+ enemy types with two bosses (Warden/Queen), wind-up trap telegraphs, spitter kiting, queen enrage — but none of it is ever shown because the game throws on its first frame.
- **Verdict:** **F.** The deliverable opens to a black screen: the first animation frame calls a non-existent `renderMenu()`, the map object is missing the tile arrays the renderer/collision need, and the door-lock predicate would seal the player in the start room even if those were fixed. This is the only one of the four files that does not run at all.

## Cross-cutting observations

- **Inverse of the Flappy Bird pattern ("bigger output = better"):** the two Qwen4 runs produced the longest, most feature-dense code (1,173–1,383 JS lines, radial lighting, boss variants, more enemy behaviours) yet neither is playable: Qwen4 L1 silently builds solid walls with zero doors (sealed start room), Qwen4 L2 throws on its first frame (black screen) and then crashes in `drawTiles`/`solidAt` because `G.map` lacks the tile arrays. The two Glimmer runs produced shorter, tighter code (371/744 JS lines) that actually runs cleanly in the headless harness and only carries secondary logic bugs (L1: weapon downgrade, saveBest-at-load, boss aggro; L2: pierce multi-hit, trap-on-spawn).
- **Runtime check catches what static reading missed:** the Qwen4 L2 reviewer assumed `drawMenu` was the called function and graded it C; the frame-level harness showed the menu call is actually `renderMenu` (undefined) → black screen → **F**. Likewise, the harness confirmed Qwen4 L1's `doors=0` sealed room and that the two Glimmer files execute 600 frames of gameplay without exceptions.
- **Model-agnostic weaknesses (all four):** no enemy pathfinding or line-of-sight (ranged enemies shoot through walls; big bodies snag in 1-tile corridors); `localStorage` never wrapped in try/catch; restart paths don't fully reset input/timers/pending state; doors in Glimmer are cosmetic tinted tiles while Qwen4's door logic/code is the fatal part; magic numbers everywhere; all state is global mutable variables; no devicePixelRatio scaling or touch input.
- **What all four got right (in source):** single self-contained file with zero network/external references; real procedural floor generation; all requested systems exist in code (WASD+mouse+click, rooms, enemies, treasure, health pickups, traps, bosses, weapons, health/XP, randomized level-up cards, death/restart, localStorage best floor); synthesized WebAudio SFX; genuine juice (particles, damage numbers, screen shake, hurt flash, HUD, minimap).
- **Caveat:** the headless harness is not a real browser — the canvas is a stub, so it verifies execution (and catches the menu/`drawTiles`/`solidAt` exceptions and the missing doors) but not rendered pixels, audio autoplay policy, or feel. The Qwen4 L2 black screen was reported by the user and reproduced mechanically here (`ReferenceError: renderMenu is not defined`, frame 1). All four HTML files were evaluated unmodified (SHA-256 verified identical to the originals on the bench host).
