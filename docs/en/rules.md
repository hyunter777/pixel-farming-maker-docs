# Game rules

The **Rules** page of the **SYSTEM** group holds the numbers that make the day: when it starts, when it ends, how fast
it runs, what you own at the start and how much a tool costs. It edits `FarmDatabaseAsset.Rules` in place.

The page header reads **Game Rules** and describes the fields: *Global day cycle timing, starting gold, inventory size,
and starting items.*

## Every rule

| Field (as shown) | Default | Meaning |
| --- | --- | --- |
| **Day Start Minute** | 360 | The minute a new day begins. 360 is 06:00. |
| **Day End Minute** | 1560 | The minute you pass out. 1560 is 26:00, that is 02:00 the next morning. |
| **Real Seconds Per Game…** (the full name is **Real Seconds Per Game Minute**) | 0.7 | Real seconds one in-game minute takes. Smaller runs faster. |
| **Start Gold** | 100 | Gold a new farm begins with. |
| **Inventory Size** | 12 | Hotbar slots. At least 1. |
| **Start Items** | empty | Items and counts a new farm begins with. |
| **Days Per Season** | 14 | Days in one season. At least 1. |
| **Active Seasons** | Spring, Autumn | The seasons that are played, in order. The calendar cycles through this list. |
| **Max Stamina** | 100 | The full stamina bar. At least 1. |
| **Stamina Per Till** | 2 | Stamina one Hoe use costs. |
| **Stamina Per Water** | 1 | Stamina one Watering Can use costs. |
| **Stamina Per Harvest** | 0 | Stamina one Sickle use costs. 0 means free. |
| **Pass Out Stamina Percent** | 50 | Percent of **Max Stamina** you keep after passing out. Normal sleep is always full. |

The times are minutes after midnight, which is why the day can end at 26:00: it keeps the whole playable day in one
increasing number. The HUD wraps the display to a twelve-hour clock, so 26:00 is shown as **2:00 AM**.

A day therefore lasts (1560 − 360) × 0.7 seconds — about fourteen real minutes with the default numbers. Doubling
**Real Seconds Per Game Minute** doubles the length of the day.

## Pace

*New in 1.1.0.* Two percentages set how fast the long goals come. They change the numbers when the game starts, so the
Buildings and Town Goals pages keep what you wrote there.

| Field | Default | Meaning |
| --- | --- | --- |
| **Building Cost Percent** | 100 | Gold and materials of every building. 50 halves them. |
| **Goal Count Percent** | 100 | Items every town goal asks for. 50 halves them. |

**Fast year 1** sets both to 50 and **Standard** sets both to 100. Results are rounded up, and the percentages work
from 10 to 500. Lowering them is safe for existing saves: a goal that is already full finishes the next time the player
hands in at the board. Raising them asks for more on goals that are still open.

## Combat

*New in 1.2.0.* The sample database has combat on. A database made with an earlier version keeps it off until you switch
it on.

| Field | Default | Meaning |
| --- | --- | --- |
| **Combat Enabled** | off | Enemies on the mine floors, weapons and the health bar. |
| **Max Health** | 100 | The full health bar. |
| **Hurt Safe Seconds** | 0.8 | How long nothing can hurt the farmer after a hit. |
| **Enemy Safe Cells** | 4 | No enemy starts closer than this to the place where the farmer arrives. |
| **Knockout Gold Percent** | 10 | Gold lost when health runs out. |
| **Knockout Gold Max** | 500 | The most gold a knockout can take. |

## Start Items

**Start Items** is a list of an item id and a count. The sample database starts a new farm with the three tools and
fifteen seeds:

| Item | Count |
| --- | --- |
| `hoe` | 1 |
| `watering_can` | 1 |
| `sickle` | 1 |
| `seed_turnip` | 5 |
| `seed_carrot` | 5 |
| `seed_strawberry` | 5 |

A start item that overflows the bag simply does not fit. A start item that is not in the database is reported by the
validator.

## Active Seasons

The list is ordered: the calendar plays the first season for **Days Per Season** days, then the second, and so on, and
then starts again with a new year. Spring and Autumn give a 28-day year; listing one season gives a one-season year;
listing all four gives a 56-day year.

Season chips elsewhere in the Studio dim the seasons that are not played, with a tooltip such as
**Winter is not played (Rules › Active Seasons).**

## Map facts

Under the rules the page shows a second, read-only card, **Map Facts (Read-Only)**, with the size of the farm and the
cells that matter:

| Tile | Meaning | In the sample |
| --- | --- | --- |
| **Size** | The map in cells. | 32 x 24 |
| **Tillable** | How many cells the Hoe may use. | 96 |
| **Blocked** | How many cells the farmer cannot walk into. | 191 |
| **Start** | The cell a new day and a new farm start on. | (4,15) |
| **Bed** | The cell that sleeps when you interact with it. | (4,17) |
| **Bin** | The cell that ships when you interact with it. | (8,15) |

These values come from the scene's map data, not from hand editing, so the Studio shows them without fields.

## Rule problems the validator reports

- **Inventory Size** below 1;
- **Day End Minute** at or before **Day Start Minute**;
- **Days Per Season** below 1;
- **Active Seasons** empty, or listing the same season twice;
- **Max Stamina** below 1;
- **Pass Out Stamina Percent** outside 0 to 100;
- a **Start Items** entry with an empty id, a count below 1, or an item that is not in the database.

Rules errors block a **▶ Play Test**, like every other problem. The Problems panel names the rule, for example
`Rules DayEndMinute 360 must be after DayStartMinute 360.`
