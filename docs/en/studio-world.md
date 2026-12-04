# Trees, debris and objects

Three pages hold the things that stand on a map: **Trees**, **Debris** and **Objects**. All
three use the same layout: a list on the left, the definition on the right, and the Problems
panel at the bottom.

## Trees

A tree is a sapling that grows into a fruit tree.

| Field | What it does |
| --- | --- |
| Id | The name other content uses |
| Display name | The name in the shop and the tooltip |
| Sapling item | The item planted to start the tree |
| Fruit item | What it drops when ripe |
| Days to mature | Nights from sapling to full tree |
| Fruit per harvest | How many drop at once |
| Seasons | When it bears fruit |
| Sprites | Sapling, growing, full, and the fruit overlay |

The sprite slots follow the growth stages, so a tree needs one picture per stage plus a
small fruit overlay. Leave the winter sprite empty unless the tree stays green in Winter.

## Debris

Debris is what the player clears: weeds, twigs, stones, stumps, boulders and the rocks of
the mine. A debris def says how it is broken and what it drops.

| Field | What it does |
| --- | --- |
| Tool | The tool that breaks it. Anything else does nothing |
| Min tier | The lowest tool tier that works |
| Hits | Swings needed at tier 0. Each tier adds one point of damage |
| Drops | A list of item, minimum, maximum and percent |
| Spawn seasons | When it may appear on a farm map |

Every drop rolls on its own, so a rock can give stone and coal in the same swing.

The sample's 13 debris defs cover the farm (weeds, tall weeds, twig, stone, stump, boulder),
the mine (mine rock, dark mine rock, copper, iron, gold, gem and deep gem nodes).

## Objects

An object is something the player places: a chest, a machine, a sprinkler, a scarecrow, a
fence, a path, a lamp, a station, or a decoration.

| Field | What it does |
| --- | --- |
| Kind | Chest, decor, machine, sprinkler, scarecrow, fence, floor, lamp, station |
| Slots | Chests only: how much it holds |
| Item id | What comes back when the object is picked up |
| Range | Sprinklers: 0 = neighbours, 1 = 3×3, 2 = 5×5. Scarecrows: radius |
| Station id | Stations only: the id a recipe names, such as `workbench` |
| Light radius | Lamps and lit machines: cells lit at night |
| Sprites | Closed and open, or working and ready |

A decor object needs nothing else: a picture and an item to place it. The sample uses decor
for the two boards, the town objects that appear when a community goal is done (lamps, a
fence row, a fountain, a pier) and the festival decorations: banners, bunting, lantern
posts, flower stalls, a harvest table and the town trophy.

## How the three connect

```
item (sapling)  ->  tree   ->  fruit item
item (placeable) -> object ->  machine / chest / decor
map cell        ->  debris ->  item drop
```

The item is the bridge in every case: an object the player can place is an item of kind
Placeable that names the object, and a sapling is an item of kind Sapling that names the
tree.

## Adding a tree

1. Add the sapling item and the fruit item first, on **Items**.
2. Open **Trees** and press **+ New**.
3. Fill the ids, the two items, the days and the seasons.
4. Drop the stage sprites into the sprite slots.
5. Put the sapling in a shop so the player can buy it.

## Adding debris

1. Open **Debris** and press **+ New**.
2. Pick the tool and the hits. Two hits is a rock; ten is a boulder.
3. Add the drops with their chances.
4. Tick the seasons it may appear in, or none for mine-only debris.
5. If it should appear on a farm map, add its id to that map's debris list.

## Adding an object

1. Add the item that places it, on **Items**.
2. Open **Objects** and press **+ New**.
3. Pick the kind and fill the fields that kind uses.
4. Drop the sprites in.
5. Add the item to a shop or a recipe so the player can get it.

See [Crafting and machines](crafting-and-machines.md) for what the machines do, and
[The Maps page](studio-maps.md) for where objects are placed.
