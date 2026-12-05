# 4Faam — Game Design Framework

**Version 0.1.0 | Design Alpha**

**چهارفام · 4F** — One foundation. Endless possibilities.

4Faam is a modular, genre-agnostic game design framework for physical tabletop and digital games. Its mathematical foundation is **4Faam6 (4F6)**, a resolution system using four distinguishable six-sided dice. Designers select, configure, combine, replace or extend optional mechanics; they define their own game content, rules and objectives.

Sections 1–9 define the dice foundation; sections 10 onward define the shared framework, modules and reference implementations. **Defined** rules are the current design baseline, not a claim of playtested balance. **Reference** values are recommended starting points, not universal constraints. **Planned** components are deliberately not complete specifications. The framework documentation is licensed under [CC BY 4.0](../../LICENSES/CC-BY-4.0.txt), with the dice foundation also available under MIT. See [LICENSING.md](../../LICENSING.md) for the applicable terms.

## Brand and deliverables

| Purpose | Official name |
| --- | --- |
| Framework | 4Faam |
| Abbreviation | 4F |
| Full name | 4Faam Game Design Framework |
| Persian name | چهارفام |
| Dice system | 4Faam6 |
| Dice notation / abbreviation | 4F6 |
| Fundamental mechanics | 4F Core |
| Optional mechanics | 4F Modules |
| Designer's toolkit | 4F Toolkit |
| System Reference Document | 4F SRD |
| Software implementation | 4F Engine |
| Compatibility branding | Powered by 4Faam |

4Faam6 tagline: *Four dice. Countless worlds.* The SRD documents the rules; the Engine is an optional software implementation. Neither is a mandatory gameplay layer. See [Branding and compatibility](../../BRANDING.md) for optional compatibility wording and brand-use terms.

## Reading map

- §§1–9: 4Faam6 dice foundation (including probability references and resolver pseudocode).
- §10: 4F Core architecture and shared vocabulary.
- §§11–18: Defined optional modules, extensions and recommended defaults.
- §§19–20: 4F Toolkit reference implementations and planned modules.
- §21: Verification, open decisions, acknowledgments and release scope.

## 1. Design philosophy (4Faam6)

Skill determines the direction; luck determines the magnitude. A valid damaging or healing ability should produce useful numerical progress even at the lowest outcome tier. Critical successes and failures should be exciting without routinely invalidating a player's decisions. The dice determine an outcome; the effect system determines what it means. Numerical scaling is universal, while additional tactical consequences are ability-specific.

## 2. Dice and their roles

Roll four distinguishable, independent, fair six-sided dice.

| Working color | Symbol | Role |
| --- | --- | --- |
| Gold | G | Positive orientation |
| White | W | Neutral orientation |
| Black | B | Negative orientation |
| Red | R | Tie-breaking orientation priority |

All **four dice** contribute to the sum and critical detection. Only Gold, White and Black compete to determine normal orientation; Red resolves ties among them. Colors can change, but the roles must remain distinguishable. Symbols or labels should accompany colors for accessibility. A physical alternative is two differently colored dice rolled twice, with four roles assigned unambiguously before rolling; the values must be independent and recorded in their assigned roles.

## 3. Resolution

### 3.1. Criticals

When natural criticals are enabled, if at least three of the four dice show the same face, that face determines the critical outcome:

- Three or four identical 1s, 2s or 3s: Critical Failure.
- Three or four identical 4s, 5s or 6s: Critical Success.

Any combination of the four roles qualifies; Red is not excluded. A roll of G1, W4, B4, R4 is Critical Success (sum 13). Four identical dice count as a single critical, not several. Two pairs do not trigger a critical.

**Critical precedence:** When enabled, natural critical outcomes override TD, all additive modifiers (including the advantage/disadvantage modifier) and orientation unconditionally. The tier shift from double advantage or double disadvantage, and any optional independent outcome-tier shifts, apply afterward as described in §5. Natural critical detection remains based exclusively on the unmodified die faces.

#### Skill checks: natural criticals disabled

A Skill Check uses the same resolver with natural critical overrides disabled, even when the Skills module is not installed. Matching faces are treated like any other roll; the TD and orientation determine the initial tier (2–7). All eight final tiers remain available through the normal tier-shift rules. Do not restrict shifts to a success or failure band. Training-effectiveness rolls are not Skill Checks and may use natural criticals. Non-skill rolls default to natural criticals enabled; a game may disable them for its own roll contexts.

A natural matching-face pattern may be retained for diagnostics, but it does not count as a natural critical event when disabled. In particular, distinguish `matching_face`, `natural_critical`, `initial_tier` and `final_roller_tier`.

### 3.2. Normal success and failure

For rolls without an active natural critical override, sum all four dice and apply eligible roll modifiers. A modified total greater than or equal to the Target Difficulty (TD) succeeds; otherwise it fails.

```text
raw_total = G + W + B + R
net_modifier = sum(eligible_modifiers)
net_advantage = clamp(sum(eligible_advantage_sources), -2, 2)
advantage_modifier = 2 × sign(net_advantage)
total_modifier = net_modifier + advantage_modifier
modified_total = raw_total + total_modifier
success = modified_total >= TD
```

The raw sum has range 4–24, mean 14 and a symmetric discrete bell-shaped distribution. The modified total may fall outside that range; the original die faces do not change. With no applicable ordinary modifiers, the net modifier is zero; with no net advantage or disadvantage, the advantage modifier is zero.

#### Roll modifiers

A roll modifier is a signed numerical adjustment to the raw total. Positive modifiers increase the total, and negative modifiers decrease it. Modifiers may originate from different sources, such as attributes, abilities, equipment, conditions, terrain or situational circumstances, where an implementation defines those sources.

- Add all eligible signed modifiers to obtain the net modifier. For example, +2 from one source and −1 from another yield a net modifier of +1.
- Modifiers affect the normal success/failure comparison only. They do not change die faces, orientation, tie-breaking priority or natural critical detection.
- Modifiers are optional to use: an implementation may use none without altering the resolution system.
- No maximum or minimum ordinary numerical modifier value is established in this version. The separate advantage/disadvantage mechanic has a fixed cap (§3.5), which does not cap ordinary modifiers. Whether to impose limits, what those limits are, and whether they apply per source, to positive and negative totals separately, or to the net total remain open design decisions.
- Eligibility, repeated modifiers from the same source, stacking restrictions and any future cap application order are not yet specified. Distinct eligible sources contribute to the sum; no implicit stacking cap is imposed.

Example: G4/W3/B2/R3 gives a raw total of 12 and Positive orientation (Gold is highest). Against TD 14, it is normally a Positive Failure. With eligible modifiers of +3 and −1, the modified total becomes 14 and the outcome becomes Positive Success. The same modifiers would not change a naturally rolled critical outcome.

An additive roll modifier is distinct from an outcome-tier shift (§5) and from an ability's base amount or numerical multiplier (§4). These operate at different stages of resolution.

#### Recommended Target Difficulty scale (reference)

| TD | Name |
| ---: | --- |
| 8 | Trivial |
| 10 | Very Easy |
| 12 | Easy |
| 14 | Standard |
| 16 | Challenging |
| 18 | Difficult |
| 20 | Epic |
| 22 | Legendary |
| 24 | Mythic |
| 27 | Extraordinary / Near-Impossible |
| 30 | Practically Impossible |

TD 12–20 is the ordinary reference range. TD above 24 is primarily intended for checks without natural critical overrides. Names are provisional recommendations; games may use any TD. A natural Critical Success can bypass any TD. Even without natural criticals, a tier shift can cross the failure/success boundary, so high TD is not an absolute prohibition. An action that is impossible under the game's rules is not eligible for a roll. The highest unmodified total is 24; totals 23 and 24 necessarily match at least three faces, so the highest total without a matching-face critical pattern is 22.

### 3.3. Normal orientation

Find the highest face among G, W and B. If one die alone is highest, its role determines orientation. Otherwise choose among the tied highest dice by Red's face:

| Red face | Priority among tied dice |
| --- | --- |
| 1–3 | Black > White > Gold (lower orientation wins) |
| 4–6 | Gold > White > Black (higher orientation wins) |

Do not choose the numerically lowest die or treat Red as an orientation candidate. For example, G5/W2/B5/R2 is Negative Success at TD 14 (sum 14); G5/W2/B5/R5 is Critical Success because three dice show 5, so tie-breaking is not reached. G5/W2/B5/R4 is Positive Success at TD 14 (sum 16).

### 3.4. Eight ordered outcome tiers

Tier indices are ordinal identifiers, not additive numerical effect values.

| Tier | Roller outcome        | Beneficial/attack multiplier | Harmful incoming multiplier when roller is defending |
| ---: | --------------------- | ---------------------------: | ---------------------------------------------------: |
|    1 | Critical Failure (CF) |                        0.30x |                                                1.50x |
|    2 | Negative Failure (NF) |                        0.45x |                                                1.20x |
|    3 | Neutral Failure (NeF) |                        0.60x |                                                1.00x |
|    4 | Positive Failure (PF) |                        0.75x |                                                0.90x |
|    5 | Negative Success (NS) |                        0.90x |                                                0.75x |
|    6 | Neutral Success (NeS) |                        1.00x |                                                0.60x |
|    7 | Positive Success (PS) |                        1.20x |                                                0.45x |
|    8 | Critical Success (CS) |                        1.50x |                                                0.30x |

The abbreviations are suggested to avoid the ambiguous use of NS/NF for both neutral and negative. The shared multiplier values are the current starting balance, not empirically validated. The mathematical mapping is identical for all rolled numerical effects; ability-specific tables define additional consequences, not bespoke multiplier curves.

### 3.5. Advantage and disadvantage

Advantage and disadvantage represent favorable and unfavorable circumstances from the roller's perspective. They are separate from ordinary signed numerical modifiers. An implementation may define eligible sources such as abilities, equipment, conditions, terrain or other situational circumstances, or use no advantage sources at all.

Each eligible source contributes a signed integer number of advantage levels: positive for advantage, negative for disadvantage. Sum all eligible contributions, allowing opposing contributions to cancel, then clamp the resulting net level to the inclusive range −2 to +2. There are exactly five resolved advantage states:

| Net advantage | State | Additive roll modifier | Outcome-tier shift |
| ---: | --- | ---: | ---: |
| −2 | Double Disadvantage | −2 | −1 |
| −1 | Disadvantage | −2 | 0 |
| 0 | Normal | 0 | 0 |
| +1 | Advantage | +2 | 0 |
| +2 | Double Advantage | +2 | +1 |

```text
raw_advantage = sum(eligible_advantage_sources)
net_advantage = clamp(raw_advantage, -2, 2)
advantage_modifier = 2 × sign(net_advantage)
advantage_tier_shift = sign(net_advantage) if abs(net_advantage) == 2 else 0
```

`sign(0) = 0`. The raw sum can exceed the range, but the resolved state cannot. There is no triple advantage, triple disadvantage or higher variation. Double advantage retains the +2 modifier and adds a one-tier increase; double disadvantage retains the −2 modifier and adds a one-tier decrease. The numerical modifier does not double to ±4.

**Cancellation and stacking:** Apply the cap only after all eligible sources have been summed. Do not clamp individual contributions, running totals, or positive and negative subtotals separately. Excess contributions can offset opposing sources, even though they cannot produce a state beyond double advantage or double disadvantage. Eligibility and repeated contributions from the same source remain game-specific.

Examples:

| Eligible contributions | Raw sum | Net advantage | Resolved state |
| --- | ---: | ---: | --- |
| +1, +1, −1 | +1 | +1 | Advantage |
| +2, −2 | 0 | 0 | Normal |
| +2, +2, −1 | +3 | +2 | Double Advantage |
| +2, +2, −2, −1 | +1 | +1 | Advantage |
| −2, −2, +1 | −3 | −2 | Double Disadvantage |

Add the advantage modifier to the ordinary net modifier before comparing the modified total with TD. It does not change die faces, orientation, tie-breaking or natural critical detection. Apply the advantage-tier shift after initial outcome resolution, including natural critical outcomes, and before save inversion (§5).

For example, G4/W3/B2/R3 at TD 14 with no ordinary modifiers has a raw total of 12 and Positive Failure (tier 4). Advantage raises the total to 14 and yields Positive Success (tier 7). Double Advantage also raises the total to 14, then increases the resulting tier by one to Critical Success (tier 8). This last result is an effective critical-tier result, not a naturally rolled critical.

## 4. Applying an outcome

### 4.1. Base effect and scaling

```text
unrounded_amount = base_amount × multiplier[effect_tier]
```

`base_amount` is supplied by the game or ability. It may be a fixed value, a level-derived power, a floor-derived enemy power, or another appropriate quantity. It need not equal raw level; nonlinear progression can be calculated first. Different components of an ability can have different base amounts. The resolver does not need to know how progression is calculated.

Before rounding and other effect-layer adjustments, a final Critical Failure yields 30% of the base amount; a final Critical Success yields 150%. A failed roll is not automatically a miss or a wasted heal. Actual HP changes may still be zero because of full HP, absorption, immunity, or a genuinely invalid/unavailable target; these are effect-layer rules rather than dice failures.

#### Rounding and minimum positive effect

Use **round half up** for all nonnegative numerical effect magnitudes that require integer results. A fractional part below 0.5 rounds down; a fractional part of 0.5 or greater rounds up. Effect direction (damage versus healing, for example) is represented separately from its nonnegative magnitude.

- Perform all applicable calculations for a numerical effect without rounding intermediate values; round once when the integer effect amount is required.
- If the calculated magnitude is positive but rounding would produce zero, use a minimum integer effect of 1.
- If the calculated magnitude is zero, the result remains zero. The minimum does not revive an effect eliminated by immunity, mitigation, absorption, target invalidity or other effect-layer rules.
- The minimum is a protection against rounding alone, not guaranteed HP loss or recovery. Actual damage or healing can still be zero because of defenses, full HP or other applicable rules.
- Effects that intentionally retain fractional values do not require integer rounding.

```text
round_effect(amount):
    assert amount >= 0
    if amount == 0:
        return 0
    return max(1, floor(amount + 0.5))
```

| Calculated magnitude | Final integer magnitude |
| ---: | ---: |
| 0.00 | 0 |
| 0.30 | 1 |
| 0.45 | 1 |
| 1.49 | 1 |
| 1.50 | 2 |
| 2.49 | 2 |
| 2.50 | 3 |
| 3.75 | 4 |

For example, base damage 1 at Critical Failure produces 0.30 before rounding and therefore 1 intended integer damage, subject to defenses and other effect-layer rules. Base damage 10 at Positive Failure produces 7.50 and therefore 8 damage before any subsequent effect-layer adjustments.

**Open per game:** caps, overflow, the exact damage/healing mitigation order, and the stage at which an integer amount is required. Once that stage is defined, avoid intermediate rounding or applying the minimum repeatedly. An implementation must not reapply the minimum to override a legitimate zero from the effect layer.

### 4.2. Attack rolls and saving throws

- An attack roll is made by the attacker. Its resolved tier directly selects the attacking effect's multiplier and additional consequences.
- A harmful saving throw is made by the defender. Invert the final roller tier before looking up the harmful effect: `effect_tier = 9 - roller_tier`.
- A beneficial or self-cast roll uses the roller tier directly.

For a defender's Critical Success, incoming damage is 30% of base; Critical Failure means 150%. The same inversion selects the ability's additional harmful consequences, so a defender's best result accesses the mildest row, not the strongest one. If an ability defines its table explicitly from the defender's perspective, do not invert a second time.

Every attack instance resolves independently, even if several attacks hit the same target. Every target of a multi-target attack receives its own attack roll; every target of an AoE saving-throw effect makes a separate saving throw. A single cast can therefore produce different outcomes on different targets. Do not roll once for an entire AoE and copy that result to every creature.

### 4.3. Additional ability consequences

Each rolled ability can have an eight-row outcome table (or a reference to an empty/default table). Each row can define zero, one or several additional effects. Possible effect types include conditions/statuses, pushing, pulling, sliding, terrain changes, resource changes and self-effects. These are possibilities, not a required global status catalogue. The table can define consequences for lower as well as higher tiers. The duration, intensity, eligibility and movement distance of an additional effect are specified by that row and the game rules; do not apply the universal multiplier to them automatically.

Illustrative table only (not a playtested ability balance):

| Effect tier | Universal damage multiplier | Additional effects of a hypothetical impact attack |
| ---: | ---: | --- |
| 1 | 0.30 | None |
| 2 | 0.45 | None |
| 3 | 0.60 | None |
| 4 | 0.75 | None |
| 5 | 0.90 | Push 1 space |
| 6 | 1.00 | Push 1 space |
| 7 | 1.20 | Push 2 spaces |
| 8 | 1.50 | Push 2 spaces; apply a condition for 1 round |

Design rows so the consequences make intuitive sense and avoid devastating critical penalties or unavoidable control chains. Effects like stun can be much more valuable than an extra damage multiplier.

### 4.4. Numerical rolls versus deterministic effects

Roll for damage, healing, temporary HP, wall HP and flat damage reduction. For persistent numerical effects, roll at creation/activation, then retain the resolved strength for the effect's lifetime; no fresh roll each tick or each absorbed hit. An attack or save on a subsequent separate attack remains independent as usual.

Accuracy changes, movement cost, range, coverage, duration, movement/action allowances, invisibility, resource costs and similar tactical parameters are deterministic unless explicitly defined as an outcome-dependent extra. This does not prohibit conditional status riders; it avoids unnecessary separate rolls for each tactical parameter. Game-specific items and hazards may have explicit deterministic rules.

When a persistent effect is shared by multiple objects, a game may explicitly assign one roll to the creation batch. This is distinct from individually rolled attacks or saving throws.

## 5. Outcome-tier shifts

Double advantage and double disadvantage supply a fixed +1 or −1 shift respectively (§3.5). A game may also introduce independent features that shift the resolved ordinal tier before applying its multiplier and additional effects. Such additional shifts are optional; they do not increase the advantage state beyond the five-state cap.

Resolve the initial outcome first, including natural critical precedence. Sum the advantage-tier shift and any allowed independent tier shifts, apply the combined shift from the roller's perspective, and clamp the final roller tier to 1–8 once. Apply harmful saving-throw inversion afterward (§4.2).

```text
roller_tier = clamp(initial_tier + advantage_tier_shift + allowed_other_shift, 1, 8)
effect_tier = 9 - roller_tier if harmful_save else roller_tier
```

Tier shifts apply even to initial natural critical outcomes. With double advantage and no other shift, a natural Critical Failure (tier 1) becomes Negative Failure (tier 2); a Positive Success (tier 7) becomes Critical Success (tier 8). With double disadvantage, a natural Critical Success (tier 8) becomes Positive Success (tier 7); a Negative Failure (tier 2) becomes Critical Failure (tier 1). Shifts beyond the endpoints are clamped.

A shift into a critical tier is an effective critical-tier result, distinct from a naturally rolled critical. The raw natural critical event is retained even if its final tier changes. The final effect tier determines the multiplier and the ability-specific additional consequences; natural-critical-only triggers, if needed, must be defined explicitly. No extra critical effects are implied beyond the final row.

The availability, direction, magnitude, eligibility, stacking and any caps for independent tier shifts remain implementation-specific. The advantage/disadvantage shift itself is always limited to −1, 0 or +1.

## 6. Exact probability reference

The following figures are calculated by exhaustive enumeration of all 6^4 = 1,296 equally likely ordered rolls. The baseline uses the rules in §§2–3, natural critical precedence, no modifiers, no advantage sources and no tier shifts. The advantage reference below varies only the advantage state. These are mathematical probabilities, not gameplay balance measurements. Expected multipliers are before rounding, minimum integer effects, mitigation or additional consequences.

- Critical Failure: 63/1,296 = 4.8611%.
- Critical Success: 63/1,296 = 4.8611%.
- Either critical: 126/1,296 = 9.7222%.
- Each particular tripled face has 4 × 5 + 1 = 21 outcomes (exactly three matching, plus all four matching).

At TD 14:

| Outcome | Count | Probability |
| --- | ---: | ---: |
| Critical Failure | 63 | 4.86% |
| Negative Failure | 181 | 13.97% |
| Neutral Failure | 172 | 13.27% |
| Positive Failure | 163 | 12.58% |
| Negative Success | 218 | 16.82% |
| Neutral Success | 218 | 16.82% |
| Positive Success | 218 | 16.82% |
| Critical Success | 63 | 4.86% |
| **Total** | **1,296** | **100%** |

Success (tiers 5–8) = 717/1,296 = **55.32%**. Failure = 579/1,296 = 44.68%. With the current multiplier curve the expected unmitigated direct/beneficial effect is **0.845756x** at TD 14, not 1.0x; 1.0x is the Neutral Success reference, not the mean. The corresponding expected incoming multiplier on a save is 0.803781x (see calculation method below; values depend on TD). Balance base powers against the actual average and spread, not only the success rate.

| TD | CF | Neg F | Neu F | Pos F | Neg S | Neu S | Pos S | CS | Success |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 12 | 63 | 93 | 88 | 83 | 306 | 302 | 298 | 63 | 74.77% |
| 14 | 63 | 181 | 172 | 163 | 218 | 218 | 218 | 63 | 55.32% |
| 15 | 63 | 230 | 218 | 206 | 169 | 172 | 175 | 63 | 44.68% |
| 16 | 63 | 276 | 262 | 248 | 123 | 128 | 133 | 63 | 34.49% |
| 18 | 63 | 350 | 334 | 318 | 49 | 56 | 63 | 63 | 17.82% |
| 20 | 63 | 388 | 374 | 360 | 11 | 16 | 21 | 63 | 8.56% |

The sum distribution is symmetric, and the tie-breaker selects lower or higher orientation priority with equal unconditional probability. It does **not** make all three orientations exactly equiprobable. Before critical overrides, the orientation counts would be Positive 438, Neutral 420, Negative 438. Among the 1,170 non-critical rolls they are Positive 381 (32.56%), Neutral 390 (33.33%), Negative 399 (34.10%). TD and orientation are not independent because Red affects both the sum and tie-breaking. This small asymmetry is a property of the specified mechanic, not a proposed rule change.

For a fixed net modifier `m`, the probability distribution is identical to the unmodified distribution at effective TD `TD − m`, because natural criticals and orientation still depend only on the raw faces. The tables above therefore also provide reference probabilities for constant modifiers. For example, a +2 net modifier against TD 14 uses the TD 12 row. These tables assume no outcome-tier shifts.

### 6.1. Advantage and disadvantage reference

At TD 14 with no ordinary modifiers and no independent tier shifts, the exact final roller-tier counts are:

| Net advantage | CF | Neg F | Neu F | Pos F | Neg S | Neu S | Pos S | CS |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| −2 | 339 | 262 | 248 | 123 | 128 | 133 | 63 | 0 |
| −1 | 63 | 276 | 262 | 248 | 123 | 128 | 133 | 63 |
| 0 | 63 | 181 | 172 | 163 | 218 | 218 | 218 | 63 |
| +1 | 63 | 93 | 88 | 83 | 306 | 302 | 298 | 63 |
| +2 | 0 | 63 | 93 | 88 | 83 | 306 | 302 | 361 |

Each row totals 1,296. Success is defined by the final roller tier being 5–8.

| Net advantage | Success | Final CF | Final CS | Expected direct multiplier | Expected incoming multiplier on save |
| ---: | ---: | ---: | ---: | ---: | ---: |
| −2 | 25.00% | 26.16% | 0.00% | 0.605285x | 1.069252x |
| −1 | 34.49% | 4.86% | 4.86% | 0.755478x | 0.894059x |
| 0 | 55.32% | 4.86% | 4.86% | 0.845756x | 0.803781x |
| +1 | 74.77% | 4.86% | 4.86% | 0.930015x | 0.719522x |
| +2 | 81.17% | 0.00% | 27.85% | 1.107060x | 0.569329x |

The natural critical failure and success probabilities remain 4.8611% each in every state. The final critical-tier probabilities change only when tier shifts are applied. In isolation, advantage cannot guarantee success: even double advantage leaves a naturally rolled Critical Failure at tier 2. Likewise, double disadvantage leaves a naturally rolled Critical Success at tier 7. Independent optional tier shifts can change these properties.

At TD 14, relative to a normal roll, ordinary advantage increases the expected direct multiplier by approximately 10.0%; double advantage increases it by 30.9%. Ordinary disadvantage reduces it by 10.7%; double disadvantage reduces it by 28.4%. These are unrounded numerical expectations; actual balance also depends on integer base amounts and ability-specific consequences, particularly those attached to critical tiers.

### 6.2. Recommended TDs: natural criticals disabled

Exact enumeration of all 1,296 ordered rolls. No advantage or tier shifts; columns are net additive modifiers. Success means the modified total meets TD.

| TD | −5 | −2 | 0 | +2 | +3 | +4 | +5 | +7 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 8 | 66.44% | 90.28% | 97.30% | 99.61% | 99.92% | 100.00% | 100.00% | 100.00% |
| 10 | 44.37% | 76.08% | 90.28% | 97.30% | 98.84% | 99.61% | 99.92% | 100.00% |
| 12 | 23.92% | 55.63% | 76.08% | 90.28% | 94.60% | 97.30% | 98.84% | 99.92% |
| 14 | 9.72% | 33.56% | 55.63% | 76.08% | 84.10% | 90.28% | 94.60% | 98.84% |
| 16 | 2.70% | 15.90% | 33.56% | 55.63% | 66.44% | 76.08% | 84.10% | 94.60% |
| 18 | 0.39% | 5.40% | 15.90% | 33.56% | 44.37% | 55.63% | 66.44% | 84.10% |
| 20 | 0.00% | 1.16% | 5.40% | 15.90% | 23.92% | 33.56% | 44.37% | 66.44% |
| 22 | 0.00% | 0.08% | 1.16% | 5.40% | 9.72% | 15.90% | 23.92% | 44.37% |
| 24 | 0.00% | 0.00% | 0.08% | 1.16% | 2.70% | 5.40% | 9.72% | 23.92% |
| 27 | 0.00% | 0.00% | 0.00% | 0.00% | 0.08% | 0.39% | 1.16% | 5.40% |
| 30 | 0.00% | 0.00% | 0.00% | 0.00% | 0.00% | 0.00% | 0.00% | 0.39% |

At TD 14, with natural criticals disabled and no ordinary modifiers:

| Advantage | CF | NF | NeF | PF | NS | NeS | PS | CS | Final success |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| -2 | 306 | 280 | 275 | 132 | 140 | 163 | 0 | 0 | 23.38% |
| -1 | 0 | 306 | 280 | 275 | 132 | 140 | 163 | 0 | 33.56% |
| 0 | 0 | 207 | 186 | 182 | 231 | 234 | 256 | 0 | 55.63% |
| 1 | 0 | 115 | 99 | 96 | 323 | 321 | 342 | 0 | 76.08% |
| 2 | 0 | 0 | 115 | 99 | 96 | 323 | 321 | 342 | 83.49% |

Even when TD 30 cannot be met numerically, double advantage with no ordinary modifiers yields 33.80% final success through tier shifts. This is intentional under unrestricted tier shifting; it is not permission to attempt an ineligible action.

## 7. Reference implementation and data model

Language-neutral pseudocode (no game-specific attributes):

```text
resolve(G, W, B, R, TD, eligible_modifiers=[], eligible_advantage_sources=[], natural_criticals=true):
    assert each die is an integer in 1..6
    assert each advantage contribution is a signed integer
    raw_total = G + W + B + R
    net_modifier = sum(eligible_modifiers)
    raw_advantage = sum(eligible_advantage_sources)
    net_advantage = clamp(raw_advantage, -2, 2)
    advantage_modifier = 2 × sign(net_advantage)
    advantage_tier_shift = sign(net_advantage) if abs(net_advantage) == 2 else 0
    total_modifier = net_modifier + advantage_modifier
    modified_total = raw_total + total_modifier

    repeated = face occurring at least three times, if any
    if natural_criticals and repeated exists:
        initial_tier = 1 if repeated <= 3 else 8
        natural_critical = true
        orientation = none
    else:
        candidates = roles tied at max(G, W, B)
        priority = [B, W, G] if R <= 3 else [G, W, B]
        orientation = first role in priority belonging to candidates
        orientation_offset = {B: 0, W: 1, G: 2}[orientation]
        initial_tier = (5 if modified_total >= TD else 2) + orientation_offset
        natural_critical = false

    return RollResult(raw_total, net_modifier, raw_advantage, net_advantage,
                      advantage_modifier, advantage_tier_shift, total_modifier,
                      modified_total, initial_tier, orientation, natural_critical,
                      raw_dice=(G,W,B,R), matching_face=repeated, natural_criticals=natural_criticals)

round_effect(amount):
    assert amount >= 0
    if amount == 0:
        return 0
    return max(1, floor(amount + 0.5))

finalize(result, allowed_other_shift=0):
    return clamp(result.initial_tier + result.advantage_tier_shift
                 + allowed_other_shift, 1, 8)

apply(result, ability, context, allowed_other_shift=0):
    roller_tier = finalize(result, allowed_other_shift)
    effect_tier = 9 - roller_tier if harmful_save else roller_tier
    unrounded_amount = ability.base_amount(context) * multiplier[effect_tier]
    # The effect layer performs applicable calculations without intermediate rounding.
    # Use round_effect once where an integer magnitude is required.
    # Respect immunity, absorption, mitigation, caps and valid zero effects.
    execute numerical effect using unrounded_amount and rounding policy
    execute ability.extra_effects[effect_tier]
```

Recommended reusable components: dice resolver; universal multiplier table; ability-specific outcome data; common effect executor. Keep raw dice, raw total, ordinary modifier values and sources, net modifier, advantage sources, raw advantage sum, clamped advantage state, advantage modifier, advantage-tier shift, combined modifier, modified total, TD, initial outcome, natural critical status, independent tier shifts, final roller tier, effect tier, unrounded amounts and resolved amounts distinct for logs, UI, testing and save/reload.

Store multipliers as integer percentages (30, 45, 60, 75, 90, 100, 120, 150) if useful for reproducibility. Use exact decimal or integer/rational arithmetic where practical to avoid floating-point errors at half-integer boundaries. For an integer nonnegative base and an integer percentage with no further calculations, `numerator = base × percentage` and `max(1, floor((numerator + 50) / 100))` implement the rounding policy exactly when the numerator is positive; a zero numerator returns zero.

Probability verification can enumerate all four dice with nested loops from 1 to 6, call `resolve` for each, apply the combined tier shift and clamp, count final roller tiers, and divide counts by 1,296. Calculate expected unrounded effects as the sum of tier probability times its multiplier; for harmful saves use the reversed multiplier array.

## 8. Scope and remaining choices

This specification does not require any particular entity attributes, progression system, creature classifications, named abilities or mandatory default TD. The selection of TDs and modifier sources, modifier limits and stacking policy, advantage-source eligibility and frequency, optional independent tier-shift restrictions, status catalogue, base power curves, caps and mitigation order, effect stacking, target validity and presentation timing remain implementation or future design choices. The multiplier curve is an initial balance choice, not a playtested conclusion.

## 9. License and use

The 4Faam6 dice specification (sections 1–9) is available under either [CC BY 4.0](../../LICENSES/CC-BY-4.0.txt) or [MIT](../../LICENSES/MIT.txt), at the recipient's choice. Commercial and noncommercial use, modification and redistribution are permitted under the applicable license, without royalties. See [Licensing and attribution](../../LICENSING.md), [Branding and compatibility](../../BRANDING.md) and [Warranty, liability and support](../../DISCLAIMER.md).

## 10. 4F Core — architecture

### 10.1. Design contract

- One universal mathematical resolution system: 4Faam6.
- Beyond the dice foundation, mechanics are opt-in. No game must adopt attributes, skills, classes, levels, resources, a grid, combat or a particular progression system.
- Modules may have nested optional extensions. Dependencies are explicit and minimal; integrations do not imply mandatory dependencies.
- Reuse shared operations before introducing new formulas or exceptions. The skill-check natural-critical policy (§3.1) is the context-specific rule; tier shifting remains universal.
- Prefer meaningful bounded modifiers, direct values and capability development over redundant statistics and automatic numerical inflation.
- Provide reference implementations rather than dictate game design. A game can replace, configure or extend them.
- Define a new module only if it supplies a genuinely useful mechanical capability not already expressed cleanly by existing modules.

### 10.2. Entity-first vocabulary

An **entity** is any identifiable game object: a character, creature, vehicle, item, settlement, organization, environmental object or other game-defined thing. An entity may have any applicable components and need not have attributes, skills, abilities or resources. Use acting entity and target entity rather than assuming a character is involved. ECS (Entity Component System) is a conceptual inspiration, not a mandatory software architecture.

| Concept | Meaning |
| --- | --- |
| Entity | Identifiable object to which mechanical state may belong |
| Component | An optional collection of related entity data and behavior |
| Tag | A game-defined classification or contextual fact |
| Requirement | A predicate that must hold for an operation or action |
| Event | A recorded occurrence, e.g. an action completed or clock filled |
| Trigger | A rule responding to an event when its requirements hold |
| Operation | A defined state change, e.g. advance clock, grant skill steps, restore resource |
| Effect | An immediate or persistent consequence, potentially containing several operations |
| Quantity | A numerical amount with an explicit unit and applicable bounds |

These are shared conventions, not a required entity simulation or event-bus implementation. Games define event ordering and handling of simultaneous effects where not specified by a module. Requirements can examine tags, resources, skills, abilities, relationships, position or other installed components. A mere requirement does not consume a resource; consumption is an explicit operation. A missing optional component must not be silently treated as an existing component that can be mutated.

### 10.3. Composability

A module owns its state and operations. Other modules request those operations rather than redefining their mechanics. For example, a completed Project may call `advance_skill`; a Background may grant skill steps; a Coordinated Action contributes advantage levels. The dice resolver does not need to know why a modifier exists.

| Shared operation | Examples of callers |
| --- | --- |
| Resolve and finalize roll | Any rolled activity |
| Contribute signed roll modifier | Attributes, Skills, equipment, conditions |
| Contribute advantage levels | Coordination, abilities, circumstances |
| Shift outcome tier | Conditions, abilities, other defined effects |
| Grant skill steps / advance skill | Backgrounds, Classes, Revelations, training |
| Advance or regress clock | Projects, events, time, Dual-Clock Resolution |
| Consume / restore resource | Actions, recovery, economy, projects |
| Unlock ability | Ability Graph, advancement, project completion |

Module specifications should declare purpose, required dependencies, state, operations, default configuration, extensions, integration rules, examples and outstanding balance decisions. The SRD records authoritative rules; the Toolkit supplies nonmandatory examples and design guidance. The Engine may implement the same rules in software.

## 11. Resolution and interaction modules

### 11.1. Contested Rolls (defined)

**Dependency:** 4Faam6. Two or more eligible entities independently resolve rolls using the appropriate TDs, modifiers, critical policy and tier shifts. A contest of Skill Checks disables natural criticals. Compare final *roller* tiers, not inverted effect tiers.

Rank contestants by the descending lexicographic tuple `(final_roller_tier, G, W, B, R)`. Compare the first field; only if equal, compare the next, in the stated order. Do not compare modified totals as an intermediate tie-breaker. This uses all four distinguishable dice and intentionally gives raw luck a role within a tied tier. Equal-capability contestants are symmetric. A higher modifier improves tier opportunities but does not automatically win within a tier. Winning a relative contest does not necessarily mean achieving the underlying task (both contestants may fail). Games determine TDs and task eligibility.

If all five fields tie for first place, the game may declare a draw or choose uniformly among the tied entities. With a d6, assign equal numbers of faces to each tied entity, rerolling unused faces: two entities get three faces each; three get two each; four or five get one each with unused faces rerolled; six get one each. For more than six, use any uniform random-selection procedure. This final roll is not a 4F6 outcome roll.

Example: A has final tier 7, dice (4,3,2,6); B has final tier 7, dice (5,1,1,6). B wins on Gold. A tier 8 would beat either regardless of dice values.

### 11.2. Coordinated Actions (defined reference mapping)

**Dependency:** 4Faam6. A coordinator performs an action whose resolved outcome influences a recipient's defined action. Coordination can help or hinder; e.g. a failed boost toward a ledge can make the recipient's attempt harder. The game specifies eligible actions, costs, timing, participants and what happens if the recipient action is canceled. A Skill Check uses the usual skill critical policy.

| Coordinator's final tier | Advantage contribution to recipient |
| --- | ---: |
| Critical Failure | −2 |
| Negative Failure | −1 |
| Neutral Failure | −1 |
| Positive Failure | −1 |
| Negative Success | +1 |
| Neutral Success | +1 |
| Positive Success | +1 |
| Critical Success | +2 |

These are **advantage levels**, not additive roll modifiers. Multiple coordinators contribute to the existing sum-and-clamp rule (§3.5). No special stacking system. Avoid unlimited cost-free coordination through the game's own action economy and eligibility rules. The table is the reference configuration; games may define different outcome effects using the same operations.

## 12. Competence and capabilities

### 12.1. Attributes (defined; arrays reference)

**Dependency:** 4Faam6; independent of Skills. An attribute is itself a direct signed value from −2 to +2; there is no underlying 6–18 score or conversion formula.

| Value | Suggested interpretation |
| ---: | --- |
| −2 | Very weak |
| −1 | Below average |
| 0 | Average |
| +1 | Above average |
| +2 | Exceptional |

An eligible attribute contributes its value directly to the roll. Games determine names, number, responsibilities and selection rules. The standard approach is to select a predefined array and freely assign its entries to the game's attributes. No point buy, random attribute generation or automatic ASI mechanic in this module. Exceptional permanent changes or respecialization may be game-specific, not automatic progression.

Illustrative selectable arrays (equal sums within each attribute count; not playtested):

| Count | Specialist | Focused | Versatile |
| ---: | --- | --- | --- |
| 3 | +2, 0, −1 | +1, +1, −1 | +1, 0, 0 |
| 4 | +2, +1, 0, −1 | +2, 0, 0, 0 | +1, +1, 0, 0 |
| 5 | +2, +1, 0, 0, −1 | +2, 0, 0, 0, 0 | +1, +1, 0, 0, 0 |
| 6 | +2, +2, 0, 0, 0, −1 | +2, +1, 0, 0, 0, 0 | +1, +1, +1, 0, 0, 0 |

These arrays are a reference, not a universal balance guarantee. Different attributes may have unequal importance. Designers may supply additional arrays (including −2 weaknesses). With only three attributes, the middle array is better described as Dual Focus, and the last as Balanced; names are nonbinding. Final array sets require game-specific validation.

### 12.2. Skills and optional extensions (defined)

**Dependency:** 4Faam6; independent of Attributes. A skill represents acquired competence or counterproductive learning. An entity has one current state per skill; lack of training is not a penalty.

| State index | Name | Additive roll modifier | Availability |
| ---: | --- | ---: | --- |
| −2 | Malexpertise | −3 | Optional advanced negative-training extension |
| −1 | Malproficiency | −2 | Optional negative-training extension |
| 0 | Untrained | 0 | Basic Skills |
| +1 | Proficiency | +2 | Basic Skills |
| +2 | Expertise | +3 | Optional expertise extension |

A state index is NOT a roll modifier. No +1 or −1 skill modifiers in this reference scale. Expertise replaces Proficiency; Malexpertise replaces Malproficiency. Negative training represents acquired counterproductive habits, methods or misconceptions, not merely low natural aptitude or a lack of education. Its scope is the defined skill, not every loosely related activity. Avoid charging the same underlying weakness multiple times through unrelated modifiers unless deliberately designed.

The enabled state indices form a contiguous range around 0. Basic Skills enables 0 and +1. Expertise adds +2 independently. Malproficiency adds −1 independently. Malexpertise requires Malproficiency and adds −2; it need not require positive Expertise. The maximum state can therefore be +1 or +2, and the minimum 0, −1 or −2. A game defines its skill catalogue, which skill is eligible per check and how grants are assigned. No automatic proficiency increase with level.

### 12.3. Skill-step operations (defined)

All grants from Backgrounds, Classes, cultures, titles, other initial features and advancement use signed **steps**, not direct additive proficiency bonuses. For a creation batch, sum all simultaneous eligible grants before clamping to the enabled bounds:

```text
initial_skill_state = clamp(sum(initial_skill_step_grants), min_state, max_state)
roll_modifier = skill_modifier[initial_skill_state]
```

For permanent subsequent development, add the signed steps to the current state and clamp once for that operation or simultaneous batch. Do not bank invisible excess steps above or below the enabled bounds. Negative and positive grants can cancel within a batch. Preserve source information for explanation; do not automatically recalculate permanent development from an ever-growing history of discarded grants.

Examples (full extensions enabled): background −2 and class +1 produces state −1, Malproficiency (roll −2); two +1 grants produce state +2, Expertise (roll +3); two +2 grants and one −2 grant sum to +2 before clamping. Later training advances the current state, not the roll modifier. The handling of removable ongoing grants and partial training progress upon unrelated skill-state changes is not yet a defined rule.

### 12.4. Combining competence modules

When both modules apply, add the eligible attribute and skill modifier through the ordinary modifier system. The recommended simple configuration uses one relevant attribute and one relevant skill per check; games can define alternative eligibility. With all extensions, intrinsic competence ranges from −5 to +5, and with situational advantage from −7 to +7 before other modifiers. Ordinary trained competence without expertise reaches +4; expert competence reaches +5. These are configuration bounds, not a global cap on the dice engine. Games may use either module independently or neither.

### 12.5. Abilities (shared interface; content game-defined)

An ability specifies a capability, its requirements, cost, targets and effects. The effects may be deterministic or rolled using §§3–5. An ability can exist independently of Skills, Attributes, Classes or Ability Graphs. A skill describes competence; an ability describes something an entity can do. Specific abilities and their effects are game content.

## 13. Clocks (defined baseline)

**Dependency:** none beyond shared conventions. A clock tracks bounded progress toward an event or goal, not necessarily time. It has a positive capacity, current progress, advancement/regression triggers (as applicable), a completion effect, and optional visibility policy. A clock may be displayed as segments or a numerical counter.

Recommended baseline: clamp updates to `[0, capacity]`; a transition from incomplete to full emits completion. A completed clock remains completed unless explicitly reset or reopened by the game. A game defines whether it is one-shot, repeating, regressing, linked to another clock or competing with others; these are configurations, not different dice rules. Units may be discrete or fractional. Preserve fractions if meaningful, and use §4.1 only when a rolled numerical effect needs integer quantization. Avoid repeated rounding or minimum application.

Examples: investigation, threats, construction, countdowns, cooldowns, recurring events and skill training. A tick can represent an action, time interval, resource delivery, event or achievement. Clock capacity is not necessarily a number of hours. The exact general event lifecycle, overflow transfer and reset scheduling beyond the baseline are design-alpha decisions, to be specified if needed by an implementation.

## 14. Dual-Clock Resolution (defined reference module)

**Dependencies:** Clocks and 4Faam6. Two opposing clocks have independently configurable positive capacities and starting progress. They represent progress in a positive and negative direction. A contribution can be rolled or produce direct clock changes through meaningful events. Use the final roller tier (including all tier shifts). If the contribution is a Skill Check, natural criticals are disabled; all eight final tiers remain accessible.

### 14.1. Shared advancement table

| Final outcome | Positive clock | Negative clock |
| --- | ---: | ---: |
| Critical Failure | 0 | +3 |
| Negative Failure | 0 | +2 |
| Neutral Failure | 0 | +1 |
| Positive Failure | +1 | +1 |
| Negative Success | +1 | +1 |
| Neutral Success | +2 | 0 |
| Positive Success | +3 | 0 |
| Critical Success | +4 | 0 |

This is a fixed reference mapping of discrete outcome effects, not a replacement for the universal numerical multiplier. Do not multiply these entries by the outcome multiplier again. The same table is used for Montage and Negotiation. There is no separate negative-interest Critical Failure rule. Apply both changes atomically, then evaluate completion; do not complete the first clock before applying the second change. Direct changes without rolling may also increase or decrease clocks when justified by the game.

### 14.2. Shared completion by thirds

The clock that fills determines direction; the opposing clock's fraction determines degree. If both fill on the same update, the result is mixed. Evaluate after clamping. For integer or rational capacities compare exactly using `3 × opposing_progress` with `capacity` and `2 × capacity`; no rounding needed. Clock sizes divisible by three make physical tracking easier but are not mandatory.

| Positive | Negative | Final outcome (ordered best to worst) |
| --- | --- | --- |
| Full | Below 1/3 | Exceptional Success |
| Full | 1/3 to below 2/3 | Full Success |
| Full | 2/3 to below full | Limited Success |
| Full | Full | Mixed Outcome |
| 2/3 to below full | Full | Limited Failure |
| 1/3 to below 2/3 | Full | Full Failure |
| Below 1/3 | Full | Exceptional Failure |

The names are generic reference labels; the consequences are supplied by the implementation. For a capacity of 9, the three incomplete bands are 0–2, 3–5 and 6–8. While neither is full the process is ongoing. Voluntary ending, external time limits, and interruption may be supported by the implementation; the module does not dictate their outcome. A terminal result is recorded once. Restarting or reopening is explicit.

## 15. Projects (defined structure)

**Dependency:** Clocks. A Project is a structured activity with precisely four essential properties:

| Property | Responsibility |
| --- | --- |
| Duration | Required progress; capacity of its clock, not necessarily elapsed time |
| Requirements | Conditions, resources, tools, abilities, participants, etc. |
| Tick | What advances progress and the base amount of progress |
| Goal | Completion operation or effect |

Requirements may be evaluated at start, at each tick, or at completion, as configured; distinguish presence from consumption. A tick can be deterministic or optionally resolved by 4Faam6. A rolled numerical tick uses the universal multiplier and rounding rules, not a bespoke curve. A game defines the cost, trigger and participants of each tick. On completion execute the goal according to the clock's completion policy. Projects may be used without a Downtime or Economy module.

Examples include skill training, crafting, construction, research, community service, rehabilitation and technology development. The game defines recipes, costs and outcomes. These do not require independent progression machinery.

## 16. Ability Graphs and development

### 16.1. Ability Graphs (defined concept; detailed schema reference)

**Dependencies:** Abilities and Requirements; advancement is optional. The official name is Ability Graph, not Skill Tree. A tree is a special case. Nodes grant or improve capabilities, and links express acquisition requirements. Support multiple entry points, branches, convergence, alternative prerequisites and cross-specialization. Node properties include the ability or upgrade, prerequisites, optional acquisition cost, optional exclusivity, optional ranks and unlock effects. Recommended: use a directed acyclic graph for mandatory prerequisite links; validate that nodes are reachable, and let games define AND/OR prerequisite conditions. Graphs may be used instead of Classes, alongside Classes, or not at all. Entities may simply have unique abilities. Technology, vehicle upgrades and settlement development can reuse this mechanism. Exact graph schema, rank rules and respecialization are open.

### 16.2. Skill Revelation (defined optional extension)

**Dependency:** Skills. A revelation is a breakthrough in learning or unlearning, not necessarily supernatural.

| Reward | Operation |
| --- | --- |
| Minor Revelation | Advance one eligible skill by one enabled state step |
| Major Revelation | Advance two different eligible skills by one enabled state step each |

Use the existing skill-step operation and enabled bounds. Do not skip states or award two steps to the same skill through a Major Revelation by default. A Revelation may be implemented as a feat, title reward, talent, milestone reward, quest reward or an independent advancement option; no Feats module required. It can bypass a conventional training project. Games define frequency and eligibility, including what happens if a skill is already at maximum or has a project in progress. One step is not always one modifier point; balance rewards accordingly.

### 16.3. Advancement (planned interface)

Advancement supplies opportunities to acquire capabilities or other rewards. Experience, milestones, practice, accomplishments, time and narrative breakthroughs are possible reference configurations. Levels, feats, titles and progression currencies are optional, not default prerequisites. No universal experience curve or reward budget is specified. Training and Revelation can work without a general Advancement module.

## 17. Resources, recovery and activities

### 17.1. Resources (defined concept; detailed lifecycle planned)

A resource is a game-defined quantity belonging to an entity or shared pool, optionally bounded by a capacity. Operations include gain, spend, restore and change capacity; games define units, valid ranges, costs, overflow and insufficient-resource behavior. Examples: integrity, health, energy, fuel, currency, materials, morale and action points. Use an atomic check-and-consume operation when multiple costs must all be satisfied (recommended interface). No universal HP, mana or death rules.

### 17.2. Recovery (reference configurations)

**Dependency:** Resources. Recovery defines how a resource is replenished. Rest is one possible trigger, not a prerequisite. Different resources can use different recovery models in the same game.

| Configuration | Behavior |
| --- | --- |
| Partial short / full long rest | Short rest restores a configured amount; long rest restores to maximum |
| Partial short / partial long rest | Both restore configured amounts; the short rest normally restores less |
| Resource-based | Consume a configured quantity of one resource to restore another (e.g. X units of Y for Z units of another resource) |

Recovery may also be time-, turn-, event-, action- or externally triggered; a non-regenerating resource has no automatic recovery. Fixed amounts, percentages and full replenishment are possible. A rolled numerical recovery uses the normal multiplier. Games define rounding, capacity, conversion granularity, excess and actual costs. Repeated short rests should have meaningful time or opportunity costs where relevant.

### 17.3. Rest and Downtime (planned interfaces)

Rest is a defined period or action during which recovery and other permitted activities may occur. Rest durations, interruption, availability and restrictions are game-specific. Downtime allocates time or activity opportunities outside the game's ordinary action sequence; it can include training, crafting, community service, work, research, relationships, maintenance or recovery. A Project can occur during downtime or through ordinary story events. Neither training nor a project requires formal downtime. Games choose hours, days, turns, downtime actions or abstract events; no mandatory calendar.

## 18. Entity customization and other module catalogue

Entity Customization replaces Character Customization throughout the framework. Backgrounds, Classes, Feats and Titles are optional ways of assigning or developing entity components. They may describe people, vehicles, institutions, settlements or any appropriate entity. None is mandatory.

### 18.1. Backgrounds, Classes, Feats and Titles (partial definitions)

A Background package may grant beneficial and detrimental skill steps reflecting prior experiences, plus other game-defined components. When negative training is enabled, reference background design encourages meaningful strengths and weaknesses; a game without it uses compatible packages. Classes may grant choices or fixed packages of skill steps, abilities or resources. Feats and Titles may grant any permitted mechanical operations, including Revelations. Resolve simultaneous skill grants with §12.3; do not add proficiency modifiers directly. No universal class structure, package size, feat frequency or point-buy budget. Balance packages against actual skill frequency and stakes, not merely signed step sums. Avoid granting arbitrary positive benefits in exchange for unused negative skills unless deliberately balanced.

Example packages (illustrative, not balanced): Merchant grants Negotiation +1 step and Appraisal +1; Dogmatic Scholar grants History +2, Research +1 and Open Inquiry −2; an unrelated Class granting Open Inquiry +1 results in Malproficiency if the extensions are enabled. These are particular entity histories, not claims about professions generally.

### 18.2. Planned module catalogue

These entries describe scope, not complete rules. Each game may implement its own version. No mandatory game-design conventions are implied.

| Category | Module / interface | Responsibility and reference direction |
| --- | --- | --- |
| Gameplay infrastructure | Time | Events and units that define temporal progression |
| Gameplay infrastructure | Action Economy | Action eligibility, timing, cost, activation and optional reactions; begin with the tactical implementation needed by the first game, add alternatives later |
| Gameplay infrastructure | Conditions / persistent effects | Named states, triggers, duration, stacking, removal and effects; timing depends on the selected time/action implementation |
| Gameplay infrastructure | Spatial Systems | Position, adjacency, distance, range, areas, terrain and visibility; first reference implementation is a hexagonal grid |
| Possession and exchange | Items | Object definitions and properties |
| Possession and exchange | Inventory | Possession, storage, optional capacity/containers |
| Possession and exchange | Equipment | Equipped benefits via shared effects; optional charges/durability |
| Possession and exchange | Economy | Exchange, payment, barter and services; no required currency or market model |
| Relationships | Relationships / Reputation | Game-defined links, trust, standing and related tags, quantities or clocks |

Action economy, time and conditions need concrete reference implementations before generalized details are finalized. No universal action points, initiative order, cooldown length, condition list or status interaction is defined. Hexagonal grids are preferred for the first tactical reference, not required; square grids, zones, continuous space and abstract positions are valid game choices. Tags, requirements and triggers are shared vocabulary (§10), not additional mandatory subsystems.

## 19. 4F Toolkit — initial reference implementations

Reference implementations are usable patterns assembled from existing operations. They may supply names, starting values and consequences, but they do not amend core rules. A designer may adopt or replace them. The following three are the most developed examples.

### 19.1. Skill Training — a Project

**Dependencies:** Skills and Projects (therefore Clocks). Optional integrations: Economy, Downtime, time/action modules. Training uses clock-based progress; a game may choose hours as its tick unit.

An entity finds an appropriate instructor or another game-defined eligible way to learn. A training project advances one skill by one state when its clock fills. The game defines instructor qualifications, fees, session requirements and meaningful ticks. Partial progress is retained between sessions unless the game defines an interruption or regression condition. Training may occur during downtime or through story events.

Recommended capacity progression doubles at each successive enabled transition. Let `C0` be the capacity of the first enabled transition; transition index `n` starts at zero from the lowest enabled state. `capacity(n) = C0 × 2^n`. Games may override the capacity schedule. Enabling or disabling extensions changes the indexing if `C0` remains unchanged; designers who want the same positive-training duration across configurations should choose the base accordingly or specify explicit capacities.

Example with all skill states and C0 = 4:

| From | To | Capacity | Cumulative progress from lowest state |
| --- | --- | ---: | ---: |
| Malexpertise | Malproficiency | 4 | 4 |
| Malproficiency | Untrained | 8 | 12 |
| Untrained | Proficiency | 16 | 28 |
| Proficiency | Expertise | 32 | 60 |

**Optional Training Roll:** at the end of a session, roll unmodified 4F6 against TD 14, with natural criticals enabled (this measures session effectiveness, not the skill's performance). The base progress of that session is multiplied by the universal outcome multiplier. No further bespoke table. Without this option, ticks contribute deterministic progress. Example with base progress 2: CF 0.6, NF 0.9, NeF 1.2, PF 1.5, NS 1.8, NeS 2, PS 2.4, CS 3. If integer progress is required, apply §4.1 once; the example CF becomes 1, CS 3. Fractional progress avoids loss of distinctions and rounding-based session splitting exploits. At base 1 with integer rounding most tiers collapse to 1 or 2; select units accordingly. Expected unrounded progress is 0.845756 times base at TD 14 (before completion/overflow). A paid instructor charges for actual sessions/time or other configured costs, not the lucky effective progress. No separate pass/fail advancement roll after the clock completes.

**Open integration decisions:** overflow between successive training projects, training interrupted by a Revelation or other skill grant, teacher availability, and payment schedule. Recommended for an initial game: one project per target transition, no automatic carryover without an explicit rule, and resolve or reconfigure obsolete projects when their source state changes. These are proposed handling policies, not settled universal constraints.

### 19.2. Montage — a Dual-Clock implementation

**Dependencies:** Dual-Clock Resolution. Optional integration: Coordinated Actions, Attributes, Skills, time/action systems. The positive clock is Progress; the negative clock is Complications. Participants address distinct challenges within a shared objective. Configure clock capacities, starting values, participation opportunities, eligible contributions, and optional deadlines for the particular scene. The GM/game determines whether a contribution requires a check, makes a direct change, or is not meaningful. Use the shared table and shared thirds evaluation in §14, including simultaneous completion. No second montage-specific resolution table.

Example: recovering manuscripts before a storm, Progress capacity 9 and Complications capacity 6. A Neutral Success adds 2 Progress, a Positive Failure adds 1 to both. If Progress fills while Complications is 0 or 1, Exceptional Success; with 2 or 3, Full Success; with 4 or 5, Limited Success. If Complications fills first, the corresponding Progress fraction yields a degree of failure. Both filling simultaneously yields Mixed Outcome. The game's fiction determines the seven consequences (e.g. all manuscripts recovered, damage or losses, partial recovery, or none). A deadline or voluntary ending is a game-defined conclusion, not an automatic new roll rule.

### 19.3. Negotiation — a Dual-Clock implementation

**Dependencies:** Dual-Clock Resolution. Optional integrations: Skills, Attributes, Relationships, Reputation and Coordinated Actions. The positive clock is Interest; the negative clock is Resistance. Interest represents willingness to accept a proposal; Resistance represents opposition, distrust, impatience or exhaustion. Their capacities and starting values are independently configurable. Existing relationships and circumstances may affect starting values. A proposal must be eligible to negotiate in the fiction; a roll is not mind control.

Define Motivations (arguments/actions that resonate positively) and Pitfalls (arguments/actions that negatively influence the target). They are contextual sources of advantage/disadvantage: a relevant motivation may supply +1 advantage level, a pitfall −1, particularly strong circumstances ±2, according to the game/GM. Sum and clamp sources normally; no new advantage rule.

Participants make meaningful arguments or actions. The game/GM determines whether a contribution directly changes either clock through roleplaying, requires a check, or produces no effect. Repeating an argument is judged by the game/GM; no mandatory argument-use tracking or restriction table. Apply both clock changes simultaneously using the **same table** as Montage. Apply the **same thirds completion rule** and map to offers:

| Shared outcome | Negotiation example | Montage example |
| --- | --- | --- |
| Exceptional Success | Exceptional offer | Exceptional success |
| Full Success | Favorable offer | Complete success |
| Limited Success | Acceptable offer with possible conditions | Success with complications |
| Mixed Outcome | Compromise | Mixed outcome |
| Limited Failure | Unfavorable offer | Failure with substantial progress |
| Full Failure | Poor offer | Failure with limited progress |
| Exceptional Failure | Refusal | Complete failure |

These are suggested interpretations; designers define actual offers and consequences. Participants may accept an available offer or withdraw voluntarily before either clock fills. The voluntary result is the offer accepted or the fictional state upon withdrawal, not automatically a terminal band. When a clock fills, the negotiation concludes with the configured final offer (or refusal); the participant is not forced to accept an offer.

### 19.4. Other reference implementations (planned)

| Reference | Underlying components |
| --- | --- |
| Crafting / construction / research / community service | Projects, Clocks, optional Resources, Items, Entities, Relationships |
| Technology progression / vehicle upgrades | Ability Graphs, optional Projects |
| Tactical movement | Hexagonal Spatial System, Actions |
| Tactical action economy and turn-based conditions | Time, Actions, Resources, Effects |
| Rest configurations | Rest, Recovery, Resources |
| Entity creation | Attributes, Backgrounds, Classes, skill-step grants |
| Investigation / diplomacy / collaborative challenges | Dual-Clock Resolution, optional Coordination |
| Information visibility / fog of war | Entity state, tags, requirements, game-defined visibility |
| Ownership / control / grouping / lifecycle | Entity components and game-defined operations |
| Random tables / procedural generation | Game-defined generation and selection rules |

Objectives, victory/defeat conditions, encounters, quests, world generation, control, ownership, factions, information visibility and entity lifecycle are game design, not mandatory framework modules. The Toolkit may offer examples for them. A game may invent original mechanics and content beyond the framework.

## 20. Ecosystem, dependencies and implementation scope

### 20.1. Dependency summary

| Module or extension | Required mechanics | Optional integrations |
| --- | --- | --- |
| Attributes | 4F6 | Skills |
| Skills | 4F6 | Attributes |
| Expertise | Skills | — |
| Malproficiency | Skills | — |
| Malexpertise | Malproficiency | Expertise (independent) |
| Contested Rolls | 4F6 | Skills, Attributes |
| Coordinated Actions | 4F6 | Actions, Skills |
| Clocks | Shared conventions | Time, events |
| Dual-Clock Resolution | Clocks, 4F6 | Skills, Coordination |
| Projects | Clocks | 4F6 rolls, Resources, Downtime |
| Ability Graphs | Abilities, Requirements | Advancement, Classes, Projects |
| Skill Revelation | Skills | Feats, Titles, Advancement |
| Skill Training (reference) | Skills, Projects | Economy, Downtime, Training Roll |
| Training Roll (extension) | Skill Training, 4F6 | — |
| Montage (reference) | Dual-Clock Resolution | Skills, Coordination, Time |
| Negotiation (reference) | Dual-Clock Resolution | Skills, Relationships |
| Recovery | Resources | Rest, time/actions |
| Rest / Downtime | Shared conventions | Recovery, Projects |
| Entity customization | Shared conventions | Any component explicitly granted |

All are grounded in the 4Faam ecosystem; a dependency means the particular mechanic is needed, not that the whole framework must be installed. Planned modules will declare their own detailed dependencies when specified.

### 20.2. Suggested module categories

- Resolution and Interaction: Contested Rolls, Coordinated Actions.
- Competence and Capabilities: Attributes, Skills (extensions), Abilities.
- Progress and Development: Clocks, Dual-Clock Resolution, Projects, Ability Graphs, Revelations, Advancement.
- Entity Customization: Backgrounds, Classes, Feats, Titles.
- Resources and Activities: Resources, Recovery, Rest, Downtime.
- Gameplay Infrastructure: Action Economy, Time, Conditions, Spatial Systems.
- Possession and Exchange: Items, Inventory, Equipment, Economy.
- Relationships: Relationships, Reputation.

Categories organize documentation, not dependency layers. Toolkit reference patterns are separate from primitive mechanics. A tactical arena game might select attributes, abilities, resources, hexagonal movement and actions without Skills; a life simulator might use Skills, Training Projects, resources, economy and relationships without a grid; a narrative game might use Skills, Revelations and Dual-Clock Resolution without classes or levels.

### 20.3. Documentation and implementations

The [versioned specifications](../README.md) define the framework and its dice foundation. The [4F Core](../../core/README.md), [4F Modules](../../modules/README.md), [4F Toolkit](../../toolkit/README.md) and [4F SRD](../../srd/README.md) organize access to shared mechanics and reference patterns. The [implementations directory](../../implementations/README.md) identifies optional software, including the separately released FourFaam Dice Engine v0.1.0. The dice engine is not an implementation of the complete framework.

## 21. Verification, design scope and acknowledgments

### 21.1. Release scope

Design alpha v0.1.0 is ready for implementation and playtesting, not a claim that every module is complete. The probability references in §6 cover both enabled and disabled natural-critical configurations. Enumerations describe mathematical behavior, not actual gameplay balance.

Before a stable SRD release, validate the following:

- Every dice combination, critical override configuration, tie orientation and advantage state; final-tier shifts and inversion; exact arithmetic and rounding; examples in the resolver.
- Contested roll ordering and unbiased random tie resolution; effect of competence on within-tier ties.
- Attribute arrays and game-specific skill importance; balance of negative training and Revelations; disabled extensions, grant batching and temporary grants.
- Clock lifecycle, simultaneous completion, thirds boundaries, project overflow, training progress under unrelated skill changes, quantization and tick granularity.
- Resource costs/caps, action/time/condition implementations, graph prerequisite validation, and other planned modules.
- Actual playtests of reference configurations, especially the effect of strong advantage sources, dual-clock pace and capacities, and game-specific consequence tables.
- Independent implementation review and further verification appropriate to the intended use.

### 21.2. Acknowledgments and licensing

Acknowledgments: Draw Steel (MCDM) inspired selectable-array character creation, montage and structured negotiation; D&D Fourth Edition provides an example of group skill challenges; Blades in the Dark is an inspiration for progress clocks; entity-component architecture inspires the shared entity model. These credits describe inspiration, not endorsement or a claim of compatibility with those games. 4Faam uses original rules wording and its own mechanical mappings; no external license is adopted merely by acknowledging inspiration. 4Faam is available for royalty-free commercial and noncommercial use under the applicable [licenses](../../LICENSING.md). Third-party rights remain subject to their own terms. See the [brand-use policy](../../BRANDING.md) for optional compatibility descriptions.

### 21.3. Defined mechanics and open design choices

The defined foundation includes direct −2…+2 attributes, selectable arrays instead of point buy/rolling/ASI, signed skill states and step grants, natural-critical-free Skill Checks with unrestricted tier shifts, colored-dice contested ordering, coordination through advantage, clock-based training, the shared dual-clock advancement and thirds rules, the four-part Project, Ability Graphs, and entity-first terminology. Proposed array values, TD names, recovery quantities, graph schemas, some clock lifecycle details, module-specific content and future reference implementations are not locked as universal rules. No unsupported implementation is presented as complete.
