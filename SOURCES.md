# Sources / 来源

Author: kagami-kasumi. Research date: 2026-12-03.

## Primary materials supplied with HOI4 1.20.1

- `documentation/triggers_documentation.md`, lines 6549–6579 in the examined installation: separate entries for `naval_strength_comparison` and `naval_strength_ratio`. The former documents default per-ship weights and `sub_unit_def_weights`; the latter does not specify a formula.
- `common/decisions/AST.txt`, decision `AST_protector_of_the_indies`, especially lines 2734–2738: HOL scope, AST comparison target, ratio < 1.
- `common/decisions/MTG_naval_treaty.txt`, around lines 714–722: a concrete use of carrier 0.5, battleship 1, battle_cruiser 0.8 and heavy_cruiser 0.5.
- Version label: Operation Postern v1.20.1.0.0fd1 (724a).

Line numbers are navigation aids for this version, not stable identifiers across updates. Search by trigger or decision identifier if line numbers differ. No full game files are redistributed here.

## Public documentation mirrors

These are third-party mirrors of trigger documentation, not websites operated by Paradox:

- https://hoi4doc.dev/item/trigger-naval_strength_comparison
- https://hoi4doc.dev/item/trigger-naval_strength_ratio
- https://www.cnsato.cn/docs/HOI4/triggers_documentation

Accessed during research on 2026-12-03. The repository does not claim that these sources establish the internal formula of naval_strength_ratio.

## Attribution / 署名

The parameter and documented behavior predate this note. This publication reports the equivalence of the default counting measures and the difference in weight configurability, with source mapping and an independent validation plan connected to the Australian decision. No worldwide-first claim is made.

## Reported finding / 本次研究结论

本次研究报告：naval_strength_ratio 与不设置 sub_unit_def_weights 的 naval_strength_comparison 采用相同军舰数量口径，ratio 不支持该权重参数。完整技术方法及底层验证材料未公开；上述文档不能单独证明这一结论。本仓库没有提供已完成的游戏内复核结果。

The default-count equivalence and lack of configurable weights in ratio are reported research findings. The complete method and underlying verification materials are not disclosed. The sources above alone do not prove these findings; no completed in-game verification is supplied.
