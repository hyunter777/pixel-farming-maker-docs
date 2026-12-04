# The Maps page

**Farming Studio > Maps** holds every place the player can stand. The left list shows the
maps and how many are in the project; the right side shows one map.

## Reading the page

The page has two halves:

- **Layout**: a small schematic of the map. Blocked cells, water, tilled soil and portals
  each get their own colour, and the player start, the bed, the bin and the boards are
  marked.
- **Map**: the facts and the links, in fields.

At the top sit **Open Prefab**, **Sync from Prefab**, **Sync All Maps** and **Set as Start
Map**.

## Sync from Prefab

The prefab owns the grid; the asset owns the rules. Sync reads the prefab and fills in:

- Width and height.
- Blocked, water and tillable cells, from the tilemaps.
- The player start, the bed and the shipping bin.
- The portals found on the map.
- The objects the map starts with.

Press it after you build a wall, widen a river or move a door. Sync never removes portals
you wrote by hand, and it never deletes a map.

**Sync All Maps** runs the same pass over every map asset and prints a report: which cells
became blocked, which portals were added and which maps no longer match their prefab. That
report is the fastest way to find a schedule stop or a festival spot that a new wall just
broke.

If a map has no prefab the page says so: assign one first, then sync.

## The fields

| Field | What it does |
| --- | --- |
| Id | The name other content uses to point at this map |
| Display name | The name on the morning card |
| Indoor | Turns off weather, sky light and outdoor ambience |
| Start map | The map a new game begins on. Only one map has this |
| Bed | The cell that ends the day when used |
| Shipping bin | The cell that opens the shipping screen |
| Debris grows | Whether weeds, twigs and stones appear on free tillable cells at night |
| Fishing water | The water tag fish are rolled from: ocean, river, pond, cave |
| Forage tag | Which forage grows on the spawn cells each morning |
| Mine floor | 1 and up makes this a mine floor, refilled with rocks daily |
| Lift | The cell of the lift, on a mine entrance |

A map that is not indoor and has no fishing water or forage simply has none. An empty tag
is not an error.

## Portals

The Portals section lists every link out of this map: the cell, the target map, the target
cell and the facing.

- **+ Add Two-Way Portal** asks for the other map and both cells, then writes one portal on
  each map. This is what you want for a path between two outdoor maps.
- A mine floor links two ways as well: its ladder names the floor below, and the floor
  below has a way back up. The lift is a field on the mine entrance map, not a portal.

A portal whose target map does not exist is shown as **missing map** with a red arrow, and
the validator reports it.

## Boards and town changes

- **Boards**: tick this and set the quest board cell and the community board cell. Both
  cells must be in bounds, and the player must be able to stand next to them.
- **Flag objects**: an object id, a flag and a cell. The object appears, and blocks its
  cell, only while the flag is set. The sample uses this for the lamp row, the plaza fence,
  the fountain and the beach pier, each unlocked by a community goal.
- **Start objects**: the objects a new game places on the map, such as the cottage kitchen.

## Adding a map

1. Duplicate an existing prefab and build the new place on its tilemaps.
2. Press **+ New** on the Maps page and assign the prefab.
3. Press **Sync from Prefab**.
4. Set the id, the display name and what the map is: indoor, fishing water, forage tag or
   mine floor.
5. Add a two-way portal from the map that leads here.
6. Press **Build and Report** and fix what the Problems panel lists.

!!! tip
    Keep the id short and stable. Schedules, heart events, festivals, quests and save files
    all use it, and renaming it later needs a search and replace across the project.

See [Maps and portals](maps-and-portals.md) for the player side and
[Trees, debris and objects](studio-world.md) for the things that stand on a map.
