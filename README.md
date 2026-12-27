# 12GB RTX 3060 Sakto Basalt-Ampere Benchmarks

Benchmark results and generated artifacts from one-shot code generation runs
using **Muse-Glimmer-1.5-30B** (STQ 2.50bpw) and **Qwen4-35B-A3B** (UD-Q4_K_M)
on an RTX 3060 12GB (sm_86, Ampere) with 200,704 token context.

## What this benchmark is

The idea: give a model a single prompt and have it generate a complete, playable
HTML5 game in one shot. No follow-up, no repair loop, no harness feedback.
Then measure not just speed and token counts, but whether the thing actually
runs, whether it's playable, and how it feels. Speed and context numbers are
easy to get. Whether the generated code is any good is the part that matters.

Two games were used as the benchmark tasks: **Dungeon Zero** (a roguelike
dungeon crawler) and **Flappy Bird** (the classic). Each was generated at
200k context with no output cap and no thinking budget. All artifacts are
included unmodified so you can run them yourself.


## Play the artifacts

Every HTML file in this repo is a complete, self-contained, playable game.
No build step, no dependencies, no server. Just download any .html file and
open it in a browser. They all run offline.

- dungeon-zero/dz_glimmer_xhigh_l1_s42.html — runs clean, 9 rooms, 14 enemies
- dungeon-zero/dz_glimmer_xhigh_l2_s44.html — runs clean, 6 rooms, 12 enemies
- dungeon-zero/dz_qwen4_xhigh_l1_s43.html — renders but sealed start room (no doors)
- dungeon-zero/dz_qwen4_xhigh_l2_s45.html — black screen (does not run)
- lappy-bird/*.html — 7 of 8 run clean end to end (Glimmer low crashes at first pipe)

All of them, forda free. Download, open, play.
## Dungeon Zero prompt

> Build a complete single-file HTML5 canvas game in index.html called DUNGEON ZERO.
> Requirements: top-down roguelike dungeon crawler; WASD movement; mouse aims;
> click attacks; procedurally generated rooms connected by doors; enemies,
> treasure, health pickups, traps, and bosses; random weapon upgrades; health
> and XP system; leveling gives randomized upgrade choices; death restarts the
> run; best floor saved in localStorage. Everything in one index.html, no
> external files or network. Make it polished, replayable, and satisfying.

(Prompt from [thecarsonford-dotcom/deadgrid](https://github.com/thecarsonford-dotcom/deadgrid),
licensed Apache 2.0.)

## Hardware

| Component | Spec |
|---|---|
| GPU | RTX 3060 12GB (360 GB/s, sm_86) |
| CPU | i7-13650HX (AVX2) |
| RAM | 48 GB |
| OS | Ubuntu 26.04 |
| CUDA | 13.1 (driver 595) |
| Engine | basalt fork (giocom/basalt-3060X2 @ d77b99b) + sm_86 STQ prompt patch |

## Dungeon Zero (roguelike one-shot, 200k context, no output limit)

4 runs: Glimmer xhigh (2 seeds) vs Qwen4 xhigh (2 seeds). All single-file
HTML5 canvas roguelikes generated in one shot.

### Glimmer xhigh L1 (Grade: B)

Menu screen:
![Dungeon Zero - Glimmer xhigh L1 (menu)](images/dz_glimmer_l1.png)

After pressing play:
![Dungeon Zero - Glimmer xhigh L1 (in game)](images/dz_glimmer_l1_play.png)

Runs clean. 9 rooms, 14 enemies, player moves, hp 100. Weapons, 11 upgrades,
boss every 5th floor, synthesized SFX. Held back by weapon downgrade bug and
boss instant aggro.

### Qwen4 xhigh L1 (Grade: D)

Menu screen:
![Dungeon Zero - Qwen4 xhigh L1 (menu)](images/dz_qwen4_l1.png)

After pressing play:
![Dungeon Zero - Qwen4 xhigh L1 (in game)](images/dz_qwen4_l1_play.png)

Renders fine and looks impressive (radial lighting, boss variants, 1,383 JS lines).
But the dungeon has zero doors. linkCells writes connectivity flags onto map
cells, but the room objects never copy them, so buildGeometry reads all-false
and seals every room. You can move around the start room but can never leave.

| Run | Grade | Elapsed | Key issue |
|---|---|---|---|
| Glimmer xhigh L1 (s42) | B | 2279.7s (38.0 min) | Weapon upgrade can downgrade; boss instant aggro |
| Glimmer xhigh L2 (s44) | A- | 1889.1s (31.5 min) | Pierce multi-hit bug; trap-on-spawn edge case |
| Qwen4 xhigh L1 (s43) | D | 339.5s (5.7 min) | Renders but sealed start room (doors=0) |
| Qwen4 xhigh L2 (s45) | F | 723.2s (12.1 min) | Black screen (renderMenu undefined, missing tile arrays) |

See dungeon-zero/DUNGEON-ZERO-200K-SUMMARY.md for full qualitative review.

## Flappy Bird (8 runs, 200k context, Loop 1)
### Flappy Bird prompt

> Build a complete, polished, playable Flappy Bird clone in a single
> self-contained HTML file. Hard requirements: One file only: HTML + CSS +
> vanilla JavaScript, no external libraries, CDNs, images, fonts, or audio
> files. HTML5 Canvas game with a bird that responds to Space, ArrowUp, mouse
> click, and touch. Gravity, flap impulse, rotation animation, scrolling green
> pipes with random gap positions, ground and ceiling collision, pipe collision.
> Score displayed in-canvas, best score persisted in localStorage, start
> screen, game-over screen, instant restart. Procedurally drawn visuals (bird,
> pipes, clouds/parallax, ground), smooth 60fps requestAnimationFrame loop
> with delta-time handling. Difficulty ramps slightly with score; hit
> feedback/screen shake is a nice touch. Responsive layout that fits desktop
> and mobile browsers. Return ONLY the full HTML file.


Effort sweep: Glimmer (xhigh/high/medium/low) + Qwen4 (xhigh/high/low/off).

### Glimmer xhigh (Grade: A-)

![Flappy Bird - Glimmer xhigh](images/flappy_glimmer_xhigh.png)

Clean, polished, runs end to end. Particles, screen shake, synth audio,
parallax hills. Pixel-fixed pipe spacing gets unfair at high scores.

### Qwen4 off (Grade: B+)

![Flappy Bird - Qwen4 off (reasoning disabled)](images/flappy_qwen4_off.png)

Geometry-exact collision, best procedural art in the set, exact hitboxes.
Mislabeled two-tap restart and unguarded localStorage.

It's so weird to me that thinking off has it be so nice looking. I'm really
not sure why this is, but maybe its just cause n is 1. Skill issue in terms
of understanding on my part haha.

| Run | Grade | Elapsed |
|---|---|---|
| Glimmer xhigh (s42) | A- | 1228.0s (20.5 min) |
| Glimmer high (s43) | A- | 940.3s (15.7 min) |
| Glimmer medium (s44) | B+ | 489.7s (8.2 min) |
| Glimmer low (s45) | F (crashes at first pipe: capH scope error) | 378.7s (6.3 min) |
| Qwen4 xhigh (s46) | A- | 60.5s (1.0 min) |
| Qwen4 high (s47) | B | 62.1s (1.0 min) |
| Qwen4 low (s48) | B+ | 34.8s (0.6 min) |
| Qwen4 off (s49) | B+ | 55.8s (0.9 min) |

See lappy-bird/FLAPPY-BIRD-200K-LOOP1-BENCHMARK.md for full qualitative
review including headless runtime check results.

## Speeds

| Model | Decode (tok/s) | Elapsed (per run) | Context | Spec |
|---|---|---|---|---|
| Glimmer 1.5 30B STQ 2.50bpw | 19.3-19.7 | ~31-38 min | 200k | 0 |
| Qwen4-35B-A3B UD-Q4_K_M | 97.0-128.0 | ~5.7-12.1 min | 200k | DFlash2 spec 8 |


Total wall clock: Dungeon Zero 87 min 24s (5244s), Flappy Bird 54 min 53s (3293s).
All runs finished with finish_reason=stop, no truncation, no cap reached.
## Inference engine

Custom basalt fork with sm_86 STQ prompt fix:
https://github.com/Githubber105/basalt-3060X2


## Note on the grades

This benchmark was mostly about **speed and context handling** under a **0-shot**
one-prompt setup. Every artifact was generated from a single prompt with no
follow-up, no repair loop, and no harness feedback. Most of the bugs found
(including the showstoppers) would likely be fixed with one additional prompt,
a self-repair loop, or a better generation harness. The grades reflect raw
one-shot output quality, not what these models are capable of with iteration.


## Prompt credits

The Dungeon Zero prompt is from
[thecarsonford-dotcom/deadgrid](https://github.com/thecarsonford-dotcom/deadgrid)
(docs/20-single-file-html5-game-prompts.md, prompt #8 "DUNGEON ZERO"),
licensed under Apache 2.0. Used as-is for benchmarking.

The Flappy Bird prompt is a standard one-shot game prompt used across the
local LLM benchmarking community.

## License

MIT. See LICENSE file.
