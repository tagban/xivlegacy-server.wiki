# Quests

As of **2026-11-17**. Back to [[Status]].

Every quest released in 1.23b, from gamedata_quests (unreleased "[en]" rows, Small Talk carriers, tutorial stubs and journal category headers such as Guild Tasks are left out). The main story is scripted through Man406, the last playable 1.23b quest. The Lv20 guild quests of the seven battle classes are done; crafting and gathering guild quests wait for those systems. The side quests of #167-#169 and #174-#176 were client-tested before merging. Only scripts that have a recorded client run are Working; the other ported side-quest scripts from ioncannon/quest_system have no recorded run.

✅ Working: tested in the client · 🔧 In progress: being worked on now · ❌ Not working: known broken · ⬜ Untested: no client run recorded yet (not the same as broken)

| Group | ✅ | 🔧 | ❌ | ⬜ | Total | Done |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| [Main story](#main-story) | 19 | 0 | 0 | 0 | 19 | 100% |
| [Pugilists](#pugilists) | 6 | 0 | 0 | 0 | 6 | 100% |
| [Gladiators](#gladiators) | 3 | 0 | 0 | 0 | 3 | 100% |
| [Archers](#archers) | 3 | 0 | 0 | 0 | 3 | 100% |
| [Lancers](#lancers) | 3 | 0 | 0 | 0 | 3 | 100% |
| [Thaumaturges](#thaumaturges) | 3 | 0 | 0 | 0 | 3 | 100% |
| [Conjurers](#conjurers) | 3 | 0 | 0 | 0 | 3 | 100% |
| [Carpenters](#carpenters) | 3 | 0 | 0 | 0 | 3 | 100% |
| [Blacksmiths](#blacksmiths) | 3 | 0 | 0 | 0 | 3 | 100% |
| [Goldsmiths](#goldsmiths) | 3 | 0 | 0 | 0 | 3 | 100% |
| [Leatherworkers](#leatherworkers) | 3 | 0 | 0 | 0 | 3 | 100% |
| [Weavers](#weavers) | 3 | 0 | 0 | 0 | 3 | 100% |
| [Alchemists](#alchemists) | 3 | 0 | 0 | 0 | 3 | 100% |
| [Culinarians](#culinarians) | 3 | 0 | 0 | 0 | 3 | 100% |
| [Miners](#miners) | 3 | 0 | 0 | 0 | 3 | 100% |
| [Botanists](#botanists) | 3 | 0 | 0 | 0 | 3 | 100% |
| [Fishermen](#fishermen) | 3 | 0 | 0 | 0 | 3 | 100% |
| [Sum](#sum) | 4 | 0 | 0 | 0 | 4 | 100% |
| [Side quests](#side-quests) | 67 | 0 | 0 | 5 | 72 | 93% |
| [Wld](#wld) | 12 | 0 | 0 | 0 | 12 | 100% |
| [Spl](#spl) | 3 | 6 | 0 | 3 | 12 | 25% |
| [Warrior](#warrior) | 6 | 0 | 0 | 0 | 6 | 100% |
| [Monk](#monk) | 6 | 0 | 0 | 0 | 6 | 100% |
| [White Mage](#white-mage) | 6 | 0 | 0 | 0 | 6 | 100% |
| [Black Mage](#black-mage) | 6 | 0 | 0 | 0 | 6 | 100% |
| [Paladin](#paladin) | 6 | 0 | 0 | 0 | 6 | 100% |
| [Bard](#bard) | 6 | 0 | 0 | 0 | 6 | 100% |
| [Dragoon](#dragoon) | 6 | 0 | 0 | 0 | 6 | 100% |
| [Grand Company](#grand-company) | 27 | 0 | 0 | 0 | 27 | 100% |
| [Gcl](#gcl) | 14 | 0 | 0 | 0 | 14 | 100% |
| [Gcg](#gcg) | 14 | 0 | 0 | 0 | 14 | 100% |
| [Gcu](#gcu) | 14 | 0 | 0 | 0 | 14 | 100% |
| **All** | 267 | 6 | 0 | 8 | 281 | 95% |

## Main story

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Court in the Sands | Man0u1 | 1 | [#186](https://github.com/tagban/xivlegacy-server/pull/186), [#187](https://github.com/tagban/xivlegacy-server/pull/187), [#213](https://github.com/tagban/xivlegacy-server/pull/213) | Court in the Sands. Played start to finish in the client: the F'lhaminn escort ([#186](https://github.com/tagban/xivlegacy-server/pull/186), [#187](https://github.com/tagban/xivlegacy-server/pull/187)), then the Coliseum, escort and payment fixes in [#213](https://github.com/tagban/xivlegacy-server/pull/213). |
| ✅ | Flowers for All | Man0u0 | 1 |  | Ul'dah opening played fresh in the client on 2026-11-08 with no changes (msq-uldah-gaps.md). |
| ✅ | Shapeless Melody | Man0l0 | 1 | [#17](https://github.com/tagban/xivlegacy-server/pull/17), [#171](https://github.com/tagban/xivlegacy-server/pull/171) | Limsa opening. A fresh Gladiator played all of it in the client in [#171](https://github.com/tagban/xivlegacy-server/pull/171), which fixes the hang on Hob's hand-off into Man0l1. |
| ✅ | Souls Gone Wild | Man0g1 | 1 | [#215](https://github.com/tagban/xivlegacy-server/pull/215) | Souls Gone Wild. Escort walked on foot in the client on 2026-11-09 ([#215](https://github.com/tagban/xivlegacy-server/pull/215)): Powle held only during each of the six ambushes and the duty finished with 4 minutes left. |
| ✅ | Sundered Skies | Man0g0 | 1 |  | Gridania opening. Played in the client by the quest session on 2026-11-06 (Gridania story run, Man0g0 to Man2g0). |
| ✅ | Treasures of the Main | Man0l1 | 1 | [#215](https://github.com/tagban/xivlegacy-server/pull/215) | Sisipu escort replayed in the client on 2026-11-09 ([#215](https://github.com/tagban/xivlegacy-server/pull/215)): she stops only while a monster is fighting the party, then walks on; arrival scene and SEQ_055 reached. |
| ✅ | Golden Sacrifices | Man1u0 | 8 | [#34](https://github.com/tagban/xivlegacy-server/pull/34) | Completes at Momodi. Replayed in the client on 2026-11-08 with real clicks; no fixes needed. |
| ✅ | Legends Adrift | Man1l0 | 8 | [#173](https://github.com/tagban/xivlegacy-server/pull/173) | Legends Adrift. Played in the client through Baderon's reward (15,000 gil, 300 EXP) with [#173](https://github.com/tagban/xivlegacy-server/pull/173)'s push-trigger fix. |
| ✅ | Whispers in the Wood | Man1g0 | 8 | [#32](https://github.com/tagban/xivlegacy-server/pull/32), [#182](https://github.com/tagban/xivlegacy-server/pull/182) | Every step played in the client; [#182](https://github.com/tagban/xivlegacy-server/pull/182) makes Miounne offer it as soon as the player reaches level 8, with no relog. |
| ✅ | Beckon of the Elementals | Man2g0 | 13 | [#33](https://github.com/tagban/xivlegacy-server/pull/33), [#181](https://github.com/tagban/xivlegacy-server/pull/181), [#233](https://github.com/tagban/xivlegacy-server/pull/233), [#262](https://github.com/tagban/xivlegacy-server/pull/262) | Played in the client on 2026-11-06: 500 EXP, 30,000 gil and the hand-off to Man200 at level 18. [#233](https://github.com/tagban/xivlegacy-server/pull/233) added the Spirit of the Wood duty with three allies; [#262](https://github.com/tagban/xivlegacy-server/pull/262) adds the spirit's aspect changing every 30 s and O-App-Pesi's wards, played in the client. One client crash on the warp home (STUCK.md). |
| ✅ | Calamity Cometh | Man2u0 | 13 | [#36](https://github.com/tagban/xivlegacy-server/pull/36), [#214](https://github.com/tagban/xivlegacy-server/pull/214), [#233](https://github.com/tagban/xivlegacy-server/pull/233) | Offer to turn-in with real clicks and walk-ins. [#214](https://github.com/tagban/xivlegacy-server/pull/214): quest marker and Ossuary warp. [#233](https://github.com/tagban/xivlegacy-server/pull/233) added the minemite duty (four waves, Niellefresne and Greinfarr fighting beside you), client-tested from the battlefield to the Phrontistery warp. |
| ✅ | Never the Twain Shall Meet | Man2l0 | 13 | [#38](https://github.com/tagban/xivlegacy-server/pull/38), [#180](https://github.com/tagban/xivlegacy-server/pull/180), [#181](https://github.com/tagban/xivlegacy-server/pull/181), [#233](https://github.com/tagban/xivlegacy-server/pull/233) | Offer to completion with real clicks and walk-ins; [#180](https://github.com/tagban/xivlegacy-server/pull/180) fixed the hold door's height and [#181](https://github.com/tagban/xivlegacy-server/pull/181) pays the 30,000 gil and 500 EXP. [#233](https://github.com/tagban/xivlegacy-server/pull/233) added the deck duty (Emerick vs Merodaulyn; the one you engage first is your side); not yet fought in the client. |
| ✅ | Fade to White | Man200 | 18 | [#31](https://github.com/tagban/xivlegacy-server/pull/31), [#37](https://github.com/tagban/xivlegacy-server/pull/37), [#39](https://github.com/tagban/xivlegacy-server/pull/39), [#190](https://github.com/tagban/xivlegacy-server/pull/190), [#191](https://github.com/tagban/xivlegacy-server/pull/191) | Market-entrance offer ([#37](https://github.com/tagban/xivlegacy-server/pull/37)), Waking Sands ([#31](https://github.com/tagban/xivlegacy-server/pull/31)) and companion/naming ending ([#39](https://github.com/tagban/xivlegacy-server/pull/39)) all played in the client. Reward from the client's sheet ([#190](https://github.com/tagban/xivlegacy-server/pull/190)); Waking Sands NPCs appear after the warp without a relog ([#191](https://github.com/tagban/xivlegacy-server/pull/191)). |
| ✅ | Together We Stand | Man206 | 22 | [#40](https://github.com/tagban/xivlegacy-server/pull/40), [#41](https://github.com/tagban/xivlegacy-server/pull/41) | Accept to Tataru's reward with real clicks; Moonspore Grove escort duty ([#41](https://github.com/tagban/xivlegacy-server/pull/41)). Escort failure path not re-run. |
| ✅ | Toll of the Warden | Man300 | 30 | [#42](https://github.com/tagban/xivlegacy-server/pull/42), [#192](https://github.com/tagban/xivlegacy-server/pull/192) | Duty starts once ([#192](https://github.com/tagban/xivlegacy-server/pull/192)). Offer to completion in the client. Consortium exit trigger not checked; overland route skipped with !warp, fight cleared with !kill all. |
| ✅ | Forever Taken | Man304 | 34 | [#99](https://github.com/tagban/xivlegacy-server/pull/99), [#100](https://github.com/tagban/xivlegacy-server/pull/100), [#104](https://github.com/tagban/xivlegacy-server/pull/104) | Offer to completion in the client: all five crystal burials, Hedyn's hand-in, Tataru, Minfilia's speech and the final scene with 102,000 gil. The office exit door was not walked through. |
| ✅ | Lord Errant | Man308 | 38 | [#105](https://github.com/tagban/xivlegacy-server/pull/105) | Offer to completion in the client: the capture at Paglth'an, the cell, Ifrit's summoning and the Amalj'aa duty, then Tataru's 114,000 gil. The Waking Sands staff chatter was not checked. |
| ✅ | Of Men They Sing | Man402 | 42 | [#159](https://github.com/tagban/xivlegacy-server/pull/159) | Offer to completion in the client: the Camp Nine Ivies scene, the two-Bloodhound duty, the ravine warp and Tataru's report with 126,000 gil. The companion's battle barks don't show in chat, and the quest gives no EXP. |
| ✅ | Futures Perfect | Man406 | 46 | [#162](https://github.com/tagban/xivlegacy-server/pull/162) | Offer to reward in the client: the Resistance audience and tales, the patrol duty (finished with !kill all), the airship scenes, the children's cave and Tataru's 138,000 gil. Staff lines after the report were not checked. |

## Pugilists

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Bloody Baptism | Exc200 | 20 | [#98](https://github.com/tagban/xivlegacy-server/pull/98) | Offer to completion in the client: Swiftperch Tower, the lemming hunt (loss and win both played) and Nunuba's payout with 2,000 EXP. |
| ✅ | The House Always Wins | Pgl200 | 20 | [#96](https://github.com/tagban/xivlegacy-server/pull/96) | Offer to completion in the client: the coin search, the Coliseum match (loss and win both played) and the reward. Lewena's trigger was fired with !pushtrigger. |
| ✅ | Here There Be Pirates | Pgl300 | 30 | [#125](https://github.com/tagban/xivlegacy-server/pull/125) | Offer to completion in the client, including the Misery's hold fight with three deckhands, all three Echoes and Gagaruna's 30,000 gil and 3,000 EXP. Step chatter and a lost fight were not played. |
| ✅ | Two-man Crew | Exc300 | 30 | [#193](https://github.com/tagban/xivlegacy-server/pull/193) | Two-man Crew: played start to finish in the client on a level 30 Marauder, 30,000 gil and 3,000 EXP. |
| ✅ | Captain's Orders | Exc306 | 36 | [#197](https://github.com/tagban/xivlegacy-server/pull/197) | Captain's Orders: played start to finish in the client. |
| ✅ | Two Sides to Every Chip | Pgl306 | 36 | [#184](https://github.com/tagban/xivlegacy-server/pull/184) | Two Sides to Every Chip: played in the client with the moved triggers and fight spot, including the thaumaturge and doppelganger fight. |

## Gladiators

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | All Bark and No Bite | Gla200 | 20 | [#97](https://github.com/tagban/xivlegacy-server/pull/97) | Offer to completion in the client: the joining scene, the bout on the bloodsands (win played) and the reward with sword, gil and 2,000 EXP. The loss path was not played. |
| ✅ | Unalienable Rights | Gla300 | 30 | [#127](https://github.com/tagban/xivlegacy-server/pull/127) | Offer to completion in the client as a Lv30 gladiator, including the duel with J'moldva, both Echoes and Lulutsu's 30,000 gil and 3,000 EXP. The Carline Canopy scene and a lost duel were not seen. |
| ✅ | Thrill of the Fight | Gla306 | 36 | [#163](https://github.com/tagban/xivlegacy-server/pull/163) | Tourney bout, rematch Echo and Silver Bazaar Echo; played in the client by the quest session after the PR merged. Crowd barks not done. |

## Archers

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Filling the Quiver | Arc200 | 20 | [#101](https://github.com/tagban/xivlegacy-server/pull/101) | Offer to completion in the client: the Ixal ambush (loss and win both played), finding Keelty and Nonolato's payout with 2,000 EXP. |
| ✅ | The Foreboding Forest | Arc300 | 30 | [#124](https://github.com/tagban/xivlegacy-server/pull/124) | Keelty's back-room circle to completion in the client, including the border ambush fight and Nonolato's 30,000 gil and 3,000 EXP. The accept scene was not replayed; arc30030 plays at the circle after the duty because it crashes the client inside it. |
| ✅ | There Can Be Only One | Arc306 | 36 | [#166](https://github.com/tagban/xivlegacy-server/pull/166) | Archers' hints, the Siward and yarzon fight and Nonolato's 36,000 gil; client-tested by the quest session before merge. |

## Lancers

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | A Wailing Welcome | Lnc200 | 20 | [#102](https://github.com/tagban/xivlegacy-server/pull/102) | Offer to completion in the client: J'moldva's briefing, the chigoe cull (won), the ambush scene and Willelda's payout with 2,000 EXP. |
| ✅ | Culture Shock | Lnc300 | 30 | [#122](https://github.com/tagban/xivlegacy-server/pull/122) | Sequence 5 to completion in the client, including the three-dreadwolf caravan fight and Willelda's 30,000 gil and 3,000 EXP. The accept scene was not replayed. |
| ✅ | Necessary Evils | Lnc306 | 36 | [#196](https://github.com/tagban/xivlegacy-server/pull/196) | Necessary Evils: played start to finish in the client. |

## Thaumaturges

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | The Big Payback | Thm200 | 20 | [#94](https://github.com/tagban/xivlegacy-server/pull/94) | Offer, joining scene, billygoat kill, report and 2,000 EXP in the client. The lure step is not modeled. |
| ✅ | Revelry in Rivalry | Thm300 | 30 | [#106](https://github.com/tagban/xivlegacy-server/pull/106) | Offer to completion in the client, including the ignis fatuus fight (lost once, then won), the Echo and Yayake's 30,000 gil and 3,000 EXP. |
| ✅ | Law and the Order | Thm306 | 36 | [#195](https://github.com/tagban/xivlegacy-server/pull/195) | Law and the Order: played in the client; reward amounts from ZAM (client row is generic). |

## Conjurers

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Dendrological Duties | Cnj200 | 20 | [#103](https://github.com/tagban/xivlegacy-server/pull/103) | Offer to completion in the client: Telent's briefing, the coywolf fight (won), Brother Morys's scene and Soileine's payout with 2,000 EXP. |
| ✅ | Good Knight, Sweet Dreams | Cnj300 | 30 | [#183](https://github.com/tagban/xivlegacy-server/pull/183) | Good Knight, Sweet Dreams: every leg played in the client, including both elemental fights. |
| ✅ | The Call of Nature | Cnj306 | 36 | [#185](https://github.com/tagban/xivlegacy-server/pull/185) | The Call of Nature: played in the client, including the dreadwolf fight at the Emerald Moss. |

## Carpenters

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | The Mouths of Babes | Wdk200 | 20 | [#289](https://github.com/tagban/xivlegacy-server/pull/289) | Carpenters' and Leatherworkers' guild quests ([#289](https://github.com/tagban/xivlegacy-server/pull/289)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |
| ✅ | Hide and Seek Shenanigans | Wdk300 | 30 | [#289](https://github.com/tagban/xivlegacy-server/pull/289) | Carpenters' and Leatherworkers' guild quests ([#289](https://github.com/tagban/xivlegacy-server/pull/289)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |
| ✅ | Spanning the Spectrum | Wdk306 | 36 | [#289](https://github.com/tagban/xivlegacy-server/pull/289) | Carpenters' and Leatherworkers' guild quests ([#289](https://github.com/tagban/xivlegacy-server/pull/289)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |

## Blacksmiths

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | An Ear for Quality | Bsm200 | 20 | [#287](https://github.com/tagban/xivlegacy-server/pull/287) | Blacksmiths' and Fishermen's guild quests ([#287](https://github.com/tagban/xivlegacy-server/pull/287)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |
| ✅ | Song of the Sirens | Bsm300 | 30 | [#287](https://github.com/tagban/xivlegacy-server/pull/287) | Blacksmiths' and Fishermen's guild quests ([#287](https://github.com/tagban/xivlegacy-server/pull/287)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |
| ✅ | The Sound of Silence | Bsm306 | 36 | [#287](https://github.com/tagban/xivlegacy-server/pull/287) | Blacksmiths' and Fishermen's guild quests ([#287](https://github.com/tagban/xivlegacy-server/pull/287)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |

## Goldsmiths

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | She Walks in Beauty | Gld200 | 20 | [#291](https://github.com/tagban/xivlegacy-server/pull/291) | Goldsmiths' and Miners' guild quests ([#291](https://github.com/tagban/xivlegacy-server/pull/291)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |
| ✅ | F'lhaminn's Flower | Gld300 | 30 | [#291](https://github.com/tagban/xivlegacy-server/pull/291) | Goldsmiths' and Miners' guild quests ([#291](https://github.com/tagban/xivlegacy-server/pull/291)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |
| ✅ | Struck Through the Heart | Gld306 | 36 | [#291](https://github.com/tagban/xivlegacy-server/pull/291) | Goldsmiths' and Miners' guild quests ([#291](https://github.com/tagban/xivlegacy-server/pull/291)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |

## Leatherworkers

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | The Silent Partners | Tan200 | 20 | [#289](https://github.com/tagban/xivlegacy-server/pull/289) | Carpenters' and Leatherworkers' guild quests ([#289](https://github.com/tagban/xivlegacy-server/pull/289)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |
| ✅ | Design Imposters | Tan300 | 30 | [#289](https://github.com/tagban/xivlegacy-server/pull/289) | Carpenters' and Leatherworkers' guild quests ([#289](https://github.com/tagban/xivlegacy-server/pull/289)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |
| ✅ | Head of the Class | Tan306 | 36 | [#289](https://github.com/tagban/xivlegacy-server/pull/289) | Carpenters' and Leatherworkers' guild quests ([#289](https://github.com/tagban/xivlegacy-server/pull/289)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |

## Weavers

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Hoodwinked | Wvr200 | 20 | [#290](https://github.com/tagban/xivlegacy-server/pull/290) | Weavers' and Alchemists' guild quests ([#290](https://github.com/tagban/xivlegacy-server/pull/290)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |
| ✅ | Dance the Night Away | Wvr300 | 30 | [#290](https://github.com/tagban/xivlegacy-server/pull/290) | Weavers' and Alchemists' guild quests ([#290](https://github.com/tagban/xivlegacy-server/pull/290)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |
| ✅ | A Fruitful Murder | Wvr306 | 36 | [#290](https://github.com/tagban/xivlegacy-server/pull/290) | Weavers' and Alchemists' guild quests ([#290](https://github.com/tagban/xivlegacy-server/pull/290)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |

## Alchemists

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Sleep, Cousin of Death | Alc200 | 20 | [#290](https://github.com/tagban/xivlegacy-server/pull/290) | Weavers' and Alchemists' guild quests ([#290](https://github.com/tagban/xivlegacy-server/pull/290)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |
| ✅ | The Boy and the Dragon Gay | Alc300 | 30 | [#290](https://github.com/tagban/xivlegacy-server/pull/290) | Weavers' and Alchemists' guild quests ([#290](https://github.com/tagban/xivlegacy-server/pull/290)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |
| ✅ | Dream On, Dream Away | Alc306 | 36 | [#290](https://github.com/tagban/xivlegacy-server/pull/290) | Weavers' and Alchemists' guild quests ([#290](https://github.com/tagban/xivlegacy-server/pull/290)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |

## Culinarians

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Showdown | Cul200 | 20 | [#288](https://github.com/tagban/xivlegacy-server/pull/288) | Botanists' and Culinarians' guild quests ([#288](https://github.com/tagban/xivlegacy-server/pull/288)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |
| ✅ | Mystery of the Gastronome Gone Home | Cul300 | 30 | [#288](https://github.com/tagban/xivlegacy-server/pull/288) | Botanists' and Culinarians' guild quests ([#288](https://github.com/tagban/xivlegacy-server/pull/288)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |
| ✅ | Something in the Soup | Cul306 | 36 | [#288](https://github.com/tagban/xivlegacy-server/pull/288) | Botanists' and Culinarians' guild quests ([#288](https://github.com/tagban/xivlegacy-server/pull/288)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |

## Miners

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | A Piece of History | Min200 | 20 | [#291](https://github.com/tagban/xivlegacy-server/pull/291) | Goldsmiths' and Miners' guild quests ([#291](https://github.com/tagban/xivlegacy-server/pull/291)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |
| ✅ | Little Saboteurs | Min300 | 30 | [#291](https://github.com/tagban/xivlegacy-server/pull/291) | Played to completion in the client 2026-11-17: both Echo choices by real talk, 30,000 gil and 3,000 EXP, "Little Saboteurs complete!". |
| ✅ | Runaway Little Girl | Min306 | 36 | [#291](https://github.com/tagban/xivlegacy-server/pull/291) | Goldsmiths' and Miners' guild quests ([#291](https://github.com/tagban/xivlegacy-server/pull/291)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |

## Botanists

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Gridanian Roots | Hrv200 | 20 | [#288](https://github.com/tagban/xivlegacy-server/pull/288) | Botanists' and Culinarians' guild quests ([#288](https://github.com/tagban/xivlegacy-server/pull/288)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |
| ✅ | The Grass is Always Greener | Hrv300 | 30 | [#288](https://github.com/tagban/xivlegacy-server/pull/288) | Botanists' and Culinarians' guild quests ([#288](https://github.com/tagban/xivlegacy-server/pull/288)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |
| ✅ | A Moogle Bouquet | Hrv306 | 36 | [#288](https://github.com/tagban/xivlegacy-server/pull/288) | Botanists' and Culinarians' guild quests ([#288](https://github.com/tagban/xivlegacy-server/pull/288)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |

## Fishermen

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | To Fight a Fishback | Fsh200 | 20 | [#287](https://github.com/tagban/xivlegacy-server/pull/287) | Blacksmiths' and Fishermen's guild quests ([#287](https://github.com/tagban/xivlegacy-server/pull/287)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |
| ✅ | The Beast of the Barrel | Fsh300 | 30 | [#287](https://github.com/tagban/xivlegacy-server/pull/287) | Blacksmiths' and Fishermen's guild quests ([#287](https://github.com/tagban/xivlegacy-server/pull/287)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |
| ✅ | Polishing the Mast | Fsh306 | 36 | [#287](https://github.com/tagban/xivlegacy-server/pull/287) | Blacksmiths' and Fishermen's guild quests ([#287](https://github.com/tagban/xivlegacy-server/pull/287)): played offer to completion in the client on 2026-11-16, ending with the quest complete and gil and EXP paid. Quest-only recipes and gathering spots appear only during their step. Dialogue-choice prompts were skipped ahead by GM, not clicked. |

## Sum

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | A Feast of Fools | Sum6m0 | 45 | [#296](https://github.com/tagban/xivlegacy-server/pull/296) | Hard primal battle, played end to end in the client; merged in [#296](https://github.com/tagban/xivlegacy-server/pull/296). |
| ✅ | Ifrit Bleeds, We Can Kill It | Sum6a0 | 45 | [#296](https://github.com/tagban/xivlegacy-server/pull/296) | Hard primal battle, played end to end in the client; merged in [#296](https://github.com/tagban/xivlegacy-server/pull/296). |
| ✅ | Taming the Tempest | Sum6g0 | 45 | [#296](https://github.com/tagban/xivlegacy-server/pull/296) | Hard primal battle, played end to end in the client; merged in [#296](https://github.com/tagban/xivlegacy-server/pull/296). |
| ✅ | The Raven, Nevermore | Sum6w0 | 45 | [#296](https://github.com/tagban/xivlegacy-server/pull/296) | Rivenroad (Hard) vs. Nael, played end to end in the client; merged in [#296](https://github.com/tagban/xivlegacy-server/pull/296). Offered only after Etc304, which is held. |

## Side quests

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Ring of Deceit | Etc5u0 | 1 | [#259](https://github.com/tagban/xivlegacy-server/pull/259) | Gridania and Ul'dah side quests played offer to reward in the client ([#259](https://github.com/tagban/xivlegacy-server/pull/259)); !talkto can now start an offered quest. |
| ✅ | The Ink Thief | Etc5l0 | 1 | [#257](https://github.com/tagban/xivlegacy-server/pull/257) | Limsa side quests played offer to reward in the client ([#257](https://github.com/tagban/xivlegacy-server/pull/257)). Fixes: Etc1l8 informants answer /psych, Etc5l0 is offered (quest chain order, lowest id first), Wld0l2's Daca Jinjahl branch no longer wedges. |
| ✅ | Waste Not Want Not | Etc5g0 | 1 | [#259](https://github.com/tagban/xivlegacy-server/pull/259) | Gridania and Ul'dah side quests played offer to reward in the client ([#259](https://github.com/tagban/xivlegacy-server/pull/259)); !talkto can now start an offered quest. |
| ✅ | A Call to Arms | Etc3u0 | 5 | [#259](https://github.com/tagban/xivlegacy-server/pull/259) | Gridania and Ul'dah side quests played offer to reward in the client ([#259](https://github.com/tagban/xivlegacy-server/pull/259)); !talkto can now start an offered quest. |
| ✅ | Seeing the Seers | Etc3g0 | 5 | [#259](https://github.com/tagban/xivlegacy-server/pull/259) | Gridania and Ul'dah side quests played offer to reward in the client ([#259](https://github.com/tagban/xivlegacy-server/pull/259)); !talkto can now start an offered quest. |
| ✅ | The Tug of the Whorl | Etc3l0 | 5 | [#257](https://github.com/tagban/xivlegacy-server/pull/257) | Limsa side quests played offer to reward in the client ([#257](https://github.com/tagban/xivlegacy-server/pull/257)). Fixes: Etc1l8 informants answer /psych, Etc5l0 is offered (quest chain order, lowest id first), Wld0l2's Daca Jinjahl branch no longer wedges. |
| ✅ | Best Flower Ever | Etc1u9 | 10 | [#167](https://github.com/tagban/xivlegacy-server/pull/167) | Ul'dah side quests (shared quest-battle flow). Every fight and hand-in passed in the client before [#167](https://github.com/tagban/xivlegacy-server/pull/167) merged. |
| ✅ | Bridging the Gap | Etc1l1 | 10 | [#9](https://github.com/tagban/xivlegacy-server/pull/9) | End to end in the client: Hihine's offer, 8 toll puks, counter 8/8, turn-in and completion. |
| ✅ | Proceed with Caution | Etc1g0 | 10 | [#169](https://github.com/tagban/xivlegacy-server/pull/169) | Gridania side quests. Fights and hand-ins passed in the client before [#169](https://github.com/tagban/xivlegacy-server/pull/169) merged. |
| ✅ | Sleepless in Eorzea | Etc1u1 | 10 | [#259](https://github.com/tagban/xivlegacy-server/pull/259) | Gridania and Ul'dah side quests played offer to reward in the client ([#259](https://github.com/tagban/xivlegacy-server/pull/259)); !talkto can now start an offered quest. |
| ✅ | The Search for Sicksa | Etc1g5 | 10 | [#259](https://github.com/tagban/xivlegacy-server/pull/259) | Gridania and Ul'dah side quests played offer to reward in the client ([#259](https://github.com/tagban/xivlegacy-server/pull/259)); !talkto can now start an offered quest. |
| ✅ | A Slippery Stone | Etc3g3 | 15 | [#259](https://github.com/tagban/xivlegacy-server/pull/259) | Gridania and Ul'dah side quests played offer to reward in the client ([#259](https://github.com/tagban/xivlegacy-server/pull/259)); !talkto can now start an offered quest. |
| ✅ | An Inconvenient Dodo | Etc1u5 | 15 | [#259](https://github.com/tagban/xivlegacy-server/pull/259) | Gridania and Ul'dah side quests played offer to reward in the client ([#259](https://github.com/tagban/xivlegacy-server/pull/259)); !talkto can now start an offered quest. |
| ✅ | Besmitten and Besmirched | Etc1u6 | 15 | [#259](https://github.com/tagban/xivlegacy-server/pull/259) | Gridania and Ul'dah side quests played offer to reward in the client ([#259](https://github.com/tagban/xivlegacy-server/pull/259)); !talkto can now start an offered quest. |
| ✅ | Call of Booty | Etc303 | 15 | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#209](https://github.com/tagban/xivlegacy-server/pull/209) | Call of Booty: Hasthwab offer, F'ongho reward in the client. |
| ✅ | Cutthroat Prices | Etc3u3 | 15 | [#259](https://github.com/tagban/xivlegacy-server/pull/259) | Gridania and Ul'dah side quests played offer to reward in the client ([#259](https://github.com/tagban/xivlegacy-server/pull/259)); !talkto can now start an offered quest. |
| ✅ | In Plain Sight | Etc5g1 | 15 | [#265](https://github.com/tagban/xivlegacy-server/pull/265) | Hildibrand chain: all five quests played to completion in the client ([#265](https://github.com/tagban/xivlegacy-server/pull/265)). |
| ✅ | No Other Dodo Will Do | Etc2u5 | 15 | [#167](https://github.com/tagban/xivlegacy-server/pull/167) | Ul'dah side quests (shared quest-battle flow). Every fight and hand-in passed in the client before [#167](https://github.com/tagban/xivlegacy-server/pull/167) merged. |
| ✅ | Playing with Fire | Etc1g1 | 15 | [#169](https://github.com/tagban/xivlegacy-server/pull/169) | Gridania side quests. Fights and hand-ins passed in the client before [#169](https://github.com/tagban/xivlegacy-server/pull/169) merged. |
| ✅ | Private Eyes | Etc5l1 | 15 | [#265](https://github.com/tagban/xivlegacy-server/pull/265) | Hildibrand chain: all five quests played to completion in the client ([#265](https://github.com/tagban/xivlegacy-server/pull/265)). |
| ✅ | Quid Pro Quo | Etc3u1 | 15 | [#233](https://github.com/tagban/xivlegacy-server/pull/233) | Quid Pro Quo: the wreck fight (four Unsavory Characters, two at a time), Nymiene and Aergfloh talks and Peneli's reward (500 EXP, 7,500 gil, Ash Mask) were client-tested in [#233](https://github.com/tagban/xivlegacy-server/pull/233). The talisman deliveries and the offer weren't. |
| ✅ | Scrubbing the Soul | Etc3g1 | 15 | [#169](https://github.com/tagban/xivlegacy-server/pull/169) | Gridania side quests. Fights and hand-ins passed in the client before [#169](https://github.com/tagban/xivlegacy-server/pull/169) merged. |
| ✅ | The Usual Suspect | Etc5u1 | 15 | [#265](https://github.com/tagban/xivlegacy-server/pull/265) | Hildibrand chain: all five quests played to completion in the client ([#265](https://github.com/tagban/xivlegacy-server/pull/265)). |
| ✅ | What a Pirate Wants | Etc3l3 | 15 | [#257](https://github.com/tagban/xivlegacy-server/pull/257) | Limsa side quests played offer to reward in the client ([#257](https://github.com/tagban/xivlegacy-server/pull/257)). Fixes: Etc1l8 informants answer /psych, Etc5l0 is offered (quest chain order, lowest id first), Wld0l2's Daca Jinjahl branch no longer wedges. |
| ✅ | Winds of Change | Etc3l1 | 15 | [#168](https://github.com/tagban/xivlegacy-server/pull/168) | Limsa side quests. Fights and hand-ins passed in the client before [#168](https://github.com/tagban/xivlegacy-server/pull/168) merged. |
| ✅ | A Misty Past | Etc2l3 | 17 | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#209](https://github.com/tagban/xivlegacy-server/pull/209), [#246](https://github.com/tagban/xivlegacy-server/pull/246) | A Misty Past: F'ongho offer and reward ([#209](https://github.com/tagban/xivlegacy-server/pull/209)); [#246](https://github.com/tagban/xivlegacy-server/pull/246) opened Shposhae and placed the ??? on floor 2, which gives the Mistbeard insignia ring in the client. |
| ✅ | Risky Business | Etc101 | 18 | [#167](https://github.com/tagban/xivlegacy-server/pull/167) | Ul'dah side quests (shared quest-battle flow). Every fight and hand-in passed in the client before [#167](https://github.com/tagban/xivlegacy-server/pull/167) merged. |
| ✅ | Stone Deaf | Etc2g2 | 18 | [#259](https://github.com/tagban/xivlegacy-server/pull/259) | Gridania and Ul'dah side quests played offer to reward in the client ([#259](https://github.com/tagban/xivlegacy-server/pull/259)); !talkto can now start an offered quest. |
| ✅ | Assessing the Damage | Etc1l0 | 20 | [#257](https://github.com/tagban/xivlegacy-server/pull/257) | Limsa side quests played offer to reward in the client ([#257](https://github.com/tagban/xivlegacy-server/pull/257)). Fixes: Etc1l8 informants answer /psych, Etc5l0 is offered (quest chain order, lowest id first), Wld0l2's Daca Jinjahl branch no longer wedges. |
| ✅ | Beryl Overboard | Etc1l6 | 20 | [#257](https://github.com/tagban/xivlegacy-server/pull/257) | Limsa side quests played offer to reward in the client ([#257](https://github.com/tagban/xivlegacy-server/pull/257)). Fixes: Etc1l8 informants answer /psych, Etc5l0 is offered (quest chain order, lowest id first), Wld0l2's Daca Jinjahl branch no longer wedges. |
| ✅ | Food for Thought | Etc1l8 | 20 | [#257](https://github.com/tagban/xivlegacy-server/pull/257) | Limsa side quests played offer to reward in the client ([#257](https://github.com/tagban/xivlegacy-server/pull/257)). Fixes: Etc1l8 informants answer /psych, Etc5l0 is offered (quest chain order, lowest id first), Wld0l2's Daca Jinjahl branch no longer wedges. |
| ✅ | Moonstruck | Etc2l1 | 20 | [#168](https://github.com/tagban/xivlegacy-server/pull/168) | Limsa side quests. Fights and hand-ins passed in the client before [#168](https://github.com/tagban/xivlegacy-server/pull/168) merged. |
| ✅ | Mysteries of the Red Moon | Etc5l2 | 20 | [#265](https://github.com/tagban/xivlegacy-server/pull/265) | Hildibrand chain: all five quests played to completion in the client ([#265](https://github.com/tagban/xivlegacy-server/pull/265)). |
| ✅ | Prophecy Inspection | Etc5l3 | 20 | [#265](https://github.com/tagban/xivlegacy-server/pull/265) | Hildibrand chain: all five quests played to completion in the client ([#265](https://github.com/tagban/xivlegacy-server/pull/265)). |
| ✅ | Seashells by the Seashore | Etc1l9 | 20 | [#168](https://github.com/tagban/xivlegacy-server/pull/168) | Limsa side quests. Fights and hand-ins passed in the client before [#168](https://github.com/tagban/xivlegacy-server/pull/168) merged. |
| ✅ | The Unheard Horizon | Etc2u0 | 20 | [#167](https://github.com/tagban/xivlegacy-server/pull/167) | Ul'dah side quests (shared quest-battle flow). Every fight and hand-in passed in the client before [#167](https://github.com/tagban/xivlegacy-server/pull/167) merged. |
| ✅ | Till Death Do Us Part | Etc1l5 | 20 | [#257](https://github.com/tagban/xivlegacy-server/pull/257) | Limsa side quests played offer to reward in the client ([#257](https://github.com/tagban/xivlegacy-server/pull/257)). Fixes: Etc1l8 informants answer /psych, Etc5l0 is offered (quest chain order, lowest id first), Wld0l2's Daca Jinjahl branch no longer wedges. |
| ✅ | Disorganized Crime | Etc3g2 | 21 | [#174](https://github.com/tagban/xivlegacy-server/pull/174) | Level 21-25 side quests. Fights and hand-ins passed in the client before [#174](https://github.com/tagban/xivlegacy-server/pull/174) merged. |
| ✅ | Shot Through the Heart | Etc3l2 | 21 | [#174](https://github.com/tagban/xivlegacy-server/pull/174) | Level 21-25 side quests. Fights and hand-ins passed in the client before [#174](https://github.com/tagban/xivlegacy-server/pull/174) merged. |
| ✅ | There Might Be Blood | Etc3u2 | 21 | [#174](https://github.com/tagban/xivlegacy-server/pull/174) | Level 21-25 side quests. Fights and hand-ins passed in the client before [#174](https://github.com/tagban/xivlegacy-server/pull/174) merged. |
| ✅ | Hunting the Hunters | Etc2g3 | 24 | [#174](https://github.com/tagban/xivlegacy-server/pull/174) | Level 21-25 side quests. Fights and hand-ins passed in the client before [#174](https://github.com/tagban/xivlegacy-server/pull/174) merged. |
| ✅ | A Hypocritical Oath | Etc2i1 | 25 | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#204](https://github.com/tagban/xivlegacy-server/pull/204), [#205](https://github.com/tagban/xivlegacy-server/pull/205) | Quest giver placed ([#204](https://github.com/tagban/xivlegacy-server/pull/204)), field hunt spawned ([#205](https://github.com/tagban/xivlegacy-server/pull/205)), offer to reward played in the client. |
| ✅ | A Well-Balanced Diet | Etc1g2 | 25 | [#203](https://github.com/tagban/xivlegacy-server/pull/203) | Offer to reward in the client; real EXP and the client table's gil/items are paid. |
| ✅ | Counting Sheep | Etc2i0 | 25 | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#204](https://github.com/tagban/xivlegacy-server/pull/204), [#205](https://github.com/tagban/xivlegacy-server/pull/205) | Quest giver placed ([#204](https://github.com/tagban/xivlegacy-server/pull/204)), field hunt spawned ([#205](https://github.com/tagban/xivlegacy-server/pull/205)), offer to reward played in the client. |
| ✅ | Fishing for Answers | Etc2l0 | 25 | [#203](https://github.com/tagban/xivlegacy-server/pull/203) | Offer to reward in the client; real EXP and the client table's gil/items are paid. |
| ✅ | Losing One's Thread | Etc2g5 | 25 | [#174](https://github.com/tagban/xivlegacy-server/pull/174) | Level 21-25 side quests. Fights and hand-ins passed in the client before [#174](https://github.com/tagban/xivlegacy-server/pull/174) merged. |
| ✅ | Ore for an Ore | Etc2u2 | 28 | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#204](https://github.com/tagban/xivlegacy-server/pull/204), [#205](https://github.com/tagban/xivlegacy-server/pull/205), [#211](https://github.com/tagban/xivlegacy-server/pull/211) | Offer and accept at Pahja Zhwan in the client; two Iron Coblyn kills in Nanawa Mines raise the counter 0 to 2 ([#211](https://github.com/tagban/xivlegacy-server/pull/211)). Turn-in replayed to the reward in the client on 2026-11-14. |
| ✅ | A Forbidden Love | Etc2g0 | 30 | [#203](https://github.com/tagban/xivlegacy-server/pull/203) | Offer to reward in the client; real EXP and the client table's gil/items are paid. |
| ✅ | Embarrassing Excerpts | Etc1g9 | 30 | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#205](https://github.com/tagban/xivlegacy-server/pull/205), [#210](https://github.com/tagban/xivlegacy-server/pull/210) | Mun-Tuy Cellars is filled and reachable from North Shroud ([#210](https://github.com/tagban/xivlegacy-server/pull/210)). Hunt counters tested in the client: Wandering Wight, Gnawing Gnats, Opo-opo. Turn-ins replayed to the reward in the client on 2026-11-14. |
| ✅ | Have You Seen My Son | Etc1l7 | 30 | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#205](https://github.com/tagban/xivlegacy-server/pull/205), [#211](https://github.com/tagban/xivlegacy-server/pull/211) | Nanawa and Copperbell Mines filled ([#211](https://github.com/tagban/xivlegacy-server/pull/211)). Hunt tested in the client: Bomb Embers, Cursed Eyes, Dapper Cadavers. Turn-ins replayed to the reward in the client on 2026-11-14. |
| ✅ | Say it with Wolf Tails | Etc1g8 | 30 | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#205](https://github.com/tagban/xivlegacy-server/pull/205), [#210](https://github.com/tagban/xivlegacy-server/pull/210) | Mun-Tuy Cellars is filled and reachable from North Shroud ([#210](https://github.com/tagban/xivlegacy-server/pull/210)). Hunt counters tested in the client: Wandering Wight, Gnawing Gnats, Opo-opo. Turn-ins replayed to the reward in the client on 2026-11-14. |
| ✅ | The Customer Comes First | Etc1u4 | 30 | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#205](https://github.com/tagban/xivlegacy-server/pull/205), [#212](https://github.com/tagban/xivlegacy-server/pull/212) | Mistbeard Cove and Cassiopeia Hollow filled ([#212](https://github.com/tagban/xivlegacy-server/pull/212)). Hunt tested in the client: Serpent Reavers (0 to 3), Stormcry crew (0 to 3). Turn-ins replayed to the reward in the client on 2026-11-14. |
| ✅ | The Penultimate Prank | Etc1g4 | 30 | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#204](https://github.com/tagban/xivlegacy-server/pull/204), [#205](https://github.com/tagban/xivlegacy-server/pull/205) | Quest giver placed ([#204](https://github.com/tagban/xivlegacy-server/pull/204)), field hunt spawned ([#205](https://github.com/tagban/xivlegacy-server/pull/205)), offer to reward played in the client. |
| ✅ | To Deskunk A Beer | Etc2g4 | 31 | [#175](https://github.com/tagban/xivlegacy-server/pull/175) | Level 31-36 side quests. Fights and hand-ins passed in the client before [#175](https://github.com/tagban/xivlegacy-server/pull/175) merged. |
| ✅ | Freedom Isn't Free | Etc2u1 | 32 | [#203](https://github.com/tagban/xivlegacy-server/pull/203) | Offer to reward in the client; real EXP and the client table's gil/items are paid. |
| ✅ | Clasping to Hope | Etc1u7 | 34 | [#175](https://github.com/tagban/xivlegacy-server/pull/175) | Level 31-36 side quests. Fights and hand-ins passed in the client before [#175](https://github.com/tagban/xivlegacy-server/pull/175) merged. |
| ✅ | A Knock in the Night | Etc1u0 | 35 | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#205](https://github.com/tagban/xivlegacy-server/pull/205), [#211](https://github.com/tagban/xivlegacy-server/pull/211) | Nanawa and Copperbell Mines filled ([#211](https://github.com/tagban/xivlegacy-server/pull/211)). Hunt tested in the client: Bomb Embers, Cursed Eyes, Dapper Cadavers. Turn-ins replayed to the reward in the client on 2026-11-14. |
| ✅ | The Ultimate Prank | Etc1g6 | 35 | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#205](https://github.com/tagban/xivlegacy-server/pull/205), [#210](https://github.com/tagban/xivlegacy-server/pull/210) | Mun-Tuy Cellars is filled and reachable from North Shroud ([#210](https://github.com/tagban/xivlegacy-server/pull/210)). Hunt counters tested in the client: Wandering Wight, Gnawing Gnats, Opo-opo. Turn-ins replayed to the reward in the client on 2026-11-14. |
| ✅ | Traumaturgy | Etc1u8 | 36 | [#175](https://github.com/tagban/xivlegacy-server/pull/175) | Level 31-36 side quests. Fights and hand-ins passed in the client before [#175](https://github.com/tagban/xivlegacy-server/pull/175) merged. |
| ✅ | Last Respects | Etc2g1 | 40 | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#204](https://github.com/tagban/xivlegacy-server/pull/204), [#205](https://github.com/tagban/xivlegacy-server/pull/205) | Quest giver placed ([#204](https://github.com/tagban/xivlegacy-server/pull/204)), field hunt spawned ([#205](https://github.com/tagban/xivlegacy-server/pull/205)), offer to reward played in the client. |
| ✅ | A Light in the Dark | Etc200 | 45 | [#176](https://github.com/tagban/xivlegacy-server/pull/176), [#303](https://github.com/tagban/xivlegacy-server/pull/303) | Played end to end in the client with its 3,500 EXP reward, including the Cutter's Cry steps ([#303](https://github.com/tagban/xivlegacy-server/pull/303)): the tomb sits by the Chimera's chamber, and leaving from it no longer stops NPC talk. |
| ✅ | Blood Price | Etc2i2 | 45 | [#263](https://github.com/tagban/xivlegacy-server/pull/263) | Blood Price: Gwyr-Aen near Foxe at Owl's Nest, night ambush and duty, played in the client ([#263](https://github.com/tagban/xivlegacy-server/pull/263)). |
| ✅ | Dressed to Be Killed | Etc1u2 | 45 | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#205](https://github.com/tagban/xivlegacy-server/pull/205), [#211](https://github.com/tagban/xivlegacy-server/pull/211) | Nanawa and Copperbell Mines filled ([#211](https://github.com/tagban/xivlegacy-server/pull/211)). Hunt tested in the client: Bomb Embers, Cursed Eyes, Dapper Cadavers. Turn-ins replayed to the reward in the client on 2026-11-14. |
| ✅ | Monster of Maw Most Massive | Etc3u9 | 45 | [#203](https://github.com/tagban/xivlegacy-server/pull/203) | Offer to reward in the client; real EXP and the client table's gil/items are paid. |
| ✅ | Revenge on the Reavers | Etc1l3 | 45 | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#205](https://github.com/tagban/xivlegacy-server/pull/205), [#212](https://github.com/tagban/xivlegacy-server/pull/212) | Mistbeard Cove and Cassiopeia Hollow filled ([#212](https://github.com/tagban/xivlegacy-server/pull/212)). Hunt tested in the client: Serpent Reavers (0 to 3), Stormcry crew (0 to 3). Turn-ins replayed to the reward in the client on 2026-11-14. |
| ✅ | What Glitters Always Isn't Gold | Etc201 | 45 | [#266](https://github.com/tagban/xivlegacy-server/pull/266) | Played start to finish in the client with rewards ([#266](https://github.com/tagban/xivlegacy-server/pull/266)). |
| ✅ | Carving a Name | Etc2l5 | 47 | [#176](https://github.com/tagban/xivlegacy-server/pull/176) | Level 45-47 side quests. Fights and hand-ins passed in the client before [#176](https://github.com/tagban/xivlegacy-server/pull/176) merged. Some spots are estimates (strongbox, entry and resting-place spots; quest markers unprobed). |
| ⬜ | Forging the Spirit | Etc102 | 18 |  | No script. |
| ⬜ | Joining the Spirit | Etc103 | 18 |  | No script. |
| ⬜ | Waking the Spirit | Etc104 | 18 |  | No script. |
| ⬜ | Living on a Prayer | Etc304 | 45 |  | No script. |
| ⬜ | A Relic Reborn | Etc106 | 50 |  | No script. |

## Wld

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Trading Tongueflaps | Wld0l1 | 5 | [#257](https://github.com/tagban/xivlegacy-server/pull/257) | Limsa side quests played offer to reward in the client ([#257](https://github.com/tagban/xivlegacy-server/pull/257)). Fixes: Etc1l8 informants answer /psych, Etc5l0 is offered (quest chain order, lowest id first), Wld0l2's Daca Jinjahl branch no longer wedges. |
| ✅ | Hearing Confession | Wld0g2 | 10 | [#266](https://github.com/tagban/xivlegacy-server/pull/266) | Played start to finish in the client with rewards ([#266](https://github.com/tagban/xivlegacy-server/pull/266)). |
| ✅ | In the Name of Science | Wld0g1 | 10 | [#259](https://github.com/tagban/xivlegacy-server/pull/259) | Gridania and Ul'dah side quests played offer to reward in the client ([#259](https://github.com/tagban/xivlegacy-server/pull/259)); !talkto can now start an offered quest. |
| ✅ | Letting Out Orion's Belt | Wld0l2 | 10 | [#257](https://github.com/tagban/xivlegacy-server/pull/257) | Limsa side quests played offer to reward in the client ([#257](https://github.com/tagban/xivlegacy-server/pull/257)). Fixes: Etc1l8 informants answer /psych, Etc5l0 is offered (quest chain order, lowest id first), Wld0l2's Daca Jinjahl branch no longer wedges. |
| ✅ | Of Archons and Muses | Wld0u1 | 10 | [#259](https://github.com/tagban/xivlegacy-server/pull/259) | Gridania and Ul'dah side quests played offer to reward in the client ([#259](https://github.com/tagban/xivlegacy-server/pull/259)); !talkto can now start an offered quest. |
| ✅ | Spores on the Brain | Wld0g4 | 11 | [#266](https://github.com/tagban/xivlegacy-server/pull/266) | Played start to finish in the client with rewards ([#266](https://github.com/tagban/xivlegacy-server/pull/266)). |
| ✅ | A Bitter Oil to Swallow | Wld0g3 | 17 | [#266](https://github.com/tagban/xivlegacy-server/pull/266) | Played start to finish in the client with rewards ([#266](https://github.com/tagban/xivlegacy-server/pull/266)). |
| ✅ | Secrets Unearthed | Wld0u3 | 17 | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#209](https://github.com/tagban/xivlegacy-server/pull/209) | Secrets Unearthed: Mumukiya offer, Abelard, Mumukiya reward (500 EXP, Leather Mitts) in the client. |
| ✅ | Sour Grapes | Wld0l3 | 17 | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#209](https://github.com/tagban/xivlegacy-server/pull/209) | Sour Grapes: Syzfrusk offer, Lolojo, Syzfrusk reward (500 EXP, Leather Pot Helm) in the client. |
| ✅ | Sanguine Studies | Wld0u2 | 27 | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#204](https://github.com/tagban/xivlegacy-server/pull/204), [#205](https://github.com/tagban/xivlegacy-server/pull/205) | Quest giver placed ([#204](https://github.com/tagban/xivlegacy-server/pull/204)), field hunt spawned ([#205](https://github.com/tagban/xivlegacy-server/pull/205)), offer to reward played in the client. |
| ✅ | Rustproof | Wld0u4 | 28 | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#204](https://github.com/tagban/xivlegacy-server/pull/204), [#205](https://github.com/tagban/xivlegacy-server/pull/205) | Quest giver placed ([#204](https://github.com/tagban/xivlegacy-server/pull/204)), field hunt spawned ([#205](https://github.com/tagban/xivlegacy-server/pull/205)), offer to reward played in the client. |
| ✅ | Sniffing Out a Profit | Wld0l4 | 37 | [#203](https://github.com/tagban/xivlegacy-server/pull/203), [#204](https://github.com/tagban/xivlegacy-server/pull/204), [#206](https://github.com/tagban/xivlegacy-server/pull/206) | Offer, Faine and reward (2,500 EXP, 2 Grade 4 Dark Matter) in the client; needs [#206](https://github.com/tagban/xivlegacy-server/pull/206)'s HasQuest fix. |

## Spl

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Gone with the Snow | Spl0i4 | 1 | [#268](https://github.com/tagban/xivlegacy-server/pull/268) | Starlight Celebration, behind the seasonal switch (!event starlight on); both quests played to completion in the client ([#268](https://github.com/tagban/xivlegacy-server/pull/268)). /snowball and the title are gaps (STUCK.md). |
| ✅ | Impish Impositions | Spl0i2 | 1 | [#277](https://github.com/tagban/xivlegacy-server/pull/277) | All Saints' Wake, behind the seasonal switch: runner, pumpkin-head cookie trade and imp riddles played in the client in Limsa ([#277](https://github.com/tagban/xivlegacy-server/pull/277)). Gridania/Ul'dah runners, the other eight imps and a real dusk/dawn change not seen in the client. |
| ✅ | Winter Is Not Coming | Spl0i3 | 1 | [#268](https://github.com/tagban/xivlegacy-server/pull/268) | Starlight Celebration, behind the seasonal switch (!event starlight on); both quests played to completion in the client ([#268](https://github.com/tagban/xivlegacy-server/pull/268)). /snowball and the title are gaps (STUCK.md). |
| 🔧 | The Dreamer's Dilemma (Gridania) | Spl0g2 | 5 | [#299](https://github.com/tagban/xivlegacy-server/pull/299), [#306](https://github.com/tagban/xivlegacy-server/pull/306) | Hatching-tide 2011: played in the client in all three cities ([#299](https://github.com/tagban/xivlegacy-server/pull/299)). [#299](https://github.com/tagban/xivlegacy-server/pull/299) landed on a feature branch, not develop; [#306](https://github.com/tagban/xivlegacy-server/pull/306) carries it over (waiting on the merge). |
| 🔧 | The Dreamer's Dilemma (Limsa Lominsa) | Spl0l2 | 5 | [#299](https://github.com/tagban/xivlegacy-server/pull/299), [#306](https://github.com/tagban/xivlegacy-server/pull/306) | Hatching-tide 2011: played in the client in all three cities ([#299](https://github.com/tagban/xivlegacy-server/pull/299)). [#299](https://github.com/tagban/xivlegacy-server/pull/299) landed on a feature branch, not develop; [#306](https://github.com/tagban/xivlegacy-server/pull/306) carries it over (waiting on the merge). |
| 🔧 | The Dreamer's Dilemma (Ul'dah) | Spl0u2 | 5 | [#299](https://github.com/tagban/xivlegacy-server/pull/299), [#306](https://github.com/tagban/xivlegacy-server/pull/306) | Hatching-tide 2011: played in the client in all three cities ([#299](https://github.com/tagban/xivlegacy-server/pull/299)). [#299](https://github.com/tagban/xivlegacy-server/pull/299) landed on a feature branch, not develop; [#306](https://github.com/tagban/xivlegacy-server/pull/306) carries it over (waiting on the merge). |
| 🔧 | The Dreamer's Gospel (Gridania) | Spl0g1 | 5 | [#299](https://github.com/tagban/xivlegacy-server/pull/299), [#306](https://github.com/tagban/xivlegacy-server/pull/306) | Hatching-tide 2011: played in the client in all three cities ([#299](https://github.com/tagban/xivlegacy-server/pull/299)). [#299](https://github.com/tagban/xivlegacy-server/pull/299) landed on a feature branch, not develop; [#306](https://github.com/tagban/xivlegacy-server/pull/306) carries it over (waiting on the merge). |
| 🔧 | The Dreamer's Gospel (Limsa Lominsa) | Spl0l1 | 5 | [#299](https://github.com/tagban/xivlegacy-server/pull/299), [#306](https://github.com/tagban/xivlegacy-server/pull/306) | Hatching-tide 2011: played in the client in all three cities ([#299](https://github.com/tagban/xivlegacy-server/pull/299)). [#299](https://github.com/tagban/xivlegacy-server/pull/299) landed on a feature branch, not develop; [#306](https://github.com/tagban/xivlegacy-server/pull/306) carries it over (waiting on the merge). |
| 🔧 | The Dreamer's Gospel (Ul'dah) | Spl0u1 | 5 | [#299](https://github.com/tagban/xivlegacy-server/pull/299), [#306](https://github.com/tagban/xivlegacy-server/pull/306) | Hatching-tide 2011: played in the client in all three cities ([#299](https://github.com/tagban/xivlegacy-server/pull/299)). [#299](https://github.com/tagban/xivlegacy-server/pull/299) landed on a feature branch, not develop; [#306](https://github.com/tagban/xivlegacy-server/pull/306) carries it over (waiting on the merge). |
| ⬜ | Bombard Backlash | Spl102 | 1 |  | Seasonal (Moonfire Faire bomb dance); not built. Seasonal events are outside the 100% count. |
| ⬜ | Scrambled Eggs | Spl101 | 1 |  | Seasonal (Hatching-tide egg hunt); not built. Seasonal events are outside the 100% count. |
| ⬜ | The Heat Is On | Spl0i1 | 1 |  | Seasonal (Moonfire Faire); not built. Seasonal events are outside the 100% count. |

## Warrior

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Pride and Duty (Will Take You from the Mountain) | War0j1 | 30 | [#224](https://github.com/tagban/xivlegacy-server/pull/224), [#249](https://github.com/tagban/xivlegacy-server/pull/249), [#286](https://github.com/tagban/xivlegacy-server/pull/286) | Warrior job quests: every one played offer to completion in the client on 2026-11-09 (job quests session), duties and armor pushes included. [#286](https://github.com/tagban/xivlegacy-server/pull/286) makes the soul crystal slot appear in the gear window, so the job can be taken up and dropped there (client-tested). |
| ✅ | Embracing the Beast | War0j2 | 35 | [#224](https://github.com/tagban/xivlegacy-server/pull/224), [#249](https://github.com/tagban/xivlegacy-server/pull/249), [#286](https://github.com/tagban/xivlegacy-server/pull/286) | Warrior job quests: every one played offer to completion in the client on 2026-11-09 (job quests session), duties and armor pushes included. [#286](https://github.com/tagban/xivlegacy-server/pull/286) makes the soul crystal slot appear in the gear window, so the job can be taken up and dropped there (client-tested). |
| ✅ | Curious Gorge Goes to the Bazaar | War0j3 | 40 | [#224](https://github.com/tagban/xivlegacy-server/pull/224), [#249](https://github.com/tagban/xivlegacy-server/pull/249), [#286](https://github.com/tagban/xivlegacy-server/pull/286) | Warrior job quests: every one played offer to completion in the client on 2026-11-09 (job quests session), duties and armor pushes included. [#286](https://github.com/tagban/xivlegacy-server/pull/286) makes the soul crystal slot appear in the gear window, so the job can be taken up and dropped there (client-tested). |
| ✅ | Looking the Part | War0j4 | 45 | [#224](https://github.com/tagban/xivlegacy-server/pull/224), [#249](https://github.com/tagban/xivlegacy-server/pull/249), [#286](https://github.com/tagban/xivlegacy-server/pull/286) | Warrior job quests: every one played offer to completion in the client on 2026-11-09 (job quests session), duties and armor pushes included. [#286](https://github.com/tagban/xivlegacy-server/pull/286) makes the soul crystal slot appear in the gear window, so the job can be taken up and dropped there (client-tested). |
| ✅ | Proof is in the Pudding | War0j5 | 45 | [#224](https://github.com/tagban/xivlegacy-server/pull/224), [#249](https://github.com/tagban/xivlegacy-server/pull/249), [#286](https://github.com/tagban/xivlegacy-server/pull/286) | Warrior job quests: every one played offer to completion in the client on 2026-11-09 (job quests session), duties and armor pushes included. [#286](https://github.com/tagban/xivlegacy-server/pull/286) makes the soul crystal slot appear in the gear window, so the job can be taken up and dropped there (client-tested). |
| ✅ | How to Quit You | War0j6 | 50 | [#224](https://github.com/tagban/xivlegacy-server/pull/224), [#249](https://github.com/tagban/xivlegacy-server/pull/249), [#286](https://github.com/tagban/xivlegacy-server/pull/286) | Warrior job quests: every one played offer to completion in the client on 2026-11-09 (job quests session), duties and armor pushes included. [#286](https://github.com/tagban/xivlegacy-server/pull/286) makes the soul crystal slot appear in the gear window, so the job can be taken up and dropped there (client-tested). |

## Monk

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Brother from Another Mother | Mnk0j1 | 30 | [#225](https://github.com/tagban/xivlegacy-server/pull/225), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Monk job quests: every one played offer to completion in the client on 2026-11-09/10 (job quests session), duties and garb pushes included. |
| ✅ | Insulted Intelligence | Mnk0j2 | 35 | [#225](https://github.com/tagban/xivlegacy-server/pull/225), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Monk job quests: every one played offer to completion in the client on 2026-11-09/10 (job quests session), duties and garb pushes included. |
| ✅ | The Pursuit of Power | Mnk0j3 | 40 | [#225](https://github.com/tagban/xivlegacy-server/pull/225), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Monk job quests: every one played offer to completion in the client on 2026-11-09/10 (job quests session), duties and garb pushes included. |
| ✅ | Five Easy Pieces | Mnk0j5 | 45 | [#225](https://github.com/tagban/xivlegacy-server/pull/225), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Monk job quests: every one played offer to completion in the client on 2026-11-09/10 (job quests session), duties and garb pushes included. |
| ✅ | Good Vibrations | Mnk0j4 | 45 | [#225](https://github.com/tagban/xivlegacy-server/pull/225), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Monk job quests: every one played offer to completion in the client on 2026-11-09/10 (job quests session), duties and garb pushes included. |
| ✅ | Return of the King...of Ruin | Mnk0j6 | 50 | [#225](https://github.com/tagban/xivlegacy-server/pull/225), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Monk job quests: every one played offer to completion in the client on 2026-11-09/10 (job quests session), duties and garb pushes included. |

## White Mage

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Seeds of Initiative | Whm0j1 | 30 | [#231](https://github.com/tagban/xivlegacy-server/pull/231), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | White Mage job quests: every one played offer to completion in the client (job quests session). [#249](https://github.com/tagban/xivlegacy-server/pull/249) retuned the bosses so a geared White Mage at the quest's level wins solo (Whm0j6 won in the client). |
| ✅ | When Sheep Attack | Whm0j2 | 35 | [#231](https://github.com/tagban/xivlegacy-server/pull/231), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | White Mage job quests: every one played offer to completion in the client (job quests session). [#249](https://github.com/tagban/xivlegacy-server/pull/249) retuned the bosses so a geared White Mage at the quest's level wins solo (Whm0j6 won in the client). |
| ✅ | Lost in Rage | Whm0j3 | 40 | [#231](https://github.com/tagban/xivlegacy-server/pull/231), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | White Mage job quests: every one played offer to completion in the client (job quests session). [#249](https://github.com/tagban/xivlegacy-server/pull/249) retuned the bosses so a geared White Mage at the quest's level wins solo (Whm0j6 won in the client). |
| ✅ | In Search of Succor | Whm0j5 | 45 | [#231](https://github.com/tagban/xivlegacy-server/pull/231), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | White Mage job quests: every one played offer to completion in the client (job quests session). [#249](https://github.com/tagban/xivlegacy-server/pull/249) retuned the bosses so a geared White Mage at the quest's level wins solo (Whm0j6 won in the client). |
| ✅ | The Wheel of Disaster | Whm0j4 | 45 | [#231](https://github.com/tagban/xivlegacy-server/pull/231), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | White Mage job quests: every one played offer to completion in the client (job quests session). [#249](https://github.com/tagban/xivlegacy-server/pull/249) retuned the bosses so a geared White Mage at the quest's level wins solo (Whm0j6 won in the client). |
| ✅ | The Chorus of Cataclysm | Whm0j6 | 50 | [#231](https://github.com/tagban/xivlegacy-server/pull/231), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | White Mage job quests: every one played offer to completion in the client (job quests session). [#249](https://github.com/tagban/xivlegacy-server/pull/249) retuned the bosses so a geared White Mage at the quest's level wins solo (Whm0j6 won in the client). |

## Black Mage

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Hearing Voices | Blm0j1 | 30 | [#236](https://github.com/tagban/xivlegacy-server/pull/236), [#250](https://github.com/tagban/xivlegacy-server/pull/250), [#285](https://github.com/tagban/xivlegacy-server/pull/285) | Black Mage job quests: every one played offer to completion in the client (job quests session). [#250](https://github.com/tagban/xivlegacy-server/pull/250) credits a duty win only to its own quest. [#285](https://github.com/tagban/xivlegacy-server/pull/285): the Sacrarium contact is Lalai (her own class), and her nameplate and dialogue read Lalai in the client; Ququruka appears only in the client's cutscenes. |
| ✅ | A Time to Kill | Blm0j2 | 35 | [#236](https://github.com/tagban/xivlegacy-server/pull/236), [#250](https://github.com/tagban/xivlegacy-server/pull/250), [#285](https://github.com/tagban/xivlegacy-server/pull/285) | Black Mage job quests: every one played offer to completion in the client (job quests session). [#250](https://github.com/tagban/xivlegacy-server/pull/250) credits a duty win only to its own quest. [#285](https://github.com/tagban/xivlegacy-server/pull/285): the Sacrarium contact is Lalai (her own class), and her nameplate and dialogue read Lalai in the client; Ququruka appears only in the client's cutscenes. |
| ✅ | International Relations | Blm0j3 | 40 | [#236](https://github.com/tagban/xivlegacy-server/pull/236), [#250](https://github.com/tagban/xivlegacy-server/pull/250), [#285](https://github.com/tagban/xivlegacy-server/pull/285) | Black Mage job quests: every one played offer to completion in the client (job quests session). [#250](https://github.com/tagban/xivlegacy-server/pull/250) credits a duty win only to its own quest. [#285](https://github.com/tagban/xivlegacy-server/pull/285): the Sacrarium contact is Lalai (her own class), and her nameplate and dialogue read Lalai in the client; Ququruka appears only in the client's cutscenes. |
| ✅ | Gearing Up | Blm0j5 | 45 | [#236](https://github.com/tagban/xivlegacy-server/pull/236), [#250](https://github.com/tagban/xivlegacy-server/pull/250), [#285](https://github.com/tagban/xivlegacy-server/pull/285) | Black Mage job quests: every one played offer to completion in the client (job quests session). [#250](https://github.com/tagban/xivlegacy-server/pull/250) credits a duty win only to its own quest. [#285](https://github.com/tagban/xivlegacy-server/pull/285): the Sacrarium contact is Lalai (her own class), and her nameplate and dialogue read Lalai in the client; Ququruka appears only in the client's cutscenes. |
| ✅ | The Voidgate Breathes Gloomy | Blm0j4 | 45 | [#236](https://github.com/tagban/xivlegacy-server/pull/236), [#250](https://github.com/tagban/xivlegacy-server/pull/250), [#285](https://github.com/tagban/xivlegacy-server/pull/285) | Black Mage job quests: every one played offer to completion in the client (job quests session). [#250](https://github.com/tagban/xivlegacy-server/pull/250) credits a duty win only to its own quest. [#285](https://github.com/tagban/xivlegacy-server/pull/285): the Sacrarium contact is Lalai (her own class), and her nameplate and dialogue read Lalai in the client; Ququruka appears only in the client's cutscenes. |
| ✅ | Always Bet on Black | Blm0j6 | 50 | [#236](https://github.com/tagban/xivlegacy-server/pull/236), [#250](https://github.com/tagban/xivlegacy-server/pull/250), [#285](https://github.com/tagban/xivlegacy-server/pull/285) | Black Mage job quests: every one played offer to completion in the client (job quests session). [#250](https://github.com/tagban/xivlegacy-server/pull/250) credits a duty win only to its own quest. [#285](https://github.com/tagban/xivlegacy-server/pull/285): the Sacrarium contact is Lalai (her own class), and her nameplate and dialogue read Lalai in the client; Ququruka appears only in the client's cutscenes. |

## Paladin

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Paladin's Pledge | Pld0j1 | 30 | [#238](https://github.com/tagban/xivlegacy-server/pull/238), [#248](https://github.com/tagban/xivlegacy-server/pull/248), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Paladin job quests: every one played in the client. [#248](https://github.com/tagban/xivlegacy-server/pull/248) moved Jenlyns onto the Gold Court floor, where she is seen and targeted (Pld0j1 replayed in the client). |
| ✅ | Honor Lost | Pld0j2 | 35 | [#238](https://github.com/tagban/xivlegacy-server/pull/238), [#248](https://github.com/tagban/xivlegacy-server/pull/248), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Paladin job quests: every one played in the client. [#248](https://github.com/tagban/xivlegacy-server/pull/248) moved Jenlyns onto the Gold Court floor, where she is seen and targeted (Pld0j1 replayed in the client). |
| ✅ | Power Struggles | Pld0j3 | 40 | [#238](https://github.com/tagban/xivlegacy-server/pull/238), [#248](https://github.com/tagban/xivlegacy-server/pull/248), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Paladin job quests: every one played in the client. [#248](https://github.com/tagban/xivlegacy-server/pull/248) moved Jenlyns onto the Gold Court floor, where she is seen and targeted (Pld0j1 replayed in the client). |
| ✅ | Parley on High Ground | Pld0j5 | 45 | [#238](https://github.com/tagban/xivlegacy-server/pull/238), [#248](https://github.com/tagban/xivlegacy-server/pull/248), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Paladin job quests: every one played in the client. [#248](https://github.com/tagban/xivlegacy-server/pull/248) moved Jenlyns onto the Gold Court floor, where she is seen and targeted (Pld0j1 replayed in the client). |
| ✅ | Poisoned Hearts | Pld0j4 | 45 | [#238](https://github.com/tagban/xivlegacy-server/pull/238), [#248](https://github.com/tagban/xivlegacy-server/pull/248), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Paladin job quests: every one played in the client. [#248](https://github.com/tagban/xivlegacy-server/pull/248) moved Jenlyns onto the Gold Court floor, where she is seen and targeted (Pld0j1 replayed in the client). |
| ✅ | Keeping the Oath | Pld0j6 | 50 | [#238](https://github.com/tagban/xivlegacy-server/pull/238), [#248](https://github.com/tagban/xivlegacy-server/pull/248), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Paladin job quests: every one played in the client. [#248](https://github.com/tagban/xivlegacy-server/pull/248) moved Jenlyns onto the Gold Court floor, where she is seen and targeted (Pld0j1 replayed in the client). |

## Bard

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | A Song of Bards and Bowmen | Brd0j1 | 30 | [#240](https://github.com/tagban/xivlegacy-server/pull/240), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Bard job quests: every one played offer to completion in the client (job quests session). [#249](https://github.com/tagban/xivlegacy-server/pull/249) set the bosses so a geared Bard wins solo; Brd0j4 and Brd0j6 won in the client. |
| ✅ | The Archer's Anthem | Brd0j2 | 35 | [#240](https://github.com/tagban/xivlegacy-server/pull/240), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Bard job quests: every one played offer to completion in the client (job quests session). [#249](https://github.com/tagban/xivlegacy-server/pull/249) set the bosses so a geared Bard wins solo; Brd0j4 and Brd0j6 won in the client. |
| ✅ | Bard's-Eye View | Brd0j3 | 40 | [#240](https://github.com/tagban/xivlegacy-server/pull/240), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Bard job quests: every one played offer to completion in the client (job quests session). [#249](https://github.com/tagban/xivlegacy-server/pull/249) set the bosses so a geared Bard wins solo; Brd0j4 and Brd0j6 won in the client. |
| ✅ | Doing It the Bard Way | Brd0j4 | 45 | [#240](https://github.com/tagban/xivlegacy-server/pull/240), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Bard job quests: every one played offer to completion in the client (job quests session). [#249](https://github.com/tagban/xivlegacy-server/pull/249) set the bosses so a geared Bard wins solo; Brd0j4 and Brd0j6 won in the client. |
| ✅ | Pieces of the Past | Brd0j5 | 45 | [#240](https://github.com/tagban/xivlegacy-server/pull/240), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Bard job quests: every one played offer to completion in the client (job quests session). [#249](https://github.com/tagban/xivlegacy-server/pull/249) set the bosses so a geared Bard wins solo; Brd0j4 and Brd0j6 won in the client. |
| ✅ | Requiem for the Fallen | Brd0j6 | 50 | [#240](https://github.com/tagban/xivlegacy-server/pull/240), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Bard job quests: every one played offer to completion in the client (job quests session). [#249](https://github.com/tagban/xivlegacy-server/pull/249) set the bosses so a geared Bard wins solo; Brd0j4 and Brd0j6 won in the client. |

## Dragoon

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Eye of the Dragon | Drg0j1 | 30 | [#247](https://github.com/tagban/xivlegacy-server/pull/247), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Dragoon job quests: every one played offer to completion in the client (job quests session). Drg0j6 won in the client at the [#249](https://github.com/tagban/xivlegacy-server/pull/249) HP. A test client once exited at a duty defeat; the stability session is replaying it (STUCK.md). |
| ✅ | Lance of Fury | Drg0j2 | 35 | [#247](https://github.com/tagban/xivlegacy-server/pull/247), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Dragoon job quests: every one played offer to completion in the client (job quests session). Drg0j6 won in the client at the [#249](https://github.com/tagban/xivlegacy-server/pull/249) HP. A test client once exited at a duty defeat; the stability session is replaying it (STUCK.md). |
| ✅ | Unfading Scars | Drg0j3 | 40 | [#247](https://github.com/tagban/xivlegacy-server/pull/247), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Dragoon job quests: every one played offer to completion in the client (job quests session). Drg0j6 won in the client at the [#249](https://github.com/tagban/xivlegacy-server/pull/249) HP. A test client once exited at a duty defeat; the stability session is replaying it (STUCK.md). |
| ✅ | Double Dragoon | Drg0j4 | 45 | [#247](https://github.com/tagban/xivlegacy-server/pull/247), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Dragoon job quests: every one played offer to completion in the client (job quests session). Drg0j6 won in the client at the [#249](https://github.com/tagban/xivlegacy-server/pull/249) HP. A test client once exited at a duty defeat; the stability session is replaying it (STUCK.md). |
| ✅ | Fatal Seduction | Drg0j5 | 45 | [#247](https://github.com/tagban/xivlegacy-server/pull/247), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Dragoon job quests: every one played offer to completion in the client (job quests session). Drg0j6 won in the client at the [#249](https://github.com/tagban/xivlegacy-server/pull/249) HP. A test client once exited at a duty defeat; the stability session is replaying it (STUCK.md). |
| ✅ | Into the Dragon's Maw | Drg0j6 | 50 | [#247](https://github.com/tagban/xivlegacy-server/pull/247), [#249](https://github.com/tagban/xivlegacy-server/pull/249) | Dragoon job quests: every one played offer to completion in the client (job quests session). Drg0j6 won in the client at the [#249](https://github.com/tagban/xivlegacy-server/pull/249) HP. A test client once exited at a duty defeat; the stability session is replaying it (STUCK.md). |

## Grand Company

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Adder's Nest Egg | Com0g3 | 22 | [#44](https://github.com/tagban/xivlegacy-server/pull/44) | All three companies, real clicks: Recruit, 250 seals, quartermaster briefing. |
| ✅ | Arms Race | Com0u4 | 22 | [#49](https://github.com/tagban/xivlegacy-server/pull/49) | Duty, three dealers, turn-in with reward window. |
| ✅ | Breaking the Seals | Com0g1 | 22 | [#43](https://github.com/tagban/xivlegacy-server/pull/43) | Offer clicked; later steps via !talkto; duty cleared with !kill all. Ended in JoinGC. |
| ✅ | Burning a Hole in One's Pocket | Com0u3 | 22 | [#44](https://github.com/tagban/xivlegacy-server/pull/44) | All three companies, real clicks: Recruit, 250 seals, quartermaster briefing. |
| ✅ | Career Opportunities | Com0u1 | 22 | [#43](https://github.com/tagban/xivlegacy-server/pull/43) | Offer clicked; later steps via !talkto; duty cleared with !kill all. Ended in JoinGC. |
| ✅ | Engineering Victory | Com0l4 | 22 | [#45](https://github.com/tagban/xivlegacy-server/pull/45) | Accept clicked, later steps via !talkto, fights cleared with !kill all. Key item and seal rewards applied. |
| ✅ | Kindling a Flame | Com0u2 | 22 | [#44](https://github.com/tagban/xivlegacy-server/pull/44) | All three companies, real clicks: Recruit, 250 seals, quartermaster briefing. |
| ✅ | Seals for the Whorl | Com0l3 | 22 | [#44](https://github.com/tagban/xivlegacy-server/pull/44) | All three companies, real clicks: Recruit, 250 seals, quartermaster briefing. |
| ✅ | Testing the Waters | Com0l2 | 22 | [#44](https://github.com/tagban/xivlegacy-server/pull/44) | All three companies, real clicks: Recruit, 250 seals, quartermaster briefing. |
| ✅ | The Mail Must Get Through | Com0g4 | 22 | [#45](https://github.com/tagban/xivlegacy-server/pull/45) | Accept clicked, later steps via !talkto, fights cleared with !kill all. Key item and seal rewards applied. |
| ✅ | The Price of Integrity | Com0l1 | 22 | [#43](https://github.com/tagban/xivlegacy-server/pull/43) | Maelstrom run with real clicks through induction. |
| ✅ | Why Did It Have to Be Snakes | Com0g2 | 22 | [#44](https://github.com/tagban/xivlegacy-server/pull/44) | All three companies, real clicks: Recruit, 250 seals, quartermaster briefing. |
| ✅ | An Officer and a Wise Man | Com0l5 | 25 | [#50](https://github.com/tagban/xivlegacy-server/pull/50), [#51](https://github.com/tagban/xivlegacy-server/pull/51), [#52](https://github.com/tagban/xivlegacy-server/pull/52) | Whole quest end to end incl. a relog; reward window shows EXP and seals. |
| ✅ | Appetite for Destruction | Com0g6 | 25 | [#56](https://github.com/tagban/xivlegacy-server/pull/56) | Whole chain to Cid's reward; placements checked. |
| ✅ | Burning Man | Com0u5 | 25 | [#54](https://github.com/tagban/xivlegacy-server/pull/54) | Whole quest end to end; reward window and completion. |
| ✅ | By Fire Reborn | Com0u7 | 25 | [#44](https://github.com/tagban/xivlegacy-server/pull/44), [#58](https://github.com/tagban/xivlegacy-server/pull/58) | Oath to Private Third Class, all three companies. [#58](https://github.com/tagban/xivlegacy-server/pull/58): oath now follows the sixth mission (tested for Ul'dah). |
| ✅ | Ceruleum Shock | Com0l6 | 25 | [#55](https://github.com/tagban/xivlegacy-server/pull/55) | Whole chain to Cid's reward; placements checked. |
| ✅ | Imperial Devices (Gridania) | Com5g0 | 25 | [#60](https://github.com/tagban/xivlegacy-server/pull/60) | End to end. Refusal path and party size not checked. |
| ✅ | Imperial Devices (Limsa Lominsa) | Com5l0 | 25 | [#61](https://github.com/tagban/xivlegacy-server/pull/61) | End to end. |
| ✅ | Imperial Devices (Ul'dah) | Com5u0 | 25 | [#59](https://github.com/tagban/xivlegacy-server/pull/59) | Start to finish, key items added and removed. |
| ✅ | Know Your Enemy | Com0u6 | 25 | [#57](https://github.com/tagban/xivlegacy-server/pull/57) | Start to finish; 1,541 EXP and 300 seals. |
| ✅ | Serenity, Purity, Sanctity | Com0g7 | 25 | [#44](https://github.com/tagban/xivlegacy-server/pull/44), [#58](https://github.com/tagban/xivlegacy-server/pull/58) | Oath to Private Third Class, all three companies. [#58](https://github.com/tagban/xivlegacy-server/pull/58): oath now follows the sixth mission (tested for Ul'dah). |
| ✅ | Their Finest Hour | Com0g5 | 25 | [#53](https://github.com/tagban/xivlegacy-server/pull/53) | Whole quest end to end; reward window and completion. |
| ✅ | Till Sea Swallows All | Com0l7 | 25 | [#44](https://github.com/tagban/xivlegacy-server/pull/44), [#58](https://github.com/tagban/xivlegacy-server/pull/58) | Oath to Private Third Class, all three companies. [#58](https://github.com/tagban/xivlegacy-server/pull/58): oath now follows the sixth mission (tested for Ul'dah). |
| ✅ | Into the Dark (Gridania) | Com5g1 | 45 | [#63](https://github.com/tagban/xivlegacy-server/pull/63) | Darkhold run to Fulke's reward. Five Owl's Nest knights' flavor lines not done. |
| ✅ | Into the Dark (Limsa Lominsa) | Com5l1 | 45 | [#64](https://github.com/tagban/xivlegacy-server/pull/64) | Darkhold run to Guincum's reward. |
| ✅ | Into the Dark (Ul'dah) | Com5u1 | 45 | [#62](https://github.com/tagban/xivlegacy-server/pull/62) | Darkhold run to Aubrey's reward. |

## Gcl

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Saving the Stead Instead | Gcl302 | 25 | [#83](https://github.com/tagban/xivlegacy-server/pull/83) | Duty, kill, turn-in; 1,541 EXP. |
| ✅ | The Cove | Gcl301 | 25 | [#81](https://github.com/tagban/xivlegacy-server/pull/81) | Six kills, turn-in; anti-venom is flavor only. |
| ✅ | It Kills with Fire (Limsa Lominsa) | Gcl101 | 30 | [#65](https://github.com/tagban/xivlegacy-server/pull/65) | Full run as Maelstrom incl. Ifrit in the Bowl of Embers. |
| ✅ | Alive | Gcl102 | 40 | [#66](https://github.com/tagban/xivlegacy-server/pull/66) | Whole quest end to end. |
| ✅ | It's a Piece of Cake to Bake a Poison Cake | Gcl303 | 40 | [#84](https://github.com/tagban/xivlegacy-server/pull/84) | Duty, talks, turn-in. |
| ✅ | Deus ex Machina | Gcl103 | 45 | [#69](https://github.com/tagban/xivlegacy-server/pull/69) | Offer to completion; fight cleared with !kill all. |
| ✅ | Don't Hate the Messenger (Limsa Lominsa) | Gcl105 | 45 | [#74](https://github.com/tagban/xivlegacy-server/pull/74) | Shared script; client-run for all three nations on develop cc8e66b. |
| ✅ | In for Garuda Wakening (Limsa Lominsa) | Gcl104 | 45 | [#72](https://github.com/tagban/xivlegacy-server/pull/72) | Shared script; client-run for all three nations on develop cc8e66b. |
| ✅ | Kobold and the Beautiful | Gcl304 | 45 | [#85](https://github.com/tagban/xivlegacy-server/pull/85) | Mine objects, exit, turn-in. |
| ✅ | The Weakest Link | Gcl701 | 45 | [#90](https://github.com/tagban/xivlegacy-server/pull/90) | All three nations: duty, War Merit 1000/1000, promotion to rank 21; abandon tested in Gridania. |
| ✅ | To Kill a Raven (Limsa Lominsa) | Gcl107 | 45 | [#76](https://github.com/tagban/xivlegacy-server/pull/76) | Shared script; client-run for all three nations on develop cc8e66b. |
| ✅ | United We Stand (Limsa Lominsa) | Gcl106 | 45 | [#75](https://github.com/tagban/xivlegacy-server/pull/75) | Shared script; client-run for all three nations on develop cc8e66b. |
| ✅ | Oil Crisis | Gcl305 | 50 | [#86](https://github.com/tagban/xivlegacy-server/pull/86) | Five kills, turn-in. |
| ✅ | Patrol, Interrupted | Gcl702 | 50 | [#82](https://github.com/tagban/xivlegacy-server/pull/82) | All three end to end on a separate local stack: promotion scene, 6,600 EXP, rank 31. |

## Gcg

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Eternal Recurrence | Gcg301 | 25 | [#87](https://github.com/tagban/xivlegacy-server/pull/87) | Kills, turn-in with reward. |
| ✅ | The Pen Is Mightier Than the Spear | Gcg302 | 25 | [#88](https://github.com/tagban/xivlegacy-server/pull/88) | Kill, sketch, turn-in with reward. |
| ✅ | It Kills with Fire (Gridania) | Gcg101 | 30 | [#65](https://github.com/tagban/xivlegacy-server/pull/65), [#73](https://github.com/tagban/xivlegacy-server/pull/73) | Client-run for Gridania and Ul'dah after [#73](https://github.com/tagban/xivlegacy-server/pull/73) on develop cc8e66b. |
| ✅ | Two Vans are Better than One | Gcg102 | 40 | [#67](https://github.com/tagban/xivlegacy-server/pull/67) | Every step SEQ_000 to completion. Fulke's accept and flavor talks not tested; player name shows GC rank in text (client). |
| ✅ | Woes of the Botanist | Gcg303 | 40 | [#89](https://github.com/tagban/xivlegacy-server/pull/89) | Kills, both field talks, turn-in. |
| ✅ | Don't Hate the Messenger (Gridania) | Gcg105 | 45 | [#74](https://github.com/tagban/xivlegacy-server/pull/74) | Shared script; client-run for all three nations on develop cc8e66b. |
| ✅ | Gone with the Wind | Gcg304 | 45 | [#91](https://github.com/tagban/xivlegacy-server/pull/91) | All three spots, turn-in. |
| ✅ | In for Garuda Wakening (Gridania) | Gcg104 | 45 | [#72](https://github.com/tagban/xivlegacy-server/pull/72) | Shared script; client-run for all three nations on develop cc8e66b. |
| ✅ | Shadow of the Raven | Gcg103 | 45 | [#70](https://github.com/tagban/xivlegacy-server/pull/70) | Offer to completion; fight cleared with !kill all. |
| ✅ | To Kill a Raven (Gridania) | Gcg107 | 45 | [#76](https://github.com/tagban/xivlegacy-server/pull/76) | Shared script; client-run for all three nations on develop cc8e66b. |
| ✅ | United We Stand (Gridania) | Gcg106 | 45 | [#75](https://github.com/tagban/xivlegacy-server/pull/75) | Shared script; client-run for all three nations on develop cc8e66b. |
| ✅ | You Don't Have the Rite | Gcg701 | 45 | [#90](https://github.com/tagban/xivlegacy-server/pull/90) | All three nations: duty, War Merit 1000/1000, promotion to rank 21; abandon tested in Gridania. |
| ✅ | A Taste for Death | Gcg305 | 50 | [#92](https://github.com/tagban/xivlegacy-server/pull/92) | Kills, lines, turn-in; 1,322 EXP. |
| ✅ | Cure for the Common Pox | Gcg702 | 50 | [#82](https://github.com/tagban/xivlegacy-server/pull/82) | All three end to end on a separate local stack: promotion scene, 6,600 EXP, rank 31. |

## Gcu

|  | Name | Code | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Different Strokes | Gcu302 | 25 | [#78](https://github.com/tagban/xivlegacy-server/pull/78) | All four sequences; 1,541 EXP. |
| ✅ | Prying Eyes | Gcu301 | 25 | [#77](https://github.com/tagban/xivlegacy-server/pull/77) | Start to finish; 1,541 EXP. |
| ✅ | It Kills with Fire (Ul'dah) | Gcu101 | 30 | [#65](https://github.com/tagban/xivlegacy-server/pull/65), [#73](https://github.com/tagban/xivlegacy-server/pull/73) | Client-run for Gridania and Ul'dah after [#73](https://github.com/tagban/xivlegacy-server/pull/73) on develop cc8e66b. |
| ✅ | A Weaver and a Mummer | Gcu303 | 40 | [#79](https://github.com/tagban/xivlegacy-server/pull/79) | Accept, duty, kill, turn-in; 1,322 EXP. |
| ✅ | Like Father, Like Son | Gcu102 | 40 | [#68](https://github.com/tagban/xivlegacy-server/pull/68) | Full run SEQ_000 to completion. Aubrey's accept and flavor talks not tested. |
| ✅ | Careless Whispers | Gcu103 | 45 | [#71](https://github.com/tagban/xivlegacy-server/pull/71) | Whole quest; 1,322 EXP. |
| ✅ | Don't Hate the Messenger (Ul'dah) | Gcu105 | 45 | [#74](https://github.com/tagban/xivlegacy-server/pull/74) | Whole quest as Immortal Flames. |
| ✅ | Gore a Lizard, Hurry | Gcu701 | 45 | [#90](https://github.com/tagban/xivlegacy-server/pull/90) | All three nations: duty, War Merit 1000/1000, promotion to rank 21; abandon tested in Gridania. |
| ✅ | In for Garuda Wakening (Ul'dah) | Gcu104 | 45 | [#72](https://github.com/tagban/xivlegacy-server/pull/72) | Whole quest as Immortal Flames incl. Garuda. |
| ✅ | To Kill a Raven (Ul'dah) | Gcu107 | 45 | [#76](https://github.com/tagban/xivlegacy-server/pull/76) | Start to finish in Ul'dah; 1,322 EXP and 6,000 seals. |
| ✅ | United We Stand (Ul'dah) | Gcu106 | 45 | [#75](https://github.com/tagban/xivlegacy-server/pull/75) | End to end in Ul'dah; 1,541 EXP and 5,000 seals. |
| ✅ | When Alchemists Cry | Gcu304 | 45 | [#93](https://github.com/tagban/xivlegacy-server/pull/93) | Accept, three feed piles, turn-in; 1,103 EXP. Feed piles are invisible triggers. |
| ✅ | Challenge Accepted | Gcu305 | 50 | [#80](https://github.com/tagban/xivlegacy-server/pull/80) | Accept, duty, kill, turn-in; 1,322 EXP. |
| ✅ | Mess with the Goat, Get the Horns | Gcu702 | 50 | [#82](https://github.com/tagban/xivlegacy-server/pull/82) | All three end to end on a separate local stack: promotion scene, 6,600 EXP, rank 31. |
