# Progress

One mod to install for players of the Progress server on [Horizon](https://playhorizon.dev) (Minecraft: Java Edition
26.3 in Rust). It has no code of its own: it lists the server's client mods as dependencies, pinned by version, so the
launcher installs all of them with it.

**Needs Horizon Nightly 2026-12-06 (`11cd443`).** In the launcher: new instance › Version › the Dec 6 update; then
search the mods for *Progress* and install it. Afterwards add the server address in Multiplayer yourself, and check
Horizonmatica's keys in Options › Controls (some may clash with the map on M).

| Mod | Version | What it does |
| --- | --- | --- |
| `hub_authme` (Progress: Login) | 0.6.0 | the server's access check |
| `serverkeys` (Progress: Keys) | 0.14.5 | keys and screens for the server's mods |
| `stackoptimized` (Progress: Stack Sizes) | 2.2.0 | the server's stack sizes |
| `hub_effortless` (Progress: Building) | 0.4.1 | build modes, opened by the server |
| `horizonmatica` by keksi2k | 0.5.5 | schematics |
| `perkgate_horizonmatica` (Progress: Printer Gate) | 0.2.1 | the printer opens with a server perk |
| `hub_atlas` (Progress: Atlas) | 0.4.1-hub.3 | minimap and world map, surface only |
| `create_rs` by leanwrldd | 0.1.7 | Create |

The source is `mod/` (`horizon-mod.toml` lists the dependencies). Licence: MIT; each mod keeps its own.
