# TazUO MW Edition wiki

TazUO MW Edition is a custom Ultima Online client based on the legacy 4.5.22.0 release of tazUO. The current beta is **0.6.2 beta update 2** (Windows file version **0.6.2.2**); the latest stable release is **0.6.1**.

- [Download 0.6.2 beta](https://github.com/mike-walker-uo/tazUO-MW-Edition/releases/tag/0.6.2-beta)
- [Download stable 0.6.1](https://github.com/mike-walker-uo/tazUO-MW-Edition/releases/tag/0.6.1)
- [Installation and feature overview](https://github.com/mike-walker-uo/tazUO-MW-Edition/blob/main/README.md)
- [Client Commands](Client-Commands): all 259 built-in chat commands, with usage and descriptions
- [0.6.2 beta guide](0.6.2-Beta-Guide): enhancements, themes, healthbar filters and Razor Enhanced setup

## New in 0.6.2 beta update 2

- **Original chat:** `-nativechat open` opens the original UOAlive Global Chat in either replacement mode without changing the saved setting. Bare `[c` opens native history when replacement is enabled; `[c message` still posts.
- **Graphics fixes:** prevent black hues after disabling linear-light composition and cover fog to viewport edges while zooming/scaling.
- **Alerts:** pet loyalty checks require rename permission; bandage warnings stay quiet for non-users. Pet/bandage sounds respect mute and snooze.
- **Equipment bar:** restore a shield displaced by a two-handed weapon when switching back to a one-handed weapon or spellbook; preserve another equipped off-hand item.
- **Reliability:** atomic layout saves; bounded and resize-aware chat; cancellable main-thread map loading; fewer repeated grid scans; session resets; corrected frame metrics; quoted marker CSV with multiline names and preserved zoom.

## New in 0.6.2 beta update 1

- **Magnifier:** illustrated UO-style mouse lens, 1×–4× zoom, exact central crosshair, opaque image, optional smoothing and Escape dismissal. Activate with `-magnifier` or a ClientCommand macro hotkey.
- **4K graphics:** new pixel art scaling with adjustable sharpness, plus optional adjustable world FXAA. Text, healthbars and UI stay sharp.
- **Body scaling:** defaults off; saved character settings are retained. Enable explicitly with `-bodyscale on`.

## New in the original 0.6.2 beta

- **Illustrated themes:** 20 new premium styles plus Eternal Eclipse, with accurate previews, favorites, per-window overrides and optional daily rotation. There are 44 selectable themes; Minimal and TazUO remain available.
- **Graphics and effects:** optional particle budgeting and texture caching, soft particle contacts, linear-light compositing, selective bloom, coordinated lighting, grounding shadows and local art packs. Spell effects have separate intensity, density and glow controls, plus classic/enhanced previews.
- **Weather and ambience:** ambient schedules by biome, season and time; compatible weather transitions; world-anchored fog; shared wind; seasonal details; regional sound beds; separate flash, thunder and shake controls.
- **Interface:** independent UI/text scaling, clearer resize/lock grips, search synonyms and corrected scrolling in the Enhancements window.
- **Healthbar drag selection:** one permanent notoriety filter, with individual modifier-key overrides. The B button was removed from healthbars.
- **Restocking:** preview planned moves and shortages; overlapping rules no longer reserve the same stock twice.
- **Chat and settings:** configurable local mention highlighting and settings history with selective undo.
- **Razor Enhanced:** pick the plugin on Windows and save its path to `settings.json`; restart to load it.
- **Reliability:** two bug/performance audit passes covering parsing, packet writing, streaming, resource lifetimes, retained references, animation/map validation and culture-sensitive item properties.

Open **Options → Enhancements** or enter `-enhancements`. Browse themes with `-gumpthemes`.

[Windows validation](https://github.com/mike-walker-uo/tazUO-MW-Edition/actions/runs/37382526034) passed 892 unit tests (0 failed, 0 skipped), Windows x64 publish, shader compilation and packaged SDL3/shader checks.

## Client tools

| Tool | Open with | Purpose |
| --- | --- | --- |
| World Explorer | `-worldexplorer` | Scan runes, runebooks and Runic Atlases; pin destinations and choose travel methods. |
| Universal Item Finder | `-itemfinder` | Scan reachable containers into a persistent catalog; search properties and locate items. |
| Equipment Guru | `-equipmentguru` | Compare target-driven equipment choices using real/effective skills and cataloged gear. |
| Restock Agent | `-restock` | Configure sources, destinations and supply targets; preview moves and check readiness. |
| Alert Center | `-alertcenter` | Review alerts with filters, history, snooze and mute controls. |
| Channel chat | `-globalchat` | View/send Global, Trade, Events, Help, LFG, Guild and Party messages. |
| Nearby Chat | `-nearbychat` | Search and filter nearby speech history. |
| Magnifying glass | `-magnifier` | Toggle the cursor lens; choose 1×–4× zoom and use Escape to dismiss it. |
| Command palette | `-commands` | Search built-in commands and their usage. |
| Chess | `-chess` | Local two-player or computer chess using a separately installed Stockfish executable. |

## Improvements retained from 0.6 and 0.6.1

- High-resolution login, server-selection, character-selection and loading screens; paperdoll skins and a movable tools panel.
- UOAlive channel colors shared by tags, messages and selectors, with separate player-name colors. **All** includes public channels.
- Global Chat, Guild Chat and Nearby Speech restore after login when previously left open.
- Backpack/container grids sort by equipment layer while retaining locked slots.
- The game viewport can be resized with its blue corner handle and moved by dragging its edges when unlocked.
- World Explorer correctly scans Runic Atlases.
- Supported gumps have individual opacity settings, optional Alt + scroll adjustment and hover boost. Use `-toastanchor` to move or resize themed toast alerts.

## Installation

The Windows client uses **.NET Framework 4.7.2** and a pinned **FNA/SDL3** runtime for Razor Enhanced compatibility. Extract the complete release ZIP into the client folder; keep its `x64` runtime directory intact.

Back up the existing client folder and profiles before upgrading. See the [installation instructions](https://github.com/mike-walker-uo/tazUO-MW-Edition/blob/main/README.md#installation), [Razor Enhanced setup](0.6.2-Beta-Guide#razor-enhanced-plugin-selection) and [Stockfish setup](https://github.com/mike-walker-uo/tazUO-MW-Edition/blob/main/README.md#chess-and-stockfish-setup).
