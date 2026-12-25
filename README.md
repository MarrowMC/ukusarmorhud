# uku's Armor HUD (Unofficial Marrow Port)

![uku's Armor HUD running on standalone Minecraft 26.4.1 with Marrow](./docs/cover.webp)

An unofficial, clean-room [Marrow](https://marrowmc.com) port of
[uku's Armor HUD](https://github.com/uku3lig/armor-hud) (`0.15.0+mc26.4`, MIT,
originally [BerdinskiyBear's Armor HUD](https://github.com/BerdinskiyBear/armor-hud)),
written in Blood for standalone vanilla Minecraft `26.4.1`.

> **Disclaimer:** This is an unofficial port. It is not made by, endorsed by,
> or affiliated with BerdinskiyBear, uku, or Mojang/Microsoft.

## Status

`v0.0.2` pre-release: **100% functional parity** (`52/52` items done, `1`
Fabric-only interop item N/A; see [`PARITY.md`](./PARITY.md)) with upstream
`0.15.0+mc26.4` on standalone vanilla Minecraft `26.4.1`.

Requires Marrow `v0.3.8+` (verified on Marrow `v0.3.9`,
`SDK_SCHEMA_HASH = 0x4300B5E946B6B30F`, manifest `sdk: "^0.3.8"`).

## Features

- **Native vanilla slot chrome:** Renders `Hotbar`, `Rounded Corners`, `Rounded`, and `None` styles plus empty-slot armor icons (`container/slot/{helmet,chestplate,leggings,boots}`) straight from Minecraft's active resource packs, including 90-degree clockwise rotated chrome for `Vertical` layouts. Zero Mojang art is bundled.
- **True HUD layering and alignment:** Draws in `HOOK_HUD_PHASE` (`HUD_PHASE_POST_HOTBAR` and `HUD_PHASE_POST_HOTBAR_DECORATIONS`), so the widget blurs behind `PauseScreen` and sits behind `ChatScreen` and toasts. Verified with 0 physical-pixel drift at both `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`).
- **Rich armor and hand items:** Displays all 4 armor slots (including elytra and broken elytra, dyed leather, armor trims, animated enchantment glint, and `ENCHANTMENT_GLINT_OVERRIDE`), plus independent offhand durability/warning and 4-way 1 px black-outlined main-hand durability on the selected hotbar slot.
- **Flexible layout and handedness:** Supports all 4 `widgetShown` modes (`always`, `if_any_present`, `not_empty`, `damaged_pieces`), `reversed` order, 5 anchors (`top_center`, `top`, `vertical_center`, `bottom`, `hotbar`), `left`/`right` side, `horizontal`/`vertical` orientation, `offsetX`/`offsetY`, offhand spacing (`always_ignore`, `adhere`, `always_leave_space`), left and right `mainHand`, and automatic `23` px shifting for the hotbar attack indicator.
- **Vanilla overlay insets:** Pushes bossbars down (`top_center`), status effect icons down (`top` + `right`), and subtitles up (`bottom` + `right`) on the same frame via `HUD_PHASE_PRE_HUD`.
- **Durability readouts and low-durability warnings:** Choose `bar`, `numeric`, or `percentage` (blank when undamaged, hidden on `unbreakable` items, colored with vanilla's HSV ramp). Shows the upstream `8x8` `warn.png` icon bobbing on `Hud.getGuiTicks()` when remaining durability crosses your flat-value or percentage threshold.
- **Client-side break warning sound:** Plays `ukus-armor-hud:armor_breaking` automatically under `SoundSource.PLAYERS` (pitch `0.8..1.2`, with the `Armor Breaking` subtitle) when equipped gear takes low-durability wear, with no `WorldWrite` capability.
- **Native keybind and actionbar feedback:** Adds `Toggle Armor Hud` (unbound by default) under `uku's Armor Hud` in `Options -> Controls -> Key Binds`, showing `Armor Hud toggled ON` / `OFF` on the actionbar.
- **3-tab config screen:** Native `kit_vanilla` screen (`Style`, `Position`, `Warning`) covering all 22 options with live draft preview, hover tooltips, select-all-on-focus numeric inputs, and two-step `Escape`. Persists to `config/ukusarmorhud.bcfg`.

## Commands and Keybinds

Client-side only (never sent to the server):

- `/armorhud` or `/ukusarmorhud` (or `... config`): open the 3-tab config screen.
- `/armorhud toggle` or `/ukusarmorhud toggle`: toggle `enabled`, save, and display actionbar feedback.
- `/armorhud reload` or `/ukusarmorhud reload`: reload `config/ukusarmorhud.bcfg`.
- `/armorhud reset` or `/ukusarmorhud reset`: reset all 22 options to defaults and save.
- **Mod Menu:** Click **Configure** on uku's Armor HUD in Mod Menu (from either the Title Screen or the Pause Menu) to open the 3-tab config screen and return cleanly to Mod Menu on **Done**, **Cancel**, or `Escape`.
- **Keybind:** `Options -> Controls -> Key Binds -> uku's Armor Hud -> Toggle Armor Hud` (default: unbound).

## License and Attribution

- Port code: `MIT` ([`LICENSE`](./LICENSE)).
- Upstream license: `MIT`, `Copyright (c) 2021 BerdinskiyBear` ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM)).
- Full asset provenance, SHA-256 hashes, and exclusions (including `icon.png` and `neoforge/`): [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md).
