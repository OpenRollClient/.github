<div align="center">

# OpenRollClient

**A 3D virtual tabletop for roleplaying and board games.**

Create a character, paint a miniature, roll dice, and set up your next encounter.

[Website](https://openrollclient.com/) · [Steam](https://store.steampowered.com/app/3325630/) · [X](https://x.com/OpenRollClient) · [Email](mailto:contact@openrollclient.com)

</div>

---

## What we build

OpenRollClient (ORC) is a playable 3D tabletop game and the toolset to run your
own. It is built by game masters with more than 20 years of tabletop experience,
around a straightforward goal: make it easier to organize, run, and play tabletop
games without fighting the tool.

The game runtime is developed privately. The repositories here hold the public
pieces around it: the CLI and MCP bridge, engine kernels, standalone libraries,
content packages, and license references.

## Featured repositories

| Repository | What it is for |
| --- | --- |
| [**orc-cli**](https://github.com/OpenRollClient/orc-cli) | Run commands against a paired game from a shell or AI assistant. No MCP client or cloud account required. |
| [**orc-mcp**](https://github.com/OpenRollClient/orc-mcp) | Connect MCP clients to a paired game in Steam or Chrome. The game confirms effects. |
| [**orc-engine**](https://github.com/OpenRollClient/orc-engine) | Deterministic board generation and dice throw physics in one compiled WebAssembly module. |
| [**orc-docs**](https://github.com/OpenRollClient/orc-docs) | Task state as folders in Git, with the OGT CLI, templates, and runnable example boards. |
| [**orc-content**](https://github.com/OpenRollClient/orc-content) | Content packages, catalogs, and the public spell library. |
| [**orc-licenses**](https://github.com/OpenRollClient/orc-licenses) | Official licenses, Terms of Service, Privacy Policy, and Steam EULA. |

## Building blocks

- **Board and dice kernels** — [`orc-bgs-wasm`](https://github.com/OpenRollClient/orc-bgs-wasm),
  [`orc-dice-physics-wasm`](https://github.com/OpenRollClient/orc-dice-physics-wasm),
  [`bgs`](https://github.com/OpenRollClient/bgs),
  [`dice`](https://github.com/OpenRollClient/dice),
  [`rng`](https://github.com/OpenRollClient/rng)
- **Libraries and UI** — [`grid`](https://github.com/OpenRollClient/grid),
  [`tweens`](https://github.com/OpenRollClient/tweens),
  [`observable`](https://github.com/OpenRollClient/observable),
  [`guid`](https://github.com/OpenRollClient/guid),
  [`flags`](https://github.com/OpenRollClient/flags),
  [`orc-ui`](https://github.com/OpenRollClient/orc-ui)
- **Companion and test tooling** — [`orc-orky`](https://github.com/OpenRollClient/orc-orky),
  [`bots`](https://github.com/OpenRollClient/bots)
- **Content and assets** — [`orc-content-base`](https://github.com/OpenRollClient/orc-content-base),
  [`orc-content-package-dice`](https://github.com/OpenRollClient/orc-content-package-dice),
  [`orc-content-package-vfxs`](https://github.com/OpenRollClient/orc-content-package-vfxs),
  [`orc-vfx`](https://github.com/OpenRollClient/orc-vfx)

## Roadmap

Public product progress is generated from the same tracker the team works from —
no hand-maintained percentages.

<!-- BEGIN:ORC-ROADMAP -->
Roadmap progress is updated automatically from the OpenRollClient project.
<!-- END:ORC-ROADMAP -->

---

Have a bug report or suggestion? Email [contact@openrollclient.com](mailto:contact@openrollclient.com)
or open an issue on the relevant repository.
