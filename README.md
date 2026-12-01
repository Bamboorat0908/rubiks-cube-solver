# Rubik's Cube Solver

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Node](https://img.shields.io/badge/node-%3E%3D18-brightgreen)

A fast, near-optimal solver for the 3×3 Rubik's Cube, written as a single
TypeScript file with no runtime dependencies.

Give it a batch of scrambled cubes; it returns short solutions in standard
move notation — typically 16–18 moves for a random scramble, which is close
to the theoretical optimum (God's number is 20 in the half-turn metric).

## Features

- **Near-optimal solutions** — averages ≈17 moves on random scrambles.
- **Single file** — the whole solver is `main.ts` (~25 KB), no dependencies.
- **Deterministic** — search budgets are counted in nodes, not wall-clock
  time, so the same input always produces the same output.
- **Batch-oriented** — solves a whole directory of cubes in one process, so
  the one-time cost of building the pruning tables is shared by every cube.
- **Always answers** — if the optimized search runs out of budget, a simpler
  fallback solver still produces a valid (longer) solution.

## Performance

Measured on the make.fun contest setup (Node 22, 1 CPU, 512 MB), where a
batch of 10 cubes had to finish within 60 seconds:

| Test set | Result |
| --- | --- |
| Contest practice set (10 cubes) | 10/10 solved, 164 moves total, ≈25–46 s per batch |
| 5 random sets × 10 cubes (same generator as the contest) | 10/10 solved on every set, 17.0 moves per cube on average, slowest set 35.7 s, no timeouts |

## How it works

The solver uses the classic two-phase approach, pushed hard on pruning:

- **Cubie model** — the cube is represented as corner/edge permutations and
  orientations, converted to and from the 54-character facelet string.
- **Phase 1** solves orientation and the middle slice with IDA\*, guided by
  a pattern database over (twist, flip, slice) coordinates, reduced by the
  16 symmetries of the cube and built out to radius 8. Per-node move masks
  are precomputed so most branches are pruned without a table lookup.
- **Phase 2** finishes the permutation inside the
  ⟨U, D, R2, F2, L2, B2⟩ subgroup, using corner/edge × slice-permutation
  distance tables plus a precomputed endgame table that closes out the last
  7 moves directly.
- **Tail joining** — all 6-move endings in the half-turn group are tabulated
  and indexed by phase-1 coordinates, so deep phase-1 nodes can jump
  straight into a precomputed ending.
- **Search strategy** — every cube is attacked from several variants (three
  rotations × the cube and its inverse), with one-move prefixes and a
  catalog of short seed words. A second pass then spends a shared node
  budget only on the longest solutions of the batch, shortening the worst
  results.

## Usage

Requirements: Node.js ≥ 18.

```bash
npm install
npm run build
```

### Input / output format

The solver processes a directory of cubes:

- **Input directory** (default `/input`, override with `MAKEFUN_INPUT_DIR`):
  one subdirectory per cube, each containing a `cube.txt` with a
  54-character facelet string.
- **Output directory** (default `/output`, override with
  `MAKEFUN_OUTPUT_DIR`): for each cube `<id>`, a file `<id>/solution.txt`
  with the solution in space-separated notation (`R U' F2 …`).

The facelet string lists the 9 stickers of each face in the order
**U, R, F, D, L, B**, row by row as you look at that face (the standard
Kociemba / cubejs order). Each character names the face whose center the
sticker belongs to, so a solved cube is:

```
UUUUUUUUURRRRRRRRRFFFFFFFFFDDDDDDDDDLLLLLLLLLBBBBBBBBB
```

### Demo

An example cube is included under `examples/input/demo/`:

```bash
npm run demo
cat examples/output/demo/solution.txt
```

Scramble:

```
LDDUULLLRUFFRRDBBDBDBUFFDFDFDLBDRFUBURULLBRLRLRFBBURFU
```

Solution (16 moves):

```
B2 U B2 L D L2 F2 B2 D2 B R2 B2 D' U2 F2 D2
```

To solve your own cubes, point the environment variables at your folders:

```bash
MAKEFUN_INPUT_DIR=my-input MAKEFUN_OUTPUT_DIR=my-output npm run solve
```

## Project layout

```
main.ts                  the solver (everything is in here)
examples/input/demo/     one example scrambled cube
package.json             build / demo / solve scripts
tsconfig.json            TypeScript configuration
```

## Background

This solver was written for the make.fun "Rubik's Cube Solver" bounty
(December 2026): 10 unseen cubes, 60 seconds, 1 CPU, 512 MB of memory, with
the score rewarding shorter solutions. That is why the design favors
bounded, deterministic search over raw speed. The contest entry lives in
[rubiks-cube-solver-makefun](https://github.com/Bamboorat0908/rubiks-cube-solver-makefun);
this repository is the standalone version.

## Credits and license

The cubie move tables are derived from
[cubejs](https://github.com/ldez/cubejs) (MIT, © Petri Lehtinen and
Ludovic Fernandez). Everything else is released under the
[MIT License](LICENSE).

---

## 中文简介

一个快速、接近最优的三阶魔方求解器：单个 TypeScript 文件，零运行时依赖。

- 随机打乱平均约 17 步即可还原（半转计量下理论最优上限为 20 步）。
- 两阶段 IDA\* 搜索 + 对称性约简的模式数据库剪枝，结果确定性可复现。
- 批量处理：输入目录中每个子目录放一个 `cube.txt`（54 字符色块串，
  顺序为 U R F D L B），输出目录生成对应的 `solution.txt`。
- 运行：`npm install && npm run build`，试跑自带示例：`npm run demo`。

本项目源自 make.fun 魔方求解器比赛（10 个魔方、60 秒、1 核 CPU、
512 MB 内存），比赛版本见 rubiks-cube-solver-makefun 仓库，此处为独立版。
