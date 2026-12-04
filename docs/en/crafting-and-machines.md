# Crafting and machines

Crafting turns what you gathered into what you need. Machines do the same thing on a timer,
so a stack of ore becomes bars while you water the crops.

## Recipes

A recipe is a station, a list of inputs, an output and a count.

| Station | Where the sample has one |
| --- | --- |
| `workbench` | A starter workbench on the farm |
| `kitchen` | The cottage kitchen |
| (empty) | Crafted anywhere from the bag |

Open the crafting screen with **C**. It lists every recipe you know that you can afford.
A recipe with a station needs that station within a few cells of the player; the screen
says which one is missing.

Recipes are learned two ways:

- **Known at start** recipes are in the crafting screen from a new game.
- **Recipe items** are items of kind Recipe. Buying one, or getting one as a gift or a
  quest reward, teaches its recipe for good.

## Machines

A machine is an object with one or more uses. Use it with an item in hand: the machine
checks its lines in order and starts the first one that matches.

| Machine | Input | Output | Minutes |
| --- | --- | --- | --- |
| Furnace | 5 ore + 1 coal | 1 bar | 30 copper, 120 iron, 300 gold |
| Preserves jar | Any fruit | Jam of that fruit | 2400 |
| Preserves jar | Any vegetable | Pickles of that vegetable | 2400 |
| Juicer | Fruit | Juice | 3500 |
| Juicer | Vegetable | Juice | 3000 |
| Cheese press | Milk | Cheese | 200 |
| Cheese press | Egg | Mayonnaise | 180 |
| Cheese press | Goat milk | Goat cheese | 200 |
| Loom | Wool | Cloth | 240 |
| Oil press | Truffle | Truffle oil | 360 |
| Seed maker | Any produce | 2 seeds of it | 20 |

A machine shows three states: empty, working and ready. A working machine shows a small
timer bar; a ready one bobs and lights up at night if it has a light radius. Use it again
to collect the output.

Machines keep working while the player sleeps and while they are on another map.

## Sprinklers, scarecrows, paths and lamps

These are objects too, but they work on their own:

- **Sprinklers** water their cells every morning. Range 0 covers the 4 neighbours, 1 covers
  a 3×3 block, 2 covers 5×5.
- **Scarecrows** keep crows off crops within their radius.
- **Paths and floors** are walkable tiles that sit under everything else. They stop debris
  and stop tilling, so a path is how you keep a route clean.
- **Lamps** light the area at night. This is display only; it does not change rules.
- **Fences** block walking and connect to neighbouring fences of the same object.

## Placing and picking up

Place a machine, a path or a lamp from the hotbar onto a free cell. Use an axe or a
pickaxe on an empty machine to pick it back up; it returns the item.

A machine with something inside cannot be picked up. Empty it first.

## The producer chain

```
ore + coal --furnace--> bar --craft--> tool upgrade
milk       --press----> cheese --cook--> dish
wool       --loom-----> cloth --craft--> clothes, rugs
fruit      --jar------> jam -----sell--> gold
truffle    --press----> oil ------sell--> gold
```

The artisan goods are worth more than their inputs, which is why a jar pays for itself in a
season. The exact sell prices are on the items themselves; see [Items](items.md).

## Adding your own

1. Give the input and output items a home on **Farming Studio > Items**.
2. Open **Farming Studio > Recipes** and press **+ New** in the Recipe section.
3. Pick the station, add the inputs and the output with its count.
4. Tick **Known at start** if every new game should have it.
5. For a machine, add a line under **Machine Recipes**: the machine id, the input item or
   input category, and the output.
6. Press **Build and Report** and read the Problems panel.

An output that does not exist, or a station no object offers, shows up as a problem before
the game runs.

!!! tip
    `{in}` in an output id is replaced with the input item id. `jam_{in}` on a strawberry
    gives `jam_strawberry`, so one line covers every fruit you add later.

See [The Recipes page](studio-recipes.md) for every field, and [Cooking](cooking.md) for the
kitchen side.
