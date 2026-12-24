# Right Click Harvest Parity Manifest

- **Upstream:** `https://github.com/JamCoreModding/RightClickHarvest`
- **Pinned tag / commit:** `4.7.2+26.4.x` (`0d37b74eea66a0b0ac9ba0362a13bc8a165e16a8`)
- **Upstream `main` note:** `e480630b205b4aef53e71628a66f14f44d2603b0` (1 commit ahead; metadata-only bump to Minecraft `26.4.1`)
- **Upstream license:** MIT (`Copyright 2026 Jamalam`, blob SHA `553eb01ef0c38d376a4943b792c284ac00574019`)
- **Target Minecraft:** `26.4.1` (standalone Marrow, zero other loaders)
- **Audited Marrow snapshot:** `f2ab81b0` (`marrow 0.3.6`, `SDK_SCHEMA_HASH = 0x04393F27529464E3`)
- **Overall status:** `BLOCKED_ON_CORE` (`v0.0.1` withheld until every `blocked:*` row reaches `done` and passes live headless E2E + video keyframe inspection)

## 16-Surface Upstream Count Summary

| # | Surface | Upstream Count | Ported / Done | Blocked on Core | Notes |
|---|---|---:|---:|---:|---|
| 1 | Blocks (registered) | 0 | 0 | 0 | Behavior-only mod; interacts with vanilla and modded plant blocks (see Gameplay rows below). |
| 2 | Items (registered) | 0 | 0 | 0 | Uses vanilla and modded hoes/tools via tags and `DataComponents.BLOCK_TRANSFORMER`. |
| 3 | Creative tabs | 0 | 0 | 0 | None upstream. |
| 4 | Recipes | 0 | 0 | 0 | None upstream. |
| 5 | Data and worldgen (tags) | 6 tags (100 entries) | 6 tags (100 entries) | 1 (`/reload` refresh) | 3 block tags (6 entries), 3 item tags (94 entries), singular `26.4.1` layout. Zero loot tables/advancements/worldgen. |
| 6 | Entities, effects, fluids, particles | 0 | 0 | 0 | Spawns vanilla `ItemEntity` (via `Block.popResource`) and `ExperienceOrb` (via `ExperienceOrb.award`). |
| 7 | GUIs, HUDs, and tooltips | 1 config screen (4 options, 4 tooltips, 3 links) | 1 | 0 | Native `kit_vanilla` screen replacing JamLib/ModMenu config GUI; no HUD overlay. |
| 8 | Keybinds | 0 | 0 | 0 | None upstream (`Escape` closes config screen). |
| 9 | Commands | 0 upstream (1 Marrow `/rightclickharvest`) | 1 (6 subcommands) | 1 (private reply) | Replaces ModMenu entry point and adds op-gated server config management. |
| 10 | Config | 6 fields (4 visible, 2 hidden) | 5 | 1 (warning chat msg) | Stored in `config/rightclickharvest.bcfg`; `showServerWarning` kept as deprecated compat field. |
| 11 | Networking | 1 S2C config sync (via JamLib) | 1 | 0 | Versioned 8-byte `rightclickharvest:config_sync` S2C packet on join and config change. |
| 12 | Visuals and rendering | 1 icon (`icon.png`) | 1 | 0 | `assets/rightclickharvest/icon.png` copied verbatim (MIT). |
| 13 | Audio | 0 custom (2 vanilla events) | 0 custom | 2 (dedicated server routing) | `minecraft:item.crop.plant` and `minecraft:item.nether_wart.plant` (`1.0f`, `1.0f`). |
| 14 | Localization | 11 files (`en_us`: 26 keys) | 11 files | 0 | All 11 valid JSON files copied verbatim; `en_us` fallbacks baked into `i18n.blood`. |
| 15 | Cross-mod interop | Tag-driven + `CropBlock` + `AfterHarvest` | Tags + `HarvestContext` | `CropBlock` facts | `farmersdelight:tomatoes` and `tomatoes_on_rope` blacklisted; 88 optional modded hoe entries. |
| 16 | Security & conservation | 5 invariants | 3 (engine + cmd + net) | 2 (live execution) | Zero seed dupe, strict `perm_level >= 2`, fail-closed S2C decode, `mayInteract`, mid-radius break. |

## Detailed Parity Rows

### A. Interaction & Preconditions (`RightClickHarvest.onBlockUse`)

| ID | Behavior | Engine (`harvest.blood`) | Live `26.4.1` Status |
|---|---|---|---|
| `P-INT-01` | Intercept right-click on vanilla and modded blocks (`MAIN_HAND` only; ignore `OFF_HAND`) | Implemented + tested | `blocked:GAP-RCH-01` |
| `P-INT-02` | Ignore `SPECTATOR` and crouching/sneaking players | Implemented + tested | `blocked:GAP-RCH-01` |
| `P-INT-03` | Cancel fall-through on successful harvest (no seed/block place, no hoe till, no offhand double-fire) | Implemented + tested | `blocked:GAP-RCH-01` |
| `P-INT-04` | Swing player main hand on successful harvest (`InteractionResult.SUCCESS_SERVER`) | Implemented + tested | `blocked:GAP-RCH-01,GAP-RCH-07` |
| `P-INT-05` | Respect `ServerLevel.mayInteract(player, pos)` (spawn protection and world border) | Implemented + tested | `blocked:GAP-RCH-09` |
| `P-INT-06` | Pass through (no cancel, no sound, no durability loss) on immature or non-harvestable blocks | Implemented + tested | `blocked:GAP-RCH-01` |

### B. Harvestable Blocks & Replant States

| ID | Block / Class | Upstream Rule | Live `26.4.1` Status |
|---|---|---|---|
| `P-BLK-01` | `minecraft:wheat` (`CropBlock`, `max_age = 7`) | Harvest at age 7, reset `age = 0`, remove 1 `wheat_seeds` | `blocked:GAP-RCH-01,GAP-RCH-02,GAP-RCH-03` |
| `P-BLK-02` | `minecraft:carrots` (`CarrotBlock extends CropBlock`, `max_age = 7`) | Harvest at age 7, reset `age = 0`, remove 1 `carrot` | `blocked:GAP-RCH-01,GAP-RCH-02,GAP-RCH-03` |
| `P-BLK-03` | `minecraft:potatoes` (`PotatoBlock extends CropBlock`, `max_age = 7`) | Harvest at age 7, reset `age = 0`, remove 1 `potato` (keeps poisonous potato) | `blocked:GAP-RCH-01,GAP-RCH-02,GAP-RCH-03` |
| `P-BLK-04` | `minecraft:beetroots` (`BeetrootBlock extends CropBlock`, `max_age = 3`) | Harvest at age 3, reset `age = 0`, remove 1 `beetroot_seeds` | `blocked:GAP-RCH-01,GAP-RCH-02,GAP-RCH-03` |
| `P-BLK-05` | `minecraft:nether_wart` (`NetherWartBlock`, `max_age = 3`) | Harvest at age 3, reset `age = 0`, remove 1 `nether_wart` | `blocked:GAP-RCH-01,GAP-RCH-02,GAP-RCH-03` |
| `P-BLK-06` | `minecraft:cocoa` (`CocoaBlock`, `max_age = 2`) | Harvest at age 2, reset `age = 0` preserving `facing`, remove 1 `cocoa_beans`; hoe never required; no radius | `blocked:GAP-RCH-01,GAP-RCH-02,GAP-RCH-03` |
| `P-BLK-07` | `minecraft:sugar_cane` (`SugarCaneBlock`) | Walk down to `bottom`; ignore if 1 tall; pass if `face == UP` holding `sugar_cane`; drop & remove `bottom + 1` (cascades above), `removeReplant = false` | `blocked:GAP-RCH-01,GAP-RCH-02,GAP-RCH-03` |
| `P-BLK-08` | `minecraft:cactus` (`CactusBlock`) | Walk down to `bottom`; ignore if 1 tall; pass if `face == UP` holding `cactus`; drop & remove `bottom + 1` (cascades above), `removeReplant = false` | `blocked:GAP-RCH-01,GAP-RCH-02,GAP-RCH-03` |
| `P-BLK-09` | Modded `CropBlock`s (e.g. Farmer's Delight) | Auto-detected via `CropBlock`, reset only `getAgeProperty()` to `0` preserving extra props (e.g. `ropelogged`) | `blocked:GAP-RCH-01,GAP-RCH-02,GAP-RCH-03` |
| `P-BLK-10` | `torchflower_crop` (`AGE_1`, `max_age = 2`), `pitcher_crop`, `sweet_berry_bush`, `cave_vines` | Not harvested by RCH (`torchflower_crop` is never `isMaxAge`; others are not `CropBlock` and keep vanilla behavior) | `blocked:GAP-RCH-03` |

### C. Drops & Replant Conservation (`dropStacks`)

| ID | Behavior | Live `26.4.1` Status |
|---|---|---|
| `P-DRP-01` | Roll real `Block.getDrops(state, level, pos, null, player, tool)` (Fortune, Silk Touch, modded tables) | `blocked:GAP-RCH-02` |
| `P-DRP-02` | Identify replant item from `state.getCloneItemStack(level, pos, true).getItem()` | `blocked:GAP-RCH-02,GAP-RCH-03` |
| `P-DRP-03` | Subtract exactly 1 from the first matching replant stack (zero seed dupe; no subtraction for tall plants) | `blocked:GAP-RCH-02` |
| `P-DRP-04` | Spawn remaining non-empty stacks via `Block.popResource` (vanilla offset, pickup delay, full components) | `blocked:GAP-RCH-02` |
| `P-DRP-05` | Respect `GameRules.BLOCK_DROPS` (`false` drops nothing) | `blocked:GAP-RCH-02` |
| `P-DRP-06` | Invoke `state.spawnAfterBreak(level, pos, tool, true, player)` | `blocked:GAP-RCH-02` |

### D. Hoes, Durability & Radius Harvesting

| ID | Behavior | Live `26.4.1` Status |
|---|---|---|
| `P-HOE-01` | `isHoe` matches `#minecraft:hoes`, `#rightclickharvest:low_tier_hoes`, `mid_tier_hoes`, `high_tier_hoes` | `done` (via `Data.tag_has`, tested) |
| `P-HOE-02` | `isHoe` matches `DataComponents.BLOCK_TRANSFORMER == BlockTransformers.HOE` | `blocked:GAP-RCH-11` |
| `P-HOE-03` | Damage held hoe by 1 per harvested block in Survival; 0 in Creative; 0 when `UNBREAKABLE` | `blocked:GAP-RCH-04` |
| `P-HOE-04` | Respect Unbreaking, `ITEM_BROKEN` stat, break sound/particles, and slot clear via `hurtAndBreak` | `blocked:GAP-RCH-04` |
| `P-HOE-05` | Mending repairs hoe from `ExperienceOrb.award` when `experienceType = REWARD` | `blocked:GAP-RCH-04,GAP-RCH-06` |
| `P-RAD-01` | Untiered hoe (wooden, stone) / bare hand: 1 block (center only) | `done` (engine + tested; live awaits `GAP-RCH-01..04`) |
| `P-RAD-02` | `low_tier_hoes` (copper, iron, ...): `radius = 1`, cardinal cross (N, E, S, W + center = 5 blocks) | `done` (engine + tested; live awaits `GAP-RCH-01..04`) |
| `P-RAD-03` | `mid_tier_hoes` (golden, diamond, ...): `radius = 1`, 3x3 square (9 blocks); `high_tier_hoes` (netherite, ...): `radius = 2`, Manhattan diamond (13 blocks) | `done` (engine + tested; live awaits `GAP-RCH-01..04`) |
| `P-RAD-04` | Neighbors harvested before center; each re-checks tags, `radius_harvest_blacklist`, hunger, XP, `requireHoe`, and `mayInteract` | `blocked:GAP-RCH-09` |
| `P-RAD-05` | Mid-radius hoe break updates held-tool state before subsequent neighbors (no 1-durability 13-crop exploit) | `blocked:GAP-RCH-04` |

### E. Hunger, XP & Statistics

| ID | Behavior | Live `26.4.1` Status |
|---|---|---|
| `P-HNG-01` | Block harvest if `hungerLevel != NONE && !instabuild && foodLevel <= 0` | `done` (engine + `PlayerVitals.food`; live awaits `GAP-RCH-01`) |
| `P-HNG-02` | Add `0.008f * modifier` exhaustion (`NONE=0.0`, `LOW=0.5`, `NORMAL=1.0`, `HIGH=2.0`) per harvested block | `blocked:GAP-RCH-05` |
| `P-HNG-03` | Zero exhaustion in Creative or when `hungerLevel == NONE` | `blocked:GAP-RCH-05` |
| `P-XP-01` | Block harvest if `experienceType == COST && !instabuild && xpLevel < 2` | `done` (engine + `WorldRead.player_xp`; live awaits `GAP-RCH-01`) |
| `P-XP-02` | `experienceType == COST`: deduct `UniformInt(0, 2)` XP points via `giveExperiencePoints(-xp)` | `blocked:GAP-RCH-06` |
| `P-XP-03` | `experienceType == REWARD`: spawn `UniformInt(0, 2)` XP via `ExperienceOrb.award` at player position | `blocked:GAP-RCH-06` |
| `P-STA-01` | Award `Stats.BLOCK_MINED.get(state.getBlock())` (+1) | `blocked:GAP-RCH-08` |
| `P-STA-02` | Award `Stats.ITEM_USED.get(stackInHand.getItem())` (+1) | `blocked:GAP-RCH-08` |
| `P-STA-03` | Award `Stats.ITEM_USED.get(replantState.getBlock().asItem())` (+1) on replant | `blocked:GAP-RCH-03,GAP-RCH-08` |

### F. Tags (`data/rightclickharvest/tags/`)

| ID | Tag | Entries | Status |
|---|---|---:|---|
| `P-TAG-01` | `block/blacklist.json` | 2 (`farmersdelight:tomatoes`, `farmersdelight:tomatoes_on_rope`, optional) | `done` |
| `P-TAG-02` | `block/hoe_never_required.json` | 1 (`minecraft:cocoa`) | `done` |
| `P-TAG-03` | `block/radius_harvest_blacklist.json` | 3 (`minecraft:cocoa`, `minecraft:sugar_cane`, `minecraft:cactus`) | `done` |
| `P-TAG-04` | `item/low_tier_hoes.json` | 17 (`copper_hoe`, `iron_hoe`, + 15 optional modded) | `done` |
| `P-TAG-05` | `item/mid_tier_hoes.json` | 63 (`golden_hoe`, `diamond_hoe`, + 61 optional modded) | `done` |
| `P-TAG-06` | `item/high_tier_hoes.json` | 14 (`netherite_hoe`, + 13 optional modded) | `done` |
| `P-TAG-07` | Live datapack `/reload` refreshes `Data.tag_has` | N/A | `blocked:GAP-RCH-12` |

### G. Config, GUI, Commands, Networking, Audio & Localization

| ID | Item | Status |
|---|---|---|
| `P-CFG-01` | `requireHoe: bool = false` (persisted in `config/rightclickharvest.bcfg`, visible in GUI) | `done` |
| `P-CFG-02` | `harvestInRadius: bool = true` (persisted, visible in GUI) | `done` |
| `P-CFG-03` | `hungerLevel: NONE/LOW/NORMAL/HIGH = NONE` (persisted, visible in GUI) | `done` |
| `P-CFG-04` | `experienceType: NONE/COST/REWARD = NONE` (persisted, visible in GUI) | `done` |
| `P-CFG-05` | `hasUserBeenWarnedForNotUsingHoe: bool = false` (hidden in GUI; one-time green-highlighted `text.rightclickharvest.use_a_hoe_warning` on empty-hand click of harvestable block) | `blocked:GAP-RCH-10` |
| `P-CFG-06` | `showServerWarning: bool = false` (hidden in GUI; deprecated upstream compat field) | `done` |
| `P-CFG-07` | `on_config_reload` and strict fail-closed config validation | `done` |
| `P-GUI-01` | Native `kit_vanilla` config screen (9-slice bevels, `0px` radius, recessed list well, 4 options, 4 hover tooltips, `Reset`/`Cancel`/`Done`, 3 upstream link copy buttons, `Escape` close, HUD exclusion, session-only state) | `done` |
| `P-CMD-01` | `/rightclickharvest [config\|status\|get\|set\|reload\|reset]` with `perm_level >= 2` on `set`/`reload`/`reset` | `done` |
| `P-CMD-02` | Private in-game chat reply to command sender (currently logged via `Core.log`) | `blocked:GAP-RCH-10` |
| `P-NET-01` | 8-byte versioned `S2C` config sync (`rightclickharvest:config_sync`) on `on_player_join` and server config change; fail-closed decode | `done` |
| `P-AUD-01` | Play `minecraft:item.crop.plant` (`1.0`, `1.0`) for crops/cocoa/sugar cane/cactus | `blocked:GAP-RCH-01,GAP-RCH-12` |
| `P-AUD-02` | Play `minecraft:item.nether_wart.plant` (`1.0`, `1.0`) for nether wart | `blocked:GAP-RCH-01,GAP-RCH-12` |
| `P-LOC-01` | All 11 upstream lang files (`en_us` 26 keys, `de_de` 29, `es_ar` 29, `fr_fr` 5, `ja_jp` 11, `ko_kr` 5, `pt_br` 5, `ru_ru` 21, `tr_tr` 29, `uk_ua` 5, `zh_cn` 29) + `en_us` fallbacks | `done` |
| `P-VIS-01` | `assets/rightclickharvest/icon.png` (MIT) | `done` |
| `P-SEC-01` | Strict seed-replant conservation, zero underflow/overflow, fail-closed `S2C` and config parsing, `perm_level >= 2` | `done` |
| `P-SEC-02` | Live `mayInteract` and atomic survival durability/XP/hunger checks on `26.4.1` | `blocked:GAP-RCH-04,GAP-RCH-05,GAP-RCH-06,GAP-RCH-09` |

## Upstream-to-Marrow Notes

- **No `playSound` or `useHunger` config keys:** Upstream `4.7.2+26.4.x` removed legacy `useHunger` in favor of `hungerLevel = NONE` and always plays `CROP_PLANTED` / `NETHER_WART_PLANTED`. This port matches `4.7.2+26.4.x` strictly.
- **Exact radius shapes:** Upstream uses a 5-block cardinal cross for `low_tier_hoes`, a 9-block 3x3 square for `mid_tier_hoes`, and a 13-block Manhattan-distance-2 diamond for `high_tier_hoes` (not a 25-block 5x5 square).
- **Cross-mod `AfterHarvest` callback:** `HarvestContext` is exported as a public Blood struct; `run_block_use` invokes `HarvestBackend.after_harvest(ctx)` on every completed harvest. No Marrow cross-mod event bus exists yet.
- **External links in config screen:** Upstream `Config.getLinks()` provides Discord, GitHub, and Modrinth links. Because Marrow mods run with `caps: []` and cannot spawn an OS browser, clicking a link button copies the URL to the clipboard via `marrow.Ui.set_clipboard` and shows a brief `Copied!` indicator.
