# Changelog

All notable changes to `ukusarmorhud` are documented in this file.

## Unreleased

`v0.0.1` is held pending Marrow core primitives tracked in [`PARITY.md`](./PARITY.md).

### Highlights

- Initial clean-room Blood port of `uku3lig/armor-hud` `0.15.0+mc26.4` (`800ab09a`, MIT) targeting standalone vanilla Minecraft `26.4.1`.

### HUD and Configuration

#### Improvements

- Added all 22 `ArmorHudConfig` options persisted in `config/ukusarmorhud.bcfg` with fail-closed parsing and bounds sanitization.
- Added armor, elytra (including broken elytra), dyed leather, armor trim, and unbreakable-item rendering with `bar`, `numeric`, and `percentage` durability modes, `warn.png` bobbing, and independent offhand and outlined main-hand overlays.
- Added a native 3-tab `kit_vanilla` config screen (`Style`, `Position`, `Warning`) with live draft preview, two-step `Escape`, and `/ukusarmorhud` and `/armorhud` client commands.
- Registered `ukus-armor-hud:armor_breaking` (`TBL_SOUND`) and `ukus-armor-hud:toggle` (`TBL_KEYBIND`) with upstream `assets/ukus-armor-hud/` resources (excluding Mojang-derived `icon.png`).
