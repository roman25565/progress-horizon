# Progress

One mod to install for players of the Progress server on [Horizon](https://playhorizon.dev) (Minecraft: Java Edition
26.4.1 in Rust). It has no code of its own: it lists the server's client mods as dependencies, pinned by version (the map by range), so the
launcher installs all of them with it. The same set also comes as the modpack `hub_pack` ("Progress: Server Pack").

**Needs Horizon 26.4.1 (Nightly 2026-12-24, `ee172b7`, or later) and launcher 0.2.125 or newer** (older launchers
can't build Create). Make an instance on that version, search the mods for *Progress* and install it. Afterwards add
the server address in Multiplayer yourself.

Version 2.3.2:

| Mod | Version | What it does |
| --- | --- | --- |
| `hub_authme` (Progress: Login) | 0.6.1 | the server's access check |
| `serverkeys` (Progress: Keys) | 0.14.7 | keys and screens for the server's mods |
| `stackoptimized` (Progress: Stack Sizes) | 2.3.0 | every item to 64 (tools stay 1), as the server |
| `hub_effortless` (Progress: Building) | 0.4.3 | build modes, opened by the server (menu: numpad Enter) |
| `horizonmatica_plus` (Horizonmatica+, from keksi2k's Horizonmatica) | 0.6.3 | schematics and the printer |
| `perkgate_horizonmatica` (Progress: Printer Gate) | 0.3.1 | Horizonmatica+ opens with a server perk |
| `hub_atlas` (Progress: Atlas) | 0.4.1-hub.4 or newer 0.4.x | minimap and world map, surface only |
| `fpsprof` (FPS Profiler) | 0.3.0 | `/fps`; once a minute tells the server the FPS, long frames, ping and blocks it put back (off: `/fps report off`) |
| `hub_jei` (Progress: JEI, from Jei by Dinorap4009 / Hark) | 0.5.0-hub.6 or newer 0.5.0 builds | item and recipe viewer with Create's machine recipes; R recipes, U uses, Ctrl+O hides it |
| `create_rs` by leanwrldd | 0.1.10 | Create |

Version 1.0.0 is the 26.3 set (Nightly 2026-12-06, `11cd443`). Voice chat is not included: no Simple Voice Chat
client in the registry builds on 26.4.1 yet.

The source is `mod/` (`horizon-mod.toml` lists the dependencies). Licence: MIT; each mod keeps its own.
