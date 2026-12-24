# uku's Armor HUD (Unofficial Marrow Port)

An unofficial, clean-room [Marrow](https://marrowmc.com) port of
[uku's Armor HUD](https://github.com/uku3lig/armor-hud) (`0.15.0+mc26.4`, MIT,
originally [BerdinskiyBear's Armor HUD](https://github.com/BerdinskiyBear/armor-hud)),
written in Blood for standalone vanilla Minecraft `26.4.1`.

> **Disclaimer:** This is an unofficial port. It is not made by, endorsed by,
> or affiliated with BerdinskiyBear, uku, or Mojang/Microsoft.

## Status

`BLOCKED_ON_CORE` on Marrow `0.3.6` (`snap-f2ab81b0`). The `v0.0.1` release tag
is held until the remaining Marrow core primitives listed in
[`PARITY.md`](./PARITY.md) land (vanilla GUI sprite loading, 90-degree sprite
rotation, HUD-phase rendering behind screens, `mainHand`/`attackIndicator`/
`attackStrengthScale`/`Hud.getGuiTicks()`, vanilla overlay push offsets,
client-side `SoundEvent` playback, native `TBL_KEYBIND` registration, client
actionbar overlay messages, and `ui48` non-divisible viewport projection).

### Working and Live-Verified on Minecraft `26.4.1`

- All 4 armor slots (`HEAD`, `CHEST` including elytra and broken elytra, `LEGS`, `FEET`) with rich `meta_id` icons (dyed leather, armor trims, static baked enchantment glint) and vanilla-aligned durability bars.
- All 4 `widgetShown` modes (`always`, `if_any_present`, `not_empty`, `damaged_pieces`) and `reversed` order.
- All 5 anchors (`top_center`, `top`, `vertical_center`, `bottom`, `hotbar`), `left`/`right` side, `horizontal`/`vertical` orientation, and `offsetX`/`offsetY`.
- Offhand slot spacing (`always_ignore`, `adhere`, `always_leave_space`) for the default right main arm.
- Durability display modes: `bar`, `numeric`, and `percentage` (blank when undamaged, hidden on `unbreakable` items, colored with vanilla's HSV ramp).
- Low-durability `8x8` `ukus-armor-hud:warn.png` warning icon with bobbing and both flat-value and percentage thresholds.
- Independent offhand durability text/warning and main-hand 4-way 1 px black-outlined durability text on the selected hotbar slot.
- `F1`, Spectator, Creative, Pause, and Chat visibility handling, plus HUD exclusion rectangles.
- Native 3-tab `kit_vanilla` config screen (`Style`, `Position`, `Warning`) covering all 22 options, with live draft preview and two-step `Escape`.
- Config persistence in `config/ukusarmorhud.bcfg` (verified across save, quit, and relaunch with no ghost screen).
- Declarative `MCNT` registration of `ukus-armor-hud:armor_breaking` (`TBL_SOUND`, verified via `/playsound`) and `ukus-armor-hud:toggle` (`TBL_KEYBIND`), plus all 50 `en_us.json` keys under `assets/ukus-armor-hud/`.

## Commands

Client-side only (never sent to the server):

- `/ukusarmorhud` or `/armorhud` (or `... config`): open the 3-tab config screen.
- `/ukusarmorhud toggle` or `/armorhud toggle`: toggle `enabled` and save.
- `/ukusarmorhud reload` or `/armorhud reload`: reload `config/ukusarmorhud.bcfg`.
- `/ukusarmorhud reset` or `/armorhud reset`: reset all 22 options to defaults and save.

## License and Attribution

- Port code: `MIT` ([`LICENSE`](./LICENSE)).
- Upstream license: `MIT`, `Copyright (c) 2021 BerdinskiyBear` ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM)).
- Full asset provenance, SHA-256 hashes, and exclusions (including `icon.png` and `neoforge/`): [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md).
