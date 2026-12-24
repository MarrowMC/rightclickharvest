# Right Click Harvest (Unofficial Marrow Port)

> **Unofficial port notice:** This is an unofficial, clean-room [Marrow](https://marrowmc.com) port of [Right Click Harvest](https://github.com/JamCoreModding/RightClickHarvest) (`4.7.2+26.4.x`, MIT) by Jamalam / JamCoreModding, written in Blood for standalone vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with the upstream authors.

> **Status: Blocked on Marrow core (`v0.0.1` not yet released).** The config system, `.bcfg` persistence, `S2C` config sync, `/rightclickharvest` commands, native `kit_vanilla` config screen, all 6 upstream tags, all 11 localization files, and the complete deterministic harvest engine (with unit, `SimHost`, and conservation tests) are implemented. Live in-world harvesting fails closed without mutating blocks or faking loot until Marrow core adds the required `26.4.1` primitives listed in [`PARITY.md`](./PARITY.md) (`GAP-RCH-01` through `GAP-RCH-12`).

## Features (Upstream `4.7.2+26.4.x` Parity Target)

- Right-click mature crops (`CropBlock` including wheat, carrots, potatoes, beetroots, and modded crops), cocoa beans, and nether wart to harvest and replant at `age = 0` while preserving all other blockstate properties (such as `facing` and `ropelogged`).
- Right-click sugar cane and cactus taller than 1 block to break the second block from the bottom while leaving the base intact (passes through when clicking the top face while holding matching sugar cane or cactus).
- Real Minecraft block loot tables (Fortune, Silk Touch, `block_drops` gamerule, and `spawnAfterBreak`) with exactly 1 replant item removed (zero seed duplication).
- Tiered hoe radius harvesting driven by item tags:
  - Untiered hoes (wooden, stone) and bare hand: 1 block (center only).
  - `#rightclickharvest:low_tier_hoes` (copper, iron, etc.): 5-block cardinal cross (`radius = 1`, Manhattan).
  - `#rightclickharvest:mid_tier_hoes` (golden, diamond, etc.): 3x3 square (9 blocks).
  - `#rightclickharvest:high_tier_hoes` (netherite, etc.): 13-block diamond (`radius = 2`, Manhattan).
- Full tag customization: `#rightclickharvest:blacklist`, `#rightclickharvest:hoe_never_required`, `#rightclickharvest:radius_harvest_blacklist`, and the three hoe-tier item tags.
- Native Minecraft-style config screen (`/rightclickharvest` or `/rightclickharvest config`), `.bcfg` persistence (`config/rightclickharvest.bcfg`), live reload, and server-to-client config sync.
- 11 upstream translations (`en_us`, `de_de`, `es_ar`, `fr_fr`, `ja_jp`, `ko_kr`, `pt_br`, `ru_ru`, `tr_tr`, `uk_ua`, `zh_cn`).

## Configuration

Stored in `config/rightclickharvest.bcfg` under the `rightclickharvest.*` prefix:

| Key | Type | Default | Description |
|---|---|---|---|
| `requireHoe` | `bool` | `false` | Require holding a hoe (unless block is in `#rightclickharvest:hoe_never_required`). |
| `harvestInRadius` | `bool` | `true` | Harvest multiple mature crops based on held hoe tier tag. |
| `hungerLevel` | `NONE` / `LOW` / `NORMAL` / `HIGH` | `NONE` | Adds `0.008 * modifier` exhaustion per harvested block (`0.0`, `0.5`, `1.0`, `2.0`). |
| `experienceType` | `NONE` / `COST` / `REWARD` | `NONE` | Deduct or spawn `0..2` XP per harvested block (`COST` requires level `>= 2` in Survival). |
| `hasUserBeenWarnedForNotUsingHoe` | `bool` | `false` | Hidden in GUI. Suppresses the one-time empty-hand warning when `requireHoe` is `true`. |
| `showServerWarning` | `bool` | `false` | Hidden in GUI. Deprecated upstream compatibility field (unused in `4.7.2`). |

## Commands

- `/rightclickharvest` or `/rightclickharvest config` (client): opens the native config screen.
- `/rightclickharvest status` (permission `0`): logs/reports active config values.
- `/rightclickharvest get <key>` (permission `0`): reads one config value.
- `/rightclickharvest set <key> <value>` (permission `2`): updates and persists a config value, then syncs to connected players.
- `/rightclickharvest reload` (permission `2`): reloads config from `config/rightclickharvest.bcfg` and syncs.
- `/rightclickharvest reset` (permission `2`): resets config to upstream defaults, persists, and syncs.

## Development

```sh
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <temp-db-dir>
marrow fuse . -o dist/rightclickharvest.clot --compile
```

## License

MIT. See [`LICENSE`](./LICENSE), [`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM), and [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md).
