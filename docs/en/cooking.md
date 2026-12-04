# Cooking

Cooking is crafting at the kitchen. A dish feeds the farmer better than a raw crop, and a
good dish adds a buff that lasts for part of the day.

## The kitchen

The cottage starts with a kitchen station. Stand near it and open the crafting screen with
**C**: the kitchen recipes appear in the list. A recipe line names the station it needs, so
a dish you cannot cook yet says `kitchen` where the station is missing.

## What a dish gives

Stamina is 100 at the start of a new game, so a 50-energy dish is half a day of work.

Every food item has these numbers:

| Field | What it does |
| --- | --- |
| Energy | Stamina restored when eaten |
| Buff | Speed, Farming, Quality or MaxStamina |
| Buff amount | How much the buff adds |
| Buff minutes | How long it lasts, up to the end of the day |

- **Speed** adds to walk speed, in percent.
- **Farming** makes each tool use cost that much less stamina.
- **Quality** adds to the silver and gold chance of the next harvest.
- **MaxStamina** raises the ceiling while it lasts.

Eat from the hotbar. A dish with a buff replaces an older buff of the same kind. All buffs
end when the day ends.

## The sample dishes

Four kitchen recipes are known from a new game: bread, roasted corn, vegetable soup and
herbal tea. The rest are learned from recipe items that shops sell and villagers give.

| Dish | Energy | Buff | Sells for |
| --- | --- | --- | --- |
| Herbal tea | 20 | — | 20 g |
| Bread | 25 | — | 22 g |
| Roasted corn | 30 | — | 25 g |
| Berry jam | 35 | — | 27 g |
| Snow pea stew | 45 | — | 114 g |
| Vegetable soup | 50 | — | 35 g |
| Spring salad | 50 | Farming −1 | 131 g |
| Pumpkin pie | 60 | — | 40 g |
| Tomato soup | 65 | Speed +10 | 163 g |
| Berry pancake | 70 | — | 230 g |
| Grape tart | 70 | Speed +20 | 202 g |
| Strawberry cake | 75 | Speed +20 | 241 g |
| Leek and onion soup | 90 | — | 221 g |
| Eggplant bake | 95 | Farming −1 | 278 g |
| Cheesy potato | 95 | Max stamina +50 | 273 g |
| Kale chowder | 100 | Quality +5 | 293 g |
| Melon sorbet | 115 | Quality +10 | 497 g |
| Harvest stew | 140 | Max stamina +30 | 359 g |

The cheap dishes are for a long day; the expensive ones sell better than their parts. A
dish is always worth more than the ingredients, which is why a kitchen pays for itself.

## A cooking routine

1. Keep one crop you never sell raw. Wheat and tomatoes are the usual picks.
2. Cook bread and vegetable soup early: they cost little and cover a whole day.
3. Keep the preserves jar and the juicer busy with fruit you cannot eat in time.
4. Take cheese or harvest stew to the mine, where stamina decides how deep you go.
5. Keep one Quality dish for the morning of a harvest day.

## Adding a dish

1. Add the dish as an item on **Farming Studio > Items**: kind Food, with energy, buff,
   buff amount and buff minutes. Leave the buff at None for a plain meal.
2. Open **Farming Studio > Recipes** and add a recipe: station `kitchen`, the inputs, the
   dish and the count.
3. Tick **Known at start** if every new game should have it. Otherwise add a recipe item
   that teaches it and put that item in a shop.
4. Press **Build and Report**.

An input or output that does not exist is reported before the game runs.

See [Crafting and machines](crafting-and-machines.md) for the other stations and
[The Recipes page](studio-recipes.md) for every field.
