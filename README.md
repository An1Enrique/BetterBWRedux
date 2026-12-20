# Project Holon: BetterBWRedux — v1.2.0 Early Access ("Competitive & Animations Update")

**Gen 1–9 AllDex + 99 Official Megas & Primals + 361 Custom 3D Move Animations + 61 Gen 6–9 Abilities + 12 Gen 6–9 Held Items** for **Pokémon Black (`Eidos 0.2.11+`)** — **100% Bilingual (English & Spanish)**

- **Live Bilingual Guide (ES / EN):** [an1enrique.github.io/BetterBWRedux](https://an1enrique.github.io/BetterBWRedux/) ([English direct link](https://an1enrique.github.io/BetterBWRedux/?lang=en))

## What's New in v1.2.0-ea ("Competitive & Animations Update")
- **361 Custom 3D Battle Animations (`a/0/6/6/560..=920`):**
  - Every single Gen 6–9 move now plays its own native BW1 3D particle choreography (**31 handcrafted signature animations** including *Moonblast, Play Rough, Dazzling Gleam, Dragon Ascent, Geomancy, Spirit Shackle, Spectral Thief, Behemoth Blade, Ivy Cudgel, Blood Moon, Make It Rain, Glaive Rush, Population Bomb, Flower Trick, Torch Song, Aqua Step*, plus **330 multi-archetype scripts** with dual-tone type palettes).
- **361 Rebuilt Gen 6–9 Move Mechanics (`move_handlers.txt` + `move_kinds.txt`):**
  - Rebuilt directly from Pokémon Showdown data using native BW1 templates & `eidos 0.2.11` handlers (`74` custom handlers, `65` stat-change moves, `25` status moves, `10` drain/recoil, `12` multi-hit, `0` broken status moves — *Parting Shot, Strength Sap, Topsy-Turvy, Sticky Web, Terrains, King's Shield, Spiky Shield, Baneful Bunker, Freeze-Dry, Flying Press, Thousand Arrows, Spectral Thief*, etc. all work accurately!).
- **61 Working Gen 6–9 Abilities & Clean Bilingual Descriptions:**
  - Expanded from 20 to **61 functional Gen 6–9 abilities** (`57` native C handlers + `8` precision battle rules), including *Competitive, Magician, Dark Aura, Fairy Aura, Primordial Sea, Desolate Land, Delta Stream, Water Compaction, Water Bubble, Steelworker, Fluffy, Soul-Heart, Full Metal Body, Shadow Shield, Prism Armor, Neuroforce, Intrepid Sword, Dauntless Shield, Steam Engine, Punk Rock, Ice Scales, Steely Spirit, Gorilla Tactics*, plus **14 Gen 8 DLC & Gen 9 superstars** (*Transistor, Dragon's Maw, Chilling Neigh, Grim Neigh, Thermal Exchange, Well-Baked Body, Earth Eater, Rocky Payload, Purifying Salt, Sharpness* across all 26 slicing moves, and all 4 *Treasures of Ruin* abilities) assigned to their exact Pokémon, regional forms, and Megas!
  - All 91 custom ability descriptions (`165..=255`) rewritten in clean EN & ES (`<= 2 lines × 34 chars`, zero Summary screen overflow).
- **12 Gen 6–9 Competitive Held Items (`746..=757`) & Shop Rebalance:**
  - **Assault Vest**, **Pixie Plate** (*Arceus-Fairy + Fairy Judgment!*), **Fairy Feather**, **Roseli Berry**, **Luminous Moss**, **Punching Glove** (all 24 punching moves), **Wellspring / Hearthflame / Cornerstone Masks** (Ogerpon omniboost), **Rusted Sword / Rusted Shield** (Zacian / Zamazenta), and **Booster Energy** (+30% for all 20 Paradox Pokémon) — all with official `24×24` pixel-art Bag icons!
  - Missing vanilla competitive staples (*Muscle Band, Wise Glasses, Expert Belt, Wide Lens, Lum Berry, Mental Herb, Power Herb, Red Card, Eject Button*, Weather Rocks) stocked in Poké Center 2nd clerks.
  - **Shop Progression Rebalance:** Moved top-tier Megas (*Alakazam, Medicham, Mawile, Gengar, Kangaskhan*) out of Nimbasa to **Mistralton / Icirrus**; moved **all Legendary & Primal Mega Stones + Rusted Sword/Shield** strictly to **Undella Town (Postgame, `mart.17`)**; restored all **14 vanilla shop TMs** into **Shopping Mall Nine (`mart.23`)**.
- **Critical Playtest Fixes & Audits:**
  - Fixed Route 4 Fishermen crash (missing relocated form learnset/evo on Blue-Striped Basculin `1139` & Zen Mode Darmanitan `1142` — audited all 241 alternate forms with `0` errors).
  - Enforced strict same-type, same-stage thematic trainer swaps across all 521 route/gym trainers.
  - Fixed Castelia Historian to grant **Liberty Pass** so players can visit **Liberty Garden** and battle **Victini** natively; bypassed Fateful Encounter locks on **Meloetta (Relic Song)** and **Keldeo (Secret Sword)**; fixed speech-balloon right-edge clipping across all 14 custom NPCs; removed stale `v0.1` welcome popup.

> **Note for `Eidos 0.2.11`:** Play in **One-Screen (Modern)** mode for Mega Evolution battles (upstream `Eidos 0.2.11` currently has a known Two-Screen Classic mode crash when pressing Fight with a Mega-capable Pokémon).

## Core Features / Características
- **Complete AllDex (1,025 Pokémon + 140 Regional Forms + 99 Megas/Primals)** — 100% obtainable in-game without hacks, with animated Gen 6–9 sprites and full **Fairy Type** integration.
- **27 Overhauled Boss & Rival Battles** — Gen 6–9-rich teams, **15 Mega users**, **5 VGC Doubles** battles (Elesa, Skyla, Brycen, Grimsley, Caitlin), smart AI & competitive items.
- **178 Rebalanced Pokémon & Modern Learnsets** — All 649 classic species upgraded to Gen 8–9 learnsets, 20 new reusable TMs (`TM96–TM115`), and buffed HMs.
- **100% Legendaries & Mythicals Obtainable** — 5 Unova Mythicals in story events + all 90 remaining Legendaries/Mythicals + Galarian Birds across 10 thematic Post-League zones.
- **Quality of Life (`settings.txt`)** — Optional Badge Level Caps (`15 → 80`), `1.5× EXP`, modern Party Exp. Share, 100₽ Rare Candies, Linking Cord, Ice Stone, and Past/Future Stones.

## Installation (`Eidos 0.2.11+`)
1. Download `alldex.bw` from **Releases** (`v1.2.0-ea`).
2. Place `alldex.bw` in your Eidos profile's `mods/` folder:
   - Windows: `%APPDATA%\eidos\profiles\<Profile>\mods\alldex.bw`
3. Load your own clean Pokémon Black ROM (English or Spanish) in Eidos and enable **Project Holon: BetterBWRedux**.

## Credits & Sprite Acknowledgments / Créditos
- **Mod, Rebalance & Battle Systems:** [An1Enrique](https://github.com/An1Enrique)
- **Eidos & Kenon Engine / Framework:** [Project Holon](https://github.com/Project-Holon)
- **Gen 6–9 & Mega Animated Sprites / Back Sprites / Icons:** **Smogon Gen 5 Sprite Project**, **Pokémon Showdown Sprite Repository**, and **Pokémon Añil** (`@EricLostie` & contributors) for pixel-art item icons and Z-A Mega sprites.
- **Pokémon Data & Mechanics Reference:** **PokéAPI** & **Pokémon Showdown**.

*(No copyrighted ROM files are distributed in this repository.)*
