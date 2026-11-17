# Item functions

As of **2026-11-17**. Back to [[Status]].

Every usable item (isUseable = 1, 343) plus item-system functions. ItemCommand handles only potions (HP/MP/TP restore) and food/medicine (Well Fed with stat bonuses); other usable categories are refused.

✅ Working: tested in the client · 🔧 In progress: being worked on now · ❌ Not working: known broken · ⬜ Untested: no client run recorded yet (not the same as broken)

| Group | ✅ | 🔧 | ❌ | ⬜ | Total | Done |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| [CmnBadStatusItem](#cmnbadstatusitem) | 0 | 0 | 0 | 8 | 8 | 0% |
| [CmnGoodStatusItem](#cmngoodstatusitem) | 0 | 0 | 0 | 27 | 27 | 0% |
| [CmnRemoveStatusItem](#cmnremovestatusitem) | 0 | 0 | 0 | 8 | 8 | 0% |
| [EnchantMedicineItem](#enchantmedicineitem) | 0 | 0 | 0 | 29 | 29 | 0% |
| [FoodItem](#fooditem) | 1 | 0 | 0 | 242 | 243 | 0% |
| [PotionItem](#potionitem) | 1 | 0 | 0 | 24 | 25 | 4% |
| [RaiseItem](#raiseitem) | 0 | 0 | 0 | 3 | 3 | 0% |
| [System](#system) | 5 | 0 | 0 | 5 | 10 | 50% |
| **All** | 7 | 0 | 0 | 346 | 353 | 2% |

## CmnBadStatusItem

|  | Name | Kind | PRs | Notes |
|---|---|---|---|---|
| ⬜ | Blinding Potion | CmnBadStatusItem |  | Not handled: ItemCommand refuses CmnBadStatusItem items ("cannot be used now"). |
| ⬜ | Disabling Potion | CmnBadStatusItem |  | Not handled: ItemCommand refuses CmnBadStatusItem items ("cannot be used now"). |
| ⬜ | Paralyzing Potion | CmnBadStatusItem |  | Not handled: ItemCommand refuses CmnBadStatusItem items ("cannot be used now"). |
| ⬜ | Poisoning Potion | CmnBadStatusItem |  | Not handled: ItemCommand refuses CmnBadStatusItem items ("cannot be used now"). |
| ⬜ | Silencing Potion | CmnBadStatusItem |  | Not handled: ItemCommand refuses CmnBadStatusItem items ("cannot be used now"). |
| ⬜ | Sleeping Potion | CmnBadStatusItem |  | Not handled: ItemCommand refuses CmnBadStatusItem items ("cannot be used now"). |
| ⬜ | Smothering Potion | CmnBadStatusItem |  | Not handled: ItemCommand refuses CmnBadStatusItem items ("cannot be used now"). |
| ⬜ | Venom Potion | CmnBadStatusItem |  | Not handled: ItemCommand refuses CmnBadStatusItem items ("cannot be used now"). |

## CmnGoodStatusItem

|  | Name | Kind | PRs | Notes |
|---|---|---|---|---|
| ⬜ | Bombard Bloom | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Cherry Confetti | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Company-issue Engineering Manual | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Company-issue Engineering Manual II | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Company-issue Survival Manual | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Company-issue Survival Manual II | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Flame Tracer | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Gridanian Sparkler | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Ironhide Unguent | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Ironwill Unguent | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Lominsan Sparkler | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Lunar Curtain | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Magicked Prism (Crimson Star) | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Magicked Prism (Emerald Star) | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Magicked Prism (Harbor Herald) | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Magicked Prism (Immortal Flames) | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Magicked Prism (Indigo Star) | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Magicked Prism (Maelstrom) | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Magicked Prism (Mythril Eye) | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Magicked Prism (The Raven) | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Magicked Prism (Twin Adder) | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Peach Confetti | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Sanction | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Serpent Tracer | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Storm Tracer | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | Ul'dahn Sparkler | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |
| ⬜ | [en] | CmnGoodStatusItem |  | Not handled: ItemCommand refuses CmnGoodStatusItem items ("cannot be used now"). |

## CmnRemoveStatusItem

|  | Name | Kind | PRs | Notes |
|---|---|---|---|---|
| ⬜ | Blood Drops | CmnRemoveStatusItem |  | Not handled: ItemCommand refuses CmnRemoveStatusItem items ("cannot be used now"). |
| ⬜ | Dawn Drops | CmnRemoveStatusItem |  | Not handled: ItemCommand refuses CmnRemoveStatusItem items ("cannot be used now"). |
| ⬜ | Eye Drops | CmnRemoveStatusItem |  | Not handled: ItemCommand refuses CmnRemoveStatusItem items ("cannot be used now"). |
| ⬜ | Gold Needle | CmnRemoveStatusItem |  | Not handled: ItemCommand refuses CmnRemoveStatusItem items ("cannot be used now"). |
| ⬜ | Heart Drops | CmnRemoveStatusItem |  | Not handled: ItemCommand refuses CmnRemoveStatusItem items ("cannot be used now"). |
| ⬜ | Lung Drops | CmnRemoveStatusItem |  | Not handled: ItemCommand refuses CmnRemoveStatusItem items ("cannot be used now"). |
| ⬜ | Spine Drops | CmnRemoveStatusItem |  | Not handled: ItemCommand refuses CmnRemoveStatusItem items ("cannot be used now"). |
| ⬜ | Throat Drops | CmnRemoveStatusItem |  | Not handled: ItemCommand refuses CmnRemoveStatusItem items ("cannot be used now"). |

## EnchantMedicineItem

|  | Name | Kind | PRs | Notes |
|---|---|---|---|---|
| ⬜ | Bloodwall Hi-potion | EnchantMedicineItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Bloodwall Mega-potion | EnchantMedicineItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Bloodwall Potion | EnchantMedicineItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Giant's Drink | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: HP +6%. |
| ⬜ | Hi-potion of Dexterity | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Accuracy +20% (max 30); type 30: 60; DEX +18%. |
| ⬜ | Hi-potion of Intelligence | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Attack magic +20% (max 30); type 30: 60; INT +18%. |
| ⬜ | Hi-potion of Mind | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Healing magic +20% (max 30); type 30: 60; MND +18%. |
| ⬜ | Hi-potion of Piety | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Magic evasion +20% (max 30); type 30: 60; PIE +18%. |
| ⬜ | Hi-potion of Strength | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Attack +22% (max 30); type 30: 90; STR +18%. |
| ⬜ | Hi-potion of Vitality | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Defense +22% (max 30); type 30: 90; VIT +18%. |
| ⬜ | Maddening Potion | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: type 15052: 100. |
| ⬜ | Manawall Hi-potion | EnchantMedicineItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Manawall Mega-potion | EnchantMedicineItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Manawall Potion | EnchantMedicineItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Mega-potion of Dexterity | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Accuracy +16% (max 40); type 40: 80; DEX +14%. |
| ⬜ | Mega-potion of Intelligence | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Attack magic +16% (max 40); type 40: 80; INT +14%. |
| ⬜ | Mega-potion of Mind | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Healing magic +16% (max 40); type 40: 80; MND +14%. |
| ⬜ | Mega-potion of Piety | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Magic evasion +16% (max 40); type 40: 80; PIE +14%. |
| ⬜ | Mega-potion of Strength | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Attack +18% (max 40); type 40: 125; STR +14%. |
| ⬜ | Mega-potion of Vitality | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Defense +18% (max 40); type 40: 125; VIT +14%. |
| ⬜ | Muscle Restorative | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: HP +5%. |
| ⬜ | Nerve Drops | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: type 15052: -80. |
| ⬜ | Over-aspected Crystal | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Attack magic +20% (max 90); type 90: 60; Attack +22%. |
| ⬜ | Potion of Dexterity | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Accuracy +24% (max 20); type 20: 40; DEX +22%. |
| ⬜ | Potion of Intelligence | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Attack magic +24% (max 20); type 20: 40; INT +22%. |
| ⬜ | Potion of Mind | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Healing magic +24% (max 20); type 20: 40; MND +22%. |
| ⬜ | Potion of Piety | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Magic evasion +24% (max 20); type 20: 40; PIE +22%. |
| ⬜ | Potion of Strength | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Attack +26% (max 20); type 20: 45; STR +22%. |
| ⬜ | Potion of Vitality | EnchantMedicineItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Defense +26% (max 20); type 20: 45; VIT +22%. |

## FoodItem

|  | Name | Kind | PRs | Notes |
|---|---|---|---|---|
| ✅ | Boiled Egg | FoodItem | [#9](https://github.com/tagban/xivlegacy-server/pull/9) | Client: Well Fed, 30:00, max HP +15% (cap 30). Effects: HP +15% |
| ⬜ | Acorn Cookie | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: VIT +3% (max 41); type 41: 6; Defense +8%. |
| ⬜ | Ala Mhigan Fighting Fish | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Aldgoat Chuck | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Aldgoat Milk | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Perception +20% (max 5); type 5: 5; Craftsmanship +20%. |
| ⬜ | Aldgoat Steak | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: STR +4% (max 30); type 30: 5; Attack +9%. |
| ⬜ | Allagan Snail | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Alligator Garfish | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Alligator Pear | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Alligator Salad | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Gathering +16% (max 22); VIT +4% (max 11); type 22: 11 (max 5); Evasion +8%. |
| ⬜ | Aloe | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Alpine Parsnip | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Antelope Shank | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Apkallu Egg | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Apkallu Omelette | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: HP +5%. |
| ⬜ | Apple Juice | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Magic craftsmanship +14% (max 120); type 120: 12; MP +7%. |
| ⬜ | Apple Tart | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: INT +5% (max 10); type 10: 4; Attack magic +10%. |
| ⬜ | Ash Tuna | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Baked Sole | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Control +9% (max 15); INT +4% (max 7); type 15: 7 (max 5); Accuracy +9%. |
| ⬜ | Beef Stew | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Output +12% (max 32); type 15001: 15 (max 15); type 32: 15; Magic evasion +6%. |
| ⬜ | Bianaq Bream | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Black Eel | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Black Ghost | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Black Sole | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Black Truffle | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Blindfish | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Blood Currant Tart | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: INT +3% (max 24); type 24: 6; Attack magic +7%. |
| ⬜ | Blood Currants | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Blowfish | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Blue Cheese | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Perception +16% (max 10); type 10: 10; Craftsmanship +16%. |
| ⬜ | Boiled Bream | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Control +9% (max 17); type 15020: 10 (max 7); type 17: 7; Accuracy +9%. |
| ⬜ | Boiled Crayfish | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Control +10% (max 7); PIE +7% (max 3); type 7: 3 (max 3); Accuracy +13%. |
| ⬜ | Bone Crayfish | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Bouillabaisse | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Output +12% (max 31); INT +3% (max 15); type 31: 15 (max 7); Magic evasion +6%. |
| ⬜ | Box Turtle | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Braised Pipira | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Control +10% (max 7); DEX +7% (max 3); type 7: 3 (max 3); Accuracy +13%. |
| ⬜ | Brass Loach | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Bubble Chocolate | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: MND +5% (max 9); type 9: 4; Attack magic +10%. |
| ⬜ | Buffalo Beans | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Buffalo Milk | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Perception +18% (max 7); type 7: 7; Craftsmanship +18%. |
| ⬜ | Buffalo Sirloin | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Button Mushroom | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Button Mushroom Saute | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: MND +3% (max 32); type 32: 7; Magic accuracy +7%. |
| ⬜ | Buttons in a Blanket | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: INT +3% (max 34); type 34: 7; Magic accuracy +7%. |
| ⬜ | Cave Cherax | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Cawl Cennin | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Output +14% (max 25); PIE +3% (max 12); type 25: 12 (max 6); Magic evasion +7%. |
| ⬜ | Chamomile Tea | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Magic craftsmanship +16% (max 80); type 80: 10; MP +8%. |
| ⬜ | Chanterelle | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Chanterelle Saute | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: MND +7% (max 7); type 7: 3; Magic accuracy +13%. |
| ⬜ | Chicken Breast | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Chicken Egg | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Chicken and Mushrooms | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: INT +5% (max 11); type 11: 4; Magic accuracy +11%. |
| ⬜ | Cieldalaes Clam | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Cieldalaes Spinach | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Cinderfoot Olive | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Coerthas Carrot | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Consecrated Chocolate | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Attack magic +10%. |
| ⬜ | Coral Butterfly | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Cornbread | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: DEX +4% (max 32); type 32: 5; Defense +9%. |
| ⬜ | Cottage Cheese | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Perception +18% (max 8); type 8: 8; Craftsmanship +18%. |
| ⬜ | Crayfish | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Cream Cheese | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Perception +14% (max 12); type 12: 12; Craftsmanship +14%. |
| ⬜ | Crimson Crayfish | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Crowned Cake | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: INT +3% (max 34); type 34: 7; Attack magic +6%. |
| ⬜ | Crumpet | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: INT +4% (max 17); type 17: 5; Attack magic +8%. |
| ⬜ | Dalamud Nut | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Dark Bass | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Dark Pretzel | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: VIT +4% (max 30); type 30: 5; Defense +9%. |
| ⬜ | Dart Frog | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Deviled Eggs | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: HP +6%. |
| ⬜ | Dinichthys | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Dodo Egg | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Dodo Omelette | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: type 15005: 2 (max 45); HP +13%. |
| ⬜ | Dodo Tenderloin | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Dried Prunes | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: type 15038: 5 (max 15); Attack magic +8%. |
| ⬜ | Dzemael Gratin | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Output +12% (max 31); MND +3% (max 15); type 31: 15 (max 7); Magic evasion +6%. |
| ⬜ | Eel Pie | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Control +10% (max 12); STR +5% (max 5); type 12: 5 (max 4); Accuracy +11%. |
| ⬜ | Eft Steak | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: INT +3% (max 51); type 51: 7; Attack +7%. |
| ⬜ | Eft Tail | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Emperor Fish | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Faerie Apple | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Finger Sandwich | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: DEX +3% (max 53); type 53: 7; Defense +7%. |
| ⬜ | Finger Shrimp | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Fish Soup | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Output +12% (max 31); PIE +3% (max 15); type 31: 15 (max 7); Magic evasion +6%. |
| ⬜ | Flatbread | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: VIT +7% (max 15); type 15: 3; Defense +13%. |
| ⬜ | Forest Miq'abob | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: MND +4% (max 16); type 16: 5; Magic accuracy +9%. |
| ⬜ | Fried Egg | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: HP +8%. |
| ⬜ | Frumenty | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Output +20% (max 10); PIE +7% (max 5); type 10: 5 (max 3); Magic evasion +12%. |
| ⬜ | Giant Catfish | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Giant Donko | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Giant Squid | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Gigant Octopus | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Gil Bun | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Ginger Cookie | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: MND +4% (max 17); type 17: 5; Attack magic +8%. |
| ⬜ | Grape Juice | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Magic craftsmanship +18% (max 50); type 50: 7; MP +10%. |
| ⬜ | Gridanian Chestnut | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Gridanian Walnut | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Grilled Carp | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Control +10% (max 7); VIT +7% (max 3); type 7: 3 (max 3); Accuracy +13%. |
| ⬜ | Grilled Dodo | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: DEX +5% (max 22); type 22: 4; Attack +11%. |
| ⬜ | Grilled Trout | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Control +10% (max 7); INT +7% (max 3); type 7: 3 (max 3); Accuracy +13%. |
| ⬜ | Gysahl Greens | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Hammerhead Shark | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Haraldr Haddock | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Heart Chocolate | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Attack magic +10%. |
| ⬜ | Helmet Crab | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Highland Parsley | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Honey Muffin | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: DEX +5% (max 22); type 22: 4; Defense +11%. |
| ⬜ | Hourglass Biscuit | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Defense +13%. |
| ⬜ | Indigo Herring | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Iron Acorn | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Jack-o'-lantern | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Gathering +20% (max 10); VIT +7% (max 5); type 10: 5 (max 3); Evasion +12%. |
| ⬜ | Jade Peas | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Jellyfish Umbrella | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Jerked Beef | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: PIE +3% (max 51); type 51: 7; Attack +7%. |
| ⬜ | King Crab | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Knight's Bread | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: DEX +3% (max 41); type 41: 6; Defense +8%. |
| ⬜ | Kukuru Bean | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | La Noscean Lettuce | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | La Noscean Orange | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | La Noscean Toast | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: VIT +3% (max 51); type 51: 7; Defense +7%. |
| ⬜ | Lalafellin Lentil | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Lamp Marimo | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Landtrap Salad | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Gathering +12% (max 31); INT +3% (max 15); type 31: 15 (max 7); Evasion +6%. |
| ⬜ | Lava Toad | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Lava Toad Legs | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Control +8% (max 34); INT +3% (max 11); type 34: 11 (max 7); Accuracy +7%. |
| ⬜ | Lentils & Chestnuts | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Output +18% (max 15); PIE +5% (max 7); type 15: 7 (max 4); Magic evasion +10%. |
| ⬜ | Lowland Grapes | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Maiden Artichoke | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Maiden Carp | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Malm Kelp | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Marmot Meat | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Marmot Steak | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: STR +7% (max 15); type 15: 3; Attack +13%. |
| ⬜ | Mazlaya Marlin | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Meat Miq'abob | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: PIE +5% (max 22); type 22: 4; Attack +11%. |
| ⬜ | Megalocrab Leg | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Megalodon | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Merlthor Goby | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Midland Cabbage | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Millioncorn | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Mineral Water | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Mizzenmast Biscuit | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Defense +13%. |
| ⬜ | Mole Loaf | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: STR +5% (max 24); type 24: 4; Attack +11%. |
| ⬜ | Mole Meat | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Monke Onke | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Moon Nut | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Mugwort Carp | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Control +9% (max 23); type 15001: 10 (max 9); type 23: 9; Accuracy +8%. |
| ⬜ | Mulled Tea | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Magic craftsmanship +12% (max 160); type 15009: 3 (max 16); type 160: 16; MP +6%. |
| ⬜ | Mustard Eggs | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: HP +10%. |
| ⬜ | Mutton Loin | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Mutton Stew | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Output +20% (max 10); MND +7% (max 5); type 10: 5 (max 3); Magic evasion +12%. |
| ⬜ | Nautilus | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Nether Newt | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Nopales | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Northern Pike | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Ocean Cloud | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Ogre Pumpkin | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Orange Juice | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Magic craftsmanship +20% (max 30); type 30: 5; MP +15%. |
| ⬜ | Ore Fruitcake | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Attack magic +12%. |
| ⬜ | Orobon Liver | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Orobon Stew | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Output +16% (max 22); MND +4% (max 10); type 22: 10 (max 5); Magic evasion +8%. |
| ⬜ | Parsnip Salad | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Gathering +18% (max 17); INT +5% (max 7); type 17: 7 (max 4); Evasion +10%. |
| ⬜ | Pastry Fish | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: MND +3% (max 33); type 33: 7; Attack magic +6%. |
| ⬜ | Pea Soup | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Output +16% (max 20); INT +4% (max 10); type 20: 10 (max 5); Magic evasion +8%. |
| ⬜ | Pearl Chocolate | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: type 15038: 5 (max 9); Attack magic +10%. |
| ⬜ | Pineapple Juice | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Magic craftsmanship +12% (max 190); type 190: 15; MP +5%. |
| ⬜ | Pipira | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Pirarucu | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Pixie Plums | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Popoto | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Prickly Pineapple | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Princess Pudding | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Attack magic +12%. |
| ⬜ | Pudding Flesh | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Puk Egg | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Pumpkin Cookie | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Attack magic +12%. |
| ⬜ | Rabbit Pie | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: INT +5% (max 24); type 24: 4; Attack +11%. |
| ⬜ | Rainbow Trout | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Raisins | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: INT +7% (max 6); type 6: 3; Attack magic +12%. |
| ⬜ | Ramhorn Zucchini | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Raptor Shank | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Raptor Stew | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: INT +3% (max 23); type 23: 6; Magic accuracy +8%. |
| ⬜ | Ratatouille | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Output +14% (max 25); type 15001: 15 (max 12); type 25: 12; Magic evasion +7%. |
| ⬜ | Ratstool | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Raw Oyster | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Control +10% (max 11); DEX +5% (max 5); type 11: 5 (max 4); Accuracy +11%. |
| ⬜ | Razor Clam | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | River Crab | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Roast Dodo | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Attack +9%. |
| ⬜ | Roasted Nopales | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Gathering +18% (max 15); VIT +5% (max 7); type 15: 7 (max 4); Evasion +10%. |
| ⬜ | Rock Lobster | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Rolanberry | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Rolanberry Cheese | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Perception +11% (max 15); type 15: 15; Craftsmanship +12%. |
| ⬜ | Rolanberry Lassi | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Perception +12% (max 15); type 15: 15; Craftsmanship +11%. |
| ⬜ | Roost Biscuit | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Defense +13%. |
| ⬜ | Rothlyt Oyster | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Ruby Tomato | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Saber Sardine | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Salamander Tail | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Salmon Meuniere | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Control +10% (max 11); PIE +5% (max 5); type 11: 5 (max 4); Accuracy +11%. |
| ⬜ | Salt Cod | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Control +10% (max 7); MND +7% (max 3); type 7: 3 (max 3); Accuracy +13%. |
| ⬜ | Salt Cod Puffs | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Control +8% (max 34); DEX +3% (max 11); type 34: 11 (max 7); Accuracy +7%. |
| ⬜ | Salt Leek | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Sandfish | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Sauerkraut | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Gathering +14% (max 25); INT +3% (max 13); type 25: 13 (max 6); Evasion +7%. |
| ⬜ | Scrambled Eggs | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: HP +7%. |
| ⬜ | Sea Cucumber | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Sea Pickle | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Shepherd's Pie | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: type 15022: 10 (max 32); Attack +9%. |
| ⬜ | Shriekshroom | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Silver Shark | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Smoked Raptor | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: STR +3% (max 41); type 41: 6; Attack +8%. |
| ⬜ | Snowflake Peak | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Attack magic +10%. |
| ⬜ | Southern Pike | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Spinach Saute | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Gathering +16% (max 20); INT +4% (max 10); type 20: 10 (max 5); Evasion +8%. |
| ⬜ | Starlight Log | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Attack magic +7%. |
| ⬜ | Sticky Rice | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Stone Soup | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Output +16% (max 20); PIE +4% (max 10); type 20: 10 (max 5); Magic evasion +8%. |
| ⬜ | Striped Goby | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Stuffed Artichoke | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Gathering +14% (max 28); VIT +3% (max 12); type 28: 12 (max 6); Evasion +7%. |
| ⬜ | Stuffed Cabbage | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Control +8% (max 34); PIE +3% (max 11); type 34: 11 (max 7); Accuracy +7%. |
| ⬜ | Sun Lemon | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Sunfish | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Sunflower Seeds | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Sweet Rice Cake | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Attack magic +10%. |
| ⬜ | Takitaro | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Tiger Cod | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Titanic Sawfish | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Tomato Pie | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Gathering +12% (max 33); VIT +3% (max 16); type 33: 16 (max 7); Evasion +6%. |
| ⬜ | Trapper's Quiche | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: type 15005: 10 (max 230); HP +5%. |
| ⬜ | Tree Toad | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Tree Toad Legs | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Control +10% (max 8); STR +7% (max 3); type 8: 3 (max 3); Accuracy +13%. |
| ⬜ | Tricorn | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Tuna Miq'abob | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Control +9% (max 24); STR +3% (max 9); type 24: 9 (max 6); Accuracy +8%. |
| ⬜ | Velodyna Carp | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Vongola Clam | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Wahoo | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Walnut Bread | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: VIT +5% (max 22); type 22: 4; Defense +11%. |
| ⬜ | White Chocolate | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Attack magic +10%. |
| ⬜ | White Truffle | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Wild Onion | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Wizard Eggplant | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Young Dodo Roaster | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Yugr'am Salmon | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Zoni | FoodItem |  | Same path as the tested Boiled Egg ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: Output +20% (max 11); type 11: 5; Magic evasion +12%. |
| ⬜ | [en] | FoodItem |  | Refused ("cannot be used now"): no effect data in the item table. |

## PotionItem

|  | Name | Kind | PRs | Notes |
|---|---|---|---|---|
| ✅ | Potion | PotionItem | [#9](https://github.com/tagban/xivlegacy-server/pull/9) | Client: heals 100 at 40% of max; second use inside the recast refused. Effects: HP restore 40% |
| ⬜ | Dusken Draught | PotionItem |  | Same path as the tested Potion ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: HP restore 50%. |
| ⬜ | Earth Ether | PotionItem |  | Same path as the tested Potion ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: MP restore 30%. |
| ⬜ | Earth Potion | PotionItem |  | Same path as the tested Potion ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: HP restore 40%. |
| ⬜ | Elixir | PotionItem |  | Same path as the tested Potion ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: MP restore 30% (max 2000); type 2000: 1050; HP restore 50%. |
| ⬜ | Ether | PotionItem |  | Same path as the tested Potion ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: MP restore 40%. |
| ⬜ | Fire Ether | PotionItem |  | Same path as the tested Potion ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: MP restore 30%. |
| ⬜ | Fire Potion | PotionItem |  | Same path as the tested Potion ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: HP restore 40%. |
| ⬜ | Hi-ether | PotionItem |  | Same path as the tested Potion ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: MP restore 30%. |
| ⬜ | Hi-potion | PotionItem |  | Same path as the tested Potion ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: HP restore 30%. |
| ⬜ | Hyper Ether | PotionItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | Ice Ether | PotionItem |  | Same path as the tested Potion ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: MP restore 30%. |
| ⬜ | Ice Potion | PotionItem |  | Same path as the tested Potion ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: HP restore 40%. |
| ⬜ | Kiss of the Morning Meadow | PotionItem |  | Same path as the tested Potion ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: MP restore 30%. |
| ⬜ | Lightning Ether | PotionItem |  | Same path as the tested Potion ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: MP restore 30%. |
| ⬜ | Lightning Potion | PotionItem |  | Same path as the tested Potion ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: HP restore 40%. |
| ⬜ | Mega-ether | PotionItem |  | Same path as the tested Potion ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: MP restore 20%. |
| ⬜ | Mega-potion | PotionItem |  | Same path as the tested Potion ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: HP restore 20%. |
| ⬜ | Onyx Tears | PotionItem |  | Same path as the tested Potion ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: MP restore 20% (max 850); type 850: 600; HP restore 20%. |
| ⬜ | Water Ether | PotionItem |  | Same path as the tested Potion ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: MP restore 30%. |
| ⬜ | Water Potion | PotionItem |  | Same path as the tested Potion ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: HP restore 40%. |
| ⬜ | Wind Ether | PotionItem |  | Same path as the tested Potion ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: MP restore 30%. |
| ⬜ | Wind Potion | PotionItem |  | Same path as the tested Potion ([#9](https://github.com/tagban/xivlegacy-server/pull/9)). Effects: HP restore 40%. |
| ⬜ | [en] | PotionItem |  | Refused ("cannot be used now"): no effect data in the item table. |
| ⬜ | [en] | PotionItem |  | Refused ("cannot be used now"): no effect data in the item table. |

## RaiseItem

|  | Name | Kind | PRs | Notes |
|---|---|---|---|---|
| ⬜ | Company-issue Expectorant | RaiseItem |  | Not handled: ItemCommand refuses RaiseItem items ("cannot be used now"). |
| ⬜ | Company-issue Tonic | RaiseItem |  | Not handled: ItemCommand refuses RaiseItem items ("cannot be used now"). |
| ⬜ | Over-aspected Cluster | RaiseItem |  | Not handled: ItemCommand refuses RaiseItem items ("cannot be used now"). |

## System

|  | Name | Kind | PRs | Notes |
|---|---|---|---|---|
| ✅ | Equip gear (Gear window) | System | [#8](https://github.com/tagban/xivlegacy-server/pull/8) | Equip and unequip; marks redraw only after reopening an open list. |
| ✅ | GM add/take items and gil | System | [#4](https://github.com/tagban/xivlegacy-server/pull/4) | Add 3, take 1, 2 left; gil set and taken. |
| ✅ | Inventory sent at zone-in | System | [#7](https://github.com/tagban/xivlegacy-server/pull/7) | Inventory shows real contents; client stable. |
| ✅ | Item recast groups | System | [#9](https://github.com/tagban/xivlegacy-server/pull/9) | Second potion inside the recast refused. |
| ✅ | Quest key items (add/remove) | System | [#45](https://github.com/tagban/xivlegacy-server/pull/45) | Delivered key items removed (transceiver gone after Ebrelnaux); many GC quests add/remove key items. |
| ⬜ | Discard item (ItemWasteCommand) | System |  | Script exists; no client test recorded. |
| ⬜ | Move between packages (ItemMovePackageCommand) | System |  | Script exists; no client test recorded. |
| ⬜ | NPC shops | System | [#29](https://github.com/tagban/xivlegacy-server/pull/29) | [#29](https://github.com/tagban/xivlegacy-server/pull/29) only removed a debug line from shop talk; buying and selling not tested. |
| ⬜ | Repair NPC (PopulaceItemRepairer) | System |  | Script exists; no client test recorded. |
| ⬜ | Trade (ItemTransferCommand) | System |  | Script exists; no client test recorded. |
