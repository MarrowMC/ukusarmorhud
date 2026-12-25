# Third-Party Notices

This repository is an **unofficial, clean-room Marrow port** of **uku's Armor HUD**
(originally **BerdinskiyBear's Armor HUD**) for standalone vanilla Minecraft `26.4.1`.
It is not made by, endorsed by, sponsored by, or affiliated with BerdinskiyBear,
uku, AnAwesomGuy, or Mojang/Microsoft.

## Upstream Provenance

- **Project:** uku's Armor HUD (`ukus-armor-hud`)
- **Authors:** BerdinskiyBear (original creator), uku (`uku3lig`, fork maintainer)
- **Contributors:** AnAwesomGuy
- **Repository:** `https://github.com/uku3lig/armor-hud` (fork of `https://github.com/BerdinskiyBear/armor-hud`)
- **Pinned branch / tag:** `26.4` / `0.15.0+mc26.4`
- **Upstream version:** `0.15.0+mc26.4` (`MINECRAFT_VERSION = "26.4"`)
- **Pinned commit SHA:** `800ab09ac6e295492f9d59a4527f8bcddfe21f80` (2026-12-17)
- **License:** `MIT` (`Copyright (c) 2021 BerdinskiyBear`, preserved verbatim in `LICENSE-UPSTREAM`)
- **License blob SHA (`HEAD:LICENSE`):** `f9c72842503c6822d47c5e5768b7dd6e66e8cb4e`
- **Metadata check:**
  - `fabric/src/main/resources/fabric.mod.json` declares `"license": "MIT"`, `"id": "ukus-armor-hud"`, `"authors": ["BerdinskiyBear", "uku"]`, and `"contributors": ["AnAwesomGuy"]`.
  - `neoforge/src/main/resources/META-INF/neoforge.mods.toml` declares `license = "MPL-2.0"` (added in commit `6959b877`, diverging from the root `MIT` `LICENSE` and `fabric.mod.json`). The entire `neoforge/` subtree is excluded and nothing from it is copied or derived here.
- **Nested license audit:** Inspected the full tracked file list (47 files) at `800ab09ac6e295492f9d59a4527f8bcddfe21f80`. Zero nested `LICENSE*`, `COPYING*`, `NOTICE*`, `CREDITS*`, or `_credits.txt` files exist under `common/`, `fabric/`, or `neoforge/`.

## Imported Upstream Static Assets (4 files, MIT)

All four files originate from `common/src/main/resources/assets/ukus-armor-hud/` and retain the exact upstream Minecraft resource namespace `ukus-armor-hud`. Three are verbatim copies; `lang/en_us.json` keeps all 50 upstream keys verbatim and adds 1 alias key (`"key.ukus-armor-hud.toggle": "Toggle Armor Hud"`) matching Marrow's `TBL_KEYBIND` `KeyMapping` name:

| Path | Details | Git blob SHA | SHA-256 |
|---|---|---|---|
| `assets/ukus-armor-hud/warn.png` | `8x8` RGBA PNG, original red warning octagon (`!!!`), verbatim | `79f7d738d90f66e5f3ca444205d0d8f45eaf9120` | `fa0bf688bceed6010f83babc0f6a43aad5a3d681c294653812d8b4e838f49595` |
| `assets/ukus-armor-hud/sounds/armor_breaking.ogg` | `7,974` B, Ogg Vorbis stereo `22,050` Hz, `0.337` s, verbatim (added in `e114219e`; checked against vanilla Minecraft asset indexes `1.7.10`, `1.12`, `17`, `30`, and `36` with no hash match) | `f8ff91ef698e45838caca5c5456f12fd2c655b45` | `17c5af6f36c21665e9c990a15ccb1a609a3f0e9e64a452a5cbf6e8b3e0f0c48e` |
| `assets/ukus-armor-hud/sounds.json` | `armor_breaking` sound event definition (`category: "player"`, subtitle `armorhud.subtitle.armorBreaking`), verbatim (`166` B LF) | `0e5992c4c3e2a37482585391e39f0b59f3c2c210` | `83dc6fdd6990ac7f4b5eb70e510d9418904741657dacf57b957c2af9a6426792` |
| `assets/ukus-armor-hud/lang/en_us.json` | `51` translation keys: all `50` upstream keys (from blob `68d64511159f0007b9d2a3f57db4fa7aed266e19`, the only locale upstream on `26.4`) plus `"key.ukus-armor-hud.toggle": "Toggle Armor Hud"` | `7b350d8ece5920a291327e4c735923d2e6db8501` | `8363a5e27b05b9a1213cfcd6e5fdd1538e39d4de115b565aa70b339557d5206b` |

## Exclusions and Clean-Room Scope

- **Excluded `common/src/main/resources/assets/ukus-armor-hud/icon.png`:** Visual inspection showed the `32x32` icon embeds a vanilla Mojang hotbar slot frame and a vanilla Mojang turtle helmet sprite beneath `warn.png`. Excluded so zero Mojang-derived art is bundled. The `assets/ukus-armor-hud/icon.png` shipped in this repository (`64x64` RGBA PNG, SHA-256 `593eeddbb14db19e72c29a6bddbce7934d6e5abf80c3bc43a7cf428198e29dcd`) is original clean-room pixel art authored for this port under `MIT`.
- **Excluded `neoforge/` subtree:** Excluded in full due to the `MPL-2.0` metadata string in `neoforge.mods.toml`.
- **Excluded `ukulib` and `Bedrockify`:** Neither library is bundled or copied. Config persistence and the 3-tab config screen are built from scratch in Blood using `marrow.Save` and `kit_vanilla`.
- **Zero upstream Java code, Gradle wrappers, scripts, or binaries copied or executed.** All `.blood` source files are clean-room implementations written from scratch for Marrow.
- **Zero Mojang assets bundled.** Vanilla GUI sprites (`hud/hotbar`, `hud/hotbar_offhand_left`, `container/slot/{helmet,chestplate,leggings,boots}`) are referenced strictly by `minecraft:` namespace paths at runtime.
