# The Fish, Forage, Mine and Enemies pages

Four pages in **Farming Studio > OUTDOORS**: **Fish**, **Forage**, **Mine** and **Enemies**. They hold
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
| Enemy count | How many enemies wait on the floor each day |
| Enemies | A list of enemy id and weight |

The last rock on a floor always reveals the ladder, so a floor can never trap the player.
The page prints that rule under the list.

A floor with no rocks listed is a warning: the floor will be empty and the player has to
walk back up.

The enemy card shows how many hits it takes to clear the floor with each weapon, so you can see when a floor is too hard.

## Enemies

*New in 1.2.0.* One entry is one kind of enemy. The page shows its pictures, how many hits each weapon needs, what it
drops and the floors it lives on.

| Field | What it does |
| --- | --- |
| Behaviour | **Walker** goes around rocks to the player. **Hopper** rests, then jumps. **Flyer** crosses rocks. **Shooter** keeps its distance and shoots |
| Max health and damage | How much it takes, and how much health it takes from the player |
| Speed and sight cells | Cells per second, and how near the player must be before it notices |
| Attack seconds | The pause between jumps or shots |
| Projectile speed | How fast a shooter's shot flies |
| Radius | Its size for hits, in cells |
| Knockback percent | How far weapons push it. 0 means not at all |
| Drops | Items, amounts and chances |
| Idle, Move, Attack, Shot | Its pictures |

Weapons are items: set the **Kind** of an item to **Weapon** on the [Items](items.md) page and fill in the weapon card.
A ranged weapon with an ammo item uses one per shot; without one it never runs out.

If combat is off, the page says so and offers **Turn combat on**.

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

## Adding an enemy

1. Press **+ New** on the Enemies page.
2. Pick a behaviour and set health, damage and speed.
3. Add its pictures: two for standing, four for moving, one for attacking. It faces right; the game mirrors it.
4. Add its drops.
5. On the **Mine** page, add its id to the **Enemies** list of a floor and give it a weight.
6. Press **▶ Play Test** and visit the floor.

See [Fishing](fishing.md) and [The mine](the-mine.md) for the player side.
