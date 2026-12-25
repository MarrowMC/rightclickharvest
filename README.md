# Right Click Harvest (Unofficial Marrow Port)

![Right Click Harvest 13-block netherite hoe diamond harvest on a cozy farm](./docs/cover.webp)

> **Unofficial port notice:** This is an unofficial, clean-room [Marrow](https://marrowmc.com) port of [Right Click Harvest](https://github.com/JamCoreModding/RightClickHarvest) (`4.7.2+26.4.x`, MIT) by Jamalam / JamCoreModding, written in Blood for standalone vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with the upstream authors.

Right-click mature crops and tall plants to harvest and replant them in one step, using real Minecraft loot tables, Fortune, Unbreaking, Mending, and tag-driven hoe radius tiers.

## Features

- **Instant harvest and replant:** Right-click mature `CropBlock`s (wheat, carrots, potatoes, beetroots, and modded crops), cocoa beans, and nether wart to harvest and reset only the age property to `0`, preserving all other blockstate properties (such as `facing` on cocoa and `ropelogged` on modded crops).
- **Tall plants:** Right-click sugar cane or cactus taller than 1 block to break the second block from the bottom while leaving the base planted. Clicking the top face while holding matching sugar cane or cactus passes through so you can stack-place normally.
- **Real loot tables, zero seed duplication:** Rolls vanilla `Block.getDrops` with the acting player and held tool (Fortune, Silk Touch, modded crop loot tables), subtracts exactly 1 replant item (`getCloneItemStack`), respects `block_drops`, and calls `spawnAfterBreak`.
- **Vanilla-safe exclusions:** Leaves immature crops, `torchflower_crop` (`age` 0..1 with `max_age` 2), `pitcher_crop`, `sweet_berry_bush`, and `cave_vines` to vanilla. Ignores sneaking, Spectator mode, and offhand clicks, suppresses same-tick offhand block placement, and checks `mayInteract` (spawn protection and world border).
- **Tiered hoe radius harvesting (tag-driven):**
  - Bare hand and untiered hoes (wooden, stone, or items with `minecraft:block_transformer="minecraft:hoe"`): 1 block (center only).
  - `#rightclickharvest:low_tier_hoes` (copper, iron, and optional modded hoes): 5-block cardinal cross (`radius = 1`, Manhattan).
  - `#rightclickharvest:mid_tier_hoes` (golden, diamond, and optional modded hoes): 3x3 square (9 blocks).
  - `#rightclickharvest:high_tier_hoes` (netherite and optional modded hoes): 13-block diamond (`radius = 2`, Manhattan).
- **Full tool, hunger, XP, stat, and sound parity:** Damages held hoes via `ItemStack.hurtAndBreak` (Unbreaking, `unbreakable`, 0 damage in Creative, stops mid-radius if a hoe breaks while `requireHoe` is `true`), adds optional food exhaustion, deducts XP points (`COST`) or spawns real `ExperienceOrb`s (`REWARD`, repairs Mending gear), awards `BLOCK_MINED` and `ITEM_USED` stats, swings the main hand, and plays `minecraft:item.crop.plant` or `minecraft:item.nether_wart.plant` from the server on `SoundSource.PLAYERS`.
- **Full tag customization with `/reload`:** `#rightclickharvest:blacklist`, `#rightclickharvest:hoe_never_required`, `#rightclickharvest:radius_harvest_blacklist`, and the three hoe-tier item tags (100 upstream entries total), refreshed live on `/reload`.
- **Native config screen, Mod Menu, and multiplayer sync:** Click **Configure** in Mod Menu (title screen, pause menu, or in-world) or run `/rightclickharvest` / `/rightclickharvest config` (with full Brigadier tab completion) to open a pixel-snapped Minecraft-styled config screen with hover tooltips and upstream link copy buttons. Settings persist in `config/rightclickharvest.bcfg` and sync server-to-client on join and change.
- **11 upstream translations:** `en_us`, `de_de`, `es_ar`, `fr_fr`, `ja_jp`, `ko_kr`, `pt_br`, `ru_ru`, `tr_tr`, `uk_ua`, and `zh_cn`.

## Configuration

Stored in `config/rightclickharvest.bcfg`:

| Key | Type | Default | Description |
|---|---|---|---|
| `requireHoe` | `bool` | `false` | Require holding a hoe (unless the block is in `#rightclickharvest:hoe_never_required`). |
| `harvestInRadius` | `bool` | `true` | Harvest multiple mature crops based on the held hoe's tier tag. |
| `hungerLevel` | `NONE` / `LOW` / `NORMAL` / `HIGH` | `NONE` | Adds `0.008 * modifier` exhaustion per harvested block (`0.0`, `0.5`, `1.0`, `2.0`). |
| `experienceType` | `NONE` / `COST` / `REWARD` | `NONE` | Deduct or spawn `0..2` XP per harvested block (`COST` requires level `>= 2` in Survival; 0 in Creative). |
| `hasUserBeenWarnedForNotUsingHoe` | `bool` | `false` | Hidden in GUI. Suppresses the one-time green-highlighted empty-hand warning when `requireHoe` is `true`. |
| `showServerWarning` | `bool` | `false` | Hidden in GUI. Deprecated upstream compatibility field (unused in `4.7.2`). |

## Commands

- `/rightclickharvest` or `/rightclickharvest config` (client): opens the native config screen.
- `/rightclickharvest status` (permission `0`): sends active config values to the sender.
- `/rightclickharvest get <key>` (permission `0`): sends one config value to the sender.
- `/rightclickharvest set <key> <value>` (permission `2`): updates and persists a config value, then syncs to connected players.
- `/rightclickharvest reload` (permission `2`): reloads config from `config/rightclickharvest.bcfg` and syncs.
- `/rightclickharvest reset` (permission `2`): resets gameplay config to upstream defaults, persists, and syncs.

## Compatibility

- **Minecraft:** `26.4.1` (standalone vanilla, no other mod loaders)
- **Marrow runtime:** `v0.3.9+` (`sdk: "^0.3.8"`, `SDK_SCHEMA_HASH = 0x4300B5E946B6B30F`)
- **Side:** Both (server-authoritative harvesting with optional client install; client install adds the native config screen and translations, and the one-time hoe warning embeds English fallbacks for vanilla-only clients)

## Development

```sh
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <temp-db-dir>
marrow fuse --compile --release . -o dist/rightclickharvest.clot --mc 26.4.1 --sdk <marrow-sdk-dir>
```

See [`PARITY.md`](./PARITY.md) for the complete 65-row upstream parity manifest.

## License

MIT. See [`LICENSE`](./LICENSE), [`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM), and [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md).
