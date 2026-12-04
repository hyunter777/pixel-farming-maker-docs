# The Festivals page

**Farming Studio > Festivals** holds the special days: when they happen, where, and what the
player does there.

## The fields

| Field | What it does |
| --- | --- |
| Id and title | The name in the list and on the morning card |
| Season and day | The date. One festival per day |
| Map | Where the festival happens |
| Start and end minute | When the spots appear and when the day ends |
| Hunt minutes | For a hunt, how long the finds stay |
| Activity | Hunt, Contest or Market |
| Spots | A villager, a cell and a facing |
| Decor | An object id and a cell |
| Hunt item and cells | What to find, and where |
| Prizes | A threshold or rank, gold and items |
| Contest scores | A villager, a score and the item kinds they judge |
| Market shop | The shop that opens for the day |

## The day

The morning card names the festival. At the start minute the villagers walk to their spots
and the decorations appear. The shops of the villagers standing at the festival are closed
for the day, which the page reminds you of: **the shops of the villagers standing here are
closed during the festival**.

The page warns when **a villager's birthday falls on this festival day**. Move one of the
two: a villager cannot be at home for a birthday and at a stall at the same time.

## The three activities

- **Hunt**: the item appears on the hunt cells; the player walks over it. Prizes are by the
  number found, highest threshold reached. The hunt closes at the start minute plus the hunt
  minutes, or at the end minute, whichever is first.
- **Contest**: the player enters one item. The score is the sell price times a quality
  factor, and the rank comes from the villagers' fixed scores. Prizes are by rank.
- **Market**: a shop opens for the day. No score.

## Placing the villagers

Every spot needs a villager who exists, a cell in bounds and a facing. Two villagers on one
cell stack on top of each other, which looks like one villager who says two things.

Keep the spots on free, walkable cells: a spot under a stall or a fountain still places the
villager, but the player cannot reach them.

## Writing a festival

1. Press **+ New** and fill the id and the title.
2. Pick the season and the day. Check the calendar for a free day.
3. Pick the map and the window. 9:00 to 22:00 is a day festival; 18:00 to 22:00 is an
   evening one.
4. Pick the activity.
5. Add a spot for every villager you want there.
6. Add the decorations: an object that exists and a free cell.
7. For a hunt, pick the item and 8 to 12 unique cells.
8. For a contest, add three prizes and the villagers' scores.
9. For a market, pick the shop.
10. Press **Build and Report**.

## What the validator checks

- One festival per season and day.
- The map exists and the window is valid.
- Every spot names an existing villager with a cell in bounds.
- Every decor object exists and every decor cell is in bounds.
- The hunt item exists, and the hunt cells are unique, in bounds and not blocked.
- A contest has at least three prizes and at least one contest score.
- The market shop exists and every prize item exists.

See [Festivals](festivals.md) for the player side and [The Maps page](studio-maps.md) for
the cells you place on.
