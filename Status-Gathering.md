# Gathering

As of **2026-11-16**. Back to [[Status]].

Gathering point areas: one row per kind, region and grade, with the items ZAM lists for it. The 1.23b client has minigames for mining, logging and fishing (quarrying and harvesting rows use those minigames; spearfishing pools are listed under Fishing). The client holds no point positions, so each area is placed near a camp of matching level (our choice). In progress means mapped but not placed; Working means placed on the server and gathered in the client.

✅ Working: tested in the client · 🔧 In progress: being worked on now · ❌ Not working: known broken · ⬜ Untested: no client run recorded yet (not the same as broken)

| Group | ✅ | 🔧 | ❌ | ⬜ | Total | Done |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| [Mining](#mining) | 5 | 13 | 0 | 0 | 18 | 28% |
| [Logging](#logging) | 5 | 13 | 0 | 0 | 18 | 28% |
| [Fishing](#fishing) | 5 | 39 | 0 | 0 | 44 | 11% |
| [Quarrying](#quarrying) | 0 | 17 | 0 | 0 | 17 | 0% |
| [Harvesting](#harvesting) | 0 | 17 | 0 | 0 | 17 | 0% |
| **All** | 15 | 99 | 0 | 0 | 114 | 13% |

## Mining

|  | Name | Region | Place | Level | PRs | Notes |
|---|---|---|---|---|---|---|
| ✅ | Mining grade 1 | Thanalan | Black Brush | 1 | [#272](https://github.com/tagban/xivlegacy-server/pull/272), [#271](https://github.com/tagban/xivlegacy-server/pull/271), [#269](https://github.com/tagban/xivlegacy-server/pull/269) | Client-tested 2026-11-14 as Miner 5: Mine (Aim/Strike) from the point gave 3 Rock Salt and 100 EXP (grade 1). |
| ✅ | Mining grade 2 | Thanalan | Drybone | 11 | [#272](https://github.com/tagban/xivlegacy-server/pull/272), [#271](https://github.com/tagban/xivlegacy-server/pull/271), [#269](https://github.com/tagban/xivlegacy-server/pull/269) | Client-tested 2026-11-14 as Miner 15: Mine (Aim/Strike) from the point gave 3 Raw Sphene and 160 EXP (grade 2). |
| ✅ | Mining grade 3 | Thanalan | Horizon's Edge | 21 | [#272](https://github.com/tagban/xivlegacy-server/pull/272), [#271](https://github.com/tagban/xivlegacy-server/pull/271), [#269](https://github.com/tagban/xivlegacy-server/pull/269) | Client-tested 2026-11-14 as Miner 25: Mine (Aim/Strike) from the point gave 3 Raw Heliodor and 220 EXP (grade 3). |
| ✅ | Mining grade 4 | Thanalan | Nophica's Wells | 31 | [#272](https://github.com/tagban/xivlegacy-server/pull/272), [#271](https://github.com/tagban/xivlegacy-server/pull/271), [#269](https://github.com/tagban/xivlegacy-server/pull/269) | Client-tested 2026-11-14 as Miner 35: Mine (Aim/Strike) from the point gave 3 Raw Amber and 280 EXP (grade 4). |
| ✅ | Mining grade 5 | Thanalan | Halatali | 41 | [#272](https://github.com/tagban/xivlegacy-server/pull/272), [#271](https://github.com/tagban/xivlegacy-server/pull/271), [#269](https://github.com/tagban/xivlegacy-server/pull/269) | Client-tested 2026-11-14 as Miner 45: Mine (Aim/Strike) from the point gave 3 Raw Amber and 340 EXP (grade 5). |
| 🔧 | Mining grade 1 | La Noscea | Bearded Rock | 1 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Mining grade 1 | The Black Shroud | Bentbranch | 1 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Mining grade 2 | La Noscea | Skull Valley | 11 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Mining grade 2 | The Black Shroud | Emerald Moss | 11 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Mining grade 3 | La Noscea | Bloodshore | 21 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Mining grade 3 | The Black Shroud | Tranquil Paths | 21 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Mining grade 4 | La Noscea | Cedarwood | 31 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Mining grade 4 | The Black Shroud | Humblehearth | 31 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Mining grade 4 | Coerthas | The Fields of Glory | 31 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Mining grade 5 | La Noscea | Iron Lake | 41 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Mining grade 5 | The Black Shroud | Treespeak | 41 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Mining grade 5 | Thanalan | Nanawa Mines | 41 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Mining grade 5 | Coerthas | Dragonhead | 41 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |

## Logging

|  | Name | Region | Place | Level | PRs | Notes |
|---|---|---|---|---|---|---|
| ✅ | Logging grade 1 | The Black Shroud | Bentbranch | 1 | [#273](https://github.com/tagban/xivlegacy-server/pull/273), [#272](https://github.com/tagban/xivlegacy-server/pull/272) | Client-tested 2026-11-14 as Botanist 5: Log (Felling, Chop) from the point gave 3 Maple Sap and 100 EXP (grade 1). |
| ✅ | Logging grade 2 | The Black Shroud | Emerald Moss | 11 | [#273](https://github.com/tagban/xivlegacy-server/pull/273), [#272](https://github.com/tagban/xivlegacy-server/pull/272) | Client-tested 2026-11-14 as Botanist 15: Log (Felling, Chop) from the point gave 3 Maple Sap and 160 EXP (grade 2). |
| ✅ | Logging grade 3 | The Black Shroud | Tranquil Paths | 21 | [#273](https://github.com/tagban/xivlegacy-server/pull/273), [#272](https://github.com/tagban/xivlegacy-server/pull/272) | Client-tested 2026-11-14 as Botanist 25: Log (Felling, Chop) from the point gave 3 Matron's Mistletoe and 220 EXP (grade 3). |
| ✅ | Logging grade 4 | The Black Shroud | Humblehearth | 31 | [#273](https://github.com/tagban/xivlegacy-server/pull/273), [#272](https://github.com/tagban/xivlegacy-server/pull/272) | Client-tested 2026-11-14 as Botanist 35: Log (Felling, Chop) from the point gave 3 Salt Leek and 280 EXP (grade 4). |
| ✅ | Logging grade 5 | The Black Shroud | Treespeak | 41 | [#273](https://github.com/tagban/xivlegacy-server/pull/273), [#272](https://github.com/tagban/xivlegacy-server/pull/272) | Client-tested 2026-11-14 as Botanist 45: Log (Felling, Chop) from the point gave 3 Oak Branch and 340 EXP (grade 5). |
| 🔧 | Logging grade 1 | La Noscea | Bearded Rock | 1 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Logging grade 1 | Thanalan | Black Brush | 1 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Logging grade 2 | La Noscea | Skull Valley | 11 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Logging grade 2 | Thanalan | Drybone | 11 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Logging grade 3 | La Noscea | Bloodshore | 21 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Logging grade 3 | Thanalan | Horizon's Edge | 21 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Logging grade 4 | La Noscea | Cedarwood | 31 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Logging grade 4 | Thanalan | Nophica's Wells | 31 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Logging grade 4 | Coerthas | The Fields of Glory | 31 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Logging grade 5 | La Noscea | Iron Lake | 41 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Logging grade 5 | The Black Shroud | Nine Ivies | 41 | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | 3 points placed, same code as Bentbranch (client-tested there); not run here yet. |
| 🔧 | Logging grade 5 | Thanalan | Halatali | 41 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Logging grade 5 | Coerthas | Dragonhead | 41 |  | Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |

## Fishing

|  | Name | Region | Place | Level | PRs | Notes |
|---|---|---|---|---|---|---|
| ✅ | Fishing grade 1 | La Noscea | Bearded Rock | 1 | [#273](https://github.com/tagban/xivlegacy-server/pull/273), [#272](https://github.com/tagban/xivlegacy-server/pull/272) | Client-tested 2026-11-14 as Fisher 5: Fish (Wait, bite, Jig) from the point gave 3 Tiger Cod and 100 EXP (grade 1). |
| ✅ | Fishing grade 2 | The Black Shroud | Emerald Moss | 11 | [#273](https://github.com/tagban/xivlegacy-server/pull/273), [#272](https://github.com/tagban/xivlegacy-server/pull/272) | Client-tested 2026-11-14 as Fisher 15: Fish (Wait, bite, Jig) from the point gave 3 Yugr'am Salmon and 160 EXP (grade 2). |
| ✅ | Fishing grade 3 | La Noscea | Bloodshore | 21 | [#273](https://github.com/tagban/xivlegacy-server/pull/273), [#272](https://github.com/tagban/xivlegacy-server/pull/272) | Client-tested 2026-11-14 as Fisher 25: Fish (Wait, bite, Jig) from the point gave 3 Bianaq Bream and 220 EXP (grade 3). |
| ✅ | Fishing grade 4 | Thanalan | Nophica's Wells | 31 | [#273](https://github.com/tagban/xivlegacy-server/pull/273), [#272](https://github.com/tagban/xivlegacy-server/pull/272) | Client-tested 2026-11-14 as Fisher 35: Fish (Wait, bite, Jig) from the point gave 3 Crayfish and 280 EXP (grade 4). |
| ✅ | Fishing grade 5 | La Noscea | Iron Lake | 41 | [#273](https://github.com/tagban/xivlegacy-server/pull/273), [#272](https://github.com/tagban/xivlegacy-server/pull/272) | Client-tested 2026-11-14 as Fisher 45: Fish (Wait, bite, Jig) from the point gave 3 Dark Bass and 340 EXP (grade 5). |
| 🔧 | Fishing grade None | Limsa Lominsa | Limsa Lominsa |  | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | The fishing window works (Wait, bite, Jig; tested on a test point), but no fishing spots are placed yet: they need water positions. |
| 🔧 | Fishing grade None | Mistbeard Cove | Mistbeard Cove |  | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | The fishing window works (Wait, bite, Jig; tested on a test point), but no fishing spots are placed yet: they need water positions. |
| 🔧 | Fishing grade None | Cassiopeia Hollow | Cassiopeia Hollow |  | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | The fishing window works (Wait, bite, Jig; tested on a test point), but no fishing spots are placed yet: they need water positions. |
| 🔧 | Fishing grade None | Gridania | Gridania |  | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | The fishing window works (Wait, bite, Jig; tested on a test point), but no fishing spots are placed yet: they need water positions. |
| 🔧 | Fishing grade None | The Mun Tuy Cellars | The Mun Tuy Cellars |  | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | The fishing window works (Wait, bite, Jig; tested on a test point), but no fishing spots are placed yet: they need water positions. |
| 🔧 | Fishing grade None | The Tam Tara Deepcroft | The Tam Tara Deepcroft |  | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | The fishing window works (Wait, bite, Jig; tested on a test point), but no fishing spots are placed yet: they need water positions. |
| 🔧 | Fishing grade None | Ul'dah | Ul'dah |  | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | The fishing window works (Wait, bite, Jig; tested on a test point), but no fishing spots are placed yet: they need water positions. |
| 🔧 | Fishing grade 1 | The Black Shroud | Bentbranch | 1 | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | No fishing spot yet: no place found where the client lights Fish (parked in STUCK.md). The fishing window itself is client-tested at other camps. |
| 🔧 | Fishing grade 1 | Thanalan | Black Brush | 1 | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | No fishing spot yet: no place found where the client lights Fish (parked in STUCK.md). The fishing window itself is client-tested at other camps. |
| 🔧 | Fishing grade 1 | La Noscea | Bearded Rock | 1 |  | Spearfishing pool; 1.23b retired the Spearfish command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Fishing grade 1 | The Black Shroud | Bentbranch | 1 |  | Spearfishing pool; 1.23b retired the Spearfish command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Fishing grade 1 | Thanalan | Black Brush | 1 |  | Spearfishing pool; 1.23b retired the Spearfish command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Fishing grade 2 | La Noscea | Skull Valley | 11 | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | Fishing spot placed (the client lights Fish there); same code as the client-tested camps, not run here yet. |
| 🔧 | Fishing grade 2 | Thanalan | Drybone | 11 | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | No fishing spot yet: no place found where the client lights Fish (parked in STUCK.md). The fishing window itself is client-tested at other camps. |
| 🔧 | Fishing grade 2 | La Noscea | Skull Valley | 11 |  | Spearfishing pool; 1.23b retired the Spearfish command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Fishing grade 2 | The Black Shroud | Emerald Moss | 11 |  | Spearfishing pool; 1.23b retired the Spearfish command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Fishing grade 2 | Thanalan | Drybone | 11 |  | Spearfishing pool; 1.23b retired the Spearfish command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Fishing grade 3 | The Black Shroud | Tranquil Paths | 21 | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | Fishing spot placed (the client lights Fish there); same code as the client-tested camps, not run here yet. |
| 🔧 | Fishing grade 3 | Thanalan | Horizon's Edge | 21 | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | Fishing spot placed (the client lights Fish there); same code as the client-tested camps, not run here yet. |
| 🔧 | Fishing grade 3 | La Noscea | Bloodshore | 21 |  | Spearfishing pool; 1.23b retired the Spearfish command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Fishing grade 3 | The Black Shroud | Tranquil Paths | 21 |  | Spearfishing pool; 1.23b retired the Spearfish command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Fishing grade 3 | Thanalan | Horizon's Edge | 21 |  | Spearfishing pool; 1.23b retired the Spearfish command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Fishing grade 4 | La Noscea | Cedarwood | 31 | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | Fishing spot placed (the client lights Fish there); same code as the client-tested camps, not run here yet. |
| 🔧 | Fishing grade 4 | The Black Shroud | Humblehearth | 31 | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | Fishing spot placed (the client lights Fish there); same code as the client-tested camps, not run here yet. |
| 🔧 | Fishing grade 4 | Coerthas | The Fields of Glory | 31 | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | Fishing spot placed (the client lights Fish there); same code as the client-tested camps, not run here yet. |
| 🔧 | Fishing grade 4 | La Noscea | Cedarwood | 31 |  | Spearfishing pool; 1.23b retired the Spearfish command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Fishing grade 4 | The Black Shroud | Humblehearth | 31 |  | Spearfishing pool; 1.23b retired the Spearfish command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Fishing grade 4 | Thanalan | Nophica's Wells | 31 |  | Spearfishing pool; 1.23b retired the Spearfish command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Fishing grade 4 | Coerthas | The Fields of Glory | 31 |  | Spearfishing pool; 1.23b retired the Spearfish command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Fishing grade 5 | La Noscea | Bald Knoll | 41 | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | Fishing spot placed (the client lights Fish there); same code as the client-tested camps, not run here yet. |
| 🔧 | Fishing grade 5 | The Black Shroud | Nine Ivies | 41 | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | Fishing spot placed (the client lights Fish there); same code as the client-tested camps, not run here yet. |
| 🔧 | Fishing grade 5 | Thanalan | Broken Water | 41 | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | No fishing spot yet: no place found where the client lights Fish (parked in STUCK.md). The fishing window itself is client-tested at other camps. |
| 🔧 | Fishing grade 5 | Thanalan | Halatali | 41 | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | Fishing spot placed (the client lights Fish there); same code as the client-tested camps, not run here yet. |
| 🔧 | Fishing grade 5 | Coerthas | Dragonhead | 41 | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | No fishing spot yet: no place found where the client lights Fish (parked in STUCK.md). The fishing window itself is client-tested at other camps. |
| 🔧 | Fishing grade 5 | Coerthas | Riversmeet | 41 | [#273](https://github.com/tagban/xivlegacy-server/pull/273) | Fishing spot placed (the client lights Fish there); same code as the client-tested camps, not run here yet. |
| 🔧 | Fishing grade 5 | La Noscea | Iron Lake | 41 |  | Spearfishing pool; 1.23b retired the Spearfish command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Fishing grade 5 | The Black Shroud | Nine Ivies | 41 |  | Spearfishing pool; 1.23b retired the Spearfish command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Fishing grade 5 | Thanalan | Halatali | 41 |  | Spearfishing pool; 1.23b retired the Spearfish command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Fishing grade 5 | Coerthas | Dragonhead | 41 |  | Spearfishing pool; 1.23b retired the Spearfish command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |

## Quarrying

|  | Name | Region | Place | Level | PRs | Notes |
|---|---|---|---|---|---|---|
| 🔧 | Quarrying grade 1 | La Noscea | Bearded Rock | 1 |  | Quarry pool; 1.23b retired the Quarry command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Quarrying grade 1 | The Black Shroud | Bentbranch | 1 |  | Quarry pool; 1.23b retired the Quarry command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Quarrying grade 1 | Thanalan | Black Brush | 1 |  | Quarry pool; 1.23b retired the Quarry command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Quarrying grade 2 | La Noscea | Skull Valley | 11 |  | Quarry pool; 1.23b retired the Quarry command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Quarrying grade 2 | The Black Shroud | Emerald Moss | 11 |  | Quarry pool; 1.23b retired the Quarry command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Quarrying grade 2 | Thanalan | Drybone | 11 |  | Quarry pool; 1.23b retired the Quarry command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Quarrying grade 3 | La Noscea | Bloodshore | 21 |  | Quarry pool; 1.23b retired the Quarry command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Quarrying grade 3 | The Black Shroud | Tranquil Paths | 21 |  | Quarry pool; 1.23b retired the Quarry command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Quarrying grade 3 | Thanalan | Horizon's Edge | 21 |  | Quarry pool; 1.23b retired the Quarry command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Quarrying grade 4 | La Noscea | Cedarwood | 31 |  | Quarry pool; 1.23b retired the Quarry command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Quarrying grade 4 | The Black Shroud | Humblehearth | 31 |  | Quarry pool; 1.23b retired the Quarry command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Quarrying grade 4 | Thanalan | Nophica's Wells | 31 |  | Quarry pool; 1.23b retired the Quarry command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Quarrying grade 4 | Coerthas | The Fields of Glory | 31 |  | Quarry pool; 1.23b retired the Quarry command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Quarrying grade 5 | La Noscea | Iron Lake | 41 |  | Quarry pool; 1.23b retired the Quarry command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Quarrying grade 5 | The Black Shroud | Treespeak | 41 |  | Quarry pool; 1.23b retired the Quarry command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Quarrying grade 5 | Thanalan | Halatali | 41 |  | Quarry pool; 1.23b retired the Quarry command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Quarrying grade 5 | Coerthas | Dragonhead | 41 |  | Quarry pool; 1.23b retired the Quarry command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |

## Harvesting

|  | Name | Region | Place | Level | PRs | Notes |
|---|---|---|---|---|---|---|
| 🔧 | Harvesting grade 1 | La Noscea | Bearded Rock | 1 |  | Harvest pool; 1.23b retired the Harvest command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Harvesting grade 1 | The Black Shroud | Bentbranch | 1 |  | Harvest pool; 1.23b retired the Harvest command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Harvesting grade 1 | Thanalan | Black Brush | 1 |  | Harvest pool; 1.23b retired the Harvest command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Harvesting grade 2 | La Noscea | Skull Valley | 11 |  | Harvest pool; 1.23b retired the Harvest command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Harvesting grade 2 | The Black Shroud | Emerald Moss | 11 |  | Harvest pool; 1.23b retired the Harvest command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Harvesting grade 2 | Thanalan | Drybone | 11 |  | Harvest pool; 1.23b retired the Harvest command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Harvesting grade 3 | La Noscea | Bloodshore | 21 |  | Harvest pool; 1.23b retired the Harvest command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Harvesting grade 3 | The Black Shroud | Tranquil Paths | 21 |  | Harvest pool; 1.23b retired the Harvest command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Harvesting grade 3 | Thanalan | Horizon's Edge | 21 |  | Harvest pool; 1.23b retired the Harvest command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Harvesting grade 4 | La Noscea | Cedarwood | 31 |  | Harvest pool; 1.23b retired the Harvest command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Harvesting grade 4 | The Black Shroud | Humblehearth | 31 |  | Harvest pool; 1.23b retired the Harvest command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Harvesting grade 4 | Thanalan | Nophica's Wells | 31 |  | Harvest pool; 1.23b retired the Harvest command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Harvesting grade 4 | Coerthas | The Fields of Glory | 31 |  | Harvest pool; 1.23b retired the Harvest command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Harvesting grade 5 | La Noscea | Iron Lake | 41 |  | Harvest pool; 1.23b retired the Harvest command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Harvesting grade 5 | The Black Shroud | Treespeak | 41 |  | Harvest pool; 1.23b retired the Harvest command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Harvesting grade 5 | Thanalan | Halatali | 41 |  | Harvest pool; 1.23b retired the Harvest command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
| 🔧 | Harvesting grade 5 | Coerthas | Dragonhead | 41 |  | Harvest pool; 1.23b retired the Harvest command. Items were mapped (mozk-tabetai 1.x pool); the point was not placed yet. |
