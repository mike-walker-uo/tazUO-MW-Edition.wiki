# TazUO MW Edition wiki

TazUO MW Edition is a custom Ultima Online client based on the legacy 4.5.22.0 release of tazUO. The latest stable release is **0.6.2** (Windows file version **0.6.2.4**).

- [Download 0.6.2](https://github.com/mike-walker-uo/tazUO-MW-Edition/releases/tag/0.6.2)
- [Full changelog since 0.6.1](https://github.com/mike-walker-uo/tazUO-MW-Edition/releases/tag/0.6.2)
- [Installation and feature overview](https://github.com/mike-walker-uo/tazUO-MW-Edition/blob/main/README.md)
- [Client Commands](Client-Commands): all 274 built-in chat commands in 0.6.4 beta, with usage and descriptions
- [0.6.2 setup guide](0.6.2-Guide): graphics, themes, healthbar filters, inventory tools, shortcuts, soundscapes and Razor Enhanced setup

## 0.6.4 beta — update 5

[Download 0.6.4 beta](https://github.com/mike-walker-uo/tazUO-MW-Edition/releases/tag/0.6.4-beta) · [0.6.4 beta setup guide](0.6.4-Beta-Guide)

- **Chat:** updated UOAlive channel shortcuts and aliases.
- **Stability:** fixed a potential artwork decoding crash when switching characters.

- **Razor Scripts:** fixed profile detection for original Razor Enhanced 1.0.0.14.

- **Boats:** fixed smooth movement placing passengers at invalid coordinates.
- **Razor Scripts:** unavailable messages identify missing Razor interfaces.

- **Vendor enhancements (experimental):** sortable sales and stock, grouped restock lists, vendor breakdowns, sold-price history and easier listing templates. Improved vendor scanning and access.
- **Bandages:** fixed command palette thresholds and saving the automatic bandage delay.
- **Durability:** reduced flicker during equipment updates.

- **Viewport alignment:** fixed movement trails, ghosts, blood and corpse effects appearing away from their targets when the game viewport is moved.
- **World overlays:** corrected target/path/range markers, pet icons and health bars, cursor badges, directional arrows and viewport HUD placement.
- **Ambient effects:** aligned seasonal/surface particles, lights, contact shadows, terrain details and water effects with the camera.
- **Spell/death visuals:** corrected Death Ray fallback positioning, Onslaught lighting and the death-screen vertical position.

### Included in 0.6.4 beta

- **Fast login:** five named character slots, saved account/server settings and desktop shortcut targets. Compact framed panel, reliable account selection and safer character login.
- **Razor Scripts:** native script window with search, running-only filter, Run/Stop/Stop All, compact layout, desktop pins and saved position/size. Improved resizing and reset controls.
- **Pet buffs and debuffs:** automatic active-pet tracking, a dedicated status window and overhead icons. Combines server status packets with observed visual/sound cues; inferred effects are marked.
- **Spell effects:** refined projectiles, impacts, area and overhead visuals. Added ground glows across supported effects, individual size/intensity controls and previews. Global ground effects switch is off by default.
- **Party HUD:** movable window with remembered position.
- **Performance and stability:** bounded ground rendering, throttled status refreshes, shared visual resources and login/UI fixes.

File version **0.6.4.5**; displayed version **0.6.4-beta**. Stable 0.6.2 remains available.

## 0.6.3 beta — hotfix 1

[Download 0.6.3 beta](https://github.com/mike-walker-uo/tazUO-MW-Edition/releases/tag/0.6.3-beta) · [0.6.3 beta setup guide](0.6.3-Beta-Guide)

Update 1 adds destination coordinates/minimaps and four World Explorer travel cards, item protection, richer container search, a searchable/detachable equipment switcher, selective profile transfers and UI/viewport fixes. **Vendor enhancements (experimental)** combine the saved shop ledger, sales/stock tools, listing templates and Market Watch scans, pricing, alerts, charts and exports.

Also included since 0.6.2: exploration bird with Q/E altitude controls, graphics presets/live Before–After, weather fixes, peace-track resume, quieter transfer progress and input/paperdoll fixes. File version **0.6.3.3**; displayed version **0.6.3-beta**. Stable 0.6.2 remains available.

## Hotfix 1

- **Vendor enhancements (experimental):** complete sold-item hover stats with item names, values and configured tooltip colors; captured stats stay saved. Repairs malformed server artifact color tags and capitalizes Major Artifact / Greater Artifacts. Use Update vendors after upgrading if old tooltips remain.
- **Enemy radar:** ring, density and fading-beam styles, improved visibility and saved controls. **Off by default**; use `-radar options`.

**Disable the new vendor windows with `-vendors off`. Reopen vendor windows to apply.**

## 0.6.2 update 1: October 8 chat additions

Pariah is available in View/Send with `[cp` and `[pariah`. Global now combines all public channels, replacing All. Chat Settings optionally include your received Guild/Party messages (default off), select light/dark message backgrounds and customize saved channel palettes. The Commands menu offers Write shortcuts and aliases. Repeated messages from the same sender/channel consolidate with a count; saved selections migrate and `-nativechat open` still opens the original server chat.

Automatic classification, channel access and moderation remain server-controlled. See the [UOAlive patch notes](https://uoalive.com/wiki/Patch_Notes:October_8_2026) and [updated chat guide](0.6.2-Guide#global-chat-and-original-server-chat).

## New since 0.6.1

- **Graphics:** UO magnifying glass with 1×–4× zoom, crosshair and Escape dismissal; pixel art scaling and optional world FXAA; improved lighting, particles and local artwork packs. Fixed black hues after disabling linear-light composition and fog gaps at viewport edges.
- **Themes and options:** 21 illustrated premium themes, previews, favorites, per-window overrides and daily rotation; independent UI scaling, corrected Enhancements pages and saved settings history.
- **Inventory:** bulk selection, configurable grid sections, parent breadcrumbs, one-gump tooltip-style item comparison with pin/unpin, ground-drop previews and Restock move/shortage previews. Locked slots remain fixed.
- **Actions:** counter cells for skills, weapon abilities, macros and loadouts; direct Ctrl+Shift+click shortcut assignment; compact status layouts and Keep existing cooldown rules.
- **Maps and travel:** cancellable map loading, marker names at every zoom, quoted marker CSV and clearly identified/preferred World Explorer sources.
- **Chat and alerts:** `-nativechat open`, mention highlighting, bounded/resizable history, relevant pet/bandage alerts and shield restoration after two-handed weapons.
- **Performance:** incremental observed inventory search, shared counts, background screenshot encoding, atomic layout saves and parser/resource/collection fixes.
- **Immersion:** improved weather, wind, seasonal scenery, regional soundscape presets and optional local regional audio packs.
- **Razor Enhanced:** Windows plugin picker saves its path to settings.json while preserving other settings.

Open **Options → Enhancements**, `-gumpthemes` or `-operations`. See the setup guide for full usage. Replace complete client files and back up your client folder/profiles before upgrading.

## Client tools

| Tool | Open with | Purpose |
| --- | --- | --- |
| World Explorer | `-worldexplorer` | Scan runes, runebooks and Runic Atlases; pin destinations and choose travel methods. |
| Universal Item Finder | `-itemfinder` | Scan reachable containers into a persistent catalog; search properties and locate items. |
| Equipment Guru | `-equipmentguru` | Compare target-driven equipment choices using real/effective skills and cataloged gear. |
| Restock Agent | `-restock` | Configure sources, destinations and supply targets; preview moves and check readiness. |
| Alert Center | `-alertcenter` | Review alerts with filters, history, snooze and mute controls. |
| Channel chat | `-globalchat` | View/send Global, Trade, Events, Help, LFG, Pariah, Guild and Party messages. |
| Nearby Chat | `-nearbychat` | Search and filter nearby speech history. |
| Magnifying glass | `-magnifier` | Toggle the cursor lens; choose 1×–4× zoom and use Escape to dismiss it. |
| Queued Actions | `-operations` | Review move/organize/restock progress and cancel unsent requests. |
| Command palette | `-commands` | Search built-in commands and their usage. |
| Chess | `-chess` | Local two-player or computer chess using a separately installed Stockfish executable. |

## Improvements retained from 0.6 and 0.6.1

- High-resolution login, server-selection, character-selection and loading screens; paperdoll skins and a movable tools panel.
- UOAlive channel colors shared by tags, messages and selectors, with separate player-name colors. **Global** now includes public channels, including Pariah; Guild/Party inclusion is optional.
- Global Chat, Guild Chat and Nearby Speech restore after login when previously left open.
- Backpack/container grids sort by equipment layer while retaining locked slots.
- The game viewport can be resized with its blue corner handle and moved by dragging its edges when unlocked.
- World Explorer correctly scans Runic Atlases.
- Supported gumps have individual opacity settings, optional Alt + scroll adjustment and hover boost. Use `-toastanchor` to move or resize themed toast alerts.

## Installation

The Windows client uses **.NET Framework 4.7.2** and a pinned **FNA/SDL3** runtime for Razor Enhanced compatibility. Extract the complete release ZIP into the client folder; keep its `x64` runtime directory intact.

Back up the existing client folder and profiles before upgrading. See the [installation instructions](https://github.com/mike-walker-uo/tazUO-MW-Edition/blob/main/README.md#installation), [Razor Enhanced setup](0.6.2-Beta-Guide#razor-enhanced-plugin-selection) and [Stockfish setup](https://github.com/mike-walker-uo/tazUO-MW-Edition/blob/main/README.md#chess-and-stockfish-setup).

## Release validation

Validation: [Windows CI](https://github.com/mike-walker-uo/tazUO-MW-Edition/actions/runs/37848555640) passed **1009 tests**, 0 failed and 0 skipped, shader compilation, Windows x64 publish and packaged SDL3/shader checks. No local build or live-shard/4K visual playtest was performed.
