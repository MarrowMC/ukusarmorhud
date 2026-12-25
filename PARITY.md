# Parity Manifest: `ukusarmorhud`

- **Upstream:** `https://github.com/uku3lig/armor-hud` (branch `26.4`, tag `0.15.0+mc26.4`, commit `800ab09ac6e295492f9d59a4527f8bcddfe21f80`, `MIT`)
- **Marrow mod ID / package:** `ukusarmorhud` (`side: .Client`)
- **Minecraft resource namespace:** `ukus-armor-hud`
- **Target Minecraft / SDK:** Minecraft `26.4.1`, verified on Marrow `v0.3.9` (`40b25370`, `SDK_SCHEMA_HASH = 0x4300B5E946B6B30F`, `sdk: "^0.3.8"`, requires Marrow `v0.3.8+`)
- **Overall status:** `SHIPPED` (`v0.0.2` pre-release: `52` done, `0` remaining, `0` blocked, `1` N/A)

Note: Upstream's `config.md` is stale from the 2021 BerdinskiyBear release (referencing removed names such as `STYLE_1_E` and `warningIconBobbingIntervalMs`). This manifest tracks the actual `0.15.0+mc26.4` code in `common/` and `fabric/`.

## Summary by Surface

| # | Surface | Upstream count | Done | Remaining | Blocked | N/A |
|---|---|---:|---:|---:|---:|---:|
| 1 | Blocks | 0 | 0 | 0 | 0 | 0 |
| 2 | Items | 0 | 0 | 0 | 0 | 0 |
| 3 | Creative tabs | 0 | 0 | 0 | 0 | 0 |
| 4 | Recipes | 0 | 0 | 0 | 0 | 0 |
| 5 | Data and worldgen | 0 | 0 | 0 | 0 | 0 |
| 6 | Entities, effects, fluids, particles | 0 | 0 | 0 | 0 | 0 |
| 7 | GUIs, HUDs, and tooltips | 14 | 14 | 0 | 0 | 0 |
| 8 | Keybinds | 1 | 1 | 0 | 0 | 0 |
| 9 | Commands | 0 (2 port aliases) | 2 | 0 | 0 | 0 |
| 10 | Config options | 22 | 22 | 0 | 0 | 0 |
| 11 | Networking | 0 | 0 | 0 | 0 | 0 |
| 12 | Visuals and rendering | 5 | 5 | 0 | 0 | 0 |
| 13 | Audio | 2 | 2 | 0 | 0 | 0 |
| 14 | Localization | 1 file (50 keys + 1 alias) | 1 | 0 | 0 | 0 |
| 15 | Cross-mod interop | 2 | 1 | 0 | 0 | 1 |
| 16 | Security and invariants | 4 | 4 | 0 | 0 | 0 |

## 7. GUIs, HUDs, and Tooltips

| ID | Feature | Upstream reference | Status | Notes |
|---|---|---|---|---|
| `HUD-01` | 4 armor slots (`HEAD, CHEST, LEGS, FEET`, incl. elytra) + `WidgetShown` (`ALWAYS`, `IF_ANY_PRESENT`, `NOT_EMPTY`, `DAMAGED_PIECES`) + `reversed` | `ArmorHudMod.getArmorItems`, `ArmorHudRenderer.drawArmorHud` | `done` | Reads `Inventory` slots `39, 38, 37, 36`; verified in `marrow test` (`15/15`) and live MC `26.4.1`. |
| `HUD-02` | Anchors (`TOP_CENTER`, `TOP`, `VERT_CENTER`, `BOTTOM`, `HOTBAR`), `Side` (`LEFT`, `RIGHT`), `Orientation` (`HORIZONTAL`, `VERTICAL`), `offsetX`, `offsetY` | `ArmorHudMod.getWidgetRect` | `done` | Exact integer layout math; live-verified at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`). |
| `HUD-03` | `OffhandSlotBehavior` (`ALWAYS_IGNORE`, `ADHERE`, `ALWAYS_LEAVE_SPACE`) for right main arm + offhand slot | `ArmorHudMod.getWidgetRect` | `done` | Shifts by `29` GUI px when offhand is occupied (live-verified). |
| `HUD-04` | Left `mainHand` (`HumanoidArm.LEFT`) and `AttackIndicatorStatus.HOTBAR` + `getAttackStrengthScale(0) < 1` + camera player | `ArmorHudMod.getWidgetRect`, `getCameraPlayer`, `renderMainAndOffhand` | `done` | Wired to `Ui.hud_bars()` (`HudBarsInfo`). Live-verified in `03_left_hand_and_keybind_720p.json` (`108/108`): right-side offhand shift (`29` px), right-side offhand durability/warning, and `23` px shift during hotbar attack-indicator cooldown. |
| `HUD-05` | Durability display (`BAR`, `NUMERIC`, `PERCENTAGE` blank when `damage == 0`, hidden when `UNBREAKABLE`, HSV `getBarColor`) | `ArmorHudMod.getDurabilityText`, `ArmorHudRenderer.drawArmorHud` | `done` | Live-verified for horizontal (top and bottom anchors) and vertical (inward side) layouts, plus unbreakable iron boots and broken elytra. |
| `HUD-06` | Low-durability warning icon (`ukus-armor-hud:warn.png`, `8x8`) and threshold (`pct <= minDurabilityPercentage` or `rem <= minDurabilityValue`) | `ArmorHudMod.shouldShowWarning`, `ArmorHudRenderer` | `done` | Live-verified crisp `8x8` icon on armor and offhand; negative `warningBobIntensity` safely clamped to `0`. |
| `HUD-07` | Warning-icon bob synced to `Hud.getGuiTicks()` / `healthExtractionRandom` | `HudAccessor.getHealthExtractionRandom` | `done` | Exact 48-bit `JavaRandom.from_hud_ticks(env.gui_ticks)` seeded from `HudPhaseContext.gui_ticks` / `HudBarsInfo.gui_ticks` and continued across `HUD_PHASE_POST_HOTBAR` and `HUD_PHASE_POST_HOTBAR_DECORATIONS` on the same tick. |
| `HUD-08` | Independent offhand durability text + warning icon and main-hand 4-way 1 px black-outlined durability text on `selectedSlot` | `ArmorHudRenderer.renderMainAndOffhand` | `done` | Live-verified on slot 0 (diamond sword) and slot 2 (iron pickaxe) plus damaged offhand shield for both right and left `mainHand`. |
| `HUD-09` | `F1` hidden, `Spectator` hidden, `Creative`/`Survival`/`Adventure` visible | `ArmorHudRenderer.drawArmorHud`, `renderMainAndOffhand` | `done` | Live-verified at `1280x720`; insets also reset cleanly when `F1` skips `HUD_PHASE_PRE_HUD`. |
| `HUD-10` | HUD-phase stratum (`Hud.extractItemHotbar` TAIL and `Hud.extractHotbarAndDecorations` TAIL, behind `Screen` blur, `ChatScreen`, and toasts) | `fabric/mixin/MixinHud.java` | `done` | Rendered in `on_hud_phase` (`.HudPhase`) at `HUD_PHASE_POST_HOTBAR` and `HUD_PHASE_POST_HOTBAR_DECORATIONS`; `on_hud_2d` draws only the config screen when open (and emits only `Ui.region` when closed). Live-verified blurred behind `PauseScreen` and behind `ChatScreen` input bar. |
| `HUD-11` | `pushBossbars` (`BossHealthOverlay` shifted down by `eff.y + eff.height` at `TOP_CENTER`) | `MixinBossHealthOverlay` | `done` | Applied in `HUD_PHASE_PRE_HUD` via `Ui.set_hud_inset(HUD_INSET_BOSSBAR_TOP, ...)`. Live-verified with active bossbar at `1280x720`. |
| `HUD-12` | `pushStatusEffectIcons` (`Hud.extractEffects` shifted down by `eff.y + eff.height` at `TOP` + `RIGHT`) | `MixinHud.java` | `done` | Applied in `HUD_PHASE_PRE_HUD` via `Ui.set_hud_inset(HUD_INSET_EFFECTS_TOP, ...)`. Live-verified with Speed and Regeneration icons at `1280x720`. |
| `HUD-13` | `pushSubtitles` (`SubtitleOverlay` shifted up by `max(eff.height - 25, 0)` at `BOTTOM` + `RIGHT`) | `MixinSubtitleOverlay` | `done` | Applied in `HUD_PHASE_PRE_HUD` via `Ui.set_hud_inset(HUD_INSET_SUBTITLES_BOTTOM, ...)`. Live-verified in `04_audio_and_subtitles_720p.json` (`67/67`) with `Armor Breaking` subtitle pushed above the vertical widget. |
| `GUI-01` | 3-tab config screen (`Style` 9, `Position` 8, `Warning` 5) with fused tabs, toggles, cycle buttons, int inputs, percent slider, tooltips, `Reset`/`Cancel`/`Done`, live draft preview, two-step `Escape` | `ArmorHudConfigScreen` | `done` | Built with `kit_vanilla` (`CONFIG_SCREEN_ID = 0x5541`). Live-verified at `1280x720` and `3440x1440`, including `EDIT_FLAG_SELECT_ALL_ON_FOCUS` replacing numeric inputs cleanly without `Backspace`. |

## 8. Keybinds

| ID | Feature | Upstream reference | Status | Notes |
|---|---|---|---|---|
| `KEY-01` | `armorhud.keybind.toggle` (default unbound, category `ukus-armor-hud:key`), toggles `enabled` and displays `"Armor Hud toggled ON/OFF"` on actionbar | `ArmorHudMod.onInitialize`, `Ukutils.registerToggleBind` | `done` | Registered via `TBL_KEYBIND` (`ukus-armor-hud:toggle`, mapping key `key.ukus-armor-hud.toggle`, category header `uku's Armor Hud`). Polled via `Input.keybind_just_pressed`; emits `Ui.add_client_message(..., CLIENT_MSG_ACTIONBAR)` with bold green `ON` / bold red `OFF`. Live-verified in `Options -> Controls -> Key Binds` (unbound by default, rebound to `K`, saved to `options.txt`, toggled `OFF`/`ON` live) and via `03_left_hand_and_keybind_720p.json`. |

## 9. Commands (Standalone Marrow Port)

| ID | Command | Side | Status | Notes |
|---|---|---|---|---|
| `CMD-01` | `/ukusarmorhud [config\|toggle\|reload\|reset]` | Client (`HOOK_CLIENT_COMMAND`) | `done` | Standalone Marrow entry point; handled locally, never sent to the server. `toggle` shows styled actionbar feedback; `reload` and `reset` emit `CLIENT_MSG_SYSTEM` confirmation messages. |
| `CMD-02` | `/armorhud [config\|toggle\|reload\|reset]` | Client (`HOOK_CLIENT_COMMAND`) | `done` | Short alias for `/ukusarmorhud`. Live-verified. |

## 10. Config Options (`config/ukusarmorhud.bcfg`, 22/22)

All 22 options are persisted, sanitized, reloadable, unit-tested, and editable in the 3-tab config screen:

| # | Key | Type | Default | Bounds / Values | Tab | Status |
|---|---|---|---|---|---|---|
| 1 | `enabled` | `bool` | `true` | `true` / `false` | Style | `done` |
| 2 | `anchor` | `Anchor` | `hotbar` | `top_center`, `top`, `vertical_center`, `bottom`, `hotbar` | Position | `done` |
| 3 | `side` | `Side` | `left` | `left`, `right` | Position | `done` |
| 4 | `offsetX` | `i32` | `0` | `-10000..=10000` | Position | `done` |
| 5 | `offsetY` | `i32` | `0` | `-10000..=10000` | Position | `done` |
| 6 | `style` | `Style` | `hotbar` | `hotbar`, `rounded_corners`, `rounded`, `none` | Style | `done` |
| 7 | `orientation` | `Orientation` | `horizontal` | `horizontal`, `vertical` | Position | `done` |
| 8 | `widgetShown` | `WidgetShown` | `not_empty` | `always`, `if_any_present`, `not_empty`, `damaged_pieces` | Style | `done` |
| 9 | `offhandSlotBehavior` | `OffhandSlotBehavior` | `adhere` | `always_ignore`, `adhere`, `always_leave_space` | Style | `done` |
| 10 | `durabilityDisplay` | `DurabilityDisplay` | `bar` | `bar`, `numeric`, `percentage` | Style | `done` |
| 11 | `offHandDurability` | `bool` | `true` | `true` / `false` | Style | `done` |
| 12 | `mainHandDurability` | `bool` | `false` | `true` / `false` | Style | `done` |
| 13 | `pushBossbars` | `bool` | `true` | `true` / `false` | Position | `done` |
| 14 | `pushStatusEffectIcons` | `bool` | `true` | `true` / `false` | Position | `done` |
| 15 | `pushSubtitles` | `bool` | `true` | `true` / `false` | Position | `done` |
| 16 | `reversed` | `bool` | `false` | `true` / `false` | Style | `done` |
| 17 | `iconsShown` | `bool` | `true` | `true` / `false` | Style | `done` |
| 18 | `warningShown` | `bool` | `true` | `true` / `false` | Warning | `done` |
| 19 | `playBreakSound` | `bool` | `true` | `true` / `false` | Warning | `done` |
| 20 | `minDurabilityValue` | `i32` | `20` | `-1..=1000000000` (`-1` disables) | Warning | `done` |
| 21 | `minDurabilityPercentage` | `f64` | `0.1` | `0.0..=1.0` | Warning | `done` |
| 22 | `warningBobIntensity` | `i32` | `3` | `0..=64` (`0` disables) | Warning | `done` |

## 12. Visuals and Rendering

| ID | Feature | Upstream reference | Status | Notes |
|---|---|---|---|---|
| `VIS-01` | `Style.NONE` + rich armor item icons (`meta_id`: dyed leather, armor trim, broken elytra, animated enchantment glint, `ENCHANTMENT_GLINT_OVERRIDE`, `popTime`) + durability bar | `ArmorHudRenderer.drawArmorHud`, `Hud.extractSlot` | `done` | `pack_item_icon_key` delegates valid non-zero `meta_id` to `marrow.stack_handle_icon_key`; `to_item_view_for_phase(true)` defers glint to the host `ItemStack.hasFoil()` during `HOOK_HUD_PHASE` replay. |
| `VIS-02` | `ukus-armor-hud:warn.png` (`8x8` RGBA) | `ArmorHudRenderer.WARNING_TEXTURE` | `done` | Loaded from `.clot` `ASSET_VFS` via `Ui.sprite`; live-verified at `4x` and `8x`. |
| `VIS-03` | Horizontal `HOTBAR`, `ROUNDED_CORNERS`, `ROUNDED` slot chrome + empty-slot icons (`container/slot/{helmet,chestplate,leggings,boots}`) | `ArmorHudRenderer.drawArmorHud` | `done` | Exact UV sub-rect plans emitted via `Ui.sprite` to `minecraft:textures/gui/sprites/...` through the host `ResourceManager` (honors active resource packs, zero bundled Mojang PNGs). Live-verified at `4x` and `8x`. |
| `VIS-04` | Vertical `HOTBAR`, `ROUNDED_CORNERS`, `ROUNDED` 90-degree clockwise rotated slot chrome | `pose().rotate(Mth.HALF_PI).translate(0, -SIZE)` | `done` | Emitted via `Ui.sprite_ex(..., SPRITE_ROT_90_CW)`. Live-verified at `1280x720` (`4x` crop) and in the demo recording. |
| `VIS-05` | Pixel-exact alignment at both divisible and non-divisible `framebuffer / guiScale` (`1280x720` scale `2`, `3440x1440` scale `3`) | `GuiRenderer` ortho projection | `done` | Measured on `8x` nearest-neighbor crops and raw RGB: `1280x720` (`guiScale: 2`) widget-to-offhand gap `14` phys px (`7` GUI px, top `y=676` vs `676`) and widget-to-hotbar gap `14` phys px (`7` GUI px, `12` phys px to protruding slot-0 selection frame); `3440x1440` (`guiScale: 3`) left gap `21` phys px (`1337` to `1359`, top `1374` vs `1374`) and right gap `21` phys px (`1991` to `2013`, top `1374` vs `1374`). Zero physical-pixel drift. |

## 13. Audio

| ID | Feature | Upstream reference | Status | Notes |
|---|---|---|---|---|
| `AUD-01` | `ukus-armor-hud:armor_breaking` `TBL_SOUND` registration + `sounds.json` + `armor_breaking.ogg` + `BreakSoundTracker` | `ArmorHudMod.ARMOR_BREAKING_SOUND`, `shouldPlayBreakSound` | `done` | Registered in `MCNT` (`mcnt=2`) with exact upstream `sounds.json` and `armor_breaking.ogg`. |
| `AUD-02` | Client-side playback of `ukus-armor-hud:armor_breaking` on `Minecraft.tick` under `SoundSource.PLAYERS` with subtitle `armorhud.subtitle.armorBreaking` | `MixinMinecraft.playBreakSound` (`player.makeSound`) | `done` | Triggered via `Ui.play_client_sound(..., SOUND_SOURCE_PLAYERS, 1.0, pitch, !pos_ok, safe_pos)` with `pitch` in `[0.8, 1.2]` and no `WorldWrite` capability. Verified via silent OpenAL `wave` capture (`04_audio_and_subtitles_720p.json`: 2 discrete bursts, peak `-0.2 dB`, dead silence elsewhere) and real `/damage @p 8 minecraft:mob_attack` armor wear showing `Player is hurt` and `Armor Breaking` subtitles together. |

## 14. Localization

| ID | Feature | Status | Notes |
|---|---|---|---|
| `LOC-01` | `assets/ukus-armor-hud/lang/en_us.json` (50 upstream keys + 1 `key.ukus-armor-hud.toggle` alias = 51 keys) | `done` | Only locale file present upstream on `26.4`. Packed into `MLOC2` (`mloc2=51`). Zero raw translation keys visible in-game, including `Options -> Controls -> Key Binds`. |

## 15. Cross-Mod Interop

| ID | Feature | Status | Notes |
|---|---|---|---|
| `INT-01` | `UkulibIntegration` / Mod Menu config-screen entry point | `done` | Wired via `has_config_screen: true` + `on_screen_lifecycle` (`SCREEN_EVENT_OPEN_CONFIG`, `Ui.open_local_screen_ex` with `SCREEN_FLAG_ALLOW_OVER_MENU | SCREEN_FLAG_MENU_BG`, plus `SCREEN_FLAG_PAUSE` in-world, and `SCREEN_EVENT_CLOSE` cleanup), plus `MCAT` metadata, clean-room `64x64` `assets/ukus-armor-hud/icon.png`, and declarative `commands:` for `/ukusarmorhud` and `/armorhud`. |
| `INT-02` | `BedrockifyCompat` (`hudOpacity`, `screenSafeArea`) | `n/a` | Optional Fabric-only mod. `ModCompat` struct is preserved in `lib.blood` defaulting to `ModCompat.noop()`. HUD exclusion rects are published via `Ui.region("ukusarmorhud.widget", ..., true)` for JEI and other Marrow overlays. |

## 16. Security and Invariants

| ID | Invariant | Status | Notes |
|---|---|---|---|
| `SEC-01` | Least-privilege client-only manifest (`side: .Client`, no `.WorldWrite`, no `.Net`, no `.Host`, zero FFI) | `done` | `caps: [.WorldRead, .Input, .Hud, .Assets, .Save]`. |
| `SEC-02` | Fail-closed config parsing (malformed enums, `NaN`/`Inf`, `i32` overflow, oversized strings, negative `warningBobIntensity`) | `done` | Tested in `tests.blood` and `sim_tests.blood`. |
| `SEC-03` | No ghost screens (session-only `ConfigScreenState`, never saved to `.bcfg`, cleared on disconnect and `on_shutdown`) | `done` | Tested in `sim_tests.blood` and live `relaunch=true` E2E (`01_hud_and_config_720p.json`, `21_reloaded_720p.png`). |
| `SEC-04` | Zero-allocation hot layout/filter/RNG/tracker paths and boxed `StateAnchor` (`std.Box<LiveState>`) | `done` | Guarded by `@budget(max_heap_allocs: 0)` in `tests.blood`. |

## Live Verification Summary (`0bf3194f`, Minecraft `26.4.1`)

- `marrow check --strict-wiring`: passed (`0` violations).
- `marrow test`: `15/15` passed (unit, property, `@budget(max_heap_allocs: 0)`, and `SimHost` tests).
- `marrow fuse --compile --release`: `ukusarmorhud.clot` (`325,888` B, `mcnt=2`, `mloc2=51`, `assets=4`, `sdk_schema_hash=0x0fdf12ab58b9dc26`).
- `tests/e2e/01_hud_and_config_720p.json`: `261/261` passed (`relaunch=true`, `0` traps, `0` quarantined).
- `tests/e2e/02_ultrawide_3440x1440.json`: `74/74` passed (`3440x1440`, `guiScale: 3`, `0` traps, `0` quarantined).
- `tests/e2e/03_left_hand_and_keybind_720p.json`: `108/108` passed (left `mainHand`, hotbar attack indicator, keybind toggle, empty-slot icons, `0` traps, `0` quarantined).
- `tests/e2e/04_audio_and_subtitles_720p.json`: `67/67` passed (silent OpenAL `wave` capture + subtitle inset, `0` traps, `0` quarantined).
- Live `Key Binds` UI rebind + real `/damage` armor-wear demo run: `388` frames (`33.12` s), `key_key.ukus-armor-hud.toggle:key.keyboard.k` saved in `options.txt`, live `K` toggle `OFF`/`ON`, `exitCode=0`, `0` traps, `0` quarantined.
