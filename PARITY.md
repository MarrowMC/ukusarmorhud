# Parity Manifest: `ukusarmorhud`

- **Upstream:** `https://github.com/uku3lig/armor-hud` (branch `26.4`, tag `0.15.0+mc26.4`, commit `800ab09ac6e295492f9d59a4527f8bcddfe21f80`, `MIT`)
- **Marrow mod ID / package:** `ukusarmorhud` (`side: .Client`)
- **Minecraft resource namespace:** `ukus-armor-hud`
- **Target Minecraft / SDK:** Minecraft `26.4.1`, audited against Marrow `0.3.6` (`snap-f2ab81b0`, `SDK_SCHEMA_HASH = 0x04393F27529464E3`)
- **Overall status:** `BLOCKED_ON_CORE` (`v0.0.1` tag and registry entry held until all `blocked:*` rows are resolved in Marrow core)

Note: Upstream's `config.md` is stale from the 2021 BerdinskiyBear release (referencing removed names such as `STYLE_1_E` and `warningIconBobbingIntervalMs`). This manifest tracks the actual `0.15.0+mc26.4` code in `common/` and `fabric/`.

## Summary by Surface

| # | Surface | Upstream count | Done | Blocked | N/A |
|---|---|---:|---:|---:|---:|
| 1 | Blocks | 0 | 0 | 0 | 0 |
| 2 | Items | 0 | 0 | 0 | 0 |
| 3 | Creative tabs | 0 | 0 | 0 | 0 |
| 4 | Recipes | 0 | 0 | 0 | 0 |
| 5 | Data and worldgen | 0 | 0 | 0 | 0 |
| 6 | Entities, effects, fluids, particles | 0 | 0 | 0 | 0 |
| 7 | GUIs, HUDs, and tooltips | 14 | 8 | 6 | 0 |
| 8 | Keybinds | 1 | 0 | 1 | 0 |
| 9 | Commands | 0 (2 port aliases) | 2 | 0 | 0 |
| 10 | Config options | 22 | 22 | 0 | 0 |
| 11 | Networking | 0 | 0 | 0 | 0 |
| 12 | Visuals and rendering | 5 | 2 | 3 | 0 |
| 13 | Audio | 2 | 1 | 1 | 0 |
| 14 | Localization | 1 file (50 keys) | 1 | 0 | 0 |
| 15 | Cross-mod interop | 2 | 0 | 0 | 2 |
| 16 | Security and invariants | 4 | 4 | 0 | 0 |

## 7. GUIs, HUDs, and Tooltips

| ID | Feature | Upstream reference | Status | Notes |
|---|---|---|---|---|
| `HUD-01` | 4 armor slots (`HEAD, CHEST, LEGS, FEET`, incl. elytra) + `WidgetShown` (`ALWAYS`, `IF_ANY_PRESENT`, `NOT_EMPTY`, `DAMAGED_PIECES`) + `reversed` | `ArmorHudMod.getArmorItems`, `ArmorHudRenderer.drawArmorHud` | `done` | Reads `Inventory` slots `39, 38, 37, 36`; verified in `marrow test` and live MC `26.4.1`. |
| `HUD-02` | Anchors (`TOP_CENTER`, `TOP`, `VERT_CENTER`, `BOTTOM`, `HOTBAR`), `Side` (`LEFT`, `RIGHT`), `Orientation` (`HORIZONTAL`, `VERTICAL`), `offsetX`, `offsetY` | `ArmorHudMod.getWidgetRect` | `done` | Exact integer layout math; live-verified at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`). |
| `HUD-03` | `OffhandSlotBehavior` (`ALWAYS_IGNORE`, `ADHERE`, `ALWAYS_LEAVE_SPACE`) for right main arm + offhand slot | `ArmorHudMod.getWidgetRect` | `done` | Shifts by `29` px when offhand is occupied (live-verified). |
| `HUD-04` | Left `mainHand` (`HumanoidArm.LEFT`) and `AttackIndicatorStatus.HOTBAR` + `getAttackStrengthScale(0) < 1` + `getCameraEntity()` | `ArmorHudMod.getWidgetRect`, `getCameraPlayer`, `renderMainAndOffhand` | `blocked:GAP-UAH-04` | Pure logic implemented and unit-tested in `logic.blood`; live host does not yet expose `mainHand`, `attackIndicator`, `attackStrengthScale`, or `cameraEntity`. |
| `HUD-05` | Durability display (`BAR`, `NUMERIC`, `PERCENTAGE` blank when `damage == 0`, hidden when `UNBREAKABLE`, HSV `getBarColor`) | `ArmorHudMod.getDurabilityText`, `ArmorHudRenderer.drawArmorHud` | `done` | Live-verified for horizontal (top and bottom anchors) and vertical (inward side) layouts, plus unbreakable iron boots. |
| `HUD-06` | Low-durability warning icon (`ukus-armor-hud:warn.png`, `8x8`) and threshold (`pct <= minDurabilityPercentage` or `rem <= minDurabilityValue`) | `ArmorHudMod.shouldShowWarning`, `ArmorHudRenderer` | `done` | Live-verified crisp `8x8` icon on armor and offhand; negative `warningBobIntensity` safely clamped to `0`. |
| `HUD-07` | Warning-icon bob synced to `Hud.getGuiTicks()` / `healthExtractionRandom` | `HudAccessor.getHealthExtractionRandom` | `blocked:GAP-UAH-04` | Exact 48-bit `JavaRandom` bob runs live using `client_ticks`; needs `Hud.getGuiTicks()` (same as `appleskin` `GAP-5`) for exact tick sync. |
| `HUD-08` | Independent offhand durability text + warning icon and main-hand 4-way 1 px black-outlined durability text on `selectedSlot` | `ArmorHudRenderer.renderMainAndOffhand` | `done` | Live-verified on slot 0 (diamond sword) and slot 2 (iron pickaxe) plus damaged offhand shield. Left-arm offhand side depends on `GAP-UAH-04`. |
| `HUD-09` | `F1` hidden, `Spectator` hidden, `Creative`/`Survival`/`Adventure` visible | `ArmorHudRenderer.drawArmorHud`, `renderMainAndOffhand` | `done` | Live-verified at `1280x720`. |
| `HUD-10` | HUD-phase stratum (`Hud.extractItemHotbar` TAIL and `Hud.extractHotbarAndDecorations` TAIL, behind `Screen` blur, `ChatScreen`, and toasts) | `fabric/mixin/MixinHud.java` | `blocked:GAP-UAH-03` | `HOOK_HUD_2D` draws at `POST_GUI`, so the overlay currently hides while a vanilla screen is open to prevent leaking over `PauseScreen`/`ChatScreen` (same as `appleskin` `GAP-4`). |
| `HUD-11` | `pushBossbars` (`BossHealthOverlay` shifted down by `eff.y + eff.height` at `TOP_CENTER`) | `MixinBossHealthOverlay` | `blocked:GAP-UAH-05` | `compute_overlay_push_offsets` implemented and unit-tested; no SDK hook/opcode to shift `BossHealthOverlay`. |
| `HUD-12` | `pushStatusEffectIcons` (`Hud.extractEffects` shifted down by `eff.y + eff.height` at `TOP` + `RIGHT`) | `MixinHud.java` | `blocked:GAP-UAH-05` | `compute_overlay_push_offsets` implemented and unit-tested; no SDK hook/opcode to shift `Hud.extractEffects`. |
| `HUD-13` | `pushSubtitles` (`SubtitleOverlay` shifted up by `max(eff.height - 25, 0)` at `BOTTOM` + `RIGHT`) | `MixinSubtitleOverlay` | `blocked:GAP-UAH-05` | `compute_overlay_push_offsets` implemented and unit-tested; no SDK hook/opcode to shift `SubtitleOverlay`. |
| `GUI-01` | 3-tab config screen (`Style` 9, `Position` 8, `Warning` 5) with fused tabs, toggles, cycle buttons, int inputs, percent slider, tooltips, `Reset`/`Cancel`/`Done`, live draft preview, two-step `Escape` | `ArmorHudConfigScreen` | `done` | Built with `kit_vanilla` (`CONFIG_SCREEN_ID = 0x5541`). Live-verified at `720p` and `3440x1440`. Note: `EDIT_FLAG_SELECT_ALL_ON_FOCUS` is ignored by core (`GAP-UAH-10`, non-blocking with `Backspace`). |


## 8. Keybinds

| ID | Feature | Upstream reference | Status | Notes |
|---|---|---|---|---|
| `KEY-01` | `armorhud.keybind.toggle` (default unbound, category `ukus-armor-hud:key`), toggles `enabled` and displays `"Armor Hud toggled ON/OFF"` on actionbar | `ArmorHudMod.onInitialize`, `Ukutils.registerToggleBind` | `blocked:GAP-UAH-07,GAP-UAH-08` | Declared in `defs.blood` (`TBL_KEYBIND`, `mcnt=2`). Needs `McntDefs` `TBL_KEYBIND` decoding + `Options.keyMappings` registration + `Input.keybind_just_pressed` (`GAP-TOP-09`) and client-side actionbar overlay message (`GAP-UAH-08`). |

## 9. Commands (Standalone Marrow Port)

| ID | Command | Side | Status | Notes |
|---|---|---|---|---|
| `CMD-01` | `/ukusarmorhud [config\|toggle\|reload\|reset]` | Client (`HOOK_CLIENT_COMMAND`) | `done` | Replaces Mod Menu / `ukulib` entry point on standalone Marrow; cancelled locally, never sent to server. |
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
| `VIS-01` | `Style.NONE` + rich armor item icons (`meta_id`: dyed leather, armor trim, broken elytra, static baked enchantment glint) + durability bar | `ArmorHudRenderer.drawArmorHud`, `Hud.extractSlot` | `done` | Live-verified via `pack_item_icon_key` (`content.canonical_fold_id28`). Animated scrolling glint, `ENCHANTMENT_GLINT_OVERRIDE`, `popTime` bounce, and `ItemCooldowns` noted in `GAP-UAH-10`. |
| `VIS-02` | `ukus-armor-hud:warn.png` (`8x8` RGBA) | `ArmorHudRenderer.WARNING_TEXTURE` | `done` | Loaded from `.clot` `ASSET_VFS` via `Ui.sprite`; live-verified at `4x`/`8x`. |
| `VIS-03` | Horizontal `HOTBAR`, `ROUNDED_CORNERS`, `ROUNDED` slot chrome + empty-slot icons (`container/slot/{helmet,chestplate,leggings,boots}`) | `ArmorHudRenderer.drawArmorHud` | `blocked:GAP-UAH-01` | Exact UV sub-rect plans emitted via `Ui.sprite` to `minecraft:textures/gui/sprites/...` with zero bundled Mojang PNGs and zero silent fallbacks. Blocked on `appleskin` `GAP-6` / `theoneprobe` `GAP-TOP-10`. |
| `VIS-04` | Vertical `HOTBAR`, `ROUNDED_CORNERS`, `ROUNDED` 90-degree clockwise rotated slot chrome | `pose().rotate(Mth.HALF_PI).translate(0, -SIZE)` | `blocked:GAP-UAH-02` | Exact rotated `dst` rects planned in `plan_slot_chrome`; skipped cleanly (never squished) until `Ui.sprite` supports quarter-turn rotation or `HOOK_HUD_ELEMENT` exposes `pose().rotate`. |
| `VIS-05` | Sub-pixel-exact `ui48` alignment at non-divisible `framebuffer / guiScale` (`3440x1440`, `guiScale: 3`) | `GuiRenderer` ortho projection | `blocked:GAP-UAH-09` | Same as `appleskin` `GAP-9` (`mrhi_emit.blood` uses ceiled `1147.0` instead of `3440.0 / 3.0`, shifting right-half widgets by up to 1 physical px). |

## 13. Audio

| ID | Feature | Upstream reference | Status | Notes |
|---|---|---|---|---|
| `AUD-01` | `ukus-armor-hud:armor_breaking` `TBL_SOUND` registration + `sounds.json` + `armor_breaking.ogg` + `BreakSoundTracker` | `ArmorHudMod.ARMOR_BREAKING_SOUND`, `shouldPlayBreakSound` | `done` | Live-verified via `/playsound ukus-armor-hud:armor_breaking player @p 0.5 64 0.5 1 1` (`Played sound ukus-armor-hud:armor_breaking`, zero missing-sound errors). |
| `AUD-02` | Client-side playback of `ukus-armor-hud:armor_breaking` on `Minecraft.tick` under `SoundSource.PLAYERS` with subtitle `armorhud.subtitle.armorBreaking` | `MixinMinecraft.playBreakSound` (`player.makeSound`) | `blocked:GAP-UAH-06` | `WorldWrite.play_sound` is in `SVC_MASK_SERVER_ONLY` (unavailable to `.Client` hooks) and lacks `SoundSource.PLAYERS`; `marrow.Audio` only streams raw 48 kHz mono PCM under `SoundSource.VOICE`. |

## 14. Localization

| ID | Feature | Status | Notes |
|---|---|---|---|
| `LOC-01` | `assets/ukus-armor-hud/lang/en_us.json` (50 keys, only upstream locale on `26.4`) | `done` | Packed into `MLOC2` (`mloc2=50`). Zero raw translation keys visible in-game. (Vanilla `options.mainHand.left`/`right` use `localize_or` with `"Left"`/`"Right"` fallback pending `GAP-TOP-07`.) |

## 15. Cross-Mod Interop

| ID | Feature | Status | Notes |
|---|---|---|---|
| `INT-01` | `UkulibIntegration` / Mod Menu config-screen entry point | `n/a` | Fabric/NeoForge-only. Standalone Marrow exposes `/ukusarmorhud` and `/armorhud` (and can hook a future Marrow mod-list "Configure" button). |
| `INT-02` | `BedrockifyCompat` (`hudOpacity`, `screenSafeArea`) | `n/a` | Optional Fabric-only mod. `ModCompat` struct is preserved in `lib.blood` defaulting to `ModCompat.noop()`. HUD exclusion rects are published via `Ui.region(..., true)` for JEI/other Marrow overlays. |

## 16. Security and Invariants

| ID | Invariant | Status | Notes |
|---|---|---|---|
| `SEC-01` | Least-privilege client-only manifest (`side: .Client`, no `.WorldWrite`, no `.Net`, no `.Host`, zero FFI) | `done` | `caps: [.WorldRead, .Input, .Hud, .Assets, .Save]`. |
| `SEC-02` | Fail-closed config parsing (malformed enums, `NaN`/`Inf`, `i32` overflow, oversized strings, negative `warningBobIntensity`) | `done` | Tested in `tests.blood` and `sim_tests.blood`. |
| `SEC-03` | No ghost screens (session-only `ConfigScreenState`, never saved to `.bcfg`, cleared on disconnect and `on_shutdown`) | `done` | Tested in `sim_tests.blood` and live `relaunch=true` E2E (`17b_reloaded_720p.png`). |
| `SEC-04` | Zero-allocation hot layout/filter/RNG/tracker paths and boxed `StateAnchor` (`std.Box<LiveState>`) | `done` | Guarded by `@budget(max_heap_allocs: 0)` in `tests.blood`. |
