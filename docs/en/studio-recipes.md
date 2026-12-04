# The Recipes page

**Farming Studio > Recipes** holds two things on one page: the crafting recipes and the
lines a machine uses.

## A crafting recipe

| Field | What it does |
| --- | --- |
| Id | The name other content uses |
| Display name | The name in the crafting screen |
| Station | Empty for anywhere, otherwise `workbench`, `kitchen` or a station you invent |
| Inputs | A list of item and count |
| Output item | What comes out |
| Output count | How many come out |
| Known at start | Whether every new game knows it |

The strip at the top of the detail pane shows the recipe as a picture: inputs on the left,
an arrow, then the output with its count. Under it the page prints the sell value of the
output, so a recipe that loses money is easy to spot.

### Station or anywhere

- **Anywhere** recipes are crafted from the bag with **C**.
- A **station** recipe needs that station within reach. The sample has a workbench on the
  farm and a kitchen in the cottage. A chest within 3 tiles counts as an ingredient source,
  so a workbench beside a chest is a small workshop.

### Scrolls

A recipe that is not known at start is learned from an item of kind Recipe that names it.
The Recipes page shows the scroll, its price and the line the player sees, and it lists
**Made by and used in**: which machines make the input, and which recipes use the output.

## Machine lines

A machine object has a list of lines. Each line is tried in order and the first match wins.

| Field | What it does |
| --- | --- |
| Input item or input category | One exact item, or any item of a kind |
| Output item | What comes out. `{in}` becomes the input id |
| Output count | How many |
| Minutes | How long it takes |
| Keep quality | Whether the input's quality carries to the output |

The page shows the machine's three sprites: closed, working and ready, plus the price. A
machine that lights up at night has a light radius.

`{in}` is the useful trick: one line with input category Fruit and output `jam_{in}` covers
every fruit in the game, including the ones you add later.

## Adding a recipe

1. Make sure the input and the output items exist on **Items**.
2. Press **+ New** on the Recipes page.
3. Set the station, or leave it empty for a bag recipe.
4. Add the inputs with their counts, then the output and its count.
5. Tick **Known at start** if every new game should have it. Otherwise add a scroll.
6. Press **Build and Report**.

## Adding a machine line

1. Open the machine object on **Objects** or from the Recipes page.
2. Add a line under **Machine Recipes**.
3. Pick the exact input item, or an input category for a whole family.
4. Set the output, the count, the minutes and whether quality carries.
5. Press **Build and Report**.

A line whose output does not exist is reported, and `{in}` with a missing result is reported
the first time the machine is used in a Play Test.

## Checking the balance

The **Made by and used in** list is the fastest way to answer "what is this item for". An
item that is made by nothing and used in nothing is usually a mistake: either a recipe is
missing, or the item should not exist.

See [Crafting and machines](crafting-and-machines.md) and [Cooking](cooking.md) for the
player side.
