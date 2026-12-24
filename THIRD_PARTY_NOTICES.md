# Third-Party Notices

This repository is an **unofficial Marrow port** of **Right Click Harvest** (`rightclickharvest`). It is not made by, endorsed by, or affiliated with Jamalam or JamCoreModding.

## Upstream Project

- **Name:** Right Click Harvest (`rightclickharvest`)
- **Author:** Jamalam (`JamCoreModding`)
- **Repository:** https://github.com/JamCoreModding/RightClickHarvest
- **Pinned tag / version:** `4.7.2+26.4.x`
- **Pinned commit SHA:** `0d37b74eea66a0b0ac9ba0362a13bc8a165e16a8` (note: `main` commit `e480630b205b4aef53e71628a66f14f44d2603b0` is 1 commit ahead and updates only `CHANGELOG.md`, `gradle.properties`, and `libs.versions.toml` metadata for Minecraft `26.4.1`)
- **License:** MIT (`Copyright 2026 Jamalam`)
- **License blob SHA-1:** `553eb01ef0c38d376a4943b792c284ac00574019`
- **Verbatim license copy:** [`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM)

## Included Upstream Files (MIT)

- `assets/rightclickharvest/icon.png` (mod icon, copied verbatim)
- `assets/rightclickharvest/lang/*.json` (11 localization files: `de_de`, `en_us`, `es_ar`, `fr_fr`, `ja_jp`, `ko_kr`, `pt_br`, `ru_ru`, `tr_tr`, `uk_ua`, `zh_cn`, copied verbatim)
- `data/rightclickharvest/tags/block/{blacklist,hoe_never_required,radius_harvest_blacklist}.json` (copied verbatim)
- `data/rightclickharvest/tags/item/{low_tier_hoes,mid_tier_hoes,high_tier_hoes}.json` (copied verbatim)

## License Audit & Exclusions

- A full recursive scan of the pinned upstream tree found only the root `LICENSE` (MIT, `Copyright 2026 Jamalam`), matching `fabric.mod.json` (`"license": "MIT"`) and `neoforge.mods.toml` (`license = "MIT"`).
- Zero nested license files, zero non-permissive assets, zero bundled fonts, zero custom audio files, and zero Mojang GUI texture sheets exist in upstream.
- Excluded files: `demo.gif` (legacy non-Marrow capture, not shipped per standalone Marrow media policy), Gradle wrapper/build scripts, loader-specific Java sources, and `fabric-gametest` `.nbt` structures.
- All `.blood` source files in this repository are clean-room implementations written for standalone Marrow.
