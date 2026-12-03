# HOI4 海军实力判定：从 `sub_unit_def_weights` 理解舰数与舰种权重
# HOI4 naval strength: ship counts and sub-unit weights

**作者 / Author:** [kagami-kasumi](https://github.com/kagami-kasumi)  
**研究记录日期 / Research date:** 2026-12-03  
**版本范围 / Version scope:** Hearts of Iron IV 1.20.1 — Operation Postern  
**原始发布地址 / Canonical publication:** https://github.com/kagami-kasumi/hoi4-naval-strength-notes

[English](#english) · [来源 / Sources](SOURCES.md) · [验证方案 / Validation plan](VALIDATION.md) · [引用 / Citation](CITATION.cff)

> **核心结论（HOI4 1.20.1）：** `naval_strength_ratio` 与不指定 `sub_unit_def_weights` 的 `naval_strength_comparison` 采用相同的军舰数量比较口径：每艘军舰计 1。`naval_strength_ratio` 不支持设置 `sub_unit_def_weights`；需要自定义舰种权重时，应使用 `naval_strength_comparison`。这是本次研究报告的结论，不是仅由下述文档推导出的结论。本文不披露得出该结论的完整技术过程，也不声称已经完成随文列出的游戏内实验。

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

## 4. 核心发现：两种触发器的关系

本次研究得出的结论是：**在默认、不加舰种权重的计数口径下，两者等价；接口能力并不完全相同。**

| 项目 | `naval_strength_ratio` | `naval_strength_comparison` |
|---|---|---|
| 比较对象参数 | `tag` | `other` |
| 默认计量 | 军舰数量，每艘计 1 | 军舰数量，每艘计 1 |
| 自定义舰种权重 `sub_unit_def_weights` | 不支持 | 支持 |
| 指定权重后的统计 | 不适用 | 只统计所列舰种，按指定权重计算 |

在通常的非零分母情况下：

```text
naval_strength_ratio(A, B)
= naval_strength_comparison(A, B, weights omitted)
= N(A) / N(B)
```

这里的“等价”指默认数量计算口径，不是说两个触发器的语法、可接受参数或所有边界行为都可互换。给 comparison 设置自定义权重后，也不能再笼统地说它与 ratio 等价。零舰队、刷新时机等边界问题不由本文公式保证。

**应用到“东印度保护者”：** HOL 作用域中的 `tag = AST; ratio < 1` 要求荷兰军舰数少于澳大利亚军舰数。两国都有军舰时，澳大利亚至少比荷兰多一艘即可满足这一项条件；这不代表满足决议的其他条件。对于这一项判定，一艘潜艇与一艘战列舰都贡献 1，舰船造价和战斗性能不是这个数量比较的权重。因此，仅为跨过该门槛增加舰数时，可以优先考虑便宜、造得快的舰船；这不是海战编成建议。

### 证据范围与复核

上述等价关系及 ratio 不支持自定义权重，是本次研究报告的发现。**完整技术方法及底层验证材料未在本仓库公开，因此读者不能仅凭仓库所附文档独立复现这一发现。** 文档和现有游戏脚本为 comparison 的参数含义提供了可公开核查的依据，但本身不足以证明 ratio 的内部计算方式。我们不将未公开的方法改称为已完成的游戏实验。

[VALIDATION.md](VALIDATION.md) 提供后续可独立执行的游戏内复核方案，尚未执行；其中的预期结果不是实测记录。

参数本身早已存在于游戏随附文档中。本文由 **kagami-kasumi** 发起，核心贡献是说明两个触发器在默认计数上的等价关系、可配置能力的差异，以及它们对澳大利亚决议的实际含义；不主张发明该参数或全网首次发现。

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

**Research finding (HOI4 1.20.1): `naval_strength_ratio` uses the same ship-count measure as `naval_strength_comparison` without `sub_unit_def_weights`: each ship counts as 1. Unlike comparison, ratio does not support configurable sub-unit weights.** This is equivalence of the default counting measure, not of all interface capabilities or untested edge cases. For ordinary nonzero denominators, ratio(A,B) = N(A)/N(B). Thus Australia's decision requires more ships than the Netherlands for this particular condition.

The complete technical method and underlying verification materials are not disclosed in this repository. This finding is not established by the cited documentation alone and cannot be independently reproduced from those sources alone. The proposed [in-game validation plan](VALIDATION.md) has not been executed; no experimental observations are invented or claimed.

### Attribution and scope

This note was initiated by **kagami-kasumi**, with AI assistance for document research and drafting. It reports the default-count equivalence, the parameter-support difference, and a proposed independent verification plan; it does not claim worldwide discovery priority. Please cite this repository and retain the distinction between documented behavior, reported findings with undisclosed methods, and unexecuted test predictions.

Keywords: Hearts of Iron IV, HOI4, naval strength ratio, naval_strength_ratio, naval_strength_comparison, sub_unit_def_weights, Australia, Protector of the Indies, ship count, 海军实力之比, 东印度保护者, 舰种权重。
