# The Quests and town goals page

Two pages in **Farming Studio > VILLAGE** hold the jobs: **Quests** and **Town Goals**.

## A quest

| Field | What it does |
| --- | --- |
| Id and title | The name in the list and in the log |
| Source | Board or Story |
| Kind | Deliver, Harvest, Fish, Mine or Talk |
| Villager | Who gives it and who takes the hand-in |
| Item | What to bring, or empty for any fish |
| Count | How many. At least 1 |
| Days | Days on the board. Zero means no limit |
| Min quality | The quality the hand-in must have |
| Reward | Gold, items and effects |
| Seasons | When a board quest may be posted |
| Conditions | Extra rules, such as a flag or a season |
| Unlock text | The line the board shows when it is done |

A **board** quest is posted on the village quest board and expires. A **story** quest starts
from a dialogue effect and does not expire.

For a mine quest, leave the item empty to count rocks, or set it to `floor` to count the
depth reached.

The page lists the quest's **chain**: which dialogue starts it, which goal it feeds, and
what it unlocks. A story quest with no dialogue starting it is shown as such, and that is
exactly why the player never sees it.

## A town goal

| Field | What it does |
| --- | --- |
| Id and title | The name on the board |
| Description | One or two sentences under the title |
| Order | The step in the chain. Unique, and the list is sorted by it |
| Requirements | Item, count and minimum quality, in display order |
| Reward gold and items | Paid when the last requirement is full |
| Effects | What happens on completion, such as a flag |
| Unlock text | The line the board shows when it is done |

Only one goal is open at a time. The page prints the chain: **a goal opens when every goal
with a lower step is done**. Requirement order is the order the player sees, so put the
cheap item first.

The flag `goal:<id>` is set automatically when a goal is done. Shop entries and map flag
objects read that flag, which is how a goal opens a shop row, lights a lamp or builds a
pier.

## Adding a quest

1. Press **+ New** on the Quests page.
2. Pick the source and the kind.
3. Pick the villager, the item and the count.
4. Set the days for a board quest, and the seasons it may appear in.
5. Add the reward: gold first, then items.
6. Press **Build and Report**.

## Adding a goal

1. Press **+ New** on the Town Goals page.
2. Give it a title, a description and the next order number.
3. Add 3 to 5 requirements of 10 to 15 items each.
4. Set the gold reward and write the unlock line.
5. Point the shop entries and map objects it unlocks at `goal:<id>`.
6. Press **Build and Report**.

## What the validator checks

- The villager of every quest exists.
- A deliver or harvest item exists; a mine item may be empty or `floor`.
- The count is at least 1 and the days are zero or more.
- Every reward item and effect exists.
- Goal orders are unique and the list runs in order.
- Every goal requirement item exists and its count is at least 1.

A problem names the asset and the field, for example
`Goal larder requirement 0: item turnip does not exist`.

See [Quests](quests.md) and [Community goals](community-goals.md) for the player side.
