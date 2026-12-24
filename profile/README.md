<img src="assets/orc-profile-hero.webp" width="100%" alt="OpenRollClient illustration: a painted 3D hex board with miniatures and dice on a wooden table beside an open grimoire, under polyhedral dice constellations in a violet night sky." />

<p align="center">
  <a href="https://openrollclient.com/">Website</a> · <a href="https://store.steampowered.com/app/3325630/">Steam</a> · <a href="https://x.com/OpenRollClient">X</a> · <a href="mailto:contact@openrollclient.com">contact@openrollclient.com</a>
</p>

## A 3D virtual tabletop for roleplaying and board games

OpenRollClient (ORC) is a playable 3D tabletop game and the toolset to run your
own. Create a character, paint a miniature, roll dice, and set up your next
encounter. During play, game masters can look up creatures in the illustrated
Grimoire while the board stays open.

Built by game masters with more than 20 years of tabletop experience, around a
straightforward goal: make it easier to organize, run, and play tabletop games
without fighting the tool.

**Platform** · 3D hex and square boards, character creation, miniature painting,
3D dice, illustrated Grimoire, scenarios, and real-time multiplayer on web and
desktop.

**Tech** · Headless TypeScript core, Go multiplayer relay and tooling, a
SvelteKit view with 3D rendering, and SQLite plus IndexedDB storage.

<p align="center">
  <a href="assets/orc-profile-constellation.webp"><img src="assets/orc-profile-constellation.webp" width="48%" alt="Painted concept illustration of the Feature Constellation in Web Mode: a central violet d20 orbited by constellation nodes for campaigns, boards, grimoire, dice, and miniatures." /></a>
  <a href="assets/orc-profile-tabletop.webp"><img src="assets/orc-profile-tabletop.webp" width="48%" alt="Painted concept illustration of an OpenRollClient session: miniatures on a 3D hex board with a ruined tower, dice on the table, an open illustrated grimoire, and dice constellations in the night sky." /></a>
  <br />
  <sub>Feature Constellation in Web Mode · 3D board and illustrated Grimoire — concept illustrations</sub>
</p>

## What we build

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
