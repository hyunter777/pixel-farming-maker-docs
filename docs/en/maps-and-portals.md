# Maps and portals

A map is one place the player can stand: the farm, the village, the beach, the inside of
the cottage, one floor of the mine. Each map is a prefab with tilemaps, plus a map asset
that holds the facts the game rules need.

The sample game has 18 maps: farm, village, beach, forest, cottage, coop, barn, the mine
entrance and ten mine floors.

## What a map asset holds

| Field | What it does |
| --- | --- |
| Display name | The name shown on the morning card and in the debug overlay |
| Size | Width and height in cells, read from the prefab |
| Start | Where the player stands when they arrive, if the portal does not say |
| Bed | The cell that ends the day when the player uses it |
| Shipping bin | The cell that opens the shipping screen |
| Tillable cells | Cells the hoe can turn into soil |
| Blocked cells | Cells nothing can walk on |
| Water cells | Cells that can be fished and that block walking |
| Portals | Cells that move the player to another map |
| Debris spawns | Free tillable cells where weeds, twigs and stones may appear |
| Start objects | Objects the map begins with, such as the cottage kitchen |
| Flag objects | Objects that appear only after a flag is set |
| Boards | Whether this map has quest and community boards, and where |
| Fishing water | The water tag fish are rolled from here: ocean, river, pond or cave |
| Forage tag | Which forage list grows on this map each morning |
| Mine floor | 1 and up makes this map a mine floor that refills with rocks daily |
| Indoor | Turns off weather, sky light and outdoor ambience |

## Portals

A portal is a cell, a target map, a target cell and a facing. When the player steps on the
portal cell, the game moves them to the target map, places them on the target cell and
turns them the way the portal says.

A two-way portal writes both directions at once: one portal on this map that leads to the
other map, and one on the other map that leads back.

1. Open **Farming Studio > Maps**.
2. Pick the map in the list on the left.
3. Press **+ Add Two-Way Portal**.
4. Choose the other map, the cell on this map and the cell on the other map.
5. Press **Sync from Prefab** if the schematic looks out of date.

Inside a building, the way out is usually a portal on the door cell that points at the
outside map. The sample uses the map id itself for the door, so the cottage door leads to
the farm, the coop door to the farm, and so on.

## Map Sync

The prefab owns the layout; the asset owns the rules. **Sync from Prefab** reads the
prefab and copies the size, the blocked, water and tillable cells, the player start, the
bed, the bin and the portals into the asset. Press it after you add a new room, move a wall
or drag a door.

**Sync All Maps** does the same for every map asset in the project and lists what moved.
Run it after a batch of art changes, then look at the report: cells that became blocked
under an NPC schedule or a festival spot are worth checking.

!!! tip
    Sync never deletes your portal list. It only fills in portals it finds in the prefab
    and keeps the ones you wrote by hand.

## How the maps link up

```
farm  <->  village  <->  beach
  |           |
  |           +--> forest
  +--> cottage, coop, barn
  +--> mine entrance --> mine_1 .. mine_10
```

The farm is the start map on a new game. The player wakes in the cottage, walks out to the
farm, and reaches the village on the east road.

## Adding a new map

1. Duplicate a map prefab that is close to what you want, for example the forest.
2. Rename it and lay the ground, the walls and the water on its tilemaps.
3. In **Farming Studio > Maps**, press **+ New** and pick the prefab.
4. Press **Sync from Prefab** and check the schematic.
5. Set what the map is: indoor, fishing water, forage tag or mine floor.
6. Add a two-way portal from the map that should lead here.
7. Press **Set as Start Map** only if a new game should begin here.

If a portal points at a map id that does not exist, the Problems panel says so and the
player is left where they stand instead of being moved.

## Cells that matter later

Schedules, heart events, festival spots and hunt cells all name a map and a cell. A cell
that is blocked, out of bounds or under a prop makes those rules skip. That is why the
Maps page shows the blocked cells in the schematic: place your spots on free ground.

See [The Maps page](studio-maps.md) for the editor side, and
[Farm life](farm-life.md) for a normal day on these maps.
