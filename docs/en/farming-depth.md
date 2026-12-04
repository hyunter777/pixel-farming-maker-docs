# Farming in depth

The loop is short: till, plant, water, wait, harvest, sell. This chapter covers the parts
that make it a game of choices over a season instead of a single day.

## Tools and stamina

| Tool | What it does | Stamina |
| --- | --- | --- |
| Hoe | Turns a free tillable cell into soil | 2 |
| Watering can | Waters one soil cell, or the cell in front of the player | 1 |
| Axe | Chops a fruit tree or a twig | 2 |
| Pickaxe | Breaks a stone or a rock | 2 |
| Sickle | Cuts weeds and tall grass | 0 |
| Fishing rod | Casts at water | 4 |

Stamina starts full each morning and is spent on tool uses. At zero the player still
moves but can no longer swing. Passing out at 2:00 takes 50 % of the next day's stamina.

Upgrades cost gold and make the tool hit more cells at once: a copper hoe tills a line of
three, an iron can waters a block. Upgrades are shop entries on the shop of the villager
who sells them.

## Soil, water and growth

A crop grows by one day each night it stands in watered soil. Soil dries at the end of the
day, so a crop that was not watered does not grow; it does not die either, unless the
season ends or a crow eats it.

- Rain and storm water every soil cell on every outdoor map in the morning, so a rainy day
  costs no watering.
- A crop names the seasons it lives in. When the season changes to one it does not name,
  it withers in the morning.
- A crop with **regrow** days comes back after harvest instead of leaving the cell empty.
- A crop needs its own soil cell and an empty cell above it to show its sprite.

## Fertilisers

Fertilisers are spread on soil before planting. Each one changes one number:

| Fertiliser | Effect | Price |
| --- | --- | --- |
| Basic fertiliser | +10 % silver and gold chance | 20 g |
| Quality fertiliser | +25 % silver and gold chance | 60 g |
| Speed-gro mix | +10 % growth speed | 25 g |
| Growth mix | +25 % growth speed | 60 g |
| Water keeper | 33 % chance the soil stays watered overnight | 20 g |
| Water keeper plus | 66 % chance the soil stays watered overnight | 45 g |

Growth speed is read as a percentage of the crop's day count, rounded up, so a 30 % bonus
on an 8-day crop saves two days. Only one fertiliser applies to a cell; spreading a second
replaces the first.

## Quality

Every harvest rolls a quality: normal, silver or gold. The base chance of silver is 15 %
and of gold 3 %; fertiliser and the Quality buff add to both. Quality changes the sell
price:

| Quality | Price |
| --- | --- |
| Normal | 100 % |
| Silver | 125 % |
| Gold | 150 % |

Quality travels with the item stack, so a quest that asks for a normal item will not take
a gold one.

## Debris

Twigs, stones and weeds appear on free tillable cells. The sample starts each map with 40
of them, grows 2 more every night and stops at 80.

| Debris | Tool | Drop |
| --- | --- | --- |
| Twig | Axe | 2–4 wood |
| Stone | Pickaxe | 1–2 stone, and coal one time in ten |
| Weeds | Sickle | 1 fibre |
| Tall weeds | Sickle, two swings | 2–3 fibre |
| Stump | Axe, six swings | 2 hardwood |
| Boulder | Pickaxe, ten swings | 8–12 stone, plus ore |

Debris never lands on a soil cell, a path, an object or a cell the player is standing on.

## Crows

A crow may visit an outdoor map that has at least 16 growing crops. The sample gives a
20 % chance per night and lets one crop be eaten. A scarecrow protects every crop inside
its radius, and a crow skips protected crops when it picks.

## Fruit trees

Trees are objects that grow on their own. The sample has apple, cherry, peach and plum.

| Field | Sample value |
| --- | --- |
| Days to mature | 21 |
| Fruit per harvest | 3 |
| Seasons | one per tree |
| Wood when chopped | 12 |

A mature tree drops its fruit in the morning of a day in its season. Shaking is not
needed; the fruit lies under the tree as a pickup.

## A good first season

1. Till a block near the shipping bin and plant the seeds you can afford.
2. Water every day; buy a sprinkler as soon as the shop sells one.
3. Keep 500 g back for a fertiliser bag before the middle of the season.
4. Plant a second crop with a different harvest day so the bin always has something in it.
5. Use the last week to clear debris and cut wood for the buildings you want next season.

See [Crops](crops.md) for the fields behind these numbers and
[Fertilisers](studio-fertilisers.md) for the editor page.
