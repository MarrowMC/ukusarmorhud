# Changelog

All notable changes to this unofficial Marrow port of uku's Armor HUD are documented in this file.

## 2026-12-31 v0.0.3

### HUD

#### Bug fixes

- Numeric durability sits at the same height as upstream again on Marrow `v0.3.24` and later. It was 1 px off there. ([#8](https://github.com/MarrowMC/ukusarmorhud/pull/8))

**Full Changelog**: https://github.com/MarrowMC/ukusarmorhud/compare/v0.0.2...v0.0.3

## 2026-12-26 v0.0.2

### Highlights

- **Mod Menu Integration**: Open the 3-tab uku's Armor HUD config screen straight from Mod Menu's Configure button on both the Title Screen and the Pause Menu, and return cleanly to Mod Menu when you click Done, Cancel, or press Escape. ([#4](https://github.com/MarrowMC/ukusarmorhud/pull/4))
- **Mod Catalog Metadata and Icon**: uku's Armor HUD now shows an original clean-room 64x64 pixel-art icon, description, author and contributor credits, and project links inside Mod Menu. ([#4](https://github.com/MarrowMC/ukusarmorhud/pull/4))
- **Command Tab-Completion**: `/ukusarmorhud` and its `/armorhud` alias now register their `config`, `toggle`, `reload`, and `reset` subcommands for client-side tab-completion in chat. ([#4](https://github.com/MarrowMC/ukusarmorhud/pull/4))

### Config & UI

#### Improvements

- Added `on_screen_lifecycle` (`.ScreenLifecycle`) handling `SCREEN_EVENT_OPEN_CONFIG` via `Ui.open_local_screen_ex` with `SCREEN_FLAG_ALLOW_OVER_MENU` and `SCREEN_FLAG_MENU_BG` (plus `SCREEN_FLAG_PAUSE` when `SCREEN_EV_IN_WORLD` is set), and `SCREEN_EVENT_CLOSE` cleanup. ([#4](https://github.com/MarrowMC/ukusarmorhud/pull/4))
- Kept the config screen open across `on_client_tick` when launched from Mod Menu on the Title Screen (no world loaded), while still clearing session state on world disconnect and allowing deferred opens over another `MarrowScreen` during the open grace window. ([#4](https://github.com/MarrowMC/ukusarmorhud/pull/4))
- Added `MCAT` manifest metadata (`has_config_screen: true`, `description`, `icon`, `repo`, `homepage`, `issues`, `authors`, `contributors`, `links`, `namespaces`), an original clean-room 64x64 RGBA `assets/ukus-armor-hud/icon.png`, and refreshed the LF SHA-256 of `sounds.json` in `THIRD_PARTY_NOTICES.md`. ([#4](https://github.com/MarrowMC/ukusarmorhud/pull/4))
- Declared the client-side `ukusarmorhud` command tree (with alias `armorhud` and subcommands `config`, `toggle`, `reload`, `reset`) in `marrow.blood` (`commands:`). ([#4](https://github.com/MarrowMC/ukusarmorhud/pull/4))
- Bumped `sdk` to `^0.3.8` for Marrow `v0.3.8+` / `v0.3.9` compatibility. ([#3](https://github.com/MarrowMC/ukusarmorhud/pull/3))

#### Bug fixes

- Guarded the config screen by `CONFIG_SCREEN_ID` so it no longer draws over, takes keys from, or closes another mod's screen or a vanilla screen that replaced it. ([#2](https://github.com/MarrowMC/ukusarmorhud/pull/2))
- Cancelled handled `Escape` presses so the first press in a focused text input only blurs the field and the second press closes the screen. ([#2](https://github.com/MarrowMC/ukusarmorhud/pull/2))

**Full Changelog**: https://github.com/MarrowMC/ukusarmorhud/compare/v0.0.1...v0.0.2

## 2026-12-25 v0.0.1

### Highlights

- **Vanilla-Matched Armor HUD**: See your equipped armor, elytra, dyed leather, armor trims, and enchantment glints right beside your hotbar or at any screen edge using real vanilla `Hotbar`, `Rounded Corners`, `Rounded`, or `None` slot frames, including 90-degree rotated vertical bars and empty-slot icons. It renders inside Minecraft's HUD pass, so it blurs behind the pause menu and stays behind chat and toasts. ([#1](https://github.com/MarrowMC/ukusarmorhud/pull/1))
- **Smart Positioning and Overlay Insets**: Place the widget at `hotbar`, `top_center`, `top`, `vertical_center`, or `bottom` with automatic shifting for left or right main hand, the offhand slot, and the hotbar attack indicator. Bossbars, status effect icons, and subtitles automatically move out of the way so nothing overlaps. ([#1](https://github.com/MarrowMC/ukusarmorhud/pull/1))
- **Low-Durability Warnings and Break Sound**: Track remaining durability as a bar, exact number, or percentage on armor, offhand, and your selected main-hand slot (with a 1 px black outline). Low-durability gear shows the bobbing `warn.png` icon and plays `ukus-armor-hud:armor_breaking` with the `Armor Breaking` subtitle when worn down. ([#1](https://github.com/MarrowMC/ukusarmorhud/pull/1))
- **Rebindable Toggle Key and Live Config Screen**: Bind `Toggle Armor Hud` in `Options -> Controls -> Key Binds` to switch the HUD on or off with colored actionbar feedback, or run `/armorhud` to adjust all 22 options in a 3-tab Minecraft-styled screen with live preview. ([#1](https://github.com/MarrowMC/ukusarmorhud/pull/1))

### HUD & Rendering

#### Improvements

- Added clean-room, zero-allocation layout, filtering, durability formatting, and 48-bit `JavaRandom` bobbing for upstream `uku3lig/armor-hud` `0.15.0+mc26.4` parity, covering all 4 armor slots, elytra and broken elytra, unbreakable items, `bar`/`numeric`/`percentage` modes, `warn.png` bobbing, independent offhand overlays, and 4-way outlined main-hand durability text. ([`c7f8515`](https://github.com/MarrowMC/ukusarmorhud/commit/c7f85155c4e10636c0fb3e6486600db53764ef30))
- Moved HUD rendering onto `on_hud_phase` (`.HudPhase`) at `HUD_PHASE_POST_HOTBAR` and `HUD_PHASE_POST_HOTBAR_DECORATIONS` (requires Marrow `v0.3.7+` / `0bf3194f+`, `SDK_SCHEMA_HASH = 0x0FDF12AB58B9DC26`), keeping `on_hud_2d` strictly for the config screen and `Ui.region` HUD exclusion bounds. ([#1](https://github.com/MarrowMC/ukusarmorhud/pull/1))
- Wired real vanilla `Hotbar`, `Rounded Corners`, and `Rounded` slot chrome plus empty-slot armor icons (`container/slot/{helmet,chestplate,leggings,boots}`) via `Ui.sprite` and 90-degree clockwise vertical rotation via `Ui.sprite_ex(..., SPRITE_ROT_90_CW)`, honoring active resource packs with zero bundled Mojang art. ([#1](https://github.com/MarrowMC/ukusarmorhud/pull/1))
- Wired `marrow.stack_handle_icon_key` and HUD-phase `ItemStack` glint handling so dyed leather, armor trims, animated enchantment glint, and `ENCHANTMENT_GLINT_OVERRIDE` render accurately, with 0 physical-pixel alignment drift at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`). ([#1](https://github.com/MarrowMC/ukusarmorhud/pull/1))
- Wired `Ui.hud_bars()` and `HudPhaseContext` for left/right `mainHand`, `AttackIndicatorStatus.HOTBAR` cooldown shifting (`23` px), and `Hud.getGuiTicks()`-synced warning bobbing carried across both hotbar phases. ([#1](https://github.com/MarrowMC/ukusarmorhud/pull/1))
- Added same-frame `Ui.set_hud_inset` updates in `HUD_PHASE_PRE_HUD` for `pushBossbars`, `pushStatusEffectIcons`, and `pushSubtitles`, resetting cleanly when hidden or in `F1`. ([#1](https://github.com/MarrowMC/ukusarmorhud/pull/1))

### Audio & Keybinds

#### Improvements

- Registered `ukus-armor-hud:armor_breaking` (`TBL_SOUND`) and `ukus-armor-hud:toggle` (`TBL_KEYBIND`) with upstream `assets/ukus-armor-hud/` resources (excluding Mojang-derived `icon.png` and `neoforge/`). ([`c7f8515`](https://github.com/MarrowMC/ukusarmorhud/commit/c7f85155c4e10636c0fb3e6486600db53764ef30))
- Added automatic client-side `ukus-armor-hud:armor_breaking` playback via `Ui.play_client_sound` under `SOUND_SOURCE_PLAYERS` (pitch `0.8` to `1.2`, positioned at the player so the `Armor Breaking` subtitle appears) with no `WorldWrite` capability. ([#1](https://github.com/MarrowMC/ukusarmorhud/pull/1))
- Wired `Input.keybind_just_pressed` for `Toggle Armor Hud` (default unbound, category `uku's Armor Hud`) with styled `CLIENT_MSG_ACTIONBAR` feedback (`ON` in bold green, `OFF` in bold red), and added the `key.ukus-armor-hud.toggle` translation alias to `assets/ukus-armor-hud/lang/en_us.json` (51 keys total). ([#1](https://github.com/MarrowMC/ukusarmorhud/pull/1))

### Config & Commands

#### Improvements

- Added all 22 `ArmorHudConfig` options persisted in `config/ukusarmorhud.bcfg` with fail-closed parsing and bounds sanitization, plus the native 3-tab `kit_vanilla` config screen (`Style`, `Position`, `Warning`) with live draft preview, hover tooltips, and two-step `Escape`. ([`c7f8515`](https://github.com/MarrowMC/ukusarmorhud/commit/c7f85155c4e10636c0fb3e6486600db53764ef30))
- Added `CLIENT_MSG_SYSTEM` confirmation messages for `/armorhud reload` and `/armorhud reset` (and `/ukusarmorhud` equivalents), plus live draft preview inside `on_hud_phase` while editing options. ([#1](https://github.com/MarrowMC/ukusarmorhud/pull/1))

**Note:** Unofficial Marrow port of [uku3lig/armor-hud](https://github.com/uku3lig/armor-hud) `0.15.0+mc26.4` (`MIT`, originally [BerdinskiyBear/armor-hud](https://github.com/BerdinskiyBear/armor-hud)), not made by, endorsed by, or affiliated with BerdinskiyBear, uku, or Mojang/Microsoft. See `THIRD_PARTY_NOTICES.md` for full attribution and asset hashes.

**Full Changelog**: https://github.com/MarrowMC/ukusarmorhud/commits/v0.0.1
