# Client Commands

TazUO MW Edition 0.6.4 beta update 5 provides 274 built-in chat commands. Enter a command in the in-game chat box with a leading `-`.

Examples: `-commands`, `-help bandage`, `-autobandage on`, `-spelleffects`.

- Use `-commands` to open the searchable command palette.
- Use `-help` to list commands in chat, or `-help <text>` to filter them.
- Run a command without arguments when you need its current state or usage guidance.
- User-created command aliases are profile-specific and are not listed here.
- Disabled Legion/Python scripting commands are not included.

## New in 0.6.4 beta

| Command and usage | Description |
| --- | --- |
| `-fastlogin` | Manage five named character login slots: Save current, Replace, Clear and Copy target for a desktop shortcut. |
| `-razorscripts [reset\|status]` | Toggle the native Razor script manager; reset its layout or report window bounds. Includes search, Running only, Run/Stop/Stop All, compact mode and desktop pins. Bind Options → Macros → ToggleRazorScripts for a hotkey. |
| `-petbuffs [on\|off]` | Open the active-pet buff/debuff monitor, enable tracking or disable it. The window also controls overhead status icons. Inferred observations are marked separately from server-confirmed statuses. |
| `-peteffects` | Open the pet packet-capture window; target a pet, pause/clear observations and copy its report. |

Desktop startup supports `ClassicUO.exe -fastlogin 1` through `-fastlogin 5`. This selects a saved slot and is separate from the in-game `-fastlogin` manager. Slot files are stored in `Data/FastLogin/slot-1.json` through `slot-5.json`; shortcut arguments contain no password.

## Command reference

### Bandage

| Command and usage | Description |
| --- | --- |
| `-autobandage on\|off\|<pct>` | Auto-bandage player on low HP. |
| `-bandage` | Use a bandage on yourself immediately. |
| `-bandageopts` | Open the bandage options gump. |
| `-bandagetimer on\|off\|<seconds>` | Toggle the on-screen bandage cooldown timer or set its duration. |
| `-extbandage pick\|clear\|on\|off` | Auto-bandage an external target (party/ally). |
| `-petbandage on\|off\|<pct>` | Auto-bandage pets within 2 tiles. |

### Heal/Buff

| Command and usage | Description |
| --- | --- |
| `-autobuff on\|off` | Auto-recast buffs when they expire. |
| `-autopot on\|off` | Auto-drink potions on threshold. |
| `-drink <heal\|cure\|refresh\|...>` | Drink a potion by name. |
| `-emergencyheal` | Trigger the emergency heal macro. |
| `-finishlow on\|off` | Finish low-HP enemies automatically. |
| `-fullhptoast on\|off` | Toast when reaching full HP after combat. |
| `-healbutton on\|off` | Toggle a quick heal button on the player floater. |
| `-healpulse on\|off` | Green pulse ring on heal received. |
| `-lowhp on\|off\|<pct>` | Low-HP screen tint toggle. |
| `-poisoncure on\|off` | Auto-cure poison. |

### Combat

| Command and usage | Description |
| --- | --- |
| `-arrowline on\|off` | Draw a green line to tracking arrows. |
| `-attackenemy` | Attack nearest hostile. |
| `-autohit on\|off` | Auto-attack current target. |
| `-cast <spell name>` | Cast a spell by name. |
| `-combatstate on\|off` | Show in/out of combat indicator. |
| `-dmgnum on\|off` | Toggle floating damage numbers. |
| `-dmgsourceline on\|off` | Draw a line from incoming damage source. |
| `-hitflash on\|off` | Brief red flash on incoming hit. |
| `-hostileline on\|off` | Draw a line to the nearest hostile. |
| `-hptint on\|off` | Tint mobs based on remaining HP%. |
| `-radar on\|off\|ring\|density\|beams\|options` | Toggle enemy radar, select a style or open its controls. Off by default; uses server-known contacts. |
| `-lastdamage` | Show last damage taken. |
| `-lastenemy` | Re-target last attacked enemy. |
| `-reflectcount on\|off` | Track magic reflection charges. |
| `-smartcast on\|off` | Smart-cast: auto-target last enemy after cast. |
| `-targetenemy` | Pick a new enemy target. |
| `-targetingyou on\|off` | Show an aura over mobs targeting you. |
| `-warborder on\|off` | Red border around viewport in war mode. |

### Pets

| Command and usage | Description |
| --- | --- |
| `-claim` | Claim stabled pets. |
| `-petbar` | Open pet command bar (Kill/Guard/Follow/...). |
| `-petcome` | Pet come command. |
| `-petfollow` | Pet follow command. |
| `-petguard` | Pet guard command. |
| `-petguardtint on\|off` | Tint pets gray when they are not guarding you. |
| `-pethp on\|off` | Show pet HP bars overhead. |
| `-petkill` | Pet kill command. |
| `-petloyalty on\|off\|status` | Remind when nearby pet loyalty is below 90%. |
| `-petpanel` | Open the pet status panel. |
| `-petstay` | Pet stay command. |
| `-petstop` | Pet stop command. |
| `-petwatch on\|off` | Watch a pet's HP and alert on low. |
| `-stable` | Open nearest stable master. |

### Loot

| Command and usage | Description |
| --- | --- |
| `-autoclosecorpse on\|off` | Auto-close empty corpses. |
| `-corpsefade on\|off` | Fade looted corpses out. |
| `-hidetrash on\|off` | Hide items matching trash filter. |
| `-loothistory` | Show recent loot history. |
| `-operations [on\|off]` | Open queued-action details manually; on/off enables/disables automatic opening (default off, saved per character). Off also closes the panel without cancelling transfers. |
| `-quickloot` | Open nearest corpse + Take All. |
| `-readycheck` | Check configured supplies, equipped-layer baseline, insurance for unblessed/uncursed equipment, durability, weight, and backpack capacity. |
| `-restock [run]` | Open the Restock Agent and refresh stock counts from selected source containers, or use `run` to fill configured destination containers from ordered sources immediately. |
| `-trash` | Open/configure trash bag. |

### UI

| Command and usage | Description |
| --- | --- |
| `-aggrobars on\|off` | Aggressor healthbars. |
| `-castbar on\|off` | Spell cast progress bar. |
| `-cdhud on\|off` | Cooldown HUD toggle. |
| `-colorpicker` | Open the client hue color picker. |
| `-compactbars on\|off` | Compact party/pet healthbars. |
| `-compass on\|off` | Toggle compass overlay. |
| `-damagetracker` | Open damage tracker gump. |
| `-dressagent <dress\|undress> \"<config name>\"` | Dress or undress using a named Dress Agent configuration. |
| `-equipmentguru` | Analyze real and effective skills plus equipped totals, then compare target-driven loadouts from the Item Finder catalog. Set minimum or keep-current targets and individual resist or regeneration goals. Results refresh when **Analyze gear** is clicked. |
| `-friendsfloater` | Open friends list floater. |
| `-globalchat` | Toggle channel chat, including Pariah. Global combines public channels; Settings optionally include received Guild/Party messages, change message backgrounds and customize colors. Commands offers Write shortcuts. Closing disables automatic opening until reopened. |
| `-guildchat` | Toggle Guild and Alliance Chat; closing disables automatic opening until reopened. |
| `-gumpopacity <all\|custom\|paperdoll\|durability\|container\|corpse\|gridborder\|journal\|buff\|slayer\|hovermin> <percent> \| <altscroll\|hoverboost> [on\|off\|toggle]` | Set a gump opacity option; pin separate area/percentage commands. Custom: 20-100; others: 0-100. `all` keeps grid borders and hover separate and clamps custom gumps to 20%. |
| `-gumpopacityall <0-100>` | Set supported gump opacity values together. Custom gumps stop at 20%; grid item borders and hover settings stay unchanged. Also available in the options menu. |
| `-gumpopacityaltscroll on\|off` | Gump opacity: adjust with Alt + scroll wheel. |
| `-gumpopacitybuff <0-100>` | Gump opacity: buff bar. |
| `-gumpopacitycontainer <0-100>` | Gump opacity: containers. |
| `-gumpopacitycorpse <0-100>` | Gump opacity: corpse containers. |
| `-gumpopacitycustom <20-100>` | Gump opacity: themed windows, main menu, and world-map border. |
| `-gumpopacitydurability <0-100>` | Gump opacity: durability display. |
| `-gumpopacitygridborder <0-100>` | Gump opacity: grid item borders. |
| `-gumpopacityhoverboost on\|off` | Gump opacity: boost low-opacity gumps on hover. |
| `-gumpopacityhovermin <0-100>` | Gump opacity: minimum while hovered. |
| `-gumpopacityjournal <0-100>` | Gump opacity: journal. |
| `-gumpopacitypaperdoll <0-100>` | Gump opacity: paperdoll background. |
| `-gumpopacityslayer <0-100>` | Gump opacity: paperdoll slayer bar. |
| `-gumptheme [Minimal\|Stone\|Wood\|Heartwood\|TazUO\|Necropolis\|Ornate\|BritannianChronicle\|MoonglowArcane\|TerMurRelic\|MarinersChart\|GildedGrove\|Aetherglass\|Celestial\|Exodus\|BloodOath\|Hildebrandt\|HdStone\|HdWood\|HdMetal\|HdMarble\|HdGlass\|HdStainedGlass\|SovereignGold\|LunarSilver\|DragonEmber\|GlacialCrown\|VerdantCathedral\|AstralObservatory\|CrimsonVelvet\|PearlSanctum\|SunkenTreasury\|RunicObsidian\|AmberAlchemist\|IvoryCitadel\|JadeDynasty\|Stormforged\|RoseQuartzCourt\|SapphireReliquary\|AncientSandstone\|Nocturne\|PhoenixImperial\|PrismaticVault\|EternalEclipse\|next]` | Theme supported utility, HUD, tracker, grid-container, journal and modern chat gumps. |
| `-itemfinder [query]` | Open Universal Item Finder or run a query against its persistent catalog. Area scans include reachable nearby containers and their inner containers, but do not open books as containers; books remain searchable items. Supports text, numeric properties, NOT, and count groups such as `2of(hci>=10,di>=20,ssi>=10)`. |
| `-magnifier [on\|off\|toggle\|1\|2\|3\|4\|next\|prev\|status]` | Toggle a circular UO-style magnifying glass with a precise crosshair; choose 1x to 4x zoom. |
| `-musicmode original\|new\|mixed\|rescan` | Choose original/new/mixed music, or scan Music/Digital for newly added MP3s. |
| `-musicplayer` | Open or close the auto-started music/radio player with playlist favorites; login starts in mini layout. |
| `-nearbychat [clear]` | Toggle Nearby Chat with search and filters, or clear its history. Closing disables automatic opening until reopened. |
| `-openjournal` | Open journal. |
| `-options` | Open modern options gump. |
| `-optlink <name>` | Jump to a specific options page. |
| `-paperdoll` | Open paperdoll. Its TOOLS button opens a movable feature panel and remembers the panel position. |
| `-partyhud on\|off` | Show or hide the compact party HUD. |
| `-perfhud on\|off` | Performance HUD (FPS/ping/GC). |
| `-pinghud on\|off` | Ping display HUD. |
| `-playerinfo` | Open player info floater. |
| `-speechhistory [clear]` | Alias for `-nearbychat`; optionally clear nearby speech history. |
| `-spellbook` | Open spellbook. |
| `-summary` | Show session summary. |
| `-timerhud on\|off` | Generic countdown HUD. |
| `-toast <text>` | Show a test toast. |
| `-toastanchor` | Move or resize the top-center, theme-aware toast stack; right-click to save. |

### Visual

| Command and usage | Description |
| --- | --- |
| `-aggrotint off\|gray\|red` | Tint mobs that have aggro on you. |
| `-ambience on\|off` | Localized atmosphere, particles, wildlife, footprints, breath, mist, clouds, and lights without a full-screen tint. |
| `-ambientlights on\|off` | Toggle client-added warm and colored ambient glows only. |
| `-ambientweather on\|off` | Random client-side weather every 8-25 min when the server sends none. |
| `-arrowglow on\|off` | Glow around arrows / projectiles. |
| `-bodyhue on\|off` | Recolor mob bodies by class. |
| `-bodyscale on\|off\|status\|<body-hex> <scale>\|del <body-hex>` | Toggle HP/type-based mob scaling or manage a body-specific scale override. |
| `-classiceffects on\|off\|status` | Hide TazUO combat enhancements while retaining original UO effects. |
| `-containerbadge on\|off` | Badge on container icons. |
| `-cursordist on\|off` | Show distance under cursor. |
| `-cursorhint on\|off` | Cursor hint text. |
| `-daycycle on\|off [30-3600 seconds]` | Continuously preview day, dusk, night, dawn, ambience, and shadows. |
| `-dmgtype on\|off` | Color damage by type. |
| `-durfloater on\|off` | Durability floater. |
| `-fly [on\|off\|toggle\|status]` | Toggle local exploration flight as a bird; steer with right mouse/WASD/arrows, Q/E adjusts height, Shift speeds up, wheel zooms and Esc exits. Character stays in place and remains vulnerable. |
| `-enhancements` | Graphics, weather, interface themes, chat mentions and settings history. |
| `-environment` | Open clickable weather, season, ambience, light and scenery controls. |
| `-envshowcase on\|off` | Cycle shuffled 10-second season/weather scenes, each with a full day/night rotation. |
| `-envshowcasebeautiful on\|off` | Rotate through curated cinematic season, weather, light, ambience, and shadow scenes. |
| `-fx on\|off` | Toggle particle FX. |
| `-ghostfade on\|off` | Fade ghost players to translucent. |
| `-guildhue <hue>` | Custom hue for guild members. |
| `-gumpthemes` | Open the visual selector for all shared custom gump themes. |
| `-hostilebox on\|off` | Box around hostile mobs. |
| `-materialdebug on\|off` | Color-code enhanced terrain classification through the exact material mask. |
| `-materialintensity [all\|sand\|grass\|mine\|dungeon\|dirt\|snow 0-200]\|reset` | Query, reset, or set one/all enhanced terrain material strengths. |
| `-mobblood on\|off` | Blood splatter on mob hit. |
| `-mobhp <range; 0=off>` | Show mob HP bars within a tile range; 0 disables them. |
| `-netherblaststyle off\|1\|2\|3\|4\|5\|6\|status` | Select the original Nether Blast art or one of six enhanced vortex styles. |
| `-notdot on\|off` | Notoriety dot over mobs. |
| `-overheadsize small\|normal\|large\|extralarge\|status` | Set the shared size of confirmed spell and ability overhead effects. |
| `-paragonglow on\|off` | Hue paragon mobs red. |
| `-radius <distance> [hue]` | Show a player-centered radius with optional hue. |
| `-rain on\|off` | Rain overlay. |
| `-range <0..60>` | Show a range marker; 0 disables it. |
| `-sceneryquality low\|medium\|high` | Set scenery interaction and atmospheric particle density. |
| `-seasontest spring\|summer\|fall\|winter\|desolation\|auto` | Preview seasonal terrain and foliage locally. |
| `-shadowtest day\|dusk\|moon\|night\|auto\|<0..30>` | Preview environmental shadow/day-night states locally. |
| `-speechfade on\|off` | Fade overhead speech faster. |
| `-spelleffects` | Open per-effect spell/ability toggles and local previews. |
| `-targethighlight on\|off` | Highlight current target. |
| `-tgtcross on\|off` | Crosshair on target cursor. |
| `-tilegrid <range; 0=off>` | Show a tile grid within a range; 0 disables it. |
| `-visualsilence on\|off\|status` | Hide original and custom spell/combat effect graphics without muting audio. |
| `-wateratmosphere on\|off` | Toggle water-only cloud reflections, fog, glints, and weather whitecaps. |
| `-waterenhancement on\|off` | Toggle enhanced water material without changing ambience. |
| `-waterintensity [0-200\|reset]` | Query, reset, or set enhanced water material strength. |
| `-waterstyle natural\|waves\|choppy\|swell\|storm\|moonlit` | Select or cycle the enhanced water material. |
| `-weather rain\|snow\|heavysnow\|blizzard\|storm\|tempest\|brewing\|hail\|sleet\|fog\|off [count]` | Force local weather (client-side preview). |
| `-weathermotion on\|off` | Toggle full weather camera motion or reduced motion. |
| `-wind on\|off` | Wind particles. |

### Movement

| Command and usage | Description |
| --- | --- |
| `-automount on\|off` | Auto-remount after stun. |
| `-dismounttilt on\|off` | Tilt-pulse on dismount. |
| `-follow <name>` | Follow a target. |
| `-jump <x> <y>` | Jump to coordinates (gm). |
| `-mark` | Mark a rune. |
| `-mount` | Mount nearest pet/mount. |
| `-pathcolor <hue>` | Set path preview hue. |
| `-pathpreview on\|off` | Preview pathfinder route. |
| `-recall <rune>` | Recall to a marked rune. |
| `-trail on\|off` | Show recent move trail. |
| `-trailfx` | Open surface-track, particle, and fantasy movement-trail controls. |
| `-walkto <x> <y>` | Pathfind to a tile. |

### Map/Markers

| Command and usage | Description |
| --- | --- |
| `-addmarker <name>` | Add a world map marker at cursor. |
| `-deathmarker on\|off` | Drop a death marker on the map. |
| `-marks` | List/manage world map markers. |
| `-marktile` | Highlight a tile in-world. |
| `-pastemarker` | Paste marker from clipboard coords. |
| `-pin` | Pin current location. |
| `-pins` | Show all pins. |
| `-waypoint` | Set a waypoint to walk to. |
| `-worldexplorer` | Scan rune books and Runic Atlases and pin quick travel destinations. Compact view supports 1–4 columns, resizes to visible entries, and restores after restart when left open. |

### Skills/Stats

| Command and usage | Description |
| --- | --- |
| `-skill <skill>` | Use a skill by name. |
| `-skillcap` | Show skill cap progress. |
| `-skillgains` | Open skill gain tracker. |
| `-statalert on\|off` | Alert on stat thresholds. |

### Alerts

| Command and usage | Description |
| --- | --- |
| `-alertcenter` | Open Alert Center history, active alerts, category/severity filters, snooze, mute, and source controls. `-alerts` is an alias. |
| `-alerts` | Alias for -alertcenter: open alert history, filters and severity settings. |
| `-alertsound <sfx#>` | Sound played on alerts. |
| `-buffexpire on\|off` | Toast on buff expiring. |
| `-hiddenwatch on\|off` | Alert when hidden status changes. |
| `-hungeralert on\|off` | Alert on hunger threshold. |
| `-idlewarn <seconds; 0=off>` | Warn after the player remains idle. |
| `-loiterwarn off\|<range> <seconds>` | Warn when a hostile remains nearby. |
| `-manaalert <percent; 0=off>` | Alert below a mana percentage; 0 disables it. |
| `-partyalert on\|off` | Alert on party member low HP. |
| `-pingwarn <milliseconds; 0=off>` | Warn above a ping threshold; 0 disables it. |
| `-poisonalert on\|off` | Alert when poisoned. |
| `-rangewarn on\|off\|<distance>` | Warn when the target exceeds a tile distance. |
| `-reagentwatch on\|off` | Low reagent toast. |
| `-stamalert <percent; 0=off>` | Alert below a stamina percentage; 0 disables it. |
| `-weightalert <percent; 0=off>` | Alert at a weight percentage; 0 disables it. |

### Debug/Tools

| Command and usage | Description |
| --- | --- |
| `-animbrowser` | Open animation browser. |
| `-artbrowser` | Open art browser. |
| `-combatlog` | Open combat log. |
| `-commands` | Open the searchable command palette with purpose tooltips and persistent quick-command pins. |
| `-datetime` | Print the current local date and time. |
| `-deathlog` | Open death log. |
| `-deathrecap` | Show last-death damage recap. |
| `-debug` | Toggle the client debug mode. |
| `-diagnostics [reenable <name>]` | Show feature failures or re-enable a failed feature. |
| `-eventlog` | Open event log. |
| `-findground <gfx>` | Find ground item by graphic. |
| `-help [filter]` | List commands in chat. |
| `-history` | Show command history. |
| `-hue` | Target a world object to inspect its hue. |
| `-info` | Target a world object to inspect its client-side information. |
| `-profilerecovery` | Restore a recent profile and gump-layout snapshot after restart. |
| `-spawntimer on\|off` | Track mob spawn timers. |
| `-updatedebug on\|off` | Toggle update-checker debug log. |
| `-version` | Print client version. |

### Games

| Command and usage | Description |
| --- | --- |
| `-chess [path <stockfish.exe>]` | Open chess for local two-player play or a computer opponent. A separate Stockfish executable is required for move validation in both modes. Place it beside the client or set its path with `-chess path <stockfish.exe>`. |

### Misc

| Command and usage | Description |
| --- | --- |
| `-afk on\|off` | Toggle AFK state. |
| `-alias <name> <cmd>` | Define a command alias. |
| `-automation on\|off` | Enable or pause all automatic gameplay actions. |
| `-autopack on\|off` | Auto-organize backpack. |
| `-autopaper on\|off` | Auto-open paperdoll on login. |
| `-autorearm on\|off` | Auto-rearm after disarm. |
| `-autorespawn on\|off` | Auto-resurrect at nearest healer. |
| `-autostealth on\|off` | Auto-use stealth when hidden. |
| `-autostop` | Stop auto-actions. |
| `-autothanks on\|off` | Auto-thank on heals received. |
| `-buyvendor` | Auto-buy from vendor shopping list. |
| `-count <gfx>` | Count items in pack. |
| `-countall` | Count all items in pack. |
| `-countdown <sec> [name]` | Start countdown timer. |
| `-countdowns` | List active countdowns. |
| `-focusmute on\|off` | Mute when window unfocused. |
| `-friend <name>` | Add a friend. |
| `-genspelldef` | Generate spell definitions file. |
| `-itemdropsound on\|off` | Play sound on item drop. |
| `-itemtoclip` | Copy item info to clipboard. |
| `-keyword <word>` | Watch journal for keyword. |
| `-lastmsg` | Replay last journal message. |
| `-loadout` | Save/load equipment loadouts. |
| `-mute <name>` | Mute a player. |
| `-nativechat on\|off\|open` | Replace server global-chat gumps; open shows the original chat without changing the preference. |
| `-note <text>` | Add a personal note. |
| `-notorietywatch on\|off` | Watch notoriety changes. |
| `-offscreenarrow on\|off` | Arrow indicator for off-screen mobs. |
| `-onlineplayers` | List online players (shard). |
| `-organize [index\|name]` | Run all organizers, or one organizer by index or name. |
| `-organizer [index\|name]` | Run all organizers, or one organizer by index or name. |
| `-organizerlist` | List the configured Organizer Agent entries. |
| `-partycycle` | Cycle to the next party member. |
| `-paste` | Paste clipboard to chat. |
| `-pintooltip` | Pin a tooltip on screen. |
| `-profilecopy <char>` | Copy settings from another character. |
| `-profileio` | Export/import profile. |
| `-rec [lasttarget]` | Recast last spell. |
| `-repairauto on\|off` | Enable recognized repair-bench auto-selection. |
| `-ruler` | Measure distance between tiles. |
| `-sellvendor` | Auto-sell vendor list. |
| `-setinscreen` | Recenter off-screen gumps. |
| `-snippet <name>` | Insert a saved chat snippet. |
| `-tilelift` | Lift one tile above for view. |
| `-use <alias>` | Use/double-click item by alias. |
| `-vendorclose` | Close vendor gump. |
| `-wparrow on\|off` | Waypoint arrow toggle. |

## UOAlive chat channels

Use `-nativechat open` to open the original UOAlive chat once, regardless of replacement mode. `-nativechat on` enables replacement; `-nativechat off` allows original chat gumps. Bare public-channel commands, including `[cp` and `[pariah`, open/select native history when replacement is enabled. With replacement disabled, commands are sent to the server. `-nativechat open` always requests the original chat.

Open `-globalchat` and choose a **View** filter and a **Send** channel. **Global** includes Global, Trade, Events, Help, LFG and Pariah. Guild and Party use separate views unless their inclusion in Global is enabled in Chat Settings (default off). Commands provides Write shortcuts. Settings offers light/dark message backgrounds and custom per-channel colors, saved separately per mode. Identical messages from the same sender/channel consolidate with a repeat count. The client sends the appropriate command when you press Enter:

| Channel | Posting command |
| --- | --- |
| Global | `[c <message>` or `[chat <message>` |
| Trade | `[ct <message>`, `[trade <message>` or `[tradechat <message>` |
| Events | `[ce <message>`, `[events <message>` or `[eventchat <message>` |
| Help | `[ch <message>`, `[help <message>` or `[helpchat <message>` |
| LFG | `[lfg <message>` |
| Pariah | `[cp <message>` or `[pariah <message>` |
| Guild | `\<message>` |
| Party | `/<message>` (requires party membership) |

These are channel posting commands, separate from the 274 built-in commands prefixed with `-`. Explicit channel commands in the native composer override Send. Automatic classification, channel access and moderation remain server-controlled. Journal persistence is unchanged.

Backpack and container grid views also offer **Sort by Equipment Layer** in their sort menu. Non-equipment sorts last; locked item slots stay in place. Global Chat, Guild Chat and Nearby Speech windows restore after login when previously left open.

_This page follows the active command registrations and descriptions included in TazUO MW Edition 0.6.4 beta._

## 0.6.2 options

Open `-enhancements` for graphics, weather, interface scaling and themes, chat mentions, spell detail and settings history. Each category scrolls independently.

Open `-gumpthemes` to preview individual themes, mark favorites and enable **Rotate themes daily**. Rotation advances once per local day, or at next login; per-window theme overrides stay fixed. Palette-only themes were retired; existing IDs remain reserved. There are 44 selectable themes. The command accepts theme names with spaces, hyphens or underscores, plus existing aliases.

**Options → General** includes permanent healthbar drag filters with individual modifier overrides and **Razor Enhanced** plugin selection on Windows. Plugin selection preserves other settings and requires a client restart.

Restock Agent now offers a move and shortage preview before execution.

Update 1 adds `-magnifier`, optional world FXAA, pixel art filter sharpness and smooth lens sampling. Body scaling defaults off unless enabled by saved settings. See the [beta guide](0.6.2-Beta-Guide) for hotkey and graphics setup.


## Queued operations

`-operations` opens progress for Multi Move, Organizer and Restock. Automatic opening defaults off in 0.6.3 beta: `-operations on` enables it, `-operations off` disables and closes it; this is saved per character. Cancel stops unsent requests for that operation; sent requests cannot be undone. Closing the panel does not cancel work. An optional **Compact item transfer indicator** under Options → Enhancements → Interface & themes defaults off; clicking it opens details.

See the [0.6.2 setup guide](0.6.2-Guide) for container sections, comparison, shortcut assignment and regional soundscapes.

## Exploration flight (0.6.3 beta)

`-fly` or `-bird` toggles exploration. Right mouse / WASD / arrows steer; Q rises, E descends, Shift speeds up, wheel zooms, Esc returns. Flight starts at the character's Z, takes off, then holds a fixed height across terrain. Pressing Q/E overrides takeoff. Enter or clicking the bottom composer enables typing and pauses steering. Ambience overlays are suspended in flight. Set a **ToggleExploration** macro hotkey under Options → Macros. Logout, map/profile changes and death end exploration. Your character stays in place and can still be attacked; only nearby live entities are available.

## Graphics and music additions (0.6.3 beta)

Options → Enhancements → Graphics offers **Crisp Classic**, **Balanced**, **Smooth**, previous-settings restore and **Live Before / After comparison**. **Keep after** saves; Cancel/Esc closes the preview. **Preserve fine detail (%)** controls FXAA protection. Point filtering and AA off retain native UO art; UI text and healthbars stay sharp. **Combat music crossfade** under Weather & ambience supports 0–1000 ms (default 350); peace music resumes after war mode.


## 0.6.3 beta hotfix 1: inventory and exploration commands

| Command and usage | Description |
| --- | --- |
| `-bird [on\|off\|toggle\|status]` | Alias for `-fly`; use the same exploration controls. |
| `-pick` | Choose an object from overlapping items/mobiles. Optional Ctrl+Shift-click shortcut is configurable. |
| `-protect` | Target equipped gear or an item in your backpack to protect it from movement. |
| `-unprotect` | Target an item to remove its saved movement protection. |
| `-protecteditems` | Open the saved protection list, remove protection or change/reset padlock colors. |
| `-weapons` | Open the searchable weapon/shield/talisman/spellbook switcher. Options control slayer hues, detachment, rotation and locking. Silver and Undead Slayer share a hue. |

Protection blocks ordinary dragging, bulk transfers, vendor selling and assistant movement requests. The weapon switcher can still swap gear within your character/backpack. Protected item identities stay per character; server-driven loss and consumption cannot be prevented.

Container search supports uppercase `AND`, `OR`, `NOT`, parentheses and quoted phrases. `a` selects all/search matches; `n` selects non-matches. Offscreen matches are included; unknown tooltip properties stay pending. Counts appear before the container breadcrumb. Move to transfers the selection; Cancel or right-click on **Multi Move** clears selection and cancels unsent moves. Closing **Queued Actions** only hides its progress window.

Options → TazUO Specific → Settings transfers supports destination selection, Select all, categories and backups. Skill buttons and individual spell icons transfer separately from skill groups and other gump layouts.

## Vendor enhancements (experimental)

| Command and usage | Description |
| --- | --- |
| `-vendors [add\|update\|search\|watch\|on\|off]` | Open the ledger; add a vendor by targeting, update nearby saved vendors, open Vendor Search/Market Watch, or enable/disable illustrated vendor gumps. |
| `-vendorwatch` | Open watched Vendor Search queries, saved scans, price tools, comparisons, alerts and CSV exports. |

Add/remove saved vendors in the ledger and stand within 3 tiles to update them. Owner menus, sales history and loaded stock supply the data; skipped/incomplete updates explain what remains unknown. With no vendor selected, history, summaries, restock and stale-stock views cover all saved vendors. Named templates fill listing fields for review.

Vendor Search opens through your character's **Vendor Search** context entry. Add watched item names and run **VS Scan all**. Available results record item, amount, total/unit price, seller, listing date and scan time; price tools offer comparable samples, median/range, fee estimates and threshold alerts. Server restrictions and cooldowns apply. Missing listings do not prove sales; unopened stock and unavailable values remain unknown. These enhancements are experimental.

World Explorer now saves available coordinates, learns unknown arrivals after travel and shows hover minimaps when known. Choose one of four travel popup styles; moving the popup saves its position.

`-vendors off` restores original server vendor windows; reopen vendor windows to apply. `-vendors on` enables the new vendor windows again.

Sales tooltips preserve captured property lines and configured stat colors, repair malformed server artifact color tags and capitalize Major Artifact / Greater Artifacts. Use **Update vendors** after upgrading if old tooltips remain.
