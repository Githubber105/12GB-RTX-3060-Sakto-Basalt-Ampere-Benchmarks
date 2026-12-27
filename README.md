# 12GB RTX 3060 Sakto Basalt-Ampere Benchmarks

Benchmark results and generated artifacts from one-shot code generation runs
using **Muse-Glimmer-1.5-30B** (STQ 2.50bpw) and **Qwen4-35B-A3B** (UD-Q4_K_M)
on an RTX 3060 12GB (sm_86, Ampere) with 200,704 token context.

## Hardware

| Component | Spec |
|---|---|
| GPU | RTX 3060 12GB (360 GB/s, sm_86) |
| CPU | i7-13650HX (AVX2) |
| RAM | 48 GB |
| OS | Ubuntu 26.04 |
| CUDA | 13.1 (driver 595) |
| Engine | basalt fork (giocom/basalt-3060X2 @ d77b99b) + sm_86 STQ prompt patch |

## Benchmarks

### Dungeon Zero (roguelike one-shot, 200k context, no output limit)

4 runs: Glimmer xhigh (2 seeds) vs Qwen4 max (2 seeds). All single-file
HTML5 canvas roguelikes generated in one shot.

| Run | Grade | Key issue |
|---|---|---|
| Glimmer xhigh L1 (s42) | B | Weapon upgrade can downgrade; boss instant aggro |
| Glimmer xhigh L2 (s44) | A- | Pierce multi-hit bug; trap-on-spawn edge case |
| Qwen4 max L1 (s43) | D | Sealed start room (doors=0, broken room connectivity) |
| Qwen4 max L2 (s45) | F | Black screen (renderMenu undefined, missing tile arrays) |

See Dungeon Zero/DUNGEON-ZERO-200K-SUMMARY.md for full qualitative review.

### Flappy Bird (8 runs, 200k context, Loop 1)

Effort sweep: Glimmer (xhigh/high/medium/low) + Qwen4 (xhigh/high/low/off).

| Run | Grade |
|---|---|
| Glimmer xhigh (s42) | A- |
| Glimmer high (s43) | A- |
| Glimmer medium (s44) | B+ |
| Glimmer low (s45) | F (crashes at first pipe: capH scope error) |
| Qwen4 xhigh (s46) | A- |
| Qwen4 high (s47) | B |
| Qwen4 low (s48) | B+ |
| Qwen4 off (s49) | B+ |

See Flappy Birds/200k-Sweep/FLAPPY-BIRD-200K-LOOP1-BENCHMARK.md for full
qualitative review including headless runtime check results.

## Speeds

| Model | Decode (tok/s) | Context | Spec |
|---|---|---|---|
| Glimmer 1.5 30B STQ 2.50bpw | 19.3-19.7 | 200k | 0 |
| Qwen4-35B-A3B UD-Q4_K_M | 97.0-128.0 | 200k | DFlash2 spec 8 |
| Ornith 1.5 9B + DFlash Q5 | 129.0 | 143k | spec 8 |

## Inference engine

Custom basalt fork with sm_86 STQ prompt fix:
https://github.com/Githubber105/basalt-3060X2

## License

MIT. See LICENSE file.
