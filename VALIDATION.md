# Proposed validation / 待执行验证方案

**Status: NOT EXECUTED in this release. 本版本未执行这些游戏内实验。**

Author: kagami-kasumi. Version of note: v0.1.0.

## Goal / 目标

Test whether naval_strength_ratio and unweighted naval_strength_comparison give the same results for controlled fleets in HOI4 1.20.1. The README reports equivalence as a research finding whose complete method is not disclosed. These proposed tests provide an independent gameplay cross-check; documentation of comparison alone does not establish equivalence.

## Controls / 控制条件

Use a separate non-Ironman test game and an original diagnostic mod using supported scripting. Record the game version/checksum, DLCs, mods and game date. Fix ownership and diplomacy, disable unrelated AI changes where possible, prevent combat and production from altering fleets, and advance the same amount of game time after each change. Do not overwrite an ongoing campaign.

Record both trigger results at matching thresholds. Use several thresholds to bracket each ratio instead of treating a single true/false outcome as a complete formula. Test both A/B and B/A.

## Test matrix / 测试矩阵

| Setup | Prediction if the simple ship-count hypothesis is correct |
|---|---|
| A: 10 submarines; B: 10 battleships | Equal counts; neither ratio > 1 nor ratio < 1 |
| A: 11 submarines; B: 10 battleships | A/B > 1 |
| A: 10 submarines; B: 11 battleships | A/B < 1 |
| Same counts, replace hulls/modules | No change after refresh |
| Same ships, split/merge task forces | No change after refresh |
| Same ships, change missions/location | No change after refresh |
| Change convoys only | No change if convoys are excluded |
| Change damage/experience only | No change if only counts matter |
| Move ships into/out of reserve fleets | Establish whether both counts include reserves |
| One side has zero ships | Record separately; do not assume ordinary division applies |

All predictions are prospective test expectations, not recorded observations. The unexecuted status of these tests is separate from the research finding reported in the README.

For comparison, separately test explicit weights: carrier = 2, battleship = 1. Adding an unlisted ship type should not change the documented weighted count.

## Evidence to publish / 待补充证据

- Exact diagnostic script and setup instructions.
- Before/after fleet lists and screenshots.
- Trigger thresholds, observed results, and elapsed in-game time.
- Repeat measurements and any counterexamples.
- A clear distinction between successful tests, failures, and untested edge cases.

After running these tests, add the actual observations and tested scope to the README. If not, publish the discrepancy rather than removing it.
