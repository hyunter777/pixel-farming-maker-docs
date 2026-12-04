# The Animals and buildings page

Two pages in **Farming Studio > RANCH**: **Animals** and **Buildings**. Both show a list, a
detail pane and a small sprite strip for the looks.

## An animal

| Field | What it does |
| --- | --- |
| Id and display name | The name in the list and in the shop |
| House tag | `coop` or `barn`; a building with the same tag holds it |
| Min house level | 0 basic, 1 big, 2 deluxe |
| Buy price | What the shop charges |
| Days to adult | Nights from a baby to an adult |
| Produce item | What it makes |
| Produce days | How many nights between products |
| Produce tool | None, milk pail or shears. The rest is a floor pickup |
| Deluxe item | The larger product, and the affection it needs |
| Deluxe percent | The chance of the larger product |
| Produce outside | Only on a day spent outside; the product drops near the door |
| Sprites | Adults and babies: walk, sleep, eat, happy, portrait |

The sprite strip tells you which picture the game asks for: an animal that is picked up,
walking, sleeping, eating, happy and shorn. An animal without a picture is reported rather
than shown as a blank.

## A building

| Field | What it does |
| --- | --- |
| Kind | Animal house, silo, upgrade, other |
| Footprint | Width and height in cells, and the door column |
| Interior map | The room behind the door |
| Interior entry | Where the player appears inside |
| House tag and level | What animals it holds |
| Capacity | How many |
| Auto feed | Fills empty troughs from the silo each morning |
| Hay capacity | Silos only |
| Upgrade of | The building this one replaces |
| Price and materials | What the carpenter charges |
| Build days | Nights of construction |
| Target map and open cells | Upgrades only: what the building opens |

A building with an interior can be built once: there is one interior map per building. An
upgrade is not placed at all; it replaces the building it names and keeps the animals
inside.

## How the two pages fit together

```
animal (house tag coop, level 1)  ->  big coop or deluxe coop
animal (produce tool milk pail)   ->  cow or goat
building (silo, hay 240)          ->  troughs of every animal house
```

A mismatch is the usual mistake: a duck in a basic coop, or a pig in a big barn. The
validator compares the numbers and reports the animal, not the building.

## Adding an animal

1. Make the product item first, on **Items**.
2. Press **+ New** on the Animals page.
3. Fill the id, the name, the house tag, the level and the price.
4. Set the produce item, the days between products and the tool that collects it.
5. Add the sprites for each state.
6. Add the animal to the ranch shop's animal list.
7. Press **Build and Report**.

## Adding a building

1. Duplicate an existing building of the same kind. A coop is the easiest base.
2. Rename it and set the footprint, the door column and the price.
3. If it has an interior, point it at an interior map and set the entry cell.
4. For an upgrade, set **Upgrade of** and leave the footprint at zero.
5. Add it to the carpenter's building list.
6. Press **Build and Report**.

If the page shows a stat tile instead of a value, the field is read-only for that kind:
a silo has no capacity and an upgrade has no footprint.

See [Animals and buildings](animals-and-buildings.md) for the player side and
[The Maps page](studio-maps.md) for the interior maps.
