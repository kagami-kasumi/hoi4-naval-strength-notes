# HOI4 海军实力判定：从 `sub_unit_def_weights` 理解舰数与舰种权重
# HOI4 naval strength: ship counts and sub-unit weights

**作者 / Author:** [kagami-kasumi](https://github.com/kagami-kasumi)  
**研究记录日期 / Research date:** 2026-12-03  
**版本范围 / Version scope:** Hearts of Iron IV 1.20.1 — Operation Postern  
**原始发布地址 / Canonical publication:** https://github.com/kagami-kasumi/hoi4-naval-strength-notes

[English](#english) · [来源 / Sources](SOURCES.md) · [验证方案 / Validation plan](VALIDATION.md) · [引用 / Citation](CITATION.cff)

> **结论边界：** 游戏文档明确说明，`naval_strength_comparison` 未指定 `sub_unit_def_weights` 时，每艘军舰权重为 1；指定后只统计列出的舰种。澳大利亚“东印度保护者”使用的是另一个触发器 `naval_strength_ratio`。**仅凭前一个接口的文档，不能证明后一个接口采用同一公式。** 本文把已确认的文档行为和待验证的推论分别列出。

## 1. 问题从哪里来

澳大利亚决议“东印度保护者”（`AST_protector_of_the_indies`）要求满足以下条件，摘自 1.20.1 的 `common/decisions/AST.txt`：

```txt
HOL = {
    naval_strength_ratio = {
        tag = AST
        ratio < 1
    }
}
```

作用域是荷兰（HOL），比较对象是澳大利亚（AST）。这要求荷兰的该项数值低于澳大利亚，而不是要求澳大利亚取得某片海域的制海权。这个片段本身没有说明“实力”究竟如何计量。

## 2. 文档里明确存在的参数

游戏随附的 `documentation/triggers_documentation.md`，在 `naval_strength_comparison` 条目下解释了 `sub_unit_def_weights`：

- 不指定这个参数时，每艘军舰权重为 1。
- 指定这个参数时，只统计其中列出的舰种，并使用给定权重。

因此，对有非零分母的普通情况，可以把它表示为：

```text
comparison(A, B) = Σ[w(t) × N_A(t)] / Σ[w(t) × N_B(t)]
```

其中 `N_A(t)` 是 A 国 t 舰种的数量。不指定权重时，所有军舰的 `w(t)=1`，于是就是军舰总数之比。这里不讨论零分母处理或刷新时机。

以下是本文自拟示例，不是游戏默认权重：

```txt
naval_strength_comparison = {
    other = ENG
    ratio > 1
    sub_unit_def_weights = {
        carrier = 2
        battleship = 1
    }
}
```

它比较“航母数量 × 2 + 战列舰数量”；未列出的驱逐舰、巡洋舰、潜艇不参与这个示例的计算。**不能将这个参数直接添加到 `naval_strength_ratio` 并假定它有效。**

## 3. 游戏实际脚本如何使用它

在 1.20.1 的 `common/decisions/MTG_naval_treaty.txt` 中，有海军条约判定明确使用：

| 舰种标识 | 权重 |
|---|---:|
| `carrier` | 0.5 |
| `battleship` | 1 |
| `battle_cruiser` | 0.8 |
| `heavy_cruiser` | 0.5 |

这说明“海军实力”在脚本中可以是人为设定的舰种加权数量，不必等同于实际战斗力。它也证明该参数不仅存在于文档中，还用于游戏内容。

## 4. 能否据此解释“东印度保护者”？

需要区分证据层级：

| 判断 | 本文证据状态 |
|---|---|
| `comparison` 支持舰种权重 | 文档及游戏脚本确认 |
| `comparison` 默认每艘军舰算 1 | 文档确认 |
| “东印度保护者”使用 `ratio`，比较 HOL 与 AST，阈值为小于 1 | 决议脚本确认 |
| `ratio` 的默认公式与 `comparison` 相同 | **本篇文档论证尚不能确认，需独立验证** |
| 为该决议生产廉价潜艇一定比生产主力舰划算 | 取决于上一项验证，不作为本文已证实攻略 |

这给出了一个可检验的假设：如果 `ratio` 也按军舰总数计算，那么保留舰数但改变舰种或装备，不应改变比值；增加一艘潜艇与增加一艘战列舰应对数量产生相同贡献。实验方案见 [VALIDATION.md](VALIDATION.md)，目前未提供已完成的游戏内实验结果。

**参数已经存在于官方随附文档中。本文的贡献是整理它的含义、实际使用方式，以及它与澳大利亚决议问题的关系，不主张发明该参数或全网首次发现。**

## 5. 引用与署名

建议引用：

> kagami-kasumi. *HOI4 naval strength: ship counts and sub-unit weights*. Research note, v0.1.0, 2026. https://github.com/kagami-kasumi/hoi4-naval-strength-notes

转载请保留作者和原始发布链接。引用具体结论时，请同时保留适用版本和“已确认 / 待验证”的区分。仓库提交记录提供版本历史；不宣称全球发现优先权或对游戏机制事实的独占权。

研究发起与问题界定：kagami-kasumi。文档检索、整理和写作由 OpenAI Codex 辅助。游戏及其文档、标识等第三方材料的权利归各自权利人所有。

## English

### Documented result

The bundled HOI4 trigger documentation explicitly states that `naval_strength_comparison` assigns weight 1 to every ship when `sub_unit_def_weights` is omitted. When the parameter is supplied, only the specified sub-unit types are counted, using their assigned weights.

For ordinary nonzero-denominator cases:

```text
comparison(A, B) = weighted ship count of A / weighted ship count of B
```

This is a configurable count-based measure, not necessarily a measure of combat effectiveness. The naval treaty decision scripts use explicit carrier, battleship, battlecruiser and heavy-cruiser weights.

### Separate question: Australia's Protector of the Indies decision

The Australian decision `AST_protector_of_the_indies` uses `naval_strength_ratio`, in HOL scope with `tag = AST` and `ratio < 1`. Its documentation describes estimated naval strength but does not specify the underlying formula.

**The documented default behavior of `naval_strength_comparison` is not, by itself, proof that `naval_strength_ratio` behaves identically.** Treat equivalence as a hypothesis within this document-based argument. See the proposed [validation plan](VALIDATION.md). No completed in-game experiment is claimed in this release.

### Attribution and scope

This note was initiated by **kagami-kasumi**, with AI assistance for document research and drafting. It documents an existing parameter and a reproducible research question; it does not claim worldwide discovery priority. Please cite this repository and retain the distinction between documented behavior and unverified hypotheses.

Keywords: Hearts of Iron IV, HOI4, naval strength ratio, naval_strength_ratio, naval_strength_comparison, sub_unit_def_weights, Australia, Protector of the Indies, ship count, 海军实力之比, 东印度保护者, 舰种权重。
