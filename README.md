# 4Faam — Game Design Framework

**چهارفام · 4F**

*One foundation. Endless possibilities.*

**v0.1.0 — Design Alpha** · [Specifications](specifications/README.md) · [License](LICENSING.md) · [Changelog](CHANGELOG.md)

4Faam is a modular, genre-agnostic game design framework for tabletop and digital games. It offers reusable mechanical building blocks rather than a complete game or a mandatory ruleset. Designers may combine, configure, replace and extend mechanics to create their own games, worlds and objectives.

## One foundation, optional modules

**4Faam6 (4F6)** uses four distinguishable six-sided dice. All four contribute to the total and natural critical detection; Gold, White and Black determine orientation, and Red resolves orientation ties. A roll produces one of eight ordered outcomes. The foundation also defines additive modifiers, five advantage states, numerical scaling and tier shifts. *Four dice. Countless worlds.*

Everything beyond the dice foundation is optional. No game is required to use attributes, skills, classes, levels, combat, a grid or a particular progression system. Modules can have explicit dependencies on other mechanics. The shared vocabulary is entity-first; it does not prescribe a software architecture.

| Part | Purpose |
| --- | --- |
| [4Faam6](dice/README.md) | Dice and mathematical foundation |
| [4F Core](core/README.md) | Shared concepts and operations |
| [4F Modules](modules/README.md) | Opt-in reusable mechanics |
| [4F Toolkit](toolkit/README.md) | Configurable reference patterns |
| [4F SRD](srd/README.md) | Rules documentation and navigation |
| [4F Engine](implementations/README.md) | Optional software implementations |

## Start here

- **Game designers:** read the [complete foundational specification](specifications/v0.1.0/4Faam-v0.1.0.md) and choose only the mechanics you need.
- **Dice-only projects:** use the [standalone 4Faam6 specification](specifications/v0.1.0/4Faam6-Dice-System-v0.1.0.md). No other modules are required.
- **Developers:** see the [published dice engine](implementations/README.md) for Rust, WebAssembly, JavaScript and TypeScript.
- **Mathematical analysis:** see the [exact probability reference](mathematics/README.md).

## Status and scope

This is the foundational design alpha. Defined rules are the current design baseline; reference configurations are suggested starting points; planned mechanics are incomplete. Exact mathematical probabilities are not proof of playtested gameplay balance. The published dice engine is not an implementation of the entire framework. A stable SRD and broader software engine are future work.

The [license notice](LICENSE) and [licensing policy](LICENSING.md) define the permissions for this framework. Nothing in this repository grants rights to unrelated game content or third-party assets.

## Free to build

Use 4Faam for commercial or noncommercial projects, without royalties or registration. Adapt and redistribute licensed material, or keep your original game code and content proprietary, subject to the applicable licenses. Attribution is required where the license requires it; no front-cover branding is mandatory. Official compatibility branding is optional: see [BRANDING.md](BRANDING.md).

## Acknowledgments

The foundational specification credits Draw Steel (MCDM), D&D Fourth Edition, Blades in the Dark and entity-component architecture as inspirations. These acknowledgments do not imply endorsement, compatibility, license adoption or revenue sharing.

Created by Mohammad Hasanzadeh. See [CONTRIBUTING.md](CONTRIBUTING.md) and [DISCLAIMER.md](DISCLAIMER.md). No maintenance, support, certification or future development is promised.
