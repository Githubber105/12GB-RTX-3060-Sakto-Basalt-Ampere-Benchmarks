# Flappy Bird one-shot — 200k context — Loop 1 benchmark

[model used: opencode/deepseek-v4.1-flash-free]

- **Date:** 2026-12-27, 14:58–15:53 local (Loop 1 complete; Loop 2 was cancelled by user)
- **Machine:** local bench host — RTX 3060 12 GB (sm_86), i7-13650HX, 45 GiB RAM; desktop session logged out (41 MiB baseline GPU)
- **Context:** 200,704 tokens, int8 KV cache
- **Prompt:** Flappy Bird one-shot (same prompt file for all runs → 352 Glimmer tokens / 228–229 Qwen4 tokens)
- **Per-request output cap:** `max_tokens = 40960`; server auto answer-reserve → thinking budget **30,720** tokens for Glimmer (30,704 when prompt is 229 tokens). No run came close to either limit.
- **Sampling:** temperature 1.0, top_p 0.95, distinct seed per run
- **Loop order:** Glimmer xhigh → high → medium → low, then Qwen4 xhigh → high → low → off

## Models & configs

| | Glimmer | Qwen4 |
|---|---|---|
| Model / quant | Muse-Glimmer-1.5-30B-STQ-2.50bpw-Attn3.00 | Qwen4-35B-A3B-UD-Q4_K_M + DFlash2 drafter |
| Engine | basalt sm_86 fork, spec **0** | basalt sm_86 fork, DFlash2 **spec 8** |
| Load | 9.0 GiB VRAM in 3.1 s | 24.0 GiB (8.8 VRAM + 15.2 RAM) in 7.4 s; kv-resident 20480, prefill 8192, reserve 1024 MiB |
| Sampling extra | top_k 64 | top_k 20, min_p 0.0, presence_penalty 0.0, repetition_penalty 1.0 |
| Effort levels run | xhigh, high, medium, low (template strengths 512/256/32/8) | xhigh, high, low, off (`max`≡`xhigh`, `medium`≡`high` internally) |

## Client-measured results (Loop 1)

| # | Model | Effort | Seed | Window (local) | Elapsed (s) | Prompt tok | Completion tok | Reasoning tok | Answer tok | Decode tok/s | Total tok/s | TTFT first tok (s) | TTFT first answer (s) | Finish | HTML | HTML bytes |
|---|---|---|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|---:|
| 1 | Glimmer 1.5 30B | xhigh | 42 | 14:58:37–15:19:05 | 1227.96 | 352 | 23929 | 15923 | 8006 | 19.56 | 19.49 | 4.34 | 813.65 | stop | [flappy_glimmer_200k_xhigh_t1_s42.html](flappy_glimmer_200k_xhigh_t1_s42.html) | 22242 |
| 2 | Glimmer 1.5 30B | high | 43 | 15:19:45–15:35:25 | 940.28 | 352 | 17723 | 9555 | 8168 | 19.56 | 18.85 | 34.19 | 520.52 | stop | [flappy_glimmer_200k_high_t1_s43.html](flappy_glimmer_200k_high_t1_s43.html) | 23876 |
| 3 | Glimmer 1.5 30B | medium | 44 | 15:35:25–15:43:35 | 489.74 | 352 | 9601 | 1721 | 7880 | 19.67 | 19.60 | 1.54 | 88.41 | stop | [flappy_glimmer_200k_medium_t1_s44.html](flappy_glimmer_200k_medium_t1_s44.html) | 22410 |
| 4 | Glimmer 1.5 30B | low | 45 | 15:43:35–15:49:54 | 378.71 | 352 | 7433 | 33 | 7400 | 19.71 | 19.63 | 1.51 | 3.42 | stop | [flappy_glimmer_200k_low_t1_s45.html](flappy_glimmer_200k_low_t1_s45.html) | 20875 |
| 5 | Qwen4-35B-A3B | xhigh | 46 | 15:49:56–15:50:57 | 60.51 | 229 | 5935 | 214 | 5721 | 117.74 | 98.09 | 10.10 | 13.07 | stop | [flappy_qwen4_200k_xhigh_t1_s46.html](flappy_qwen4_200k_xhigh_t1_s46.html) | 15460 |
| 6 | Qwen4-35B-A3B | high | 47 | 15:50:57–15:51:59 | 62.09 | 228 | 7364 | 561 | 6803 | 119.61 | 118.61 | 0.52 | 7.77 | stop | [flappy_qwen4_200k_high_t1_s47.html](flappy_qwen4_200k_high_t1_s47.html) | 17366 |
| 7 | Qwen4-35B-A3B | low | 48 | 15:51:59–15:52:34 | 34.77 | 228 | 4231 | 12 | 4219 | 123.53 | 121.68 | 0.52 | 0.69 | stop | [flappy_qwen4_200k_low_t1_s48.html](flappy_qwen4_200k_low_t1_s48.html) | 11125 |
| 8 | Qwen4-35B-A3B | off | 49 | 15:52:34–15:53:30 | 55.80 | 229 | 7058 | 0 | 7058 | 127.70 | 126.49 | 0.53 | 0.53 | stop | [flappy_qwen4_200k_off_t1_s49.html](flappy_qwen4_200k_off_t1_s49.html) | 19440 |

Notes:
- **Decode tok/s** = completion tokens ÷ (last token time − first token time) as measured by the client.
- **Total tok/s** = completion tokens ÷ whole request elapsed (includes TTFT/thinking start).
- **Answer tok** = completion_tokens − reasoning_tokens (server usage details).
- **TTFT first tok** = first streamed token (reasoning or content); **TTFT first answer** = first content token, i.e. includes the whole thinking phase.
- All 8 runs: `http_status=200`, `finish_reason=stop`, no truncation.

## Server-side engine metrics (from serve logs)

| # | Run | Prompt read (`pp`) | Engine tg | Draft acc | Mean draft len | Expert cache hit | PCIe routed | Engine TTFT | Reasoning chars |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | Glimmer xhigh s42 | 352 tok, 0 cached, 1.2 s | 23929 @ 19.6 t/s | – (spec 0) | – | – | – | 1.3 s | 54658 |
| 2 | Glimmer high s43 | 352 tok, 0 cached, 1.3 s | 17723 @ 19.6 t/s | – (spec 0) | – | – | – | 31.9 s | 34617 |
| 3 | Glimmer medium s44 | 352 tok, 0 cached, 1.3 s | 9601 @ 19.7 t/s | – (spec 0) | – | – | – | 1.4 s | 7298 |
| 4 | Glimmer low s45 | 352 tok, 0 cached, 1.3 s | 7433 @ 19.7 t/s | – (spec 0) | – | – | – | 1.4 s | 158 |
| 5 | Qwen4 xhigh s46 | 229 tok, 0 cached, 0.4 s | 5935 @ 117.6 t/s | 70% | 4.3 | 86.8% | 0.0% | 0.5 s | 910 |
| 6 | Qwen4 high s47 | 228 tok, 0 cached, 0.4 s | 7364 @ 119.5 t/s | 72% | 4.4 | 87.0% | 0.0% | 0.5 s | 2042 |
| 7 | Qwen4 low s48 | 228 tok, 0 cached, 0.5 s | 4231 @ 123.3 t/s | 73% | 4.6 | 87.3% | 0.0% | 0.5 s | 51 |
| 8 | Qwen4 off s49 | 228 tok, 0 cached, 0.5 s | 7058 @ 127.6 t/s | 76% | 4.9 | 86.8% | 0.0% | 0.5 s | 0 |

Server `s1 done` lines (verbatim):
- G xhigh: `pp=352/0c 1.2s  tg=23929 19.6t/s  ttft=1.3s  end=stop`
- G high: `pp=352/0c 1.3s  tg=17723 19.6t/s  ttft=31.9s  end=stop`
- G medium: `pp=352/0c 1.3s  tg=9601 19.7t/s  ttft=1.4s  end=stop`
- G low: `pp=352/0c 1.3s  tg=7433 19.7t/s  ttft=1.4s  end=stop`
- Q xhigh: `pp=229/0c 0.4s  tg=5935 117.6t/s  acc=70% dl=4.3  ttft=0.5s  end=stop  hit=86.8%  pcie=0.0%`
- Q high: `pp=228/0c 0.4s  tg=7364 119.5t/s  acc=72% dl=4.4  ttft=0.5s  end=stop  hit=87.0%  pcie=0.0%`
- Q low: `pp=228/0c 0.5s  tg=4231 123.3t/s  acc=73% dl=4.6  ttft=0.5s  end=stop  hit=87.3%  pcie=0.0%`
- Q off: `pp=228/0c 0.5s  tg=7058 127.6t/s  acc=76% dl=4.9  ttft=0.5s  end=stop  hit=86.8%  pcie=0.0%`

## Totals

| Phase | Runs | Sum of run elapsed |
|---|---:|---:|
| Glimmer (xhigh/high/medium/low) | 4 | 3036.7 s (50.6 min) |
| Qwen4 (xhigh/high/low/off) | 4 | 213.2 s (3.6 min) |
| **Loop 1 total wall clock** (14:58:37 → 15:53:30) | 8 | **3293 s (54 min 53 s)** |

## Observations

- **Glimmer decode speed is flat** at 19.56–19.71 tok/s regardless of effort; effort only changes how many tokens it thinks. Thinking tokens drop sharply: xhigh 15,923 → high 9,555 → medium 1,721 → low 33, while the answer stays ~7.4–8.2k tokens.
- **Glimmer answer size is consistent** (HTML 20.9–23.9 KB); its wall time is dominated by thinking (813 s of xhigh's 1228 s elapsed was spent before the first content token).
- **Qwen4 + DFlash2 is ~6× faster in decode** (117.7–127.7 tok/s vs ~19.6), with draft acceptance 70–76%, mean draft length 4.3–4.9 tokens/window, ~87% expert cache hit, and 0% PCIe expert traffic.
- **Qwen4 thinking is short at these runs** (214/561/12/0 reasoning tokens); `high` (s47) thought more than `xhigh` (s46) — seed + temperature 1.0 variance, not a monotonic effort effect.
- Both servers were loaded once per phase and kept resident; total load time is not included in run elapsed.
- One outlier to note: Glimmer `high` s43 engine TTFT was 31.9 s (client first token 34.2 s) vs 1.3–1.5 s for the other Glimmer runs; cause not investigated.
- Loop-1 used the standard `max_tokens = 40960` request cap (no run hit it). The later Dungeon Zero runs use no output limit (`max_tokens=-1`, whole 200,704 ctx) and no thinking cap (`reasoning_budget_tokens=0`).

---

# Qualitative evaluation of the generated code

Method: each HTML was read end-to-end by an independent static reviewer (8 reviewers, one file each), plus automated checks and a **headless runtime harness** (Node `vm` with DOM/canvas stubs): 5 frames on the menu → Space keydown → 600 frames (~10 s) with a flap every 26 frames (one mouse click mid-run) → 240 frames with no input (die) → Space (restart) → 40 frames. The harness captured exceptions and the text drawn on the canvas per phase. **Artifacts were never modified** — the headless run reads the downloaded files as-is; local SHA-256 hashes match the untouched originals on the bench host byte-for-byte for all 8 HTMLs. This is not a real browser: the canvas is a stub (draw calls counted, no pixels inspected), so "no exception + expected texts drawn" means the menu/play/death/restart path executes, not that it looks right.

Automated checks (all 8 files): JS parses cleanly (`node --check`, exit 0 on extracted script); **0 external URL/CDN/import/fetch/XHR/WebSocket references**; single `<script>` + single `<style>` block; `localStorage` get+set present; `requestAnimationFrame` present.

## Runtime check results (unmodified files, headless harness)

| File | Menu | Start + 10 s gameplay (bot flaps) | Death → restart | Verdict |
|---|---|---|---|---|
| `flappy_glimmer_200k_xhigh_t1_s42.html` | draws "FLAPPY / B I R D / Tap, Click or press SPACE / ↑ to flap / START" | clean 600 f; state `ready→playing`; score "0" drawn; pipes spawn | death → `over`; "GAME OVER / SCORE / BEST / RESTART / Press SPACE or tap anywhere"; Space → `playing`, score 0 | **Runs** |
| `flappy_glimmer_200k_high_t1_s43.html` | draws "FLAPPY BIRD / Tap, click or press SPACE to fly / … / PRESS SPACE TO START" | clean 600 f; score "0" drawn | death → "GAME OVER / SCORE / BEST / SPACE / TAP TO RESTART"; Space → play | **Runs** |
| `flappy_glimmer_200k_medium_t1_s44.html` | draws "FLAPPY / BIRD / TAP, CLICK or press / SPACE / ↑ to flap / BEST SCORE: 0" | clean 600 f; "0" and "BEST 0" drawn | death → "GAME OVER / SCORE / BEST / PLAY AGAIN / Tap / Space to restart"; Space → play | **Runs** |
| `flappy_glimmer_200k_low_t1_s45.html` | draws "FLAPPY / BIRD / TAP / SPACE / BEST 0 / Get ready! / HOW TO PLAY …" | Space → play (score "0", "BEST 0"); **then `ReferenceError: capH is not defined` in `drawPipeBody` on the frame the first pipe spawns (~1.15 s / ~65 play frames in)** — and on every frame after | all later frames throw the same error (render stops after `drawBackground`); restart attempts still throw | **Dead — crashes at first pipe** |
| `flappy_qwen4_200k_xhigh_t1_s46.html` | draws "FLAPPY BIRD / Best: 0 / TAP / SPACE / CLICK" | clean 600 f; score "0" drawn | death → "GAME OVER / SCORE / BEST / TAP TO RESTART"; restart → READY screen then play on next tap | **Runs** |
| `flappy_qwen4_200k_high_t1_s47.html` | draws "FLAPPY BIRD / TAP / SPACE TO FLY / Best: 0 / Avoid the pipes!" | clean 600 f; score "0" drawn | death panel exists in code (`drawMedalPanel` incl. "GAME OVER" L468, "TAP TO RESTART" L574); harness bot died mid-play and a periodic Space press restarted it to the START screen (state START captured in the idle phase); restart → play, score 0 | **Runs** |
| `flappy_qwen4_200k_low_t1_s48.html` | draws "FLAPPY BIRD / Tap / Click / Space / to flap! / Best: 0 / ▶ START" | clean 600 f; score "0" drawn | death → "GAME OVER / Score / 0 / Best / TAP TO RESTART"; restart → play | **Runs** |
| `flappy_qwen4_200k_off_t1_s49.html` | draws "Flappy Bird / Tap or Press Space" | clean 600 f; score "0" drawn | death → "Game Over / Score / Best / Tap to Restart"; restart → play | **Runs** |

Feature grep notes: synthesized audio (WebAudio) present in 3/8 (Glimmer xhigh, high, medium) and absent in 5/8 (Glimmer low + all Qwen4) — sound was not a prompt requirement. `try/catch` around `localStorage` present in Glimmer xhigh/high/medium, absent in Glimmer low and all four Qwen4 files. `devicePixelRatio` used in Glimmer xhigh/high and Qwen4 xhigh/high/low, absent in Glimmer medium/low and Qwen4 off.

## Scorecard

| Criterion | G xhigh s42 | G high s43 | G medium s44 | G low s45 | Q xhigh s46 | Q high s47 | Q low s48 | Q off s49 |
|---|---|---|---|---|---|---|---|---|
| Requirements met | All | All | All | Most in code, but pipes crash | All; restart needs 2 taps | All; restart needs 2 taps | All; restart gated 0.5 s | All; restart needs 2 taps |
| Runs in headless harness | **Yes** | **Yes** | **Yes** | **No — crash at first pipe** | **Yes** | **Yes** | **Yes** | **Yes** |
| Code organization | Strong, sectioned, guarded storage/audio | Strong, strict IIFE, guarded, clean | Strong, strict IIFE, clean; touch double-fire | Clean structure but scope bug | Clean strict IIFE, named constants | Clean IIFE, shared draw helpers | Clean IIFE, compact & readable | Strong, sectioned, geometry-exact collision |
| Main flaws | pixel-fixed spacing; cap art > hitbox | overlay prompt overlap; blink vs 500 ms gate | CSS squash/blur, no DPR; touch double-fire | **`capH` block-scope ReferenceError**; no DPR | shared mutable `gapSize` warps live pipes; unguarded storage | 0.55 s + two-tap restart; unguarded storage | unguarded storage; DPR blur; 0.5 s gate | two-tap restart; unguarded storage; no DPR |
| Polish / feel (code-visible) | High: particles, shake, flash, synth audio, parallax | High: feathers/dust, medals, shake, flash, tones | High: 32-particle burst, medals, tones, pop | Good art code, but unreachable past 1.15 s | High: shake, flash, bounce death, hills | High: medal panel, shake, flash, strong art | Good art, shake, minimal juice, no audio | Very good procedural art, shake, flash |
| **Grade** | **A−** | **A−** | **B+** | **F** | **A−** | **B** | **B+** | **B+** |

**Ranking: Glimmer xhigh (A−) = Glimmer high (A−) = Qwen4 xhigh (A−) > Glimmer medium (B+) = Qwen4 low (B+) = Qwen4 off (B+) > Qwen4 high (B) > Glimmer low (F).**

## Per-file findings

### Glimmer xhigh — `flappy_glimmer_200k_xhigh_t1_s42.html` — Grade A−
- **Met:** single file/no externals, Canvas, Space/ArrowUp/pointer (mouse+touch via `pointerdown`, `e.repeat` guarded), gravity 1900/flap −560/rotation lerp, pipes with random clamped gaps and gradient art, non-lethal ceiling clamp + lethal ground + pipe AABB, in-canvas score with pop, best in `localStorage` **with try/catch read+write** (L84, L101–103), start/game-over screens, restart gated 350 ms, procedural bird/pipes/sun/clouds/parallax hills/ground, rAF with dt clamped to 1/30, speed+gap ramp capped, shake+flash+18-particle burst+synth audio, responsive CSS `min()` + capped DPR.
- **Flaws:** pipe spacing fixed in px (`W−275`, L323) so interval shrinks 1.30 s→0.81 s at speed cap while gap narrows to 136 px, and consecutive gap centres can differ ~300 px → late game feels unfair; pipe caps drawn 4 px wider than the hitbox (L496–497 vs L265); after death pipes are skipped so the bird falls through the bottom pipe (L299–309); DPR computed once (L76); Pointer Events only (no fallback).
- **Verdict:** complete, polished, correct, with real juice and no runtime errors; only fairness tuning and minor visual/hitbox mismatches.

### Glimmer high — `flappy_glimmer_200k_high_t1_s43.html` — Grade A−
- **Met:** all hard requirements; `pointerdown` covers mouse+touch (no `mousedown` string needed); `e.repeat` guard; ceiling clamp non-lethal; pipe gap test; best in `localStorage` guarded; `visibilitychange` resyncs `last`; dt clamped [0, 1/30]; speed 200→285, gap 185→140 capped; `resize` handler + capped DPR; medals (10/20/30/40), NEW BEST badge, 18 feathers, flap dust, shake 16, flash 0.6, WebAudio tones, parallax cloud/hill layers.
- **Flaws:** restart prompt blinks from frame 1 but presses inside the 500 ms gate are silently ignored (L271); start-screen layout overlap — instruction panel ends y=508 (L663) while "PRESS SPACE TO START" sits at y=510 (L685); square AABB hitbox vs circle vs 6 px wider cap art (forgiving); dt cap 0.033 runs <30 fps devices in slow motion; pointer-only, no fallback; first WebAudio tone may be dropped while `resume()` pending; no mute.
- **Verdict:** the most polished Glimmer file — clean strict-mode IIFE, guarded storage/audio, strong procedural art and juice; only overlay UX and minor collision/tuning edge cases.

### Glimmer medium — `flappy_glimmer_200k_medium_t1_s44.html` — Grade B+
- **Met:** all hard requirements; physics 1550/−435, rotation, random gap pipes, ground/ceiling/pipe collision, in-canvas score, guarded `localStorage` read/write, start + game-over screens, restart (380 ms lockout — partial), procedural bird/pipes/sun/clouds/hills/ground, rAF with 33 ms dt cap, speed +2.6/point (+82) and gap 168→128, shake+flash+32-particle death burst+WebAudio tones, score pop, medals.
- **Flaws:** **touch double-fire** — `pointerdown` (L245) and `touchstart` (L246) both run `handleAction`, doubling flaps/tones per touch; responsive CSS (`width:100%; height:auto; max-height`) squashes the fixed 420×640 canvas on short viewports and has no DPR scaling or resize handler (L5, L31–45, L64); hitbox ignores 5 px cap overhang and unrotated bird box lets the nose clip visually (forgiving); "NEW BEST" fires on a tie because `best` updates before the `score >= best` check (L173, L620); taps during the 380 ms gate vanish; shake exposes a sky sliver (L442 vs L645).
- **Verdict:** complete, readable, attractive; mechanics and feedback hold up, but responsive handling and touch double-fire are real blemishes.

### Glimmer low — `flappy_glimmer_200k_low_t1_s45.html` — Grade F (crashes at first pipe)
- **Showstopper (verified in headless run):** `const capH = 30;` is declared inside `function drawPipe(p)` (L339), but `drawPipeBody(x, y, h, w, isTop)` (L345) references `capH` at L347, L349, L373, L376 and L384. Every call to `drawPipeBody` throws `ReferenceError: capH is not defined`. `pipeTimer` starts at 1.15 s (L141); the first pipe spawns at `x = W + 20` (L167, L623–625) and `render()` iterates all pipes with no culling (L683) → the first pipe draw fires ~1.15 s after starting, before the pipe even enters the screen. The harness reproduced this at play frame 65 (`errorAtFrame play-block@52 + 13`), and the error repeats every subsequent frame (rAF is queued before `render()`, L705–706, so updates keep running invisibly while each render aborts right after `drawBackground` — bird, ground, HUD, pipes never draw).
- **Requirements:** menu/art/physics/input/collision/score/localStorage/difficulty/restart are all implemented in code, but the pipe system and everything past 1.15 s of play is unreachable or invisible.
- **Other flaws:** unguarded `localStorage` (L83, L202) throws at boot if storage is blocked; three input handlers (`pointerdown`+`touchstart`+`mousedown`, L227–229) can multi-fire; CSS distortion (fixed `min-aspect` height 100vh with max-width 480, and portrait 100vw×100vh), no DPR; 0.45 s restart cooldown; "NEW BEST" tie bug (L200 vs L533); dead code: `wobble` (L171/L631), unused `drawHills` params (L285), no-op `groundX += 0` (L597), unreachable clamps (L128–129); no audio or particles.
- **Verdict:** **F.** Visually ambitious and cleanly sectioned, but a single block-scope error makes the core game unplayable ~1.15 s after every start; the only file in the set that does not run. (Interesting: this was the lowest-effort run — only 33 reasoning tokens.)

### Qwen4 xhigh — `flappy_qwen4_200k_xhigh_t1_s46.html` — Grade A−
- **Met:** all hard requirements; clean strict-mode IIFE, named constants, READY/PLAYING/GAMEOVER state machine; input Space/ArrowUp/mousedown/touchstart (+`preventDefault`); gravity 1500/flap −420/clamp/rotation lerp; random pipes with gradient bodies+caps; ceiling clamp, ground kill, radius-vs-rect collision; in-canvas score; best in localStorage (unguarded); start + game-over screens; restart → READY (needs 2 taps — partial); procedural bird, pipes, clouds, hills, ground; rAF dt clamped 0.05; ramp of speed/gap/spacing capped; shake + white flash + death bounce; responsive `min()` scaling + capped DPR.
- **Flaws:** **shared mutable `gapSize`** — pipes store `{x, top, scored}` (L117) but drawing (L288) and collision (L237) read the current global `gapSize`; when `difficulty()` shrinks it (L123) every live pipe (including the next) visually jumps and its hitbox shrinks mid-flight; `localStorage` unguarded (L77, L207) — a `setItem` throw inside `die()` skips the rAF re-schedule (L518) and freezes the game; "NEW!" shows on ties (L461); held Space auto-repeats; restart gate only ~0.22 s; bitmap is `W*dpr` regardless of CSS scale (blurry upscaled on 1× desktop); input only on canvas (letterbox dead zones).
- **Verdict:** complete, clean, well-tuned and juicy (shake, flash, bounce, wing animation, layered scenery) — one of the best; the mutable `gapSize` is a genuine gameplay bug.

### Qwen4 high — `flappy_qwen4_200k_high_t1_s47.html` — Grade B
- **Met:** all requirements in code; Space/ArrowUp + mousedown/touchstart, gravity 1350/flap −390, rotation lerp, random pipes, ground/ceiling/pipe collision, in-canvas score with `passed` flag, best in localStorage, start screen + **medal panel game-over screen** (drawMedalPanel L453–518 with "GAME OVER" L468, "TAP TO RESTART" L574), procedural bird/pipes/sky/sun/clouds/parallax hills/ground, rAF dt clamp 0.05, speed/gap/spacing ramp capped, shake 14 + flash 0.8 + X-eyes, responsive DPR-capped fit + resize listener.
- **Flaws:** **restart UX deviation** — taps in DEAD are ignored until `deadTimer > 0.55` (L150) and then `resetGame()` sets state START, not PLAY (L150–153), so "instant restart" costs a 0.55 s wait + a second tap; unguarded `localStorage` (L71, L137) → boot failure or frozen loop on throw; "NEW" badge on ties (L509); no `e.repeat` filter (holding Space auto-flaps); pipe cap art overhangs 5 px beyond the hitbox; mouse/touch only on canvas; dirt speckles use `groundX*0.5` while `groundX` wraps mod 24 (L361 vs L173) → 12 px jump each cycle; shake exposes cleared strips (L531–537); no audio/particles.
- **Verdict:** polished and well-organized with strong procedural art and a nice death sequence, held back by the two-tap delayed restart and storage crash risk.

### Qwen4 low — `flappy_qwen4_200k_low_t1_s48.html` — Grade B+
- **Met:** every requirement; Space/ArrowUp/mousedown/touchstart; gravity 1400/flap −380; rotation eased toward target; random pipes; circle-vs-AABB collision (L195–205); in-canvas score; localStorage best; start/game-over screens; restart (0.5 s gate — partial); procedural bird, clouds, ground stripes, gradient pipes; rAF dt clamp 0.05; difficulty ramp gap 165→125 & speed 130→190 by score 40; shake 12.
- **Flaws:** unguarded `localStorage` (L65, L132) — throw at boot or inside `die()` aborts the loop before `requestAnimationFrame` (L381) and freezes the game; DPR mismatch — backing `W*dpr` vs CSS upscale (soft on 1× desktops); hitbox radius 12 vs drawn 17×13 ellipse and 4 px cap overhang (forgiving); no `e.repeat` filter; dead-state freezes pipes; `PIPE_SPACING` naming misleading (actual spacing 280 px); no audio/particles; 0.5 s restart gate.
- **Verdict:** tightest file in the set (356 JS lines) yet complete and clean — the compactness costs almost nothing (only juice/sound and 2-tap-free restart).

### Qwen4 off — `flappy_qwen4_200k_off_t1_s49.html` — Grade B+
- **Met:** all hard requirements; Space/ArrowUp/mousedown/touchstart; gravity 980/flap −320; rotation/wing animation; random pipes; **geometry-exact collision** (pipe bodies + caps match art, L644–665 with `rectColl` L143–148); in-canvas score (once per pipe via `scored`); localStorage best (unguarded); start (drawStartScreen L403–445) + game-over (drawGameOver L447–534) screens; procedural shaded bird/pipes/clouds/hills/ground with parallax; dt guard + 0.05 clamp; speed/gap/interval ramp capped at score 40–75; shake + flash.
- **Flaws:** **restart is two-step and ungated** — any tap/key in "over" immediately sets state `"start"` (L106–110) so "Tap to Restart" (L530) returns to the title and needs a second tap; rhythmic tapping can dismiss the score panel in ~100 ms; unguarded `localStorage` (L36, L686) → boot failure or frozen loop; "NEW!" on ties (`deathScore >= best`, L507); no `e.repeat` filter; score increments ~14 px before the bird visually clears (L632); no DPR (288×512 bitmap with `image-rendering:pixelated`); resize resets `groundOffset` → stripe snap; no audio/particles; empty `if (state === "start")` block (L714–717).
- **Verdict:** very strong procedural art and exact collision in a clearly structured file; the mislabeled two-tap restart and storage guard are the main reasons it isn't an A−.

## Cross-cutting observations

- **Flappy Bird is a much easier one-shot than Dungeon Zero for these models:** 7/8 files run cleanly end-to-end (menu → play → death → restart) in the headless harness; 3 score A−; only one is broken. Compare Dungeon Zero Loop-1, where 2/4 files were unplayable (one black screen, one sealed start room).
- **The single failure is a one-line scope bug, not a design failure:** Glimmer low declares `const capH = 30` inside `drawPipe` and uses it in `drawPipeBody` → `ReferenceError` at first pipe draw. Everything else in that file (art, physics, input, collision, restart, difficulty) is implemented. It was also the lowest-effort run (33 reasoning tokens) — the only zero-thinking/very-low-effort case in the set to ship broken code (Qwen4 `off`, 0 reasoning tokens, still scored B+).
- **Effort vs quality (Glimmer):** xhigh A−, high A−, medium B+, low F — the top two Glimmer runs are the best-polished ones; the low-effort run loses everything to one bug. **Qwen4:** xhigh A−, high B, low B+, off B+ — no monotonic effort effect; differences are dominated by restart UX, storage guards and DPR, not core correctness.
- **Size is not quality:** Glimmer 20.9–23.9 KB (651–779 JS lines) → A−/A−/B+/F; Qwen4 11.1–19.4 KB (356–732 JS lines) → A−/B/B+/B+. The smallest file (Qwen4 low, 356 JS lines) is complete and scored B+, while the broken file is one of the larger ones.
- **Recurring defects across the set:**
  - **Unguarded `localStorage`** in 5/8 (Glimmer low + all four Qwen4): a `setItem` throw inside `die()` can skip the `requestAnimationFrame` re-schedule and freeze the game; a blocked `getItem` at boot kills the script. Only Glimmer xhigh/high/medium wrap it.
  - **Instant-restart deviations:** Qwen4 xhigh/high/off restart to the start screen (2 taps) instead of directly into play; Qwen4 low and Glimmer medium/low gate restarts 0.38–0.5 s; three Glimmer runs gate 350–500 ms while still claiming instant restart.
  - **`NEW BEST` on ties** in 5/8 (Glimmer low/medium; Qwen4 xhigh/high/low/off): `best` is updated before the comparison, or `>=` is used.
  - **Hitbox vs art mismatch:** 7/8 draw pipe caps wider than the collision rect (forgiving, never phantom deaths); Qwen4 off is the only file where collision matches drawn geometry exactly.
  - **Input quirks:** Glimmer medium/low double-fire on touch (`pointerdown` + `touchstart`); all Qwen4 bind mouse/touch only on the canvas (dead letterbox areas); no `e.repeat` guard in the Qwen4 files.
  - **DPR/responsive:** Glimmer xhigh/high and Qwen4 xhigh/high/low cap DPR; Glimmer medium/low and Qwen4 off have no DPR (soft or blocky on hi-DPI); Qwen4 scales `W*dpr` regardless of CSS size (blurry when upscaled on 1× desktops); Glimmer medium's CSS squashes the canvas on short viewports.
  - **Juice gap:** only the three Glimmer files with audio (xhigh/high/medium) synthesize sound; Glimmer low and all Qwen4 are silent (sound was not required); particles exist mainly in Glimmer runs; all 8 implement screen shake.
- **What all 8 got right:** single self-contained HTML file with zero external references; Canvas rendering with procedural bird/pipes/clouds/parallax ground; gravity + flap impulse + rotation animation; scrolling pipes with random gaps; ground/ceiling/pipe collision; in-canvas score; best score in localStorage; start and game-over screens; rAF loop with delta-time clamping; score-based difficulty ramp with caps; screen shake; clean JS syntax (`node --check`).
- **Caveat:** the headless harness is not a real browser (canvas stub, no pixels, audio stubbed) — it proves the state machine runs and caught the `capH` crash, but not visual quality or real-device input. All 8 HTML files were evaluated unmodified (SHA-256 verified identical to the originals on the bench host).
