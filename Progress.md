# Progress

What works, what's being worked on and what comes next, as of **2026-11-03**. The origin tags
are explained on the [[Timeline]].

For the current row-by-row state of quests, leves, dungeons, recipes and the rest, see [[Status]] (updated with the status tracker).

## Done

### Server

| Piece | What it does | Origin | Where |
| --- | --- | --- | --- |
| Lobby, world, map and web services | The four services, the 1.x wire protocol, Blowfish session handshake, packet framing | Meteor, ported by Garlemald | Base |
| Lua content system | 1,142 scripts (quests, directors, shops, aetherytes, populace) on a coroutine scheduler | Meteor, ported by Garlemald | Base |
| Character creation, zone-in, chat, movement | Making a character and getting into the world | Meteor, Garlemald | Base |
| Opening stories and story quests | The three city openings; *Court in the Sands*, *Souls Gone Wild*, *Legends Adrift* | Meteor scripts, finished by Garlemald | Base |
| Movement speed, server list | Run and walk speeds; servers listed in `configs/servers.toml` | Garlemald | Base |
| Tutorial softlock fixes | Magic and war combat tutorials, the Rostnsthal tutorial, quest talk on menu NPCs | XIVLegacy | Garlemald [#212](https://github.com/swstegall/Garlemald-Server/pull/212), [#215](https://github.com/swstegall/Garlemald-Server/pull/215), [#223](https://github.com/swstegall/Garlemald-Server/pull/223), [#224](https://github.com/swstegall/Garlemald-Server/pull/224) |
| Real gil in NPC scripts | Chocobo rental and shops see the player's gil | XIVLegacy | Garlemald [#214](https://github.com/swstegall/Garlemald-Server/pull/214) |
| Open-world monsters | About 3,200 monsters across the four regions, with the standard monster init | XIVLegacy, xivl-captures | Garlemald [#213](https://github.com/swstegall/Garlemald-Server/pull/213), [#216](https://github.com/swstegall/Garlemald-Server/pull/216) |
| Streaming to 100 yalms | Far monsters are removed, so the world fills in without overflowing the client | XIVLegacy | Local commit, 2026-10-24 |
| Crafter and gatherer starter kit | Tools and outfits at first login | XIVLegacy | Local commit, 2026-10-24 |
| LAN address | Players on the server's own network reach it | XIVLegacy | Local commit, 2026-10-24 |
| Settings, sessions, modules, `/status` | Hosting without editing tracked files; one record of who's online; optional modules | XIVLegacy | [#1](https://github.com/tagban/xivlegacy-server/pull/1) |
| GM levels and GM tools | `!zone`, `!camp`, `!setgm`, the GM tag, Mordion Gaol, `!pos`, items | XIVLegacy (tool set from our FFXI server) | [#2](https://github.com/tagban/xivlegacy-server/pull/2), [#3](https://github.com/tagban/xivlegacy-server/pull/3), [#4](https://github.com/tagban/xivlegacy-server/pull/4) |
| Linkshells | Crests, invites, members, linkshell chat | XIVLegacy | [#5](https://github.com/tagban/xivlegacy-server/pull/5), [#6](https://github.com/tagban/xivlegacy-server/pull/6) |
| Inventory and gear | Items survive login and zone changes; equipping from the Gear window | XIVLegacy | [#7](https://github.com/tagban/xivlegacy-server/pull/7), [#8](https://github.com/tagban/xivlegacy-server/pull/8) |
| Quests, usable items, spawns | With GM test tools | XIVLegacy | [#9](https://github.com/tagban/xivlegacy-server/pull/9) |
| The Final Days | `!worldend`, Dalamud's red sky, an optional module | XIVLegacy | [#12](https://github.com/tagban/xivlegacy-server/pull/12), [#14](https://github.com/tagban/xivlegacy-server/pull/14) |
| Battle leves | Levemete offers, camp start, kill tracking, gil rewards, abandon | XIVLegacy | [#16](https://github.com/tagban/xivlegacy-server/pull/16) |
| Opening relog | Relogging during an opening replays it instead of locking the tutorial | XIVLegacy | [#17](https://github.com/tagban/xivlegacy-server/pull/17) (also Garlemald [#217](https://github.com/swstegall/Garlemald-Server/pull/217)) |
| Ul'dah landing and GM warps | Land in the plaza; no floor camera; same-zone quick warp | XIVLegacy | [#15](https://github.com/tagban/xivlegacy-server/pull/15), [#18](https://github.com/tagban/xivlegacy-server/pull/18), [#20](https://github.com/tagban/xivlegacy-server/pull/20) |
| Camp Black Brush | NPCs on the ground, and the camp's residents | XIVLegacy, Kodama | [#19](https://github.com/tagban/xivlegacy-server/pull/19) |
| Other players | Seeing each other, nameplates, targeting, female flag, grand company, mounts | XIVLegacy | [#21](https://github.com/tagban/xivlegacy-server/pull/21), [#22](https://github.com/tagban/xivlegacy-server/pull/22) |
| Parties | Invite, accept, party list, party chat, logout handling; linkshell invite and disband fixed along the way | XIVLegacy | [#23](https://github.com/tagban/xivlegacy-server/pull/23) |
| Terrain heights | Monsters and NPCs stand on the ground, read from the client's own collision data | XIVLegacy | [#114](https://github.com/tagban/xivlegacy-server/pull/114) |

### Combat

How each formula works and where its numbers came from: [Combat formulas](https://github.com/tagban/xivlegacy-server/blob/develop/docs/combat.md).

| Piece | What it does | Origin | Where |
| --- | --- | --- | --- |
| Battle commands | Every class's commands resolve; trait-gated statuses, refusal texts | XIVLegacy | [#95](https://github.com/tagban/xivlegacy-server/pull/95), [#115](https://github.com/tagban/xivlegacy-server/pull/115) |
| Skill power | Spells and weaponskills hit and heal by potency, level and stats, fitted to retail captures | XIVLegacy, xivl-captures | [#111](https://github.com/tagban/xivlegacy-server/pull/111) |
| Area, multi-hit and class fixes | Cone and box attacks hit their target, multi-hit weaponskills, usable MP for physical classes, enhancing potency from MND, archers auto-attack from range | XIVLegacy | [#116](https://github.com/tagban/xivlegacy-server/pull/116), [#117](https://github.com/tagban/xivlegacy-server/pull/117), [#118](https://github.com/tagban/xivlegacy-server/pull/118), [#123](https://github.com/tagban/xivlegacy-server/pull/123) |
| Status effects change stats | An effect's stat changes go on when it lands and come off when it ends | XIVLegacy | [#112](https://github.com/tagban/xivlegacy-server/pull/112) |
| Combat hooks | Effects react to hits, crits, misses, blocks, damage taken and commands (Life Surge, Blood for Blood, Barrage…) | XIVLegacy | [#119](https://github.com/tagban/xivlegacy-server/pull/119) |
| Fists and hit rate | Pugilist fists toggle; hit rate follows the level gap (2% a level, 20–95%) | XIVLegacy | [#120](https://github.com/tagban/xivlegacy-server/pull/120), [#121](https://github.com/tagban/xivlegacy-server/pull/121) |
| Status effects end to end | Ticks, your own Sleep/Stun/Silence/Bind stop you, speed effects, toggles, stacking rules; all 103 effects audited | XIVLegacy | [#126](https://github.com/tagban/xivlegacy-server/pull/126) |
| Accuracy, evasion, potency, resistances | Blind, Hawk's Eye, Minuet, Cleric Stance, Magic Evasion Down and elemental resistances count in combat | XIVLegacy | [#128](https://github.com/tagban/xivlegacy-server/pull/128) |
| Effects kept across a relog | Saved with when they started; at login they resume with the time they had left, and ended ones stay gone | XIVLegacy, after LandSandBoat | [#130](https://github.com/tagban/xivlegacy-server/pull/130) |

### Client and launcher

| Piece | What it does | Origin | Where |
| --- | --- | --- | --- |
| Installer | Builds 1.23b from the original disc image and patches, or downloads them; checks and repairs an install | XIVLegacy | [Launcher](https://github.com/tagban/xivlegacy-launcher) |
| Native client | `ffxivgame.exe` translated to native code on the player's machine; no Wine, no Square Enix files shipped | XIVLegacy (recompiler from our FFXI client, with SSE added) | Launcher |
| Windows APIs | A small portable implementation of what the game calls: files, threads, fibers, input, XAudio2, sockets | XIVLegacy | Launcher |
| Direct3D 9 on Metal | Drawing and shader translation on macOS | XIVLegacy | Launcher |
| Direct3D 9 on wgpu | Drawing on Windows (Direct3D 12 or Vulkan underneath) | XIVLegacy, with [wgpu-native](https://github.com/gfx-rs/wgpu-native) | 0.1.6 |
| Three game-code patches | Clock pin for the lobby, two crash guards | Found by Garlemald Client | Applied when the game is made |
| Windows: 60 fps, clean audio | One sleep timer per thread | XIVLegacy | 0.1.14 |
| Mac app | Notarized, Apple Silicon | XIVLegacy | 0.1.14 |
| Gamepads | Writes the game's gamepad settings so controllers work | XIVLegacy | 0.1.16 |
| Faster login and loading | Lobby hello in under a second; select to world in 11 s | XIVLegacy | [Launcher #1](https://github.com/tagban/xivlegacy-launcher/pull/1), 0.1.17 |
| Battle log tab | Battle messages in a tab of the main log window | XIVLegacy | [Launcher #2](https://github.com/tagban/xivlegacy-launcher/pull/2) (merged, not released) |

## In progress and pipeline

### Server

| Piece | State | Where |
| --- | --- | --- |
| Tells | Working in testing, no pull request yet | — |
| Linkshell polish | "Active linkshell changed to" shows no name; client message 0x0130 (likely the member list) unhandled | — |
| Needs testing | He/she in dialog text; how other players' mounts look; leave, kick, promote and disband from the party menu | [#22](https://github.com/tagban/xivlegacy-server/pull/22), [#23](https://github.com/tagban/xivlegacy-server/pull/23) |
| Fixes offered upstream | 13 pull requests waiting for review | Garlemald [#212](https://github.com/swstegall/Garlemald-Server/pull/212)–[#224](https://github.com/swstegall/Garlemald-Server/pull/224) |
| Phase 2: database | Foreign keys; NPC, monster, drop and notorious-monster tables | [Design](https://github.com/tagban/xivlegacy-server/blob/main/docs/DESIGN.md) |
| Phase 3: world as the authority | Zone routing, cross-zone chat, tells and parties through the world server | Design |
| Phase 4: MariaDB and `dbtool` | The same tests on SQLite and MariaDB | Design |
| Phase 5: load test | 100 bots at a steady tick | Design |
| Phase 6: operations | Docker, CI, backups | Design |
| Known gaps | Crafters and gatherers skip the combat tutorial; placeholder monster stats | [Server docs](https://github.com/tagban/xivlegacy-server-docs/blob/main/docs/known-gaps.md) |

### Combat

| Piece | State | Where |
| --- | --- | --- |
| Stats and gear in combat | Accuracy, evasion and potency count only what status effects add; reading DEX, MND, PIE and gear needs the hit and resist rates retuned | [Combat formulas](https://github.com/tagban/xivlegacy-server/blob/develop/docs/combat.md#not-modeled-yet) |
| Monster stats | Monsters have no accuracy, evasion or potency of their own | — |
| Knockback, ammo | No knockback (Tempered Will does nothing); arrows are never used up, so Refill has nothing to do | — |
| Party effects | Cover, Collusion and Divine Veil's party Regen need party and enmity support in effect scripts | — |

### Client and launcher

| Piece | State | Where |
| --- | --- | --- |
| Crash logs | Keep the log of a game that closed right after starting | [Launcher #3](https://github.com/tagban/xivlegacy-launcher/pull/3), in review |
| Snappy menus | Windows load at full speed after a tap | [Launcher #4](https://github.com/tagban/xivlegacy-launcher/pull/4), in review |
| Next release | Ships the battle log tab and whatever of #3 and #4 is merged | — |
| In-game bug report | A button that sends a screenshot, location, the player's notes and logs | Planned next |
| Linux | A Vulkan host through wgpu | Later |
