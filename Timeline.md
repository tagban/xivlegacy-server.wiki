# Timeline

How XIVLegacy got here, newest last. Each entry says where the work came from:

| Tag | Origin |
| --- | --- |
| **Meteor** | [Project Meteor Server](https://bitbucket.org/Ioncannon/project-meteor-server/), the original C# 1.0 server, ported to Rust by Garlemald |
| **Garlemald** | [Garlemald Server](https://github.com/swstegall/Garlemald-Server) upstream, by Samuel Stegall and contributors |
| **Kodama** | Data cross-checked or copied from [Kodama](https://codeberg.org/redstrate/Kodama) (AGPL-3.0) |
| **xivl-captures** | Retail 1.23b research data from [xivl-captures](https://github.com/XIVLegacy/xivl-captures) (CC BY 4.0) |
| **XIVLegacy** | Our own work |

For what's finished and what's next in table form, see [[Progress]].

## Before XIVLegacy

| Date | Milestone | Origin |
| --- | --- | --- |
| 2015-08-26 | Project Meteor Server begins: a lobby server for FFXIV 1.0, later world and map servers, Lua quest scripts and a MySQL schema | Meteor |
| 2026-04-16 | Garlemald Server begins: Project Meteor ported to Rust (lobby, world, map and web services, SQLite, Lua through mlua) | Garlemald |
| 2026-05-02 | Garlemald widens the 0x0133 client message after a cross-check against Kodama | Garlemald, Kodama |
| 2026-07 | Garlemald ports main story quests: *Court in the Sands*, *Souls Gone Wild*, *Legends Adrift* | Garlemald |
| 2026-08-12 | Garlemald moves the server list to `configs/servers.toml`: the last upstream change in our base | Garlemald |

## October 2026

| Date | Milestone | Side | Origin |
| --- | --- | --- | --- |
| 2026-10-21 | XIVLegacy starts. The installer builds a 1.23b install from the original disc image and the 52 patches: its own UDF, InstallShield and ZiPatch readers | Client | XIVLegacy |
| 2026-10-21 | Garlemald chosen as the server instead of writing one from scratch; forked as tagban/Garlemald-Server | Server | Garlemald |
| 2026-10-22 | Native client: `ffxivgame.exe` translated to native code with SSE support added to the recompiler; title screen drawn through Direct3D 9 on Metal | Client | XIVLegacy |
| 2026-10-22 | First character created through the real UI and logged in to the Limsa Lominsa boat, with sound and movement | Client | XIVLegacy |
| 2026-10-22 – 25 | 13 fixes offered upstream as Garlemald PRs [#212](https://github.com/swstegall/Garlemald-Server/pull/212)–[#224](https://github.com/swstegall/Garlemald-Server/pull/224): tutorial softlocks, NPC gil, monster init, session end, open-world monsters | Server | XIVLegacy |
| 2026-10-23 | Walking stutter cut from 15–19 hitches to 1–2 per walk; cutscene smearing fixed | Client | XIVLegacy |
| 2026-10-24 | About 3,200 open-world monsters for La Noscea, Coerthas, the Black Shroud and Thanalan | Server | xivl-captures |
| 2026-10-24 | Actors stream to 100 yalms and far monsters are removed; starter tools and outfits for crafters and gatherers | Server | XIVLegacy |
| 2026-10-24 | Public [launcher](https://github.com/tagban/xivlegacy-launcher) and v0.1.0, a Windows test build; the public server goes up at xiv.ffxi.cc | Client | XIVLegacy |
| 2026-10-25 | **XIVLegacy Server splits from Garlemald**: the fork becomes [tagban/xivlegacy-server](https://github.com/tagban/xivlegacy-server); fixes are still offered upstream | Server | XIVLegacy |
| 2026-10-25 | The game becomes a module made on the player's own machine; a wgpu back end; Windows runs our own client (0.1.6) | Client | XIVLegacy |
| 2026-10-25 | 0.1.14: 60 fps and clean audio on Windows, and a notarized Apple Silicon Mac app | Client | XIVLegacy |
| 2026-10-26 | Settings, sessions, modules and a `/status` page ([#1](https://github.com/tagban/xivlegacy-server/pull/1)); GM levels and GM tools ([#2](https://github.com/tagban/xivlegacy-server/pull/2)–[#4](https://github.com/tagban/xivlegacy-server/pull/4)) | Server | XIVLegacy |
| 2026-10-26 | Linkshells with crests, invites and chat ([#5](https://github.com/tagban/xivlegacy-server/pull/5), [#6](https://github.com/tagban/xivlegacy-server/pull/6)); inventory kept across zones ([#7](https://github.com/tagban/xivlegacy-server/pull/7)); equipping gear ([#8](https://github.com/tagban/xivlegacy-server/pull/8)) | Server | XIVLegacy |
| 2026-10-26 | The [XIVLegacy Reference](https://tagban.github.io/xivlegacy-reference/) opens: items, quests, monsters, NPCs and leves from the game data and the archived ZAM database | Docs | XIVLegacy |
| 2026-10-27 | Quests, usable items and monster spawns ([#9](https://github.com/tagban/xivlegacy-server/pull/9)); the Final Days as a GM event with Dalamud's red sky ([#12](https://github.com/tagban/xivlegacy-server/pull/12), [#14](https://github.com/tagban/xivlegacy-server/pull/14)) | Server | XIVLegacy |
| 2026-10-27 | Battle leves ([#16](https://github.com/tagban/xivlegacy-server/pull/16)); relogging during an opening no longer locks the tutorial ([#17](https://github.com/tagban/xivlegacy-server/pull/17)); Ul'dah landing fixes ([#15](https://github.com/tagban/xivlegacy-server/pull/15), [#18](https://github.com/tagban/xivlegacy-server/pull/18)) | Server | XIVLegacy |
| 2026-10-27 | 0.1.16: gamepads work. 0.1.17: lobby hello in under a second, character select to world in 11 s instead of 42 ([launcher #1](https://github.com/tagban/xivlegacy-launcher/pull/1)) | Client | XIVLegacy |
| 2026-10-28 | Camp Black Brush residents placed from Kodama positions ([#19](https://github.com/tagban/xivlegacy-server/pull/19)); GM quick warp ([#20](https://github.com/tagban/xivlegacy-server/pull/20)) | Server | XIVLegacy, Kodama |
| 2026-10-28 | **Players see each other** ([#21](https://github.com/tagban/xivlegacy-server/pull/21)), with nameplates, targeting, grand company and mounts ([#22](https://github.com/tagban/xivlegacy-server/pull/22)), and **parties** ([#23](https://github.com/tagban/xivlegacy-server/pull/23)) | Server | XIVLegacy |
| 2026-10-28 | Battle messages in their own log tab ([launcher #2](https://github.com/tagban/xivlegacy-launcher/pull/2), merged, not yet released) | Client | XIVLegacy |
