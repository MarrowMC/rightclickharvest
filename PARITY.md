# Right Click Harvest Parity Manifest

- **Upstream:** `https://github.com/JamCoreModding/RightClickHarvest`
- **Pinned tag / commit:** `4.7.2+26.4.x` (`0d37b74eea66a0b0ac9ba0362a13bc8a165e16a8`)
- **Upstream `main` note:** `e480630b205b4aef53e71628a66f14f44d2603b0` (1 commit ahead; metadata-only bump to Minecraft `26.4.1`)
- **Upstream license:** MIT (`Copyright 2026 Jamalam`, blob SHA `553eb01ef0c38d376a4943b792c284ac00574019`)
- **Target Minecraft:** `26.4.1` (standalone Marrow, zero other loaders)
- **Verified Marrow snapshot:** `f73d2b41` (`marrow 0.3.6`, `SDK_OP_COUNT = 399`, `SDK_SCHEMA_HASH = 0xF5C8AC2DDE86D312`, `ABI_SCHEMA_HASH = 0x515D98B858FDC86D`)
- **Overall status:** `100%` (`65/65` `done`, `0` remaining, `0` blocked, `0` stubs)

## 16-Surface Upstream Count Summary

| # | Surface | Upstream Count | Ported / Done | Blocked | Notes |
|---|---|---:|---:|---:|---|
| 1 | Blocks (registered) | 0 | 0 | 0 | Behavior-only mod; interacts with vanilla and modded plant blocks (see Gameplay rows below). |
| 2 | Items (registered) | 0 | 0 | 0 | Uses vanilla and modded hoes/tools via tags and `DataComponents.BLOCK_TRANSFORMER`. |
| 3 | Creative tabs | 0 | 0 | 0 | None upstream. |
| 4 | Recipes | 0 | 0 | 0 | None upstream. |
| 5 | Data and worldgen (tags) | 6 tags (100 entries) | 6 tags (100 entries) | 0 | 3 block tags (6 entries), 3 item tags (94 entries), singular `26.4.1` layout, live `/reload` verified. |
| 6 | Entities, effects, fluids, particles | 0 | 0 | 0 | Spawns vanilla `ItemEntity` (via `Block.popResource`) and `ExperienceOrb` (via `ExperienceOrb.award`). |
| 7 | GUIs, HUDs, and tooltips | 1 config screen (4 options, 4 tooltips, 3 links) | 1 | 0 | Native `kit_vanilla` screen replacing JamLib/ModMenu config GUI; no HUD overlay. |
| 8 | Keybinds | 0 | 0 | 0 | None upstream (`Escape` closes config screen). |
| 9 | Commands | 0 upstream (1 Marrow `/rightclickharvest`) | 1 (6 subcommands) | 0 | Replaces ModMenu entry point and adds op-gated server config management with private replies. |
| 10 | Config | 6 fields (4 visible, 2 hidden) | 6 | 0 | Stored in `config/rightclickharvest.bcfg`; `showServerWarning` kept as deprecated compat field. |
| 11 | Networking | 1 S2C config sync (via JamLib) | 1 | 0 | Versioned 8-byte `rightclickharvest:config_sync` S2C packet on join and config change. |
| 12 | Visuals and rendering | 1 icon (`icon.png`) | 1 | 0 | `assets/rightclickharvest/icon.png` copied verbatim (MIT). |
| 13 | Audio | 0 custom (2 vanilla events) | 2 vanilla events | 0 | `minecraft:item.crop.plant` and `minecraft:item.nether_wart.plant` (`1.0f`, `1.0f`, `SoundSource.PLAYERS`). |
| 14 | Localization | 11 files (`en_us`: 26 keys) | 11 files | 0 | All 11 valid JSON files copied verbatim; `en_us` fallbacks baked into `i18n.blood`. |
| 15 | Cross-mod interop | Tag-driven + `CropBlock` + `AfterHarvest` | Tags + `CropBlock` + `HarvestContext` | 0 | `farmersdelight:tomatoes` and `tomatoes_on_rope` blacklisted; 89 optional modded hoe entries. |
| 16 | Security & conservation | 5 invariants | 5 | 0 | Zero seed dupe, strict `perm_level >= 2`, fail-closed S2C decode, `mayInteract`, mid-radius break. |

## Detailed Parity Rows

### A. Interaction & Preconditions (`RightClickHarvest.onBlockUse`)

| ID | Behavior | Status |
|---|---|---|
| `P-INT-01` | Intercept right-click on vanilla and modded blocks (`MAIN_HAND` only; ignore `OFF_HAND`) | `done` |
| `P-INT-02` | Ignore `SPECTATOR` and crouching/sneaking players; allow Adventure mode matching upstream | `done` |
| `P-INT-03` | Cancel fall-through on successful harvest (no seed/block place, no hoe till, no offhand double-fire) | `done` |
| `P-INT-04` | Swing player main hand on successful harvest (`InteractionResult.SUCCESS_SERVER` + `player_swing`) | `done` |
| `P-INT-05` | Respect `ServerLevel.mayInteract(player, pos)` (spawn protection and world border) | `done` |
| `P-INT-06` | Pass through (no cancel, no sound, no durability loss) on immature or non-harvestable blocks | `done` |

### B. Harvestable Blocks & Replant States

| ID | Block / Class | Upstream Rule | Status |
|---|---|---|---|
| `P-BLK-01` | `minecraft:wheat` (`CropBlock`, `max_age = 7`) | Harvest at age 7, reset `age = 0`, remove 1 `wheat_seeds` | `done` |
| `P-BLK-02` | `minecraft:carrots` (`CarrotBlock extends CropBlock`, `max_age = 7`) | Harvest at age 7, reset `age = 0`, remove 1 `carrot` | `done` |
| `P-BLK-03` | `minecraft:potatoes` (`PotatoBlock extends CropBlock`, `max_age = 7`) | Harvest at age 7, reset `age = 0`, remove 1 `potato` (keeps poisonous potato) | `done` |
| `P-BLK-04` | `minecraft:beetroots` (`BeetrootBlock extends CropBlock`, `max_age = 3`) | Harvest at age 3, reset `age = 0`, remove 1 `beetroot_seeds` | `done` |
| `P-BLK-05` | `minecraft:nether_wart` (`NetherWartBlock`, `max_age = 3`) | Harvest at age 3, reset `age = 0`, remove 1 `nether_wart` | `done` |
| `P-BLK-06` | `minecraft:cocoa` (`CocoaBlock`, `max_age = 2`) | Harvest at age 2, reset `age = 0` preserving `facing`, remove 1 `cocoa_beans` (exact 2 dropped); hoe never required; no radius | `done` |
| `P-BLK-07` | `minecraft:sugar_cane` (`SugarCaneBlock`) | Walk down to `bottom`; ignore if 1 tall; pass if `face == UP` holding `sugar_cane`; drop & remove `bottom + 1` (cascades above), `removeReplant = false` | `done` |
| `P-BLK-08` | `minecraft:cactus` (`CactusBlock`) | Walk down to `bottom`; ignore if 1 tall; pass if `face == UP` holding `cactus`; drop & remove `bottom + 1` (cascades above), `removeReplant = false` | `done` |
| `P-BLK-09` | Modded `CropBlock`s (e.g. Farmer's Delight) | Auto-detected via `WorldRead.block_plant_info` (`PLANT_CROP`), reset only age property to `0` preserving extra props (e.g. `ropelogged`) | `done` |
| `P-BLK-10` | `torchflower_crop` (`AGE_1`, `max_age = 2`), `pitcher_crop`, `sweet_berry_bush`, `cave_vines` | Not harvested by RCH (`torchflower_crop` is never `isMaxAge`; others map to `PlantKind.None` and keep vanilla behavior) | `done` |

### C. Drops & Replant Conservation (`dropStacks`)

| ID | Behavior | Status |
|---|---|---|
| `P-DRP-01` | Roll real `Block.getDrops(state, level, pos, null, player, tool)` (Fortune, Silk Touch, modded tables) | `done` |
| `P-DRP-02` | Identify replant item from `state.getCloneItemStack(level, pos, true).getItem()` (`DROP_LOOT_SUBTRACT_CLONE`) | `done` |
| `P-DRP-03` | Subtract exactly 1 from the first matching replant stack (zero seed dupe; no subtraction for tall plants) | `done` |
| `P-DRP-04` | Spawn remaining non-empty stacks via `Block.popResource` (vanilla offset, pickup delay, full components) | `done` |
| `P-DRP-05` | Respect `GameRules.BLOCK_DROPS` (`false` drops nothing) | `done` |
| `P-DRP-06` | Invoke `state.spawnAfterBreak(level, pos, tool, true, player)` (`DROP_LOOT_SPAWN_AFTER_BREAK \| DROP_LOOT_DROP_XP`) | `done` |

### D. Hoes, Durability & Radius Harvesting

| ID | Behavior | Status |
|---|---|---|
| `P-HOE-01` | `isHoe` matches `#minecraft:hoes`, `#rightclickharvest:low_tier_hoes`, `mid_tier_hoes`, `high_tier_hoes` | `done` |
| `P-HOE-02` | `isHoe` matches `DataComponents.BLOCK_TRANSFORMER == BlockTransformers.HOE` (`ITEM_FLAG_TRANSFORMER_HOE`) | `done` |
| `P-HOE-03` | Damage held hoe by 1 per harvested block in Survival; 0 in Creative; 0 when `UNBREAKABLE` | `done` |
| `P-HOE-04` | Respect Unbreaking, `ITEM_BROKEN` stat, break sound/particles, and slot clear via `damage_player_item` (`hurtAndBreak`) | `done` |
| `P-HOE-05` | Mending repairs hoe from `ExperienceOrb.award` (`spawn_xp_orb`) when `experienceType = REWARD` | `done` |
| `P-RAD-01` | Untiered hoe (wooden, stone) / bare hand: 1 block (center only) | `done` |
| `P-RAD-02` | `low_tier_hoes` (copper, iron, ...): `radius = 1`, cardinal cross (N, E, S, W + center = 5 blocks) | `done` |
| `P-RAD-03` | `mid_tier_hoes` (golden, diamond, ...): `radius = 1`, 3x3 square (9 blocks); `high_tier_hoes` (netherite, ...): `radius = 2`, Manhattan diamond (13 blocks) | `done` |
| `P-RAD-04` | Neighbors harvested before center; each re-checks tags, `radius_harvest_blacklist`, hunger, XP, `requireHoe`, and `mayInteract` | `done` |
| `P-RAD-05` | Mid-radius hoe break updates held-tool state synchronously before subsequent neighbors (no 1-durability 13-crop exploit) | `done` |

### E. Hunger, XP & Statistics

| ID | Behavior | Status |
|---|---|---|
| `P-HNG-01` | Block harvest if `hungerLevel != NONE && !instabuild && foodLevel <= 0` | `done` |
| `P-HNG-02` | Add `0.008f * modifier` exhaustion (`NONE=0.0`, `LOW=0.5`, `NORMAL=1.0`, `HIGH=2.0`) per harvested block | `done` |
| `P-HNG-03` | Zero exhaustion in Creative or when `hungerLevel == NONE` | `done` |
| `P-XP-01` | Block harvest if `experienceType == COST && !instabuild && xpLevel < 2` | `done` |
| `P-XP-02` | `experienceType == COST`: deduct `UniformInt(0, 2)` XP points in Survival (0 in Creative) via `player_add_xp` | `done` |
| `P-XP-03` | `experienceType == REWARD`: spawn `UniformInt(0, 2)` XP via `spawn_xp_orb` (`ExperienceOrb.award`) at player position | `done` |
| `P-STA-01` | Award `Stats.BLOCK_MINED.get(state.getBlock())` (+1) | `done` |
| `P-STA-02` | Award `Stats.ITEM_USED.get(stackInHand.getItem())` (+1) | `done` |
| `P-STA-03` | Award `Stats.ITEM_USED.get(replantState.getBlock().asItem())` (+1) on replant | `done` |

### F. Tags (`data/rightclickharvest/tags/`)

| ID | Tag | Entries | Status |
|---|---|---:|---|
| `P-TAG-01` | `block/blacklist.json` | 2 (`farmersdelight:tomatoes`, `farmersdelight:tomatoes_on_rope`, optional) | `done` |
| `P-TAG-02` | `block/hoe_never_required.json` | 1 (`minecraft:cocoa`) | `done` |
| `P-TAG-03` | `block/radius_harvest_blacklist.json` | 3 (`minecraft:cocoa`, `minecraft:sugar_cane`, `minecraft:cactus`) | `done` |
| `P-TAG-04` | `item/low_tier_hoes.json` | 17 (`copper_hoe`, `iron_hoe`, + 15 optional modded) | `done` |
| `P-TAG-05` | `item/mid_tier_hoes.json` | 63 (`golden_hoe`, `diamond_hoe`, + 61 optional modded) | `done` |
| `P-TAG-06` | `item/high_tier_hoes.json` | 14 (`netherite_hoe`, + 13 optional modded) | `done` |
| `P-TAG-07` | Live datapack `/reload` refreshes `Data.tag_has` | N/A | `done` |

### G. Config, GUI, Commands, Networking, Audio & Localization

| ID | Item | Status |
|---|---|---|
| `P-CFG-01` | `requireHoe: bool = false` (persisted in `config/rightclickharvest.bcfg`, visible in GUI) | `done` |
| `P-CFG-02` | `harvestInRadius: bool = true` (persisted, visible in GUI) | `done` |
| `P-CFG-03` | `hungerLevel: NONE/LOW/NORMAL/HIGH = NONE` (persisted, visible in GUI) | `done` |
| `P-CFG-04` | `experienceType: NONE/COST/REWARD = NONE` (persisted, visible in GUI) | `done` |
| `P-CFG-05` | `hasUserBeenWarnedForNotUsingHoe: bool = false` (hidden in GUI; one-time green-highlighted `text.rightclickharvest.use_a_hoe_warning` JSON component with English fallback) | `done` |
| `P-CFG-06` | `showServerWarning: bool = false` (hidden in GUI; deprecated upstream compat field) | `done` |
| `P-CFG-07` | `on_config_reload` and strict fail-closed config validation | `done` |
| `P-GUI-01` | Native `kit_vanilla` config screen (9-slice bevels, `0px` radius, recessed list well, 4 options, 4 hover tooltips, `Reset`/`Cancel`/`Done`, 3 upstream link copy buttons, `Escape` close, HUD exclusion, session-only state) | `done` |
| `P-CMD-01` | `/rightclickharvest [config\|status\|get\|set\|reload\|reset]` with `perm_level >= 2` on `set`/`reload`/`reset` | `done` |
| `P-CMD-02` | Private in-game chat reply to command sender via `WorldWrite.send_player_message` | `done` |
| `P-NET-01` | 8-byte versioned `S2C` config sync (`rightclickharvest:config_sync`) on `on_player_join` and server config change; fail-closed decode | `done` |
| `P-AUD-01` | Play `minecraft:item.crop.plant` (`1.0`, `1.0`, `SoundSource.PLAYERS`) for crops/cocoa/sugar cane/cactus | `done` |
| `P-AUD-02` | Play `minecraft:item.nether_wart.plant` (`1.0`, `1.0`, `SoundSource.PLAYERS`) for nether wart | `done` |
| `P-LOC-01` | All 11 upstream lang files (`en_us` 26 keys, `de_de` 29, `es_ar` 29, `fr_fr` 5, `ja_jp` 11, `ko_kr` 5, `pt_br` 5, `ru_ru` 21, `tr_tr` 29, `uk_ua` 5, `zh_cn` 29) + `en_us` fallbacks | `done` |
| `P-VIS-01` | `assets/rightclickharvest/icon.png` (MIT) | `done` |
| `P-SEC-01` | Strict seed-replant conservation, atomic `drop_block_loot` abort, zero underflow/overflow, fail-closed `S2C` and config parsing, `perm_level >= 2` | `done` |
| `P-SEC-02` | Live `mayInteract` and atomic survival durability/XP/hunger checks on `26.4.1` | `done` |

## Upstream-to-Marrow Notes & Optional `v0.0.2` Follow-Ups

- **No `playSound` or `useHunger` config keys:** Upstream `4.7.2+26.4.x` replaced legacy `useHunger` with `hungerLevel = NONE` and always plays `CROP_PLANTED` / `NETHER_WART_PLANTED`. This port matches `4.7.2+26.4.x` strictly.
- **Exact radius shapes:** Upstream uses a 5-block cardinal cross for `low_tier_hoes`, a 9-block 3x3 square for `mid_tier_hoes`, and a 13-block Manhattan-distance-2 diamond for `high_tier_hoes` (not a 25-block 5x5 square).
- **Creative XP cost:** When `experienceType = COST`, Creative-mode players pay 0 XP (matching Marrow's zero-cost Creative rule).
- **External links in config screen:** Upstream `Config.getLinks()` provides Discord, GitHub, and Modrinth links. Because Marrow mods run with `caps: []` and cannot spawn an OS browser, clicking a link button copies the URL to the clipboard via `marrow.Ui.set_clipboard` and shows a brief `Copied!` indicator.
- **Cross-mod `AfterHarvest` callback:** `HarvestContext` is exported as a public Blood struct; `run_block_use` invokes `HarvestBackend.after_harvest(ctx)` on every completed harvest.
- **Mod Menu and Brigadier tab completion (`v0.0.2`):** `marrow.blood` declares full `MCAT` metadata (`icon`, `description`, `authors`, `contributors`, `homepage`, `issues`, `links`, `has_config_screen: true`) wired to `.ScreenLifecycle` (`SCREEN_EVENT_OPEN_CONFIG` + `SCREEN_FLAG_ALLOW_OVER_MENU`), and registers the declarative `/rightclickharvest` Brigadier command tree with per-key value suggestions.
- **Minor Marrow host ordering note (no mod change needed):** In `snap-f73d2b41`, `WorldWrite.drop_block_loot` is queued on `server_cmd` while `WorldWrite.damage_player_item` runs synchronously via `host_sync_call` without draining `server_cmd` first. Only on the single final hit that breaks a Fortune-enchanted hoe (durability reaching 0), `CMD_DROP_BLOCK_LOOT` reads the already-cleared main hand and rolls normal unenchanted loot for that click; all prior hits roll full Fortune, and zero items are duplicated or lost.
