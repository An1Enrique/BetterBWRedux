# Project Holon: BetterBWRedux — v1.0.1 Early Access

**Gen 1–9 AllDex + Drayano-style Rebalance Mod** for **Pokémon Black (`Eidos 0.2.9+`)**

## What's New in v1.0.1-ea
- **Fixed Pokédex registration crash** when catching any Gen 6–9 Pokémon (both USA & EUR ROMs): compressed all 516 added Pokédex mini-icons (`a/1/6/7`) to LZ10 and wrapped all 1,504 Pokédex flavor entries (`235`/`236` EN+ES) to ≤3×35 chars.
- **Polished 506 Gen 6–9 animated sprites**: eliminated floating cross-node fragments (e.g. Rookidee) and widened UV inset for cleaner rendering in both Classic and Remaster modes.
- **National Dex auto-unlock**: reliably enables National Dex on any save after taking 1 step.
- **Clean startup**: removed 5 unsupported entries from `ability_handlers.txt` (0 warnings).

## Features / Características
- **Complete AllDex (1,025 Pokémon + 140 Regional Forms)** — 100% catchable in-game without hacks, with 1:1 animated Gen 6–9 sprites and full **Fairy Type** integration.
- **27 Overhauled Boss & Rival Battles** — Gen 6–9-rich teams (`1 Gen 1–4 · 1–2 Gen 5 · 3–4 Gen 6–9`), 5 **VGC Doubles** battles (Elesa, Skyla, Brycen, Grimsley, Caitlin), smart AI & real competitive items.
- **178 Rebalanced Pokémon & Modern Learnsets** — All 649 classic species upgraded to Gen 8–9 learnsets, 20 new reusable TMs (`TM96–TM115`), and useful HMs.
- **100% Legendaries & Mythicals Obtainable** — 5 Unova Mythicals in story events + all 90 remaining Legendaries/Mythicals + Galarian Birds distributed across 10 thematic Post-League zones.
- **Quality of Life (`settings.txt`)** — Optional Medal Level Caps (`15 → 80`), `1.5× EXP`, modern Party Exp. Share, 10₽ Rare Candies, Linking Cord, Ice Stone, Past/Future Stones with custom 24×24 bag icons.

## Installation (Eidos 0.2.9+)
1. Download `alldex.bw` from **Releases**.
2. Place `alldex.bw` in your Eidos profile's `mods/` folder:
   - Windows: `%APPDATA%\eidos\profiles\<Profile>\mods\alldex.bw`
3. Load your own clean Pokémon Black ROM in Eidos and enable **Project Holon: BetterBWRedux**.

## Credits / Créditos
- **Mod & Rebalance:** [An1Enrique](https://github.com/An1Enrique)
- **Eidos & Kenon Engine / Framework:** [Project Holon](https://github.com/Project-Holon)

*(No copyrighted ROM files are distributed in this repository.)*
