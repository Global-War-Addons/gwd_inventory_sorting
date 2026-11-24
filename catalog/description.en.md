Tabs and sorting in the inventory window. A panel appears under the backpack: "All", "Guns" and eight tabs of its kinds (pistols, SMGs, shotguns, rifles, snipers, heavy,
melee, grenades), "Armor", "Ammo", "Food",
"Meds", "Arts", "Misc", "Fav", "Junk" and a button of the sort mode. Press a tab and the backpack keeps only such items.

- **Marks.** In the item menu (right click): "Mark as junk" and "Add to favourites", and the way back. A mark is for one
  item or for all such items (an option). Kept in the save.
- **Favourites** go to the start of the list, **junk** goes to the end (or is not shown at all when the option is on; it
  is then visible on the "Junk" tab).
- **Sorting:** by type (weapons, armor, ammo...), by weight, by cost, by name - with the button of the panel or an option.
- **Trade and search.** The tabs work with the list of a trader, a corpse and a box too; the junk marks work in a search
  and on your own items. Hidden items are not sold by "Sell all" and not taken by "Take all".
- **The tab is remembered** between the opens of the window (an option).
- **For other addons:** the marks are available through `addons.import("gwd_inventory_sorting")` (gwd_loot_tools uses them).

Needs an engine that can fill the lists of the window again (`CUIActorMenu:reload_lists`). On an older engine only the
marks work. The addon replaces no game files.