# Recipes

As of **2026-11-20**. Back to [[Status]].

Synthesis work: [#270](https://github.com/tagban/xivlegacy-server/pull/270), [#278](https://github.com/tagban/xivlegacy-server/pull/278), [#282](https://github.com/tagban/xivlegacy-server/pull/282). Untested rows: Client-crafted at level 43

Every recipe in gamedata_recipes (5,384, ported from Meteor). Synthesis works class by class: the right class and level, materials and crystals used, quality, HQ results and crafting EXP (#270, #278, #282). A recipe moves to Working once the client recipe sweep has crafted it: the test client gets the materials with GM commands, crafts the recipe at its level and checks the result, materials, crystals and EXP. The sweep is working through all 5,384.

✅ Working: tested in the client · 🔧 In progress: being worked on now · ❌ Not working: known broken · ⬜ Untested: no client run recorded yet (not the same as broken)

| Class | ✅ | 🔧 | ❌ | ⬜ | Total | Done | State |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Carpenter](Status-Recipes-Carpenter) | 386 | 0 | 0 | 0 | 386 | 100% | Finished |
| [Blacksmith](Status-Recipes-Blacksmith) | 389 | 0 | 0 | 0 | 389 | 100% | Finished |
| [Armorer](Status-Recipes-Armorer) | 401 | 0 | 0 | 0 | 401 | 100% | Finished |
| [Goldsmith](Status-Recipes-Goldsmith) | 531 | 0 | 0 | 0 | 531 | 100% | Finished |
| [Leatherworker](Status-Recipes-Leatherworker) | 1053 | 0 | 0 | 0 | 1053 | 100% | Finished |
| [Weaver](Status-Recipes-Weaver) | 2118 | 0 | 0 | 0 | 2118 | 100% | Finished |
| [Alchemist](Status-Recipes-Alchemist) | 329 | 0 | 0 | 0 | 329 | 100% | Finished |
| [Culinarian](Status-Recipes-Culinarian) | 177 | 0 | 0 | 0 | 177 | 100% | Finished |
| **All** | 5384 | 0 | 0 | 0 | 5384 | 100% | 8 of 8 classes finished |
