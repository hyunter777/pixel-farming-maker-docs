# The Fish, Forage and Mine pages

Three pages in **Farming Studio > OUTDOORS**: **Fish**, **Forage** and **Mine**. They hold
what lives in the water, what grows on the ground and what waits under it.

## Fish

A fish def is one species. A cast rolls among the fish whose water list contains the map's
fishing water and whose season, weather and time match.

| Field | What it does |
| --- | --- |
| Id and display name | The name in the bag and the log |
| Waters | Ocean, river, pond or cave. A list, so a fish can live in two |
| Seasons | When it bites. Empty means all year |
| Start and end minute | **When & Where**: biting hours, 6:00 to 2:00 |
| Weathers | Rain, storm, snow or sun. Empty means any |
| Difficulty | 1 to 100. The higher, the faster it moves |
| Behaviour | Calm, darting, bottom, jumpy, mixed |
| Min rod tier | The lowest rod that can hook it |
| Weight | Its share of the roll, against the other fish |
| Sell price and sizes | What it is worth, and the size range it prints |

The page also shows the **catch bar per rod**: a table of every rod and how wide the bar is.
A bigger bar is easier, so a hard fish with a small bar is a long fight.

A weight of 14 against three fish of weight 5 each means the first fish turns up about half
the time. Empty weights fall back to one, so a list of fish with no weights is an even roll.

## Forage

A forage def is something that grows on a map each morning.

| Field | What it does |
| --- | --- |
| Id and item | The item the player picks up |
| Where it grows | The maps and seasons it appears on |
| Chance per spawn | The chance for each spawn cell, by place and season |

The spawn cells belong to the map, not the forage: a map names its forage tag, and every
forage def with that tag may appear. A cap keeps a map from filling up.

The page reminds you when an item id does not exist yet: **no item with this id yet, add
one on the Items page**.

## Mine

A mine floor def is one level of the mine.

| Field | What it does |
| --- | --- |
| Floor | The number. 1 is the top |
| Map | The map the floor uses |
| Rock count | How many rocks appear |
| Rocks | A list of rock id and weight |
| Ladder percent | The chance a broken rock reveals the ladder |

The last rock on a floor always reveals the ladder, so a floor can never trap the player.
The page prints that rule under the list.

A floor with no rocks listed is a warning: the floor will be empty and the player has to
walk back up.

## Adding a fish

1. Add the item that goes in the bag, on **Items**.
2. Press **+ New** on the Fish page.
3. Fill the waters, the seasons and the hours.
4. Set the difficulty, the behaviour and the minimum rod tier.
5. Set the weight and the sell price.
6. Press **Build and Report**; a fish with no water never bites.

## Adding a forage

1. Add the item first.
2. Press **+ New** on the Forage page.
3. Set the item, the maps and the season chances.
4. Give the map the same forage tag, on the **Maps** page.
5. Press **Build and Report**.

## Adding a mine floor

1. Make the map first: a dark 24 by 18 room with a ladder up.
2. Press **+ New** on the Mine page.
3. Set the floor number, the map and the rock count.
4. Add the rocks with weights that sum to something sensible.
5. Set the ladder percent, or zero for the bottom floor.
6. Press **Build and Report**.

See [Fishing](fishing.md) and [The mine](the-mine.md) for the player side.
