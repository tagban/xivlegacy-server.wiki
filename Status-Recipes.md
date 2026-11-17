# Recipes

As of **2026-11-17**. Back to [[Status]].

Synthesis work: [#270](https://github.com/tagban/xivlegacy-server/pull/270), [#278](https://github.com/tagban/xivlegacy-server/pull/278), [#282](https://github.com/tagban/xivlegacy-server/pull/282). Untested rows: Passes the server's bulk check (materials, crystals, level, result: recipe_check.csv); not run one by one in the client. One recipe per craft per level band was client-tested and passed.

Every recipe in gamedata_recipes (5,384, ported from Meteor). Synthesis works class by class: the right class and level, materials and crystals used, quality, HQ results and crafting EXP (#270, #278, #282). A recipe moves to Working once the client recipe sweep has crafted it: the test client gets the materials with GM commands, crafts the recipe at its level and checks the result, materials, crystals and EXP. The sweep is working through all 5,384.

✅ Working: tested in the client · 🔧 In progress: being worked on now · ❌ Not working: known broken · ⬜ Untested: no client run recorded yet (not the same as broken)

| Class | ✅ | 🔧 | ❌ | ⬜ | Total | Done | State |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [Carpenter](Status-Recipes-Carpenter) | 386 | 0 | 0 | 0 | 386 | 100% | Finished |
| [Blacksmith](Status-Recipes-Blacksmith) | 389 | 0 | 0 | 0 | 389 | 100% | Finished |
| [Armorer](Status-Recipes-Armorer) | 400 | 0 | 0 | 1 | 401 | 100% | Under way |
| [Goldsmith](Status-Recipes-Goldsmith) | 529 | 0 | 0 | 2 | 531 | 100% | Under way |
| [Leatherworker](Status-Recipes-Leatherworker) | 1053 | 0 | 0 | 0 | 1053 | 100% | Finished |
| [Weaver](Status-Recipes-Weaver) | 2117 | 0 | 0 | 1 | 2118 | 100% | Under way |
| [Alchemist](Status-Recipes-Alchemist) | 112 | 0 | 0 | 217 | 329 | 34% | Under way |
| [Culinarian](Status-Recipes-Culinarian) | 59 | 0 | 0 | 118 | 177 | 33% | Under way |
| **All** | 5045 | 0 | 0 | 339 | 5384 | 94% | 3 of 8 classes finished |
