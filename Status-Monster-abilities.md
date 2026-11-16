# Monster abilities

As of **2026-11-16**. Back to [[Status]].

Every monster move in server_battle_commands (476 client moves, classJob 0) with its family and level gate from the monster skill lists (#146-#148), plus monster AI and dungeon rows. Moves forced with !usemove in the client (#161, #165) are Working; a wider sweep (#164) left no per-move record, so the rest are Untested. Dungeons: Toto-Rak's three bosses are placed; the other seven bosses have pools and move lists but are not placed yet.

✅ Working: tested in the client · 🔧 In progress: being worked on now · ❌ Not working: known broken · ⬜ Untested: no client run recorded yet (not the same as broken)

| Group | ✅ | 🔧 | ❌ | ⬜ | Total | Done |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| [Chimera](#chimera) | 8 | 0 | 0 | 1 | 9 | 89% |
| [Rodent](#rodent) | 0 | 0 | 0 | 2 | 2 | 0% |
| [Dodo](#dodo) | 0 | 0 | 0 | 8 | 8 | 0% |
| [Basilisk](#basilisk) | 0 | 0 | 0 | 9 | 9 | 0% |
| [Raptor](#raptor) | 0 | 0 | 0 | 8 | 8 | 0% |
| [Bomb](#bomb) | 0 | 0 | 0 | 4 | 4 | 0% |
| [Jellyfish](#jellyfish) | 0 | 0 | 0 | 4 | 4 | 0% |
| [Ogre](#ogre) | 0 | 0 | 0 | 6 | 6 | 0% |
| [Bat](#bat) | 0 | 0 | 0 | 3 | 3 | 0% |
| [Chigoe](#chigoe) | 0 | 0 | 0 | 2 | 2 | 0% |
| [Mole](#mole) | 0 | 0 | 0 | 3 | 3 | 0% |
| [Puk](#puk) | 0 | 0 | 0 | 3 | 3 | 0% |
| [Orobon](#orobon) | 0 | 0 | 0 | 3 | 3 | 0% |
| [Gnat](#gnat) | 0 | 0 | 0 | 5 | 5 | 0% |
| [Snurble](#snurble) | 0 | 0 | 0 | 4 | 4 | 0% |
| [Opo-opo](#opo-opo) | 0 | 0 | 0 | 4 | 4 | 0% |
| [Unplaced](#unplaced) | 0 | 0 | 0 | 32 | 32 | 0% |
| [Antelope](#antelope) | 0 | 0 | 0 | 2 | 2 | 0% |
| [Hippogryph](#hippogryph) | 0 | 0 | 0 | 4 | 4 | 0% |
| [Beetle](#beetle) | 0 | 0 | 0 | 2 | 2 | 0% |
| [Flytrap](#flytrap) | 0 | 0 | 0 | 4 | 4 | 0% |
| [Aldgoat](#aldgoat) | 0 | 0 | 0 | 3 | 3 | 0% |
| [Ahriman](#ahriman) | 3 | 0 | 0 | 0 | 3 | 100% |
| [Coeurl](#coeurl) | 0 | 0 | 0 | 2 | 2 | 0% |
| [Slug](#slug) | 0 | 0 | 0 | 3 | 3 | 0% |
| [Coblyn](#coblyn) | 0 | 0 | 0 | 2 | 2 | 0% |
| [Imp](#imp) | 0 | 0 | 0 | 5 | 5 | 0% |
| [Spriggan](#spriggan) | 0 | 0 | 0 | 15 | 15 | 0% |
| [Ghost](#ghost) | 0 | 0 | 0 | 4 | 4 | 0% |
| [Crab](#crab) | 0 | 0 | 0 | 4 | 4 | 0% |
| [Yarzon](#yarzon) | 0 | 0 | 0 | 3 | 3 | 0% |
| [Wolf](#wolf) | 0 | 0 | 0 | 5 | 5 | 0% |
| [Cactuar](#cactuar) | 0 | 0 | 0 | 5 | 5 | 0% |
| [Elemental](#elemental) | 0 | 0 | 0 | 8 | 8 | 0% |
| [Boar](#boar) | 0 | 0 | 0 | 4 | 4 | 0% |
| [Salamander](#salamander) | 0 | 0 | 0 | 2 | 2 | 0% |
| [Kobold](#kobold) | 0 | 0 | 0 | 9 | 9 | 0% |
| [Sylph](#sylph) | 0 | 0 | 0 | 2 | 2 | 0% |
| [Ixal](#ixal) | 0 | 0 | 0 | 5 | 5 | 0% |
| [Amalj'aa](#amaljaa) | 0 | 0 | 0 | 9 | 9 | 0% |
| [Apkallu](#apkallu) | 0 | 0 | 0 | 3 | 3 | 0% |
| [Goobbue](#goobbue) | 0 | 0 | 0 | 6 | 6 | 0% |
| [Garlean](#garlean) | 0 | 0 | 0 | 2 | 2 | 0% |
| [Ant](#ant) | 4 | 0 | 0 | 0 | 4 | 100% |
| [Fomor](#fomor) | 0 | 0 | 0 | 3 | 3 | 0% |
| [Vulture](#vulture) | 0 | 0 | 0 | 5 | 5 | 0% |
| [Sheep](#sheep) | 0 | 0 | 0 | 3 | 3 | 0% |
| [Wight](#wight) | 0 | 0 | 0 | 4 | 4 | 0% |
| [Funguar](#funguar) | 0 | 0 | 0 | 5 | 5 | 0% |
| [Swarm](#swarm) | 0 | 0 | 0 | 1 | 1 | 0% |
| [Wisp](#wisp) | 0 | 0 | 0 | 4 | 4 | 0% |
| [Gigantoad](#gigantoad) | 0 | 0 | 0 | 6 | 6 | 0% |
| [Drake](#drake) | 0 | 0 | 0 | 9 | 9 | 0% |
| [Morbol](#morbol) | 6 | 0 | 0 | 0 | 6 | 100% |
| [Diremite](#diremite) | 5 | 0 | 0 | 0 | 5 | 100% |
| [Buffalo](#buffalo) | 0 | 0 | 0 | 4 | 4 | 0% |
| [Batraal](#batraal) | 7 | 0 | 0 | 1 | 8 | 88% |
| [Flan](#flan) | 0 | 0 | 0 | 3 | 3 | 0% |
| [Goblin](#goblin) | 2 | 0 | 0 | 3 | 5 | 40% |
| [Qiqirn](#qiqirn) | 0 | 0 | 0 | 7 | 7 | 0% |
| [Coincounter](#coincounter) | 3 | 0 | 0 | 0 | 3 | 100% |
| [Miser's Mistress](#misers-mistress) | 3 | 0 | 0 | 0 | 3 | 100% |
| [Gargoyle](#gargoyle) | 5 | 0 | 0 | 0 | 5 | 100% |
| [Ifrit](#ifrit) | 0 | 0 | 0 | 23 | 23 | 0% |
| [Golem](#golem) | 0 | 0 | 0 | 13 | 13 | 0% |
| [Moogle](#moogle) | 0 | 0 | 0 | 15 | 15 | 0% |
| [Treant](#treant) | 0 | 0 | 0 | 13 | 13 | 0% |
| [Cyclops](#cyclops) | 9 | 0 | 0 | 0 | 9 | 100% |
| [Enemy marauder](#enemy-marauder) | 0 | 0 | 0 | 5 | 5 | 0% |
| [Enemy pugilist](#enemy-pugilist) | 0 | 0 | 0 | 3 | 3 | 0% |
| [Enemy lancer](#enemy-lancer) | 0 | 0 | 0 | 5 | 5 | 0% |
| [Enemy thaumaturge](#enemy-thaumaturge) | 0 | 0 | 0 | 15 | 15 | 0% |
| [Enemy conjurer](#enemy-conjurer) | 0 | 0 | 0 | 12 | 12 | 0% |
| [Garuda](#garuda) | 0 | 0 | 0 | 17 | 17 | 0% |
| [Myrmidon Princess](#myrmidon-princess) | 0 | 0 | 0 | 1 | 1 | 0% |
| [Magitek Vanguard](#magitek-vanguard) | 0 | 0 | 0 | 3 | 3 | 0% |
| [Bahamut](#bahamut) | 0 | 0 | 0 | 11 | 11 | 0% |
| [Nael van Darnus](#nael-van-darnus) | 0 | 0 | 0 | 13 | 13 | 0% |
| [System](#system) | 6 | 1 | 0 | 7 | 14 | 43% |
| [Dungeons](#dungeons) | 2 | 0 | 0 | 4 | 6 | 33% |
| **All** | 63 | 1 | 0 | 432 | 496 | 13% |

## Chimera

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Breath of the Dragon | Chimera | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Chimera list (family evidence: block), from level 1. |
| ✅ | Breath of the Lion | Chimera | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Chimera list (family evidence: block), from level 1. |
| ✅ | Breath of the Ram | Chimera | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Chimera list (family evidence: block), from level 1. |
| ✅ | Chaotic Chorus | Chimera | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Chimera list (family evidence: modern), from level 1. |
| ✅ | Dissent of the Bat | Chimera | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Chimera list (family evidence: block), from level 1. |
| ✅ | Voice of the Dragon | Chimera | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): the ring hit for 293 from 18 yalms. On the Chimera list (family evidence: block), from level 1. |
| ✅ | Voice of the Lion | Chimera | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Chimera list (family evidence: block), from level 1. |
| ✅ | Voice of the Ram | Chimera | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Chimera list (family evidence: block), from level 1. |
| ⬜ | the Scorpion's Sting | Chimera | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Rear cone: not hit from the front in the [#165](https://github.com/tagban/xivlegacy-server/pull/165) client sweep, as designed; the battle audit flags it too. On the Chimera list (family evidence: modern), from level 1. |

## Rodent

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Bark to Arms | Rodent | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Rodent list (family evidence: ge), from level 1. Not checked in the client. |
| ⬜ | Nutshell | Rodent | 21 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Rodent list (family evidence: block), from level 21. Not checked in the client. |

## Dodo

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Regurgitate | Dodo | 10 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Dodo list (family evidence: zam), from level 10. Not checked in the client. |
| ⬜ | Rancid Belch | Dodo | 15 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Dodo list (family evidence: zam), from level 15. Not checked in the client. |
| ⬜ | Rancid Belch | Dodo | 20 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Dodo list (family evidence: zam), from level 20. Not checked in the client. |
| ⬜ | Rancid Belch | Dodo | 25 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Dodo list (family evidence: zam), from level 25. Not checked in the client. |
| ⬜ | Fowl Stench | Dodo | 30 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Dodo list (family evidence: block), from level 30. Not checked in the client. |
| ⬜ | Fowl Stench | Dodo | 35 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Dodo list (family evidence: block), from level 35. Not checked in the client. |
| ⬜ | Fowl Stench | Dodo | 40 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Dodo list (family evidence: block), from level 40. Not checked in the client. |
| ⬜ | Regurgitate | Dodo | 45 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Dodo list (family evidence: zam), from level 45. Not checked in the client. |

## Basilisk

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Vorpal Roar | Basilisk | 23 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Basilisk list (family evidence: ge), from level 23. Not checked in the client. |
| ⬜ | Cold Gaze | Basilisk | 27 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Basilisk list (family evidence: modern), from level 27. Not checked in the client. |
| ⬜ | Stone Gaze | Basilisk | 31 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Basilisk list (family evidence: block), from level 31. Not checked in the client. |
| ⬜ | Sand Breath | Basilisk | 36 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Basilisk list (family evidence: ge), from level 36. Not checked in the client. |
| ⬜ | Heavy Stomp | Basilisk | 40 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Basilisk list (family evidence: block), from level 40. Not checked in the client. |
| ⬜ | Body Slam | Basilisk | 45 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Basilisk list (family evidence: block), from level 45. Not checked in the client. |
| ⬜ | Wall of Scales | Basilisk | 49 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Basilisk list (family evidence: block), from level 49. Not checked in the client. |
| ⬜ | Basilisk Breath | Basilisk | 54 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Basilisk list (family evidence: name), from level 54. Not checked in the client. |
| ⬜ | Stomp | Basilisk | 58 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Basilisk list (family evidence: name), from level 58. Not checked in the client. |

## Raptor

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Foul Breath | Raptor | 23 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Raptor list (family evidence: zam), from level 23. Not checked in the client. |
| ⬜ | Ripper Fang | Raptor | 28 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Raptor list (family evidence: block), from level 28. Not checked in the client. |
| ⬜ | Foul Breath | Raptor | 33 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Raptor list (family evidence: zam), from level 33. Not checked in the client. |
| ⬜ | Scythe Tail | Raptor | 38 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Raptor list (family evidence: block), from level 38. Not checked in the client. |
| ⬜ | Tail Strike | Raptor | 43 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Raptor list (family evidence: zam), from level 43. Not checked in the client. |
| ⬜ | Frenzied Claw | Raptor | 48 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Raptor list (family evidence: block), from level 48. Not checked in the client. |
| ⬜ | Forward Kick | Raptor | 53 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Raptor list (family evidence: block), from level 53. Not checked in the client. |
| ⬜ | Squawk | Raptor | 58 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Raptor list (family evidence: block), from level 58. Not checked in the client. |

## Bomb

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Fireball | Bomb | 23 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Bomb list (family evidence: zam), from level 23. Not checked in the client. |
| ⬜ | Self-destruct | Bomb | 33 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Bomb list (family evidence: zam), from level 33. Not checked in the client. |
| ⬜ | Combustion | Bomb | 43 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Bomb list (family evidence: modern), from level 43. Not checked in the client. |
| ⬜ | Fast Burn | Bomb | 53 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Bomb list (family evidence: block), from level 53. Not checked in the client. |

## Jellyfish

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Tendril Spines | Jellyfish | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Jellyfish list (family evidence: ge), from level 1. Not checked in the client. |
| ⬜ | Binding Tendrils | Jellyfish | 11 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Jellyfish list (family evidence: block), from level 11. Not checked in the client. |
| ⬜ | Numbing Tendrils | Jellyfish | 21 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Jellyfish list (family evidence: block), from level 21. Not checked in the client. |
| ⬜ | Firespit | Jellyfish | 31 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Jellyfish list (family evidence: block), from level 31. Not checked in the client. |

## Ogre

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Double Smash | Ogre | 70 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ogre list (family evidence: modern), from level 70. Not checked in the client. |
| ⬜ | Elbow Drop | Ogre | 73 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ogre list (family evidence: modern), from level 73. Not checked in the client. |
| ⬜ | Inferno Drop | Ogre | 76 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ogre list (family evidence: modern), from level 76. Not checked in the client. |
| ⬜ | Bone Breaker | Ogre | 79 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#152](https://github.com/tagban/xivlegacy-server/pull/152) | On the Ogre list (family evidence: ge), from level 79. Not checked in the client. Knocks back (level 2, [#152](https://github.com/tagban/xivlegacy-server/pull/152)). |
| ⬜ | Booming Bellow | Ogre | 82 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ogre list (family evidence: ge), from level 82. Not checked in the client. |
| ⬜ | Primal Scream | Ogre | 85 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ogre list (family evidence: block), from level 85. Not checked in the client. |

## Bat

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Blood Drain | Bat | 10 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Bat list (family evidence: name), from level 10. Not checked in the client. |
| ⬜ | Guano Lob | Bat | 10 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Bat list (family evidence: zam), from level 10. Not checked in the client. |
| ⬜ | Ultrasonics | Bat | 23 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Bat list (family evidence: name), from level 23. Not checked in the client. |

## Chigoe

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Digestive Ooze | Chigoe | 3 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Chigoe list (family evidence: zam), from level 3. Not checked in the client. |
| ⬜ | Mortal Mist | Chigoe | 23 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Chigoe list (family evidence: ge), from level 23. Not checked in the client. |

## Mole

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Gravel Burst | Mole | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Mole list (family evidence: zam), from level 1. Not checked in the client. |
| ⬜ | Breakout | Mole | 14 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Mole list (family evidence: zam), from level 14. Not checked in the client. |
| ⬜ | Spinout | Mole | 27 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Mole list (family evidence: block), from level 27. Not checked in the client. |

## Puk

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Backflip | Puk | 35 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Puk list (family evidence: zam), from level 35. Not checked in the client. |
| ⬜ | Cliff Cry | Puk | 35 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Puk list (family evidence: zam), from level 35. Not checked in the client. |
| ⬜ | Tail Chase | Puk | 35 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Puk list (family evidence: zam), from level 35. Not checked in the client. |

## Orobon

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Brine Blast | Orobon | 20 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Orobon list (family evidence: zam), from level 20. Not checked in the client. |
| ⬜ | Rage of the Deep | Orobon | 31 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Orobon list (family evidence: zam), from level 31. Not checked in the client. |
| ⬜ | Feeding Frenzy | Orobon | 42 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Orobon list (family evidence: zam), from level 42. Not checked in the client. |

## Gnat

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Brundleflight | Gnat | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Gnat list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Shockbreath | Gnat | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Gnat list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Thunderstorm | Gnat | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Gnat list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Thunderstrike | Gnat | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Gnat list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Thunderwall | Gnat | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Gnat list (family evidence: block), from level 1. Not checked in the client. |

## Snurble

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Prickle | Snurble | 55 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Snurble list (family evidence: ge), from level 55. Not checked in the client. |
| ⬜ | Hair Ball | Snurble | 57 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Snurble list (family evidence: ge), from level 57. Not checked in the client. |
| ⬜ | Furfall | Snurble | 59 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Snurble list (family evidence: block), from level 59. Not checked in the client. |
| ⬜ | Fursquall | Snurble | 61 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Snurble list (family evidence: block), from level 61. Not checked in the client. |

## Opo-opo

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Reaching Scratch | Opo-opo | 10 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Opo-opo list (family evidence: zam), from level 10. Not checked in the client. |
| ⬜ | Drop Kick | Opo-opo | 20 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#152](https://github.com/tagban/xivlegacy-server/pull/152) | On the Opo-opo list (family evidence: zam), from level 20. Not checked in the client. Knocks back (level 1, [#152](https://github.com/tagban/xivlegacy-server/pull/152)). |
| ⬜ | Deep Scratch | Opo-opo | 30 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Opo-opo list (family evidence: block), from level 30. Not checked in the client. |
| ⬜ | Soil Smear | Opo-opo | 40 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Opo-opo list (family evidence: ge), from level 40. Not checked in the client. |

## Unplaced

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Attrition | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Circle Attack | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Death March | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Death Throes | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Deft Slash | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Dia II | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Head Butt | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Kinetic Pulse | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Kinetic Pulse | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Kinetic Pulse | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Magnetic Pulse | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Magnetic Pulse | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Magnetic Pulse | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Mindwipe | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Radiant Plume | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Remembrance | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Sand Pillar | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Sand Pillar | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Sand Pillar | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Sand Pillar | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Sand Spire | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Sandtrap | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Sandtrap | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Sandtrap | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Self-destruct | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Sneeze | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Soul Eater | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Sound of the Sea | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Stampede | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Stunner | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Sunset Plumes | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |
| ⬜ | Terrene Blast | Unplaced |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Not on any monster's list yet. Not checked in the client. |

## Antelope

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Stampede | Antelope | 19 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Antelope list (family evidence: block), from level 19. Not checked in the client. |
| ⬜ | Hoofkick | Antelope | 39 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Antelope list (family evidence: modern), from level 39. Not checked in the client. |

## Hippogryph

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Beak Snap | Hippogryph | 52 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Hippogryph list (family evidence: block), from level 52. Not checked in the client. |
| ⬜ | Gale Switch | Hippogryph | 52 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Hippogryph list (family evidence: ge), from level 52. Not checked in the client. |
| ⬜ | Overtone Shriek | Hippogryph | 52 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Hippogryph list (family evidence: block), from level 52. Not checked in the client. |
| ⬜ | Shriek | Hippogryph | 52 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Hippogryph list (family evidence: block), from level 52. Not checked in the client. |

## Beetle

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Bombardier | Beetle | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Beetle list (family evidence: zam), from level 1. Not checked in the client. |
| ⬜ | Spoil | Beetle | 20 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Beetle list (family evidence: zam), from level 20. Not checked in the client. |

## Flytrap

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Seedvolley | Flytrap | 10 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Flytrap list (family evidence: zam), from level 10. Not checked in the client. |
| ⬜ | Germinate | Flytrap | 20 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Flytrap list (family evidence: zam), from level 20. Not checked in the client. |
| ⬜ | Seedspray | Flytrap | 30 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Flytrap list (family evidence: block), from level 30. Not checked in the client. |
| ⬜ | Sough | Flytrap | 40 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Flytrap list (family evidence: block), from level 40. Not checked in the client. |

## Aldgoat

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Bleat | Aldgoat | 17 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Aldgoat list (family evidence: zam), from level 17. Not checked in the client. |
| ⬜ | Head Butt | Aldgoat | 30 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Aldgoat list (family evidence: modern), from level 30. Not checked in the client. |
| ⬜ | Alpine Fury | Aldgoat | 43 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Aldgoat list (family evidence: zam), from level 43. Not checked in the client. |

## Ahriman

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Aural Vacuum | Ahriman | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Ahriman, All-seeing Eye, Soulgazer lists (family evidence: ge), from level 1. |
| ✅ | Level 5 Petrify | Ahriman | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Ahriman, All-seeing Eye, Soulgazer lists (family evidence: block), from level 1. |
| ✅ | Seismic Scream | Ahriman | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Ahriman, All-seeing Eye, Soulgazer lists (family evidence: ge), from level 1. |

## Coeurl

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Caterwaul | Coeurl | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Coeurl list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Tail Whip | Coeurl | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Coeurl list (family evidence: name), from level 1. Not checked in the client. |

## Slug

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Aqueous Discharge | Slug | 20 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Slug list (family evidence: modern), from level 20. Not checked in the client. |
| ⬜ | Viscous Discharge | Slug | 30 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Slug list (family evidence: zam), from level 30. Not checked in the client. |
| ⬜ | Mucous Discharge | Slug | 41 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Slug list (family evidence: block), from level 41. Not checked in the client. |

## Coblyn

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Mine Dust | Coblyn | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Coblyn list (family evidence: zam), from level 1. Not checked in the client. |
| ⬜ | Cluster Geyser | Coblyn | 21 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Coblyn list (family evidence: zam), from level 21. Not checked in the client. |

## Imp

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Impish Incantations | Imp | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Imp list (family evidence: zam), from level 1. Not checked in the client. |
| ⬜ | Impish Incantations | Imp | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Imp list (family evidence: zam), from level 1. Not checked in the client. |
| ⬜ | Impish Incantations | Imp | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Imp list (family evidence: zam), from level 1. Not checked in the client. |
| ⬜ | Sphere of Cold | Imp | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Imp list (family evidence: zam), from level 1. Not checked in the client. |
| ⬜ | Stardust | Imp | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Imp list (family evidence: ge), from level 1. Not checked in the client. |

## Spriggan

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Quickchant | Spriggan | 5 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Spriggan list (family evidence: ge), from level 5. Not checked in the client. |
| ⬜ | Frenetic Flurry | Spriggan | 6 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Spriggan list (family evidence: ge), from level 6. Not checked in the client. |
| ⬜ | Romp | Spriggan | 8 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Spriggan list (family evidence: block), from level 8. Not checked in the client. |
| ⬜ | Triple Tumble | Spriggan | 10 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Spriggan list (family evidence: block), from level 10. Not checked in the client. |
| ⬜ | Forbidden Magicks | Spriggan | 11 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Spriggan list (family evidence: block), from level 11. Not checked in the client. |
| ⬜ | Quickchant | Spriggan | 13 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Spriggan list (family evidence: ge), from level 13. Not checked in the client. |
| ⬜ | Quickchant | Spriggan | 15 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Spriggan list (family evidence: ge), from level 15. Not checked in the client. |
| ⬜ | Quickchant | Spriggan | 16 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Spriggan list (family evidence: ge), from level 16. Not checked in the client. |
| ⬜ | Quickchant | Spriggan | 18 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Spriggan list (family evidence: ge), from level 18. Not checked in the client. |
| ⬜ | Quickchant | Spriggan | 20 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Spriggan list (family evidence: ge), from level 20. Not checked in the client. |
| ⬜ | Forbidden Magicks | Spriggan | 21 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Spriggan list (family evidence: block), from level 21. Not checked in the client. |
| ⬜ | Forbidden Magicks | Spriggan | 23 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Spriggan list (family evidence: block), from level 23. Not checked in the client. |
| ⬜ | Forbidden Magicks | Spriggan | 25 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Spriggan list (family evidence: block), from level 25. Not checked in the client. |
| ⬜ | Forbidden Magicks | Spriggan | 26 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Spriggan list (family evidence: block), from level 26. Not checked in the client. |
| ⬜ | Forbidden Magicks | Spriggan | 28 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Spriggan list (family evidence: block), from level 28. Not checked in the client. |

## Ghost

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Dark Cloud | Ghost | 52 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ghost list (family evidence: zam), from level 52. Not checked in the client. |
| ⬜ | Curse | Ghost | 53 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ghost list (family evidence: block), from level 53. Not checked in the client. |
| ⬜ | Grave Reel | Ghost | 54 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ghost list (family evidence: block), from level 54. Not checked in the client. |
| ⬜ | Gate to Oblivion | Ghost | 55 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ghost list (family evidence: block), from level 55. Not checked in the client. |

## Crab

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Brackish Bubble | Crab | 20 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Crab list (family evidence: block), from level 20. Not checked in the client. |
| ⬜ | Claw Guard | Crab | 30 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Crab list (family evidence: ge), from level 30. Not checked in the client. |
| ⬜ | Bubble Shower | Crab | 40 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Crab list (family evidence: zam), from level 40. Not checked in the client. |
| ⬜ | Backclip | Crab | 50 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Crab list (family evidence: block), from level 50. Not checked in the client. |

## Yarzon

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Brain Spike | Yarzon | 16 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Yarzon list (family evidence: modern), from level 16. Not checked in the client. |
| ⬜ | Corrosive Spit | Yarzon | 16 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Yarzon list (family evidence: zam), from level 16. Not checked in the client. |
| ⬜ | Piercing Din | Yarzon | 16 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Yarzon list (family evidence: zam), from level 16. Not checked in the client. |

## Wolf

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Vertical Lash | Wolf | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Wolf list (family evidence: zam), from level 1. Not checked in the client. |
| ⬜ | Midnight Howl | Wolf | 9 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Wolf list (family evidence: zam), from level 9. Not checked in the client. |
| ⬜ | Threatening Growl | Wolf | 17 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Wolf list (family evidence: block), from level 17. Not checked in the client. |
| ⬜ | Foul Bite | Wolf | 25 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Wolf list (family evidence: zam), from level 25. Not checked in the client. |
| ⬜ | Sanguine Bite | Wolf | 33 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Wolf list (family evidence: ge), from level 33. Not checked in the client. |

## Cactuar

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | 1000 Needles | Cactuar | 47 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Cactuar list (family evidence: zam), from level 47. Not checked in the client. |
| ⬜ | Needleshot | Cactuar | 47 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Cactuar list (family evidence: block), from level 47. Not checked in the client. |
| ⬜ | Tender Thrust | Cactuar | 61 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#152](https://github.com/tagban/xivlegacy-server/pull/152) | On the Cactuar list (family evidence: ge), from level 61. Not checked in the client. Knocks back (level 1, [#152](https://github.com/tagban/xivlegacy-server/pull/152)). |
| ⬜ | Sun Spines | Cactuar | 69 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Cactuar list (family evidence: block), from level 69. Not checked in the client. |
| ⬜ | Desert Respite | Cactuar | 76 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Cactuar list (family evidence: block), from level 76. Not checked in the client. |

## Elemental

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Aetherial Barrier | Elemental | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Elemental list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Aetherial Torrent | Elemental | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Elemental list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Aetherial Wave | Elemental | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Elemental list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Aetherial Wave | Elemental | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Elemental list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Aetherial Wave | Elemental | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Elemental list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Aetherial Wave | Elemental | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Elemental list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Aetherial Wave | Elemental | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Elemental list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Aetherial Wave | Elemental | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Elemental list (family evidence: name), from level 1. Not checked in the client. |

## Boar

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Bristle | Boar | 40 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Boar list (family evidence: block), from level 40. Not checked in the client. |
| ⬜ | Snort | Boar | 40 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Boar list (family evidence: ge), from level 40. Not checked in the client. |
| ⬜ | Reckless Charge | Boar | 49 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Boar list (family evidence: block), from level 49. Not checked in the client. |
| ⬜ | Bellowing Grunt | Boar | 69 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Boar list (family evidence: block), from level 69. Not checked in the client. |

## Salamander

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Circlespark | Salamander | 40 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Salamander list (family evidence: zam), from level 40. Not checked in the client. |
| ⬜ | Thundervapor | Salamander | 60 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Salamander list (family evidence: block), from level 60. Not checked in the client. |

## Kobold

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Titan's Flesh | Kobold | 25 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Kobold list (family evidence: block), from level 25. Not checked in the client. |
| ⬜ | Titan's Soul | Kobold | 27 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Kobold list (family evidence: block), from level 27. Not checked in the client. |
| ⬜ | Titan's Anger | Kobold | 30 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Kobold list (family evidence: block), from level 30. Not checked in the client. |
| ⬜ | Titan's Boon | Kobold | 32 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Kobold list (family evidence: ge), from level 32. Not checked in the client. |
| ⬜ | Wing Clipper | Kobold | 35 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Kobold list (family evidence: block), from level 35. Not checked in the client. |
| ⬜ | Strong Shoulder | Kobold | 37 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Kobold list (family evidence: block), from level 37. Not checked in the client. |
| ⬜ | Firedamp | Kobold | 40 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Kobold list (family evidence: block), from level 40. Not checked in the client. |
| ⬜ | Titan's Heart | Kobold | 42 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Kobold list (family evidence: block), from level 42. Not checked in the client. |
| ⬜ | Titan's Boon | Kobold | 45 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Kobold list (family evidence: ge), from level 45. Not checked in the client. |

## Sylph

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Lay of the Leaves | Sylph | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Sylph list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Woodland Lullaby | Sylph | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Sylph list (family evidence: name), from level 1. Not checked in the client. |

## Ixal

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Wind Claw | Ixal | 18 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ixal list (family evidence: block), from level 18. Not checked in the client. |
| ⬜ | Updraft | Ixal | 24 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ixal list (family evidence: modern), from level 24. Not checked in the client. |
| ⬜ | Sunset Plumes | Ixal | 30 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ixal list (family evidence: modern), from level 30. Not checked in the client. |
| ⬜ | Swift Gust | Ixal | 36 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ixal list (family evidence: modern), from level 36. Not checked in the client. |
| ⬜ | Swift Gale | Ixal | 42 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ixal list (family evidence: block), from level 42. Not checked in the client. |

## Amalj'aa

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Devastate | Amalj'aa | 27 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Amalj'aa list (family evidence: block), from level 27. Not checked in the client. |
| ⬜ | Decimate | Amalj'aa | 29 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Amalj'aa list (family evidence: zam), from level 29. Not checked in the client. |
| ⬜ | Pulverize | Amalj'aa | 31 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Amalj'aa list (family evidence: block), from level 31. Not checked in the client. |
| ⬜ | Scrutinize | Amalj'aa | 34 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Amalj'aa list (family evidence: block), from level 34. Not checked in the client. |
| ⬜ | Infuriate | Amalj'aa | 36 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Amalj'aa list (family evidence: block), from level 36. Not checked in the client. |
| ⬜ | Mud Sling | Amalj'aa | 39 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Amalj'aa list (family evidence: block), from level 39. Not checked in the client. |
| ⬜ | Kibosh | Amalj'aa | 41 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Amalj'aa list (family evidence: block), from level 41. Not checked in the client. |
| ⬜ | Sandspray | Amalj'aa | 44 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Amalj'aa list (family evidence: block), from level 44. Not checked in the client. |
| ⬜ | Misdirection | Amalj'aa | 46 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Amalj'aa list (family evidence: block), from level 46. Not checked in the client. |

## Apkallu

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Flying Sardine | Apkallu | 50 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Apkallu list (family evidence: zam), from level 50. Not checked in the client. |
| ⬜ | Yawn | Apkallu | 56 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Apkallu list (family evidence: block), from level 56. Not checked in the client. |
| ⬜ | Flying Marlin | Apkallu | 62 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Apkallu list (family evidence: block), from level 62. Not checked in the client. |

## Goobbue

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Loam Cough | Goobbue | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Goobbue list (family evidence: zam), from level 1. Not checked in the client. |
| ⬜ | Violent Sneeze | Goobbue | 7 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Goobbue list (family evidence: modern), from level 7. Not checked in the client. |
| ⬜ | Violent Sneeze | Goobbue | 14 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Goobbue list (family evidence: modern), from level 14. Not checked in the client. |
| ⬜ | Beatdown | Goobbue | 21 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Goobbue list (family evidence: block), from level 21. Not checked in the client. |
| ⬜ | Violent Sneeze | Goobbue | 27 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Goobbue list (family evidence: modern), from level 27. Not checked in the client. |
| ⬜ | Inhale | Goobbue | 34 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Goobbue list (family evidence: modern), from level 34. Not checked in the client. |

## Garlean

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Imperial Guard | Garlean | 40 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Garlean list (family evidence: block), from level 40. Not checked in the client. |
| ⬜ | Magitek Cannon | Garlean | 47 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Garlean list (family evidence: modern), from level 47. Not checked in the client. |

## Ant

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Formic Pheromones | Ant | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Ant, Myrmidon Princess lists (family evidence: name), from level 1. |
| ✅ | Mandible Bite | Ant | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Ant, Myrmidon Princess lists (family evidence: name), from level 1. |
| ✅ | Stridulation | Ant | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Ant, Myrmidon Princess lists (family evidence: name), from level 1. |
| ✅ | Trap Jaws | Ant | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Ant, Myrmidon Princess lists (family evidence: name), from level 1. |

## Fomor

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Cloud of Pestilence | Fomor | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Fomor list (family evidence: ge), from level 1. Not checked in the client. |
| ⬜ | Rot Breath | Fomor | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Fomor list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Stone's Throw | Fomor | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Fomor list (family evidence: block), from level 1. Not checked in the client. |

## Vulture

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Deafening Caw | Vulture | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Vulture list (family evidence: ge), from level 1. Not checked in the client. |
| ⬜ | Feather Flurry | Vulture | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Vulture list (family evidence: zam), from level 1. Not checked in the client. |
| ⬜ | Silencing Caw | Vulture | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Vulture list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Wing Cutter | Vulture | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Vulture list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Yolk Shower | Vulture | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Vulture list (family evidence: zam), from level 1. Not checked in the client. |

## Sheep

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Wooly Spindle | Sheep | 5 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Sheep list (family evidence: block), from level 5. Not checked in the client. |
| ⬜ | Lullaby | Sheep | 18 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Sheep list (family evidence: ge), from level 18. Not checked in the client. |
| ⬜ | Dream Bubble | Sheep | 31 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#152](https://github.com/tagban/xivlegacy-server/pull/152) | On the Sheep list (family evidence: zam), from level 31. Not checked in the client. Knocks back (level 1, [#152](https://github.com/tagban/xivlegacy-server/pull/152)). |

## Wight

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Doomwave | Wight | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Wight list (family evidence: zam), from level 1. Not checked in the client. |
| ⬜ | Magicked Skull | Wight | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Wight list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Minions of the Pit | Wight | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Wight list (family evidence: zam), from level 1. Not checked in the client. |
| ⬜ | Shadow Sickle | Wight | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Wight list (family evidence: block), from level 1. Not checked in the client. |

## Funguar

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Slumber Spores | Funguar | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Funguar list (family evidence: ge), from level 1. Not checked in the client. |
| ⬜ | Slumber Cloud | Funguar | 9 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Funguar list (family evidence: block), from level 9. Not checked in the client. |
| ⬜ | Queasy Spores | Funguar | 17 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Funguar list (family evidence: zam), from level 17. Not checked in the client. |
| ⬜ | Hypha Whip | Funguar | 25 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Funguar list (family evidence: zam), from level 25. Not checked in the client. |
| ⬜ | Queasy Cloud | Funguar | 33 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Funguar list (family evidence: zam), from level 33. Not checked in the client. |

## Swarm

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Agitation | Swarm | 51 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Swarm list (family evidence: zam), from level 51. Not checked in the client. |

## Wisp

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Stellar Flame | Wisp | 5 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Wisp list (family evidence: zam), from level 5. Not checked in the client. |
| ⬜ | Blinding Burst | Wisp | 13 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Wisp list (family evidence: zam), from level 13. Not checked in the client. |
| ⬜ | Innernova | Wisp | 22 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Wisp list (family evidence: ge), from level 22. Not checked in the client. |
| ⬜ | Hypernova | Wisp | 30 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Wisp list (family evidence: block), from level 30. Not checked in the client. |

## Gigantoad

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Sticky Tongue | Gigantoad | 40 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Gigantoad list (family evidence: name), from level 40. Not checked in the client. |
| ⬜ | Ranine Stare | Gigantoad | 44 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Gigantoad list (family evidence: name), from level 44. Not checked in the client. |
| ⬜ | Slimy Secretion | Gigantoad | 48 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Gigantoad list (family evidence: name), from level 48. Not checked in the client. |
| ⬜ | Livid Lap | Gigantoad | 52 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Gigantoad list (family evidence: name), from level 52. Not checked in the client. |
| ⬜ | Gut Press | Gigantoad | 56 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Gigantoad list (family evidence: name), from level 56. Not checked in the client. |
| ⬜ | Ranine Glare | Gigantoad | 60 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Gigantoad list (family evidence: name), from level 60. Not checked in the client. |

## Drake

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Caudal Spine | Drake | 23 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Drake list (family evidence: block), from level 23. Not checked in the client. |
| ⬜ | Smoulder | Drake | 26 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Drake list (family evidence: modern), from level 26. Not checked in the client. |
| ⬜ | Surge | Drake | 29 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Drake list (family evidence: modern), from level 29. Not checked in the client. |
| ⬜ | Raging Horn | Drake | 32 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Drake list (family evidence: block), from level 32. Not checked in the client. |
| ⬜ | Burning Cyclone | Drake | 35 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Drake list (family evidence: block), from level 35. Not checked in the client. |
| ⬜ | Levinshower | Drake | 39 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Drake list (family evidence: block), from level 39. Not checked in the client. |
| ⬜ | Flames of Defiance | Drake | 42 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Drake list (family evidence: ge), from level 42. Not checked in the client. |
| ⬜ | Bolt of Defiance | Drake | 45 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Drake list (family evidence: block), from level 45. Not checked in the client. |
| ⬜ | Serpentine Tail | Drake | 48 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Drake list (family evidence: ge), from level 48. Not checked in the client. |

## Morbol

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Bad Breath | Morbol | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#160](https://github.com/tagban/xivlegacy-server/pull/160), [#161](https://github.com/tagban/xivlegacy-server/pull/161) | Client ([#160](https://github.com/tagban/xivlegacy-server/pull/160), [#161](https://github.com/tagban/xivlegacy-server/pull/161)): Bad Breath hits the player (442) and the Morbol faces the player while winding up. On the Miser's Mistress, Morbol lists (family evidence: zam), from level 1. |
| ✅ | Sour Breath | Morbol | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#161](https://github.com/tagban/xivlegacy-server/pull/161) | Client ([#161](https://github.com/tagban/xivlegacy-server/pull/161)): forced with !usemove, it readied, animated and hit the player. On the Miser's Mistress, Morbol lists (family evidence: block), from level 1. |
| ✅ | Sweeping Lash | Morbol | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#161](https://github.com/tagban/xivlegacy-server/pull/161) | Client ([#161](https://github.com/tagban/xivlegacy-server/pull/161)): forced with !usemove, it readied, animated and hit the player. On the Miser's Mistress, Morbol lists (family evidence: block), from level 1. |
| ✅ | Sweet Breath | Morbol | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#161](https://github.com/tagban/xivlegacy-server/pull/161) | Client ([#161](https://github.com/tagban/xivlegacy-server/pull/161)): forced with !usemove, it readied, animated and hit the player. On the Miser's Mistress, Morbol lists (family evidence: block), from level 1. |
| ✅ | Tendril Tremor | Morbol | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#161](https://github.com/tagban/xivlegacy-server/pull/161) | Client ([#161](https://github.com/tagban/xivlegacy-server/pull/161)): forced with !usemove, it readied, animated and hit the player. On the Miser's Mistress, Morbol lists (family evidence: block), from level 1. |
| ✅ | Vine Probe | Morbol | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#161](https://github.com/tagban/xivlegacy-server/pull/161) | Client ([#161](https://github.com/tagban/xivlegacy-server/pull/161)): forced with !usemove, it readied, animated and hit the player. On the Miser's Mistress, Morbol lists (family evidence: block), from level 1. |

## Diremite

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Caustic Blow | Diremite | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Antares, Diremite, Sargas, Shaula lists (family evidence: block), from level 1. |
| ✅ | Deadly Thrust | Diremite | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Antares, Diremite, Sargas, Shaula lists (family evidence: ge), from level 1. |
| ✅ | Deadly Thrust | Diremite | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): Shaula used it at 1000 TP (it missed); forced with !usemove it resolves. On the Antares, Diremite, Sargas, Shaula lists (family evidence: ge), from level 1. |
| ✅ | Realm Shaker | Diremite | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): Shaula used it at 1000 TP and hit for 283. On the Antares, Diremite, Sargas, Shaula lists (family evidence: block), from level 1. |
| ✅ | Sticky Web | Diremite | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Antares, Diremite, Sargas, Shaula lists (family evidence: ge), from level 1. |

## Buffalo

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Onrush | Buffalo | 52 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Buffalo list (family evidence: block), from level 52. Not checked in the client. |
| ⬜ | Pulverizing Pound | Buffalo | 52 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Buffalo list (family evidence: modern), from level 52. Not checked in the client. |
| ⬜ | Seismic Rift | Buffalo | 52 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Buffalo list (family evidence: modern), from level 52. Not checked in the client. |
| ⬜ | Sonorous Blast | Buffalo | 52 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Buffalo list (family evidence: block), from level 52. Not checked in the client. |

## Batraal

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Ancient Wrath | Batraal | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Batraal list (family evidence: name), from level 1. |
| ✅ | Desolation | Batraal | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Batraal list (family evidence: name), from level 1. |
| ✅ | Grim Fate | Batraal | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Batraal list (family evidence: name), from level 1. |
| ✅ | Immortal Effigy | Batraal | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Batraal list (family evidence: name), from level 1. |
| ✅ | Infuriate | Batraal | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Batraal list (family evidence: name), from level 1. |
| ✅ | Scrutinize | Batraal | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Batraal list (family evidence: name), from level 1. |
| ✅ | Shadow Burst | Batraal | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Batraal list (family evidence: name), from level 1. |
| ⬜ | Chthonic Call | Batraal | 1 | [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Joined Batraal's list after the [#165](https://github.com/tagban/xivlegacy-server/pull/165) sweep: calls two Purgatory Knights (up to four alive) and does no damage. Not client-checked. On the Batraal list (family evidence: name), from level 1. |

## Flan

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Amorphic Spear | Flan | 35 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Flan list (family evidence: name), from level 35. Not checked in the client. |
| ⬜ | Custard Cuff | Flan | 35 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Flan list (family evidence: name), from level 35. Not checked in the client. |
| ⬜ | Glossolalia | Flan | 35 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Flan list (family evidence: name), from level 35. Not checked in the client. |

## Goblin

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Bomb Toss | Goblin | 51 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#156](https://github.com/tagban/xivlegacy-server/pull/156) | Client ([#156](https://github.com/tagban/xivlegacy-server/pull/156)): a level 52 Goblin's Bomb Toss hit for 462 against swings of 164-173 (which of the two Bomb Toss rows was not recorded). On the Goblin list (family evidence: zam), from level 51. |
| ✅ | Bomb Toss | Goblin | 51 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#156](https://github.com/tagban/xivlegacy-server/pull/156) | Client ([#156](https://github.com/tagban/xivlegacy-server/pull/156)): a level 52 Goblin's Bomb Toss hit for 462 against swings of 164-173 (which of the two Bomb Toss rows was not recorded). On the Goblin list (family evidence: zam), from level 51. |
| ⬜ | Hail Mary | Goblin | 67 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Goblin list (family evidence: zam), from level 67. Not checked in the client. |
| ⬜ | Hail Mary | Goblin | 75 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Goblin list (family evidence: zam), from level 75. Not checked in the client. |
| ⬜ | Firecracker Shower | Goblin | 83 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Goblin list (family evidence: zam), from level 83. Not checked in the client. |

## Qiqirn

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Charged Whisker | Qiqirn | 35 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Qiqirn list (family evidence: name), from level 35. Not checked in the client. |
| ⬜ | Charged Whisker | Qiqirn | 40 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Qiqirn list (family evidence: name), from level 40. Not checked in the client. |
| ⬜ | Charged Whisker | Qiqirn | 46 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Qiqirn list (family evidence: name), from level 46. Not checked in the client. |
| ⬜ | Blaster | Qiqirn | 52 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Qiqirn list (family evidence: name), from level 52. Not checked in the client. |
| ⬜ | Chaotic Eye | Qiqirn | 57 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Qiqirn list (family evidence: name), from level 57. Not checked in the client. |
| ⬜ | Whisker Charge | Qiqirn | 63 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Qiqirn list (family evidence: name), from level 63. Not checked in the client. |
| ⬜ | Whisker Charge | Qiqirn | 69 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Qiqirn list (family evidence: name), from level 69. Not checked in the client. |

## Coincounter

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Gillbrations | Coincounter | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Coincounter list (family evidence: name), from level 1. |
| ✅ | Good Gillbrations | Coincounter | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Coincounter list (family evidence: name), from level 1. |
| ✅ | Mode Change | Coincounter | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Coincounter list (family evidence: name), from level 1. |

## Miser's Mistress

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Corrosive Spit | Miser's Mistress | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Miser's Mistress list (family evidence: name), from level 1. |
| ✅ | Mucous Discharge | Miser's Mistress | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Miser's Mistress list (family evidence: name), from level 1. |
| ✅ | Poison Breath | Miser's Mistress | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Miser's Mistress list (family evidence: name), from level 1. |

## Gargoyle

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Corrupted Tail | Gargoyle | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Batraal, Gargoyle lists (family evidence: modern), from level 1. |
| ✅ | Desolation | Gargoyle | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Batraal, Gargoyle lists (family evidence: modern), from level 1. |
| ✅ | Grim Cleaver | Gargoyle | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Batraal, Gargoyle lists (family evidence: block), from level 1. |
| ✅ | Grim Fate | Gargoyle | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Batraal, Gargoyle lists (family evidence: modern), from level 1. |
| ✅ | Grim Halo | Gargoyle | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Batraal, Gargoyle lists (family evidence: modern), from level 1. |

## Ifrit

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Crimson Cyclone | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ifrit list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Crimson Cyclone | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ifrit list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Eruption | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ifrit list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Eruption | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ifrit list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Eruption | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ifrit list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Eruption | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ifrit list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Eruption | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ifrit list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Eruption | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ifrit list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Hellfire | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ifrit list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Hellfire | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ifrit list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Hellfire | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ifrit list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Hellfire | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ifrit list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Incinerate | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ifrit list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Incinerate | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ifrit list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Radiant Plume | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ifrit list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Radiant Plume | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ifrit list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Radiant Plume | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ifrit list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Radiant Plume | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ifrit list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Radiant Plume | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ifrit list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Sear | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ifrit list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Sear | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Ifrit list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Vulcan Burst | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#152](https://github.com/tagban/xivlegacy-server/pull/152) | On the Ifrit list (family evidence: block), from level 1. Not checked in the client. Knocks back (level 3, [#152](https://github.com/tagban/xivlegacy-server/pull/152)). |
| ⬜ | Vulcan Burst | Ifrit | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#152](https://github.com/tagban/xivlegacy-server/pull/152) | On the Ifrit list (family evidence: block), from level 1. Not checked in the client. Knocks back (level 3, [#152](https://github.com/tagban/xivlegacy-server/pull/152)). |

## Golem

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Boulder Clap | Golem | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Golem list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Boulder Clap | Golem | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Golem list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Heavy Heel | Golem | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Golem list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Heavy Heel | Golem | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Golem list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Landslide | Golem | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Golem list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Landslide | Golem | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Golem list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Molten Core | Golem | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Golem list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Plaincracker | Golem | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Golem list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Plaincracker | Golem | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Golem list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Scree Scatter | Golem | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Golem list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Scree Scatter | Golem | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Golem list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Stone Skull | Golem | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Golem list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | True Grit | Golem | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Golem list (family evidence: modern), from level 1. Not checked in the client. |

## Moogle

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | 100 Needles | Moogle | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Moogle list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Maximoogle | Moogle | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Moogle list (family evidence: ge), from level 1. Not checked in the client. |
| ⬜ | Memento Moogle | Moogle | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Moogle list (family evidence: ge), from level 1. Not checked in the client. |
| ⬜ | Memento Moogle | Moogle | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Moogle list (family evidence: ge), from level 1. Not checked in the client. |
| ⬜ | Memento Moogle | Moogle | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Moogle list (family evidence: ge), from level 1. Not checked in the client. |
| ⬜ | Memento Moogle | Moogle | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Moogle list (family evidence: ge), from level 1. Not checked in the client. |
| ⬜ | Mogdive | Moogle | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Moogle list (family evidence: ge), from level 1. Not checked in the client. |
| ⬜ | Mognesia | Moogle | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Moogle list (family evidence: ge), from level 1. Not checked in the client. |
| ⬜ | Moogle Eye Shot | Moogle | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Moogle list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Moogle-Go-Round | Moogle | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Moogle list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Pom Flare | Moogle | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Moogle list (family evidence: ge), from level 1. Not checked in the client. |
| ⬜ | Whisker Bash | Moogle | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Moogle list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Whisker Charge | Moogle | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Moogle list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Whisker Charge | Moogle | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Moogle list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Whisker Charge | Moogle | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Moogle list (family evidence: block), from level 1. Not checked in the client. |

## Treant

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Arboreal Storm | Treant | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Treant list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Backhand Blow | Treant | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Treant list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Bough Down | Treant | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Treant list (family evidence: ge), from level 1. Not checked in the client. |
| ⬜ | Break | Treant | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Treant list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Canopy | Treant | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Treant list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Entangle | Treant | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Treant list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Photosynthesis | Treant | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Treant list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Pinecone Bomb | Treant | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Treant list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Rise and Fall | Treant | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Treant list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Switch Swipe | Treant | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Treant list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Switch Swipe | Treant | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Treant list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Switch Swipe | Treant | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Treant list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Switch Swipe | Treant | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Treant list (family evidence: modern), from level 1. Not checked in the client. |

## Cyclops

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | 10-tonze Swing | Cyclops | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Coincounter, Cyclops lists (family evidence: block), from level 1. |
| ✅ | 10-tonze Swipe | Cyclops | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Coincounter, Cyclops lists (family evidence: block), from level 1. |
| ✅ | 100-tonze Swing | Cyclops | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Coincounter, Cyclops lists (family evidence: block), from level 1. |
| ✅ | 100-tonze Swing | Cyclops | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Coincounter, Cyclops lists (family evidence: block), from level 1. |
| ✅ | 100-tonze Swing | Cyclops | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Coincounter, Cyclops lists (family evidence: name), from level 1. |
| ✅ | 100-tonze Swipe | Cyclops | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Coincounter, Cyclops lists (family evidence: block), from level 1. |
| ✅ | 100-tonze Swipe | Cyclops | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Coincounter, Cyclops lists (family evidence: name), from level 1. |
| ✅ | Eye of the Beholder | Cyclops | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Coincounter, Cyclops lists (family evidence: block), from level 1. |
| ✅ | Glower | Cyclops | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): forced with !usemove on its boss, it resolves on the player. On the Coincounter, Cyclops lists (family evidence: block), from level 1. |

## Enemy marauder

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Bloodbath | Enemy marauder | 6 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy marauder list (family evidence: name), from level 6. Not checked in the client. |
| ⬜ | Animal Instinct | Enemy marauder | 43 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy marauder list (family evidence: name), from level 43. Not checked in the client. |
| ⬜ | Steel Cyclone | Enemy marauder | 45 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy marauder list (family evidence: name), from level 45. Not checked in the client. |
| ⬜ | Whirlwind | Enemy marauder | 46 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy marauder list (family evidence: name), from level 46. Not checked in the client. |
| ⬜ | Godsbane | Enemy marauder | 50 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy marauder list (family evidence: name), from level 50. Not checked in the client. |

## Enemy pugilist

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Second Wind | Enemy pugilist | 6 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy pugilist list (family evidence: name), from level 6. Not checked in the client. |
| ⬜ | Fists of Wind | Enemy pugilist | 40 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy pugilist list (family evidence: name), from level 40. Not checked in the client. |
| ⬜ | Dragon Kick | Enemy pugilist | 45 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy pugilist list (family evidence: name), from level 45. Not checked in the client. |

## Enemy lancer

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Invigorate | Enemy lancer | 14 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy lancer list (family evidence: name), from level 14. Not checked in the client. |
| ⬜ | Jump | Enemy lancer | 30 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy lancer list (family evidence: name), from level 30. Not checked in the client. |
| ⬜ | Wyvern Dive | Enemy lancer | 38 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy lancer list (family evidence: name), from level 38. Not checked in the client. |
| ⬜ | Dragon's Grasp | Enemy lancer | 42 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy lancer list (family evidence: name), from level 42. Not checked in the client. |
| ⬜ | Ring of Thorns | Enemy lancer | 46 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy lancer list (family evidence: name), from level 46. Not checked in the client. |

## Enemy thaumaturge

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Thunder II | Enemy thaumaturge | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy thaumaturge list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Burn II | Enemy thaumaturge | 3 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy thaumaturge list (family evidence: name), from level 3. Not checked in the client. |
| ⬜ | Blizzard II | Enemy thaumaturge | 4 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy thaumaturge list (family evidence: name), from level 4. Not checked in the client. |
| ⬜ | Slow | Enemy thaumaturge | 8 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy thaumaturge list (family evidence: name), from level 8. Not checked in the client. |
| ⬜ | Fire II | Enemy thaumaturge | 10 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy thaumaturge list (family evidence: name), from level 10. Not checked in the client. |
| ⬜ | Frost II | Enemy thaumaturge | 11 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy thaumaturge list (family evidence: name), from level 11. Not checked in the client. |
| ⬜ | Shock II | Enemy thaumaturge | 19 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy thaumaturge list (family evidence: name), from level 19. Not checked in the client. |
| ⬜ | Paralyze | Enemy thaumaturge | 28 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy thaumaturge list (family evidence: name), from level 28. Not checked in the client. |
| ⬜ | Freeze | Enemy thaumaturge | 35 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy thaumaturge list (family evidence: name), from level 35. Not checked in the client. |
| ⬜ | Blind | Enemy thaumaturge | 38 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy thaumaturge list (family evidence: name), from level 38. Not checked in the client. |
| ⬜ | Shock Spikes II | Enemy thaumaturge | 38 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy thaumaturge list (family evidence: name), from level 38. Not checked in the client. |
| ⬜ | Flare | Enemy thaumaturge | 40 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy thaumaturge list (family evidence: name), from level 40. Not checked in the client. |
| ⬜ | Sleep | Enemy thaumaturge | 42 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy thaumaturge list (family evidence: name), from level 42. Not checked in the client. |
| ⬜ | Stygian Spikes II | Enemy thaumaturge | 42 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy thaumaturge list (family evidence: name), from level 42. Not checked in the client. |
| ⬜ | Burst | Enemy thaumaturge | 50 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy thaumaturge list (family evidence: name), from level 50. Not checked in the client. |

## Enemy conjurer

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Stone II | Enemy conjurer | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy conjurer list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Aero II | Enemy conjurer | 4 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy conjurer list (family evidence: name), from level 4. Not checked in the client. |
| ⬜ | Choke II | Enemy conjurer | 4 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy conjurer list (family evidence: name), from level 4. Not checked in the client. |
| ⬜ | Tornado | Enemy conjurer | 7 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy conjurer list (family evidence: name), from level 7. Not checked in the client. |
| ⬜ | Rasp II | Enemy conjurer | 14 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy conjurer list (family evidence: name), from level 14. Not checked in the client. |
| ⬜ | Quake | Enemy conjurer | 17 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy conjurer list (family evidence: name), from level 17. Not checked in the client. |
| ⬜ | Water II | Enemy conjurer | 21 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy conjurer list (family evidence: name), from level 21. Not checked in the client. |
| ⬜ | Drown II | Enemy conjurer | 24 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy conjurer list (family evidence: name), from level 24. Not checked in the client. |
| ⬜ | Stoneskin II | Enemy conjurer | 26 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy conjurer list (family evidence: name), from level 26. Not checked in the client. |
| ⬜ | Flood | Enemy conjurer | 27 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy conjurer list (family evidence: name), from level 27. Not checked in the client. |
| ⬜ | Silence | Enemy conjurer | 31 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy conjurer list (family evidence: name), from level 31. Not checked in the client. |
| ⬜ | Gravity | Enemy conjurer | 34 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Enemy conjurer list (family evidence: name), from level 34. Not checked in the client. |

## Garuda

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Aerial Blast | Garuda | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Garuda list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Aerial Blast | Garuda | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Garuda list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Aerial Blast | Garuda | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Garuda list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Aerial Blast | Garuda | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Garuda list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Downburst | Garuda | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Garuda list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Eye of the Storm | Garuda | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Garuda list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Featherlance | Garuda | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Garuda list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Featherlance | Garuda | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Garuda list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Great Whirlwind | Garuda | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Garuda list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Mistral Shriek | Garuda | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Garuda list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Mistral Shriek | Garuda | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Garuda list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Mistral Song | Garuda | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Garuda list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Mistral Song | Garuda | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Garuda list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Plumage | Garuda | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Garuda list (family evidence: modern), from level 1. Not checked in the client. |
| ⬜ | Slipstream | Garuda | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Garuda list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Thermal Tumult | Garuda | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Garuda list (family evidence: block), from level 1. Not checked in the client. |
| ⬜ | Wicked Wheel | Garuda | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Garuda list (family evidence: block), from level 1. Not checked in the client. |

## Myrmidon Princess

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Formic Pheromones | Myrmidon Princess | 1 | [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Resolved in the [#165](https://github.com/tagban/xivlegacy-server/pull/165) client sweep; since then it calls three Myrmidon Soldiers (up to six alive) and does no damage, which is not client-checked. On the Myrmidon Princess list (family evidence: name), from level 1. |

## Magitek Vanguard

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Cermet Drill | Magitek Vanguard | 45 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Magitek Vanguard list (family evidence: ge), from level 45. Not checked in the client. |
| ⬜ | Drill Cannon | Magitek Vanguard | 45 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Magitek Vanguard list (family evidence: block), from level 45. Not checked in the client. |
| ⬜ | Overcharge | Magitek Vanguard | 46 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Magitek Vanguard list (family evidence: modern), from level 46. Not checked in the client. |

## Bahamut

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Aetherial Emission | Bahamut | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Bahamut list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Aetherial Eruption | Bahamut | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Bahamut list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Aetherial Eruption | Bahamut | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Bahamut list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Aetherial Eruption | Bahamut | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Bahamut list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Cataclysm | Bahamut | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Bahamut list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Cavernous Maw | Bahamut | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Bahamut list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Megaflare | Bahamut | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Bahamut list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Megaflare | Bahamut | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Bahamut list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Megaflare | Bahamut | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Bahamut list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Megaflare | Bahamut | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Bahamut list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Voidbrume | Bahamut | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Bahamut list (family evidence: name), from level 1. Not checked in the client. |

## Nael van Darnus

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ⬜ | Chaos Thrust | Nael van Darnus | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Nael van Darnus list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Dalamud Dive | Nael van Darnus | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Nael van Darnus list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Dalamud Dive | Nael van Darnus | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Nael van Darnus list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Dalamud Dive | Nael van Darnus | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Nael van Darnus list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Fierce Ravensbeak | Nael van Darnus | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Nael van Darnus list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Iron Chariot | Nael van Darnus | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#152](https://github.com/tagban/xivlegacy-server/pull/152) | On the Nael van Darnus list (family evidence: name), from level 1. Not checked in the client. Knocks back (level 2, [#152](https://github.com/tagban/xivlegacy-server/pull/152)). |
| ⬜ | Lunar Dynamo | Nael van Darnus | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Nael van Darnus list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Lunar Dynamo | Nael van Darnus | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Nael van Darnus list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Plasma Acoustics | Nael van Darnus | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Nael van Darnus list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Ravensbeak | Nael van Darnus | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Nael van Darnus list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Thermionic Beam | Nael van Darnus | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Nael van Darnus list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Thermionic Burst | Nael van Darnus | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Nael van Darnus list (family evidence: name), from level 1. Not checked in the client. |
| ⬜ | Twisting Vice | Nael van Darnus | 1 | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | On the Nael van Darnus list (family evidence: name), from level 1. Not checked in the client. |

## System

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | !usemove GM command | System |  | [#161](https://github.com/tagban/xivlegacy-server/pull/161), [#164](https://github.com/tagban/xivlegacy-server/pull/164) | Client ([#161](https://github.com/tagban/xivlegacy-server/pull/161)): all six Morbol moves fired on command. [#164](https://github.com/tagban/xivlegacy-server/pull/164)'s nearest-monster fallback is not client-checked yet. |
| ✅ | "Readies" announcement | System |  | [#150](https://github.com/tagban/xivlegacy-server/pull/150), [#161](https://github.com/tagban/xivlegacy-server/pull/161) | The battle log shows "&lt;monster> readies &lt;move>." during the wind-up. Client ([#161](https://github.com/tagban/xivlegacy-server/pull/161)): the Morbol's moves readied before landing. |
| ✅ | Magic moves scale with the monster | System |  | [#156](https://github.com/tagban/xivlegacy-server/pull/156) | Client: a level 52 Goblin's Bomb Toss hit for 462 instead of a flat 57. |
| ✅ | Monster move lists | System |  | [#146](https://github.com/tagban/xivlegacy-server/pull/146), [#147](https://github.com/tagban/xivlegacy-server/pull/147), [#148](https://github.com/tagban/xivlegacy-server/pull/148) | 429 of 476 client moves placed in 73 kind, class and boss lists, with level gates (a monster below a move's level can't use it). Families from ZAM and archived 1.0 Gamer Escape pages. |
| ✅ | Monsters face a target just past their reach | System |  | [#160](https://github.com/tagban/xivlegacy-server/pull/160) | Client: the Morbol faces the player while winding up and its Bad Breath hits. |
| ✅ | Monsters use TP moves at 1000 TP | System |  | [#149](https://github.com/tagban/xivlegacy-server/pull/149), [#165](https://github.com/tagban/xivlegacy-server/pull/165) | A monster banks TP and uses a random move that reaches its target, at most one every 10 s. Client ([#165](https://github.com/tagban/xivlegacy-server/pull/165)): Shaula used her own moves at 1000 TP. |
| 🔧 | Monster move client sweep | System |  | [#164](https://github.com/tagban/xivlegacy-server/pull/164) | A !usemove sweep fired 146 of 209 moves; the 63 missed moves wait for a re-sweep with GM spawns. Per-move results are not recorded, so those rows stay Untested. |
| ⬜ | A missed swing pulls the monster | System |  | [#157](https://github.com/tagban/xivlegacy-server/pull/157) | Misses add base hate, so a monster you keep missing fights back. Unit-tested; the client check is still to come. |
| ⬜ | Enemy casters | System |  | [#148](https://github.com/tagban/xivlegacy-server/pull/148), [#149](https://github.com/tagban/xivlegacy-server/pull/149) | Pools with a spell list (12 caster pools) cast a random spell from it. Unit-tested only. |
| ⬜ | Gladiator, archer and weapon-class enemies | System |  | [#151](https://github.com/tagban/xivlegacy-server/pull/151), [#154](https://github.com/tagban/xivlegacy-server/pull/154) | Enemies of those classes, and classless bandits by their weapon, use the player weaponskills at their learn level. Unit-tested only. |
| ⬜ | Knockback moves | System |  | [#152](https://github.com/tagban/xivlegacy-server/pull/152) | Six moves carry the client's knockback bits (strengths guessed). Not checked in the client. |
| ⬜ | Leash and walk home | System |  | [#155](https://github.com/tagban/xivlegacy-server/pull/155) | A monster led over 50 yalms from its spawn drops the fight and walks home. Unit-tested only. |
| ⬜ | Level 1-20 monster stats | System |  | [#172](https://github.com/tagban/xivlegacy-server/pull/172) | Monster fallback stats size a same-level swing to about 7% of the player's HP and TP moves to 17-24%. Unit-tested against retail captures. |
| ⬜ | Monster status moves | System |  | [#153](https://github.com/tagban/xivlegacy-server/pull/153), [#158](https://github.com/tagban/xivlegacy-server/pull/158) | Moves inflict Sleep, Petrify, Poison, Bind, Stun and Slow, and carry their 1.0 element and type. Unit-tested only. |

## Dungeons

|  | Name | Family | Level | PRs | Notes |
|---|---|---|---|---|---|
| ✅ | Dungeon boss pools and move lists | Dungeons |  | [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Ten bosses have pools and their own move lists and can be spawned with !spawn. Client: 53 of 55 moves resolve; the other two are the Chimera's positional moves. |
| ✅ | Toto-Rak bosses placed | Dungeons |  | [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Antares, Sargas and Shaula stand in their chambers in every Toto-Rak copy. Client: all three in place; Shaula auto-attacks and uses her moves. |
| ⬜ | Batraal calls Purgatory Knights | Dungeons |  | [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Chthonic Call calls two Purgatory Knights, up to four alive. Not client-checked. |
| ⬜ | Dzemael Darkhold, Aurum Vale and Cutter's Cry bosses placed | Dungeons |  | [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Batraal, All-seeing Eye, Soulgazer, Coincounter, Miser's Mistress, Myrmidon Princess and the Chimera are not placed yet. Those dungeons wait for monster lists per area. |
| ⬜ | Myrmidon Princess calls Myrmidon Soldiers | Dungeons |  | [#165](https://github.com/tagban/xivlegacy-server/pull/165) | Formic Pheromones calls three Myrmidon Soldiers that engage her target, up to six alive. Not client-checked. |
| ⬜ | Unspawned dungeon monster classes | Dungeons |  | [#165](https://github.com/tagban/xivlegacy-server/pull/165) | 19 dungeon classes now have pools (bastard mite, purgatory knight, giltrap, myrmidon soldier...), but only the boss adds spawn. The nine tunnel worm classes are left out (no class path). |
