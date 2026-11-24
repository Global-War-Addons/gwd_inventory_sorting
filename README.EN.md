Русский: [README.md](README.md)

# gwd_inventory_sorting — "Inventory Sorting"

A GlobalWar addon: filter tabs under the backpack (weapons and their kinds, armor, ammo, food, medical, artefacts, misc, favourites, junk),
a sort mode (type / weight / cost / name), the marks "junk" and "favourite" in the item menu. Lua scripts, an XML layout, ltx
and strings only; no files of the base are replaced or patched. Idea: Sorting Plus (ModDB), no code taken.

## How to use

- **Tabs.** In the inventory, trade and search windows a vertical column of eighteen tab icons and a sort mode icon stands between
  the slots and the actor backpack (every icon has a tooltip). The current tab is lit yellow, the sort icon shows the
  current mode, a click switches to the next one. These tabs filter the actor backpack.
- **Kinds of weapons.** Right under "Weapons" - eight tabs: pistols, SMGs, shotguns, assault rifles, sniper rifles,
  heavy (launchers and weapons without a kind too), melee, grenades and explosives. The kind comes from the
  `debugger_category` of the section (`utils.item_kind` of the base). Both columns have them: the backpack one and the
  trader / corpse / box one. The option "Tabs of weapon kinds" (on by default) turns them off: the column is as
  before (the buttons below move up), the sort by type does not split the weapons by kind, a chosen kind tab acts as
  "Weapons".
- **Partner tabs.** In a trade and in a corpse / box search a second column of the same tabs stands between the list of
  the trader (corpse, box) and the slots: it filters the partner list apart from the backpack. The sort is shared (the
  button of the first column). A trader has no "Fav" and "Junk" tabs - his goods are not marked. The partner tab is not
  saved: every new window starts from "All".
- **Marks.** Right click on an item → "Mark as junk" / "Add to favourites" (and "Unmark..." / "Remove..."). The option
  "A mark applies to": "The item" or "All such" (by section). A mark of an item is more exact than a mark of a section;
  "favourite" and "junk" exclude each other.
- **Order.** Favourites first, junk last (the option "Hide junk completely" removes it from the list; it is visible on the
  "Junk" tab). The rest follows the mode: by type (weapons by kind in the same order → armor → ammo → food → medical → artefacts → misc), by weight
  (heavy first), by cost (expensive first), by name. Equal items keep the order of the engine.
- **Settings** — the tab "Inventory sorting" (order 993): on/off, the tab panel, the default sorting, favourites first, hide
  junk, remember the tab, the tabs of weapon kinds, the scope of a mark.
- Hidden items stay in the backpack: the weight, "Sell all" and "Take all" of the engine see only what is shown.

## Reduced mode (an older engine)

Tabs and sorting work through the inventory arranger registry of the base (`addons.register_inventory_arranger`) and the
refill of the window lists (`CUIActorMenu:reload_lists`, `addons.inventory_reload`) - that is a new build of the engine.
On an older engine the addon makes no panel and the arranger is never called; only the marks in the item menu work
(they need the item menu fix P45), their save and the export for other addons. The log has one line "no
CUIActorMenu:reload_lists".

## For other addons

`local api = addons.import("gwd_inventory_sorting")` (an optional dependency: `load_after = gwd_inventory_sorting`):
`api.is_junk(obj_or_id)`, `api.is_fav(obj_or_id)`, `api.set_junk(obj_or_id, flag, scope)`, `api.set_fav(...)` (`scope` is
`"item"` or `"section"`), `api.category(obj_or_id)` → `"weapons" | "armor" | "ammo" | "food" | "medical" | "artefacts" |
"misc"`. The export version is `1.0`.

## Files

| File | What is in it |
|---|---|
| `gamedata/scripts/gwd_inventory_sorting_main.script` | entry: the options tab, the item menu lines, the export, the subscriptions, `on_unload` |
| `gamedata/scripts/gwd_inventory_sorting_filters.script` | options, categories (cached by section), the tab, the sort mode, the arranger |
| `gamedata/scripts/gwd_inventory_sorting_marks.script` | the marks and the last tab in `addons.state`, clean-up |
| `gamedata/scripts/gwd_inventory_sorting_ui.script` | the tab panel (`CUIScriptWnd`, `ActorMenu.get_actor_menu():AttachChild`) |
| `gamedata/configs/ui/gwd_inventory_sorting.xml` + `_16.xml` | the layout of the panel (4:3 and 16:9), a column of icons between the slots and the backpack; icons - `textures/ui/gwd_isort/*.dds` |
| `gamedata/configs/gwd_inventory_sorting/defaults.ltx` | default junk (`[junk_sections]`: `bolt`, `bolt_bag`) |
| `gamedata/configs/text/{rus,eng}/st_gwd_inventory_sorting.xml` | strings |

## Save data

`addons.state("gwd_inventory_sorting")`, format version 1: `junk_ids`, `fav_ids` (item ids), `junk_sec`, `fav_sec`,
`keep_sec` (sections), `tab`. Once per game load the ids of gone items are dropped. With the addon off the block stays in the save.

## Known limits

- The place of the column (`x=684/644`, `y=100`) is taken from `actor_menu.xml` / `actor_menu_16.xml` of the base; check in the
  game that it overlaps nothing and fix the coordinates in the XML (both files) if needed.
- The panel is made once per level and hangs on the inventory window; on a level change the window takes it with itself.
- No hotkeys: the keys of the inventory window do not reach Lua key handlers.

## Checks

`python GlobalWar/utils/eoc_suite/luacheck.py gamedata/scripts/*.script` - OK; XML - `xml.etree` parse. Not tried in the game
(an engine with `reload_lists` is not built); the test plan is in the report of the developer.