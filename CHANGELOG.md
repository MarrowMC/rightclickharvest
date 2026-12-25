# Changelog

All notable changes to this unofficial Marrow port of Right Click Harvest are documented here.

## 2026-12-26 v0.0.2

### Highlights

- **Mod Menu Integration**: Added full Mod Menu catalog metadata (description, upstream icon, authors, credits, homepage, issues, Modrinth and Discord links, and `has_config_screen: true`) and wired the Configure button so you can open the Right Click Harvest config screen directly from Mod Menu on the title screen, pause menu, or in-world. ([#2](https://github.com/MarrowMC/rightclickharvest/pull/2))
- **Command Tab Completion**: Registered the `/rightclickharvest` Brigadier command tree with tab-completion suggestions for `config`, `status`, `get`, `set` (including per-option boolean and enum values), `reload`, and `reset`. ([#2](https://github.com/MarrowMC/rightclickharvest/pull/2))

### Config & Commands

#### Improvements

- Subscribed to `.ScreenLifecycle` to handle `SCREEN_EVENT_OPEN_CONFIG` via `Ui.open_local_screen_ex` with `SCREEN_FLAG_ALLOW_OVER_MENU` (plus `SCREEN_FLAG_PAUSE`, and `SCREEN_FLAG_MENU_BG` outside a world), clear session UI on `SCREEN_EVENT_CLOSE`, and respect `Ui.is_screen_suspended()`. ([#2](https://github.com/MarrowMC/rightclickharvest/pull/2))
- Added `commands:` and `MCAT` metadata fields to `marrow.blood` and bumped `sdk` to `^0.3.8` for Marrow `v0.3.9` compatibility. ([#2](https://github.com/MarrowMC/rightclickharvest/pull/2))

## 2026-12-25 v0.0.1

### Highlights

- **Right-Click Harvest and Replant**: Right-click mature wheat, carrots, potatoes, beetroots, nether wart, cocoa beans, and modded `CropBlock`s to harvest with real Minecraft loot tables, remove exactly 1 replant item, and reset only the age property to `0` (preserving `facing` and extra properties). ([#1](https://github.com/MarrowMC/rightclickharvest/pull/1))
- **Tall Plants and Vanilla Exclusions**: Right-click sugar cane and cactus taller than 1 block to break the second block from the bottom while keeping the base planted, and pass through when clicking the top face with the matching item. Immature crops, `torchflower_crop`, `pitcher_crop`, `sweet_berry_bush`, and `cave_vines` stay handled by vanilla. ([#1](https://github.com/MarrowMC/rightclickharvest/pull/1))
- **Tiered Hoe Radius, Enchantments, and Costs**: Harvest 1 block (bare hand, wooden, stone, or `minecraft:block_transformer="minecraft:hoe"`), a 5-block cardinal cross (`low_tier_hoes`), a 3x3 square (`mid_tier_hoes`), or a 13-block Manhattan diamond (`high_tier_hoes`) with Fortune, Unbreaking, Mending via real `ExperienceOrb` rewards, optional hunger exhaustion, XP cost, and vanilla `BLOCK_MINED`/`ITEM_USED` stats. ([#1](https://github.com/MarrowMC/rightclickharvest/pull/1))
- **Native Config Screen, Tags, and Translations**: Configure all four visible upstream options via `/rightclickharvest` (or `/rightclickharvest config`) in a pixel-snapped Minecraft-styled screen persisted to `config/rightclickharvest.bcfg`, backed by all 6 upstream tags (100 entries, refreshed on `/reload`), server-to-client sync, and all 11 upstream translations. ([`39857e4`](https://github.com/MarrowMC/rightclickharvest/commit/39857e4034344dcea7a989bb7db4dc6a60a68456), [#1](https://github.com/MarrowMC/rightclickharvest/pull/1))

### Harvesting & Gameplay

#### Improvements

- Wired `LiveHarvestBackend` onto Marrow's `26.4.1` `HOOK_BLOCK_INTERACT`, `WorldRead.block_plant_info`, `WorldWrite.drop_block_loot` (`DROP_LOOT_SUBTRACT_CLONE`, `DROP_LOOT_SPAWN_AFTER_BREAK`, `DROP_LOOT_DROP_XP`, `DROP_LOOT_CHECK_MAY_INTERACT`), `WorldWrite.damage_player_item`, `WorldWrite.player_add_exhaustion`, `WorldWrite.player_add_xp`, `WorldWrite.spawn_xp_orb`, `WorldWrite.player_swing`, `WorldWrite.player_award_stat`, `WorldRead.player_may_interact`, and `ITEM_FLAG_TRANSFORMER_HOE`. ([#1](https://github.com/MarrowMC/rightclickharvest/pull/1))
- Added server-routed `minecraft:item.crop.plant` and `minecraft:item.nether_wart.plant` audio on `SoundSource.PLAYERS` for singleplayer, LAN, and dedicated servers. ([#1](https://github.com/MarrowMC/rightclickharvest/pull/1))
- Added atomic abort if `drop_block_loot` cannot be queued, re-checked player preconditions after radius neighbors so a 1-durability hoe cannot harvest extra blocks when `requireHoe` is `true`, and skipped XP deduction in Creative mode. ([#1](https://github.com/MarrowMC/rightclickharvest/pull/1))
- Added the one-time localized `text.rightclickharvest.use_a_hoe_warning` JSON text component with green highlights and embedded English fallbacks for vanilla-only clients. ([#1](https://github.com/MarrowMC/rightclickharvest/pull/1))

### Config, Commands & Networking

#### Improvements

- Added `config/rightclickharvest.bcfg` persistence, fail-closed parsing, `on_config_reload`, and an 8-byte versioned `rightclickharvest:config_sync` server-to-client packet sent on join and config changes. ([`39857e4`](https://github.com/MarrowMC/rightclickharvest/commit/39857e4034344dcea7a989bb7db4dc6a60a68456))
- Added `/rightclickharvest` (`config`, `status`, `get`, `set`, `reload`, `reset`) with `perm_level >= 2` enforcement on mutating subcommands and private per-player replies via `WorldWrite.send_player_message`. ([#1](https://github.com/MarrowMC/rightclickharvest/pull/1))
- Added the native `kit_vanilla` config screen with hover tooltips, `Reset`/`Cancel`/`Done`, clipboard copy buttons for upstream Discord/GitHub/Modrinth links, `Escape` close, and session-only UI state cleared on world load and shutdown. ([`39857e4`](https://github.com/MarrowMC/rightclickharvest/commit/39857e4034344dcea7a989bb7db4dc6a60a68456))

### Notes & Attribution

- Unofficial Marrow port of [JamCoreModding/RightClickHarvest](https://github.com/JamCoreModding/RightClickHarvest) `4.7.2+26.4.x` (`0d37b74eea66a0b0ac9ba0362a13bc8a165e16a8`, MIT, by Jamalam). Not made by, endorsed by, or affiliated with the upstream authors.
- Requires Marrow `v0.3.7+` (post-`v0.3.6` `main` `f73d2b41+`, `SDK_SCHEMA_HASH = 0xF5C8AC2DDE86D312`) on Minecraft `26.4.1`.
- Optional `v0.0.2` follow-ups: Brigadier tab-completion registration for `/rightclickharvest` and Mod Menu `OPEN_CONFIG` integration once those Marrow core features land.
