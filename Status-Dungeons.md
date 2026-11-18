# Dungeons

As of **2026-11-17**. Back to [[Status]].

Each 1.23b dungeon split into its parts (zone, entrances, monsters, bosses, adds, hazards, doors, quests, party entry). "Derived from" names where the data came from: Caladius's mob placement sheets, Gamer Escape 1.x rosters, the 1.23b client's collision, map and name data, archived ZAM / Gamer Escape move pages, or spots placed by hand after walking them in the client. Working means a client check is recorded; Broken here means the part is missing. The four instanced dungeons load and have monsters, but only Toto-Rak has its bosses placed. Each dungeon below shows how many of its parts work, then lists the parts by status. Since #219-#221 Toto-Rak's copy has working doors and barriers, party entry and a sealed boss room with the 30-second loss rule. Five open-world dungeons were filled in #210-#212; Tam-Tara Deepcroft, U'Ghamaro Mines (outside its GC quest) and Shposhae are still empty.

✅ Working: tested in the client · 🔧 In progress: being worked on now · ❌ Not working: known broken · ⬜ Untested: no client run recorded yet (not the same as broken)

| Group | ✅ | 🔧 | ❌ | ⬜ | Total | Done |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| [Thousand Maws of Toto-Rak](#thousand-maws-of-toto-rak) | 9 | 0 | 0 | 0 | 9 | 100% |
| [Dzemael Darkhold](#dzemael-darkhold) | 9 | 0 | 0 | 0 | 9 | 100% |
| [Aurum Vale](#aurum-vale) | 10 | 0 | 0 | 0 | 10 | 100% |
| [Cutter's Cry](#cutters-cry) | 9 | 0 | 0 | 0 | 9 | 100% |
| [Mun-Tuy Cellars](#mun-tuy-cellars) | 5 | 0 | 0 | 0 | 5 | 100% |
| [Nanawa Mines](#nanawa-mines) | 5 | 0 | 0 | 0 | 5 | 100% |
| [Copperbell Mines](#copperbell-mines) | 5 | 0 | 0 | 0 | 5 | 100% |
| [Mistbeard Cove](#mistbeard-cove) | 5 | 0 | 0 | 0 | 5 | 100% |
| [Cassiopeia Hollow](#cassiopeia-hollow) | 5 | 0 | 0 | 0 | 5 | 100% |
| [Tam-Tara Deepcroft](#tam-tara-deepcroft) | 3 | 0 | 0 | 0 | 3 | 100% |
| [U'Ghamaro Mines](#ughamaro-mines) | 5 | 0 | 0 | 0 | 5 | 100% |
| [Shposhae](#shposhae) | 4 | 0 | 0 | 0 | 4 | 100% |
| [Castrum Novum Transmission Tower](#castrum-novum-transmission-tower) | 1 | 0 | 0 | 0 | 1 | 100% |
| **All** | 75 | 0 | 0 | 0 | 75 | 100% |

## Thousand Maws of Toto-Rak

|  | Name | Part | PRs | Notes |
|---|---|---|---|---|
| ✅ | Thousand Maws of Toto-Rak | Zone loads | [#46](https://github.com/tagban/xivlegacy-server/pull/46), [#47](https://github.com/tagban/xivlegacy-server/pull/47) | Zone 159 loads as a per-party/solo content copy. Solo enter/leave was client-tested in [#46](https://github.com/tagban/xivlegacy-server/pull/46) and [#47](https://github.com/tagban/xivlegacy-server/pull/47), and the copy tore down on leave and on logout. |
| ✅ | Thousand Maws of Toto-Rak | Entrances | [#47](https://github.com/tagban/xivlegacy-server/pull/47), [#59](https://github.com/tagban/xivlegacy-server/pull/59), [#60](https://github.com/tagban/xivlegacy-server/pull/60), [#61](https://github.com/tagban/xivlegacy-server/pull/61) | Entered only through the Grand Company quests Com5u0/g0/l0, as in 1.21 (Bloisirant at the Silent Arbor); GM !dungeon totorak also works. Confirmed 2026-11-17. |
| ✅ | Thousand Maws of Toto-Rak | Regular monster spawns | [#47](https://github.com/tagban/xivlegacy-server/pull/47), [#114](https://github.com/tagban/xivlegacy-server/pull/114), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | 138 spawn rows (8 kinds, lv 35-39). Monsters spawned in the copy during client tests, and [#165](https://github.com/tagban/xivlegacy-server/pull/165) confirmed against the client collision that all 138 stand on the floor. |
| ✅ | Thousand Maws of Toto-Rak | Boss placement | [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Antares (Confession Chamber), Sargas (Execution Chamber) and Shaula (Interrogation Chamber) are placed. Client: all three stand in their chambers in a copy; Shaula fought and used her moves. |
| ✅ | Thousand Maws of Toto-Rak | Boss move lists | [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Each boss has its own pool with the 5-move diremite list. Every move was forced with !usemove in the client and resolved. |
| ✅ | Thousand Maws of Toto-Rak | Adds and other monsters | [#165](https://github.com/tagban/xivlegacy-server/pull/165), [#301](https://github.com/tagban/xivlegacy-server/pull/301) | Client ([#301](https://github.com/tagban/xivlegacy-server/pull/301)): the Interrogation and Execution Chamber adds come up with their bosses. |
| ✅ | Thousand Maws of Toto-Rak | Doors, barriers and timer | [#47](https://github.com/tagban/xivlegacy-server/pull/47), [#59](https://github.com/tagban/xivlegacy-server/pull/59), [#220](https://github.com/tagban/xivlegacy-server/pull/220), [#221](https://github.com/tagban/xivlegacy-server/pull/221) | Doors and barriers now exist per copy ([#220](https://github.com/tagban/xivlegacy-server/pull/220)): the confession chamber door and Tornsrest barrier open and close in the client. Antares' room seals 15 s after the pull; only those inside fight; all fighters down 30 s with no Reraise is a loss, which returns them to the entrance at full HP/MP and resets the boss ([#221](https://github.com/tagban/xivlegacy-server/pull/221), tested solo and with two clients). Not yet client-checked: a raise inside the sealed room, and the client blocking a shut-out member's actions. |
| ✅ | Thousand Maws of Toto-Rak | Quests that use it | [#59](https://github.com/tagban/xivlegacy-server/pull/59), [#60](https://github.com/tagban/xivlegacy-server/pull/60), [#61](https://github.com/tagban/xivlegacy-server/pull/61) | Com5u0/Com5g0/Com5l0 Imperial Devices go in and come out through the transmitter and moogles in the last chamber. All three were client-tested end to end. |
| ✅ | Thousand Maws of Toto-Rak | Party entry | [#46](https://github.com/tagban/xivlegacy-server/pull/46), [#47](https://github.com/tagban/xivlegacy-server/pull/47), [#219](https://github.com/tagban/xivlegacy-server/pull/219) | Two clients: !dungeon totorak brings both into one copy, the member runs the director event too, and leaving by any zone change hands the copy over or tears it down ([#219](https://github.com/tagban/xivlegacy-server/pull/219)). Com5u0 Bloisirant entry for a party not yet tried. |

## Dzemael Darkhold

|  | Name | Part | PRs | Notes |
|---|---|---|---|---|
| ✅ | Dzemael Darkhold | Zone loads | [#46](https://github.com/tagban/xivlegacy-server/pull/46), [#47](https://github.com/tagban/xivlegacy-server/pull/47) | Solo enter/leave was client-tested in [#46](https://github.com/tagban/xivlegacy-server/pull/46) and [#47](https://github.com/tagban/xivlegacy-server/pull/47). |
| ✅ | Dzemael Darkhold | Entrances | [#47](https://github.com/tagban/xivlegacy-server/pull/47), [#62](https://github.com/tagban/xivlegacy-server/pull/62), [#63](https://github.com/tagban/xivlegacy-server/pull/63), [#64](https://github.com/tagban/xivlegacy-server/pull/64) | Entered only through the Grand Company quests Com5u1/g1/l1, as in 1.21 (House Dzemael guard); GM !dungeon dzemael also works. Confirmed 2026-11-17. |
| ✅ | Dzemael Darkhold | Regular monster spawns | [#47](https://github.com/tagban/xivlegacy-server/pull/47), [#165](https://github.com/tagban/xivlegacy-server/pull/165), [#301](https://github.com/tagban/xivlegacy-server/pull/301) | Client ([#301](https://github.com/tagban/xivlegacy-server/pull/301)): fuller packs, the whole copy toured in the client. |
| ✅ | Dzemael Darkhold | Boss placement | [#165](https://github.com/tagban/xivlegacy-server/pull/165), [#252](https://github.com/tagban/xivlegacy-server/pull/252) | Batraal, All-seeing Eye and Soulgazer are placed with BossRoom rows (15 s seal, 30 s loss, Return). Batraal's seal and loss were client-tested; the other two were seen standing on the floor. |
| ✅ | Dzemael Darkhold | Boss move lists | [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Batraal has 12 moves and the two ahrimans 3 each. Every move was forced with !usemove on bosses spawned in a field zone and resolved; none was tested in the dungeon. |
| ✅ | Dzemael Darkhold | Adds and other monsters | [#165](https://github.com/tagban/xivlegacy-server/pull/165), [#252](https://github.com/tagban/xivlegacy-server/pull/252) | 28 empty rooms got packs of 3-4 from the dungeon's own kinds, with deepvoid slave, chain bearer and purgatory mage pools mixed in. Positions come from the client floor graph. |
| ✅ | Dzemael Darkhold | Doors, terminal and treasure | [#47](https://github.com/tagban/xivlegacy-server/pull/47), [#62](https://github.com/tagban/xivlegacy-server/pull/62), [#63](https://github.com/tagban/xivlegacy-server/pull/63), [#64](https://github.com/tagban/xivlegacy-server/pull/64), [#258](https://github.com/tagban/xivlegacy-server/pull/258), [#260](https://github.com/tagban/xivlegacy-server/pull/260), [#310](https://github.com/tagban/xivlegacy-server/pull/310) | All 7 layout doors spawn and open. The magitek terminal takes anyone out of the copy to Boulder Downs ([#310](https://github.com/tagban/xivlegacy-server/pull/310), client-tested). No layout gate stands at a boss room, so there's nothing to seal. |
| ✅ | Dzemael Darkhold | Quests that use it | [#62](https://github.com/tagban/xivlegacy-server/pull/62), [#63](https://github.com/tagban/xivlegacy-server/pull/63), [#64](https://github.com/tagban/xivlegacy-server/pull/64) | Com5u1/g1/l1 Into the Dark: entry, a kill inside and the terminal exit were client-tested. |
| ✅ | Dzemael Darkhold | Party entry | [#46](https://github.com/tagban/xivlegacy-server/pull/46), [#219](https://github.com/tagban/xivlegacy-server/pull/219) | Client 2026-11-17: party entry with two clients works in Dzemael. |

## Aurum Vale

|  | Name | Part | PRs | Notes |
|---|---|---|---|---|
| ✅ | Aurum Vale | Zone loads | [#46](https://github.com/tagban/xivlegacy-server/pull/46), [#47](https://github.com/tagban/xivlegacy-server/pull/47) | Solo enter/leave was client-tested. The in-game map (m) doesn't open inside the Vale. |
| ✅ | Aurum Vale | Entrances | [#47](https://github.com/tagban/xivlegacy-server/pull/47), [#302](https://github.com/tagban/xivlegacy-server/pull/302) | Client ([#302](https://github.com/tagban/xivlegacy-server/pull/302)): Sir Tristechambel shows the client's own entry prompt and applies the 1.21 rules; a refusal and a party entry were both tested. Only the person who talks is checked for Into the Dark, not the party (STUCK.md). |
| ✅ | Aurum Vale | Regular monster spawns | [#47](https://github.com/tagban/xivlegacy-server/pull/47), [#301](https://github.com/tagban/xivlegacy-server/pull/301) | Client ([#301](https://github.com/tagban/xivlegacy-server/pull/301)): fuller packs, the whole copy toured in the client. |
| ✅ | Aurum Vale | Boss placement | [#165](https://github.com/tagban/xivlegacy-server/pull/165), [#253](https://github.com/tagban/xivlegacy-server/pull/253) | Coincounter and Miser's Mistress are placed with BossRoom rows. Coincounter's barrier closes at the 15 s seal and reopens on a win or loss (client-tested). |
| ✅ | Aurum Vale | Boss move lists | [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Coincounter has 12 moves and Miser's Mistress 9. All were forced with !usemove outside the dungeon and resolved. |
| ✅ | Aurum Vale | Adds and other monsters | [#165](https://github.com/tagban/xivlegacy-server/pull/165), [#253](https://github.com/tagban/xivlegacy-server/pull/253) | Giltraps and aloes rosetraps wait by Miser's Mistress; 24 empty rooms got packs from the Vale's kinds plus victuals and slugs. |
| ✅ | Aurum Vale | Hazards (goldbile pools, Gold Lung) | [#261](https://github.com/tagban/xivlegacy-server/pull/261), [#274](https://github.com/tagban/xivlegacy-server/pull/274) | Goldbile pools and Gold Lung gas played in the client ([#261](https://github.com/tagban/xivlegacy-server/pull/261), [#274](https://github.com/tagban/xivlegacy-server/pull/274)). Gold Lung stacks; Blood Drops or Esuna cure it, or it wears off 2 min after leaving the gas (cures checked by tests, wear-off in the client). |
| ✅ | Aurum Vale | Doors and treasure | [#47](https://github.com/tagban/xivlegacy-server/pull/47), [#253](https://github.com/tagban/xivlegacy-server/pull/253), [#258](https://github.com/tagban/xivlegacy-server/pull/258), [#260](https://github.com/tagban/xivlegacy-server/pull/260), [#307](https://github.com/tagban/xivlegacy-server/pull/307) | Both layout doors open, the Coincounter barrier gates his fight, and the boss chest opens ([#307](https://github.com/tagban/xivlegacy-server/pull/307)): the director's zone-in fade lock used to block all talk in the copy. Client-tested on an unpatched client. |
| ✅ | Aurum Vale | Quests that use it |  | Etc201 What Glitters Always Isn't Gold played end to end in the client (2026-11-17). |
| ✅ | Aurum Vale | Party entry | [#46](https://github.com/tagban/xivlegacy-server/pull/46), [#219](https://github.com/tagban/xivlegacy-server/pull/219) | Client 2026-11-17: party entry with two clients works in Aurum Vale. One client crashed once during a party hand-over and could not be reproduced (STUCK.md). |

## Cutter's Cry

|  | Name | Part | PRs | Notes |
|---|---|---|---|---|
| ✅ | Cutter's Cry | Zone loads | [#46](https://github.com/tagban/xivlegacy-server/pull/46), [#47](https://github.com/tagban/xivlegacy-server/pull/47) | Solo enter/leave was client-tested. |
| ✅ | Cutter's Cry | Entrances | [#47](https://github.com/tagban/xivlegacy-server/pull/47), [#176](https://github.com/tagban/xivlegacy-server/pull/176), [#254](https://github.com/tagban/xivlegacy-server/pull/254), [#305](https://github.com/tagban/xivlegacy-server/pull/305) | Flame Private Stark at the Cutter's Pass camp (Northern Thanalan) asks "Begin your duty in Cutter's Cry?" and takes the party in, checking every member ([#305](https://github.com/tagban/xivlegacy-server/pull/305)). His exact 1.21 spot isn't in any data; placed by the camp's aetherial gate. |
| ✅ | Cutter's Cry | Regular monster spawns | [#47](https://github.com/tagban/xivlegacy-server/pull/47), [#301](https://github.com/tagban/xivlegacy-server/pull/301) | Client ([#301](https://github.com/tagban/xivlegacy-server/pull/301)): fuller packs, the whole copy toured in the client. |
| ✅ | Cutter's Cry | Boss placement | [#165](https://github.com/tagban/xivlegacy-server/pull/165), [#254](https://github.com/tagban/xivlegacy-server/pull/254) | Myrmidon Princess stands in the arena pit and the Chimera in the open, both targetable. The layout's chimerabeya room has no floor in the client. |
| ✅ | Cutter's Cry | Boss move lists | [#165](https://github.com/tagban/xivlegacy-server/pull/165) | All moves were forced with !usemove outside the dungeon. Voice of the Dragon (ring) hit from 18 yalms; the Scorpion's Sting rear cone missed from the front as designed. |
| ✅ | Cutter's Cry | Adds and other monsters | [#165](https://github.com/tagban/xivlegacy-server/pull/165), [#254](https://github.com/tagban/xivlegacy-server/pull/254) | Myrmidon guards at the gatekeeper markers, a marshal, scavengers at the ant middens, and 29 empty rooms filled. Tunnel worms are left out (no class path; they would crash the client). |
| ✅ | Cutter's Cry | Quests that use it | [#176](https://github.com/tagban/xivlegacy-server/pull/176), [#303](https://github.com/tagban/xivlegacy-server/pull/303) | Client ([#303](https://github.com/tagban/xivlegacy-server/pull/303)): Etc200 A Light in the Dark played end to end with its 3,500 EXP reward. The tomb moved next to the Chimera's chamber (the layout's room is walled off in the client); leaving from the tomb no longer stops NPC talk. |
| ✅ | Cutter's Cry | Treasure and timer | [#47](https://github.com/tagban/xivlegacy-server/pull/47), [#260](https://github.com/tagban/xivlegacy-server/pull/260), [#307](https://github.com/tagban/xivlegacy-server/pull/307) | The Chimera's chest opens and hands out its loot ([#307](https://github.com/tagban/xivlegacy-server/pull/307)), client-tested. No time limit (user's call). |
| ✅ | Cutter's Cry | Party entry | [#46](https://github.com/tagban/xivlegacy-server/pull/46), [#219](https://github.com/tagban/xivlegacy-server/pull/219) | Client 2026-11-17: party entry with two clients works in Cutter's Cry. |

## Mun-Tuy Cellars

|  | Name | Part | PRs | Notes |
|---|---|---|---|---|
| ✅ | Mun-Tuy Cellars | Zone loads | [#210](https://github.com/tagban/xivlegacy-server/pull/210) | Loads from the zone lines and from the camp aetheryte, whose gate row was fixed to zone 157. Client-tested. |
| ✅ | Mun-Tuy Cellars | Entrances | [#210](https://github.com/tagban/xivlegacy-server/pull/210) | Two zone lines each way with North Shroud. Both walked in and out in the client. |
| ✅ | Mun-Tuy Cellars | Regular monster spawns | [#210](https://github.com/tagban/xivlegacy-server/pull/210) | 73 spawn rows in 15 groups (lv 25-35, hunts included). Client screenshots show the monsters on the floor. |
| ✅ | Mun-Tuy Cellars | Notorious monsters | [#210](https://github.com/tagban/xivlegacy-server/pull/210) | Alux and Prince of Pestilence were fought in the client (dungeon-fill round 2, 2026-11-12). |
| ✅ | Mun-Tuy Cellars | Quests that use it | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#210](https://github.com/tagban/xivlegacy-server/pull/210) | Hunts for Etc1g6, Etc1g8 and Etc1g9. Kill counters were client-tested; turn-ins after the hunt weren't replayed. |

## Nanawa Mines

|  | Name | Part | PRs | Notes |
|---|---|---|---|---|
| ✅ | Nanawa Mines | Zone loads | [#211](https://github.com/tagban/xivlegacy-server/pull/211) | The aetheryte gate row was fixed to zone 176. Entering and leaving were client-tested. |
| ✅ | Nanawa Mines | Entrances | [#211](https://github.com/tagban/xivlegacy-server/pull/211) | One zone line each way. Walked both ways in the client. |
| ✅ | Nanawa Mines | Regular monster spawns | [#211](https://github.com/tagban/xivlegacy-server/pull/211) | 81 spawn rows in 17 groups (lv 18-44, hunts included). Client screenshots show them on the floor. |
| ✅ | Nanawa Mines | Notorious monsters | [#211](https://github.com/tagban/xivlegacy-server/pull/211) | Bardi and Kokoroon Quickfingers were fought in the client (dungeon-fill round 2, 2026-11-12). |
| ✅ | Nanawa Mines | Quests that use it | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#211](https://github.com/tagban/xivlegacy-server/pull/211) | Hunts for Etc1l7, Etc1u0 and Etc2u2. Kill counters were client-tested; turn-ins after the hunt weren't replayed. |

## Copperbell Mines

|  | Name | Part | PRs | Notes |
|---|---|---|---|---|
| ✅ | Copperbell Mines | Zone loads | [#211](https://github.com/tagban/xivlegacy-server/pull/211) | The aetheryte gate row was fixed to zone 178. Client-tested. |
| ✅ | Copperbell Mines | Entrances | [#211](https://github.com/tagban/xivlegacy-server/pull/211) | One zone line each way to the upper level. Walked both ways in the client. |
| ✅ | Copperbell Mines | Regular monster spawns | [#211](https://github.com/tagban/xivlegacy-server/pull/211) | 39 spawn rows in 8 groups (lv 35-52). Screenshots show them on the floor. |
| ✅ | Copperbell Mines | Notorious monsters |  | 1.0 had no notorious monster here: the Big Game Hunter achievement lists every regional NM and none are in Copperbell Mines. |
| ✅ | Copperbell Mines | Quests that use it | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#211](https://github.com/tagban/xivlegacy-server/pull/211) | Etc1u2 Dapper Cadaver hunt: a kill moved the quest forward in the client. |

## Mistbeard Cove

|  | Name | Part | PRs | Notes |
|---|---|---|---|---|
| ✅ | Mistbeard Cove | Zone loads | [#212](https://github.com/tagban/xivlegacy-server/pull/212) | Client-tested through the zone lines. |
| ✅ | Mistbeard Cove | Entrances | [#212](https://github.com/tagban/xivlegacy-server/pull/212) | Zone line from the Western La Noscea cave's inner end (the cave ends about 40 yalms above the cove). Walked both ways in the client. |
| ✅ | Mistbeard Cove | Regular monster spawns | [#212](https://github.com/tagban/xivlegacy-server/pull/212) | 108 spawn rows in 23 groups (lv 28-49). Screenshots show them on the floor. |
| ✅ | Mistbeard Cove | Notorious monsters |  | 1.0 had no notorious monster here: the Big Game Hunter achievement lists every regional NM and none are in Mistbeard Cove. |
| ✅ | Mistbeard Cove | Quests that use it | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#212](https://github.com/tagban/xivlegacy-server/pull/212) | Etc1l3 Serpent Reavers in Glowdom Hold: names and models show, and the counter reached 3 in the client. |

## Cassiopeia Hollow

|  | Name | Part | PRs | Notes |
|---|---|---|---|---|
| ✅ | Cassiopeia Hollow | Zone loads | [#212](https://github.com/tagban/xivlegacy-server/pull/212) | Client-tested through the zone lines. |
| ✅ | Cassiopeia Hollow | Entrances | [#212](https://github.com/tagban/xivlegacy-server/pull/212) | One zone line each way with Eastern La Noscea. Walked both ways in the client. |
| ✅ | Cassiopeia Hollow | Regular monster spawns | [#212](https://github.com/tagban/xivlegacy-server/pull/212) | 98 spawn rows in 20 groups (lv 18-39). Screenshots show them on the floor. Six aggressive lv 30 Stormcry pirates stand together and are hard to fight solo. |
| ✅ | Cassiopeia Hollow | Notorious monsters | [#212](https://github.com/tagban/xivlegacy-server/pull/212) | Bomb Baron and Unknown Soldier were fought in the client (dungeon-fill round 2, 2026-11-12). |
| ✅ | Cassiopeia Hollow | Quests that use it | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#212](https://github.com/tagban/xivlegacy-server/pull/212) | Etc1u4 Stormcry hunt: the counter reached 3 in the client. |

## Tam-Tara Deepcroft

|  | Name | Part | PRs | Notes |
|---|---|---|---|---|
| ✅ | Tam-Tara Deepcroft | Zone loads | [#255](https://github.com/tagban/xivlegacy-server/pull/255) | Aetheryte gate row 797 now stands in zone 158 at the aetheryte floor (y -36.2); client-tested. Offset: server = layout + (224, -35.9, -97). |
| ✅ | Tam-Tara Deepcroft | Entrances | [#255](https://github.com/tagban/xivlegacy-server/pull/255) | Walk-in from the Central Shroud lands on the stairs; walking up the stairs returns to the slope. Client-tested. |
| ✅ | Tam-Tara Deepcroft | Regular monster spawns | [#255](https://github.com/tagban/xivlegacy-server/pull/255) | 14 kinds, levels 35-49; lemurs, goblins and corpses seen standing on the floor. Toad poachers left out (no model path). No notorious monsters yet. |

## U'Ghamaro Mines

|  | Name | Part | PRs | Notes |
|---|---|---|---|---|
| ✅ | U'Ghamaro Mines | Zone loads | [#85](https://github.com/tagban/xivlegacy-server/pull/85) | Loaded in the client during Gcl304. |
| ✅ | U'Ghamaro Mines | Entrances | [#85](https://github.com/tagban/xivlegacy-server/pull/85), [#256](https://github.com/tagban/xivlegacy-server/pull/256) | A general push circle at the mine-mouth barricade leads into the entry tunnel and back out (client-tested). Gcl304's own trigger still takes quest players in at step 5. |
| ✅ | U'Ghamaro Mines | Regular monster spawns | [#256](https://github.com/tagban/xivlegacy-server/pull/256) | Kobolds and ashmen, levels 50-57, plus Third Order Patriarch Zu Ga (59) as a notorious monster in the far west dome. The Titan half east of the titan doors has nothing yet (no floor link). |
| ✅ | U'Ghamaro Mines | Doors and quest objects | [#85](https://github.com/tagban/xivlegacy-server/pull/85) | The three Gcl304 objects and the exit were client-tested; the other doors stay shut outside the quest, as Gcl304's text says. Confirmed 2026-11-17. |
| ✅ | U'Ghamaro Mines | Quests that use it | [#85](https://github.com/tagban/xivlegacy-server/pull/85) | Gcl304 Kobold and the Beautiful was client-tested from accept to reward, including going in and out. |

## Shposhae

|  | Name | Part | PRs | Notes |
|---|---|---|---|---|
| ✅ | Shposhae | Zone loads | [#246](https://github.com/tagban/xivlegacy-server/pull/246) | Client-tested through the zone lines. Offset 256, 20.3, 288. |
| ✅ | Shposhae | Entrances | [#246](https://github.com/tagban/xivlegacy-server/pull/246) | Zone line from the cave behind F'ongho. The client walls off the layout's first yalms, so the exit circle sits just inside. Walked both ways in the client. |
| ✅ | Shposhae | Regular monster spawns | [#246](https://github.com/tagban/xivlegacy-server/pull/246) | 79 spawn rows in 16 groups (lv 15-22), NMs Shearing Sheridan, Giant Remora, Remora, Lone Coeurl. Seen standing on the floor. |
| ✅ | Shposhae | Quests that use it | [#209](https://github.com/tagban/xivlegacy-server/pull/209), [#246](https://github.com/tagban/xivlegacy-server/pull/246) | Etc2l3 ??? on floor 2 at map (4,4): client-tested (ring, sequence 5). |

## Castrum Novum Transmission Tower

|  | Name | Part | PRs | Notes |
|---|---|---|---|---|
| ✅ | Castrum Novum Transmission Tower | Zone, entrance and monsters | [#75](https://github.com/tagban/xivlegacy-server/pull/75) | Grand Company duty zone for Gc?106 with 5 fixed enemies. The Ul'dah version was client-tested end to end. A GC duty, not a regular dungeon. |
