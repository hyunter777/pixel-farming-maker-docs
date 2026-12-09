# Community goals

A community goal is a big job for the whole town: fill a basket, stock a pantry, light the
plaza. The town pays in gold and changes for good.

The goal board stands in the village at cell (16, 17).

## How it works

Only one goal is open at a time. Hand in the previous one and the next opens the same day,
in the order the goals were written.

Each goal is a list of requirements. Every requirement is an item and a count. Hand items
in one requirement at a time, from the board; the board shows a small bar for each.

- Items are taken when you hand them in, so a goal can be filled over several days.
- Quality matters only where the goal asks for it. The sample asks for normal quality on
  anything you cannot choose the quality of, such as ore, stone or forage.
- The reward is paid when the last requirement is full.

Talk to nobody to hand in: use the board.

## The chain

The sample has six goals, in this order.

| Step | Goal | Asks for | Pays | What changes |
| --- | --- | --- | --- | --- |
| 1 | Spring Larder | Turnip 12, potato 12, strawberry 10, cabbage 10 | 1500 g | Lamps light the village path, and Mira stocks three more seed kinds |
| 2 | Fisher's Pantry | Anchovy 12, sardine 10, chub 12, trout 10 | 2400 g | The pier is repaired, and Wren sells the iron rod |
| 3 | Mine Treasures | Copper bar 4, iron bar 2, coal 4, stone 15 | 2700 g | Tom puts the gold tool upgrades on the counter |
| 4 | Ranch Basket | Egg 6, milk 6, wool 5, cheese 5 | 2700 g | A fence row closes the plaza, and Hazel stocks the oil press recipe |
| 5 | Artisan Fair | Strawberry jam 10, potato juice 10, beet pickles 10, cheese 10 | 2700 g | Mira's extras arrive: three rare seed kinds and a decor set |
| 6 | Festival Lights | Pumpkin 10, emerald 1, tuna 5, harvest stew 5 | 2700 g | The plaza fountain runs, and the town celebrates |

Each goal can be done inside the season it opens, and the items are the ones that season
gives you. Nothing expires: a goal waits until it is full.

## What a goal unlocks

A goal sets a flag, `goal:<id>`. Two things read that flag:

- **Shop entries** with that flag appear on the shop counter. The iron rod, the gold tool
  upgrades, the rare seeds and the oil press recipe are all entries with a flag.
- **Map objects** with that flag appear in the village and on the beach: the lamp row along
  the path, the plaza fence, the plaza fountain, the pier. Until the goal is done the
  objects are not there, and the cells are free to walk on.

The trophy in the plaza is the reward for the last goal, as a decor item and an object you
can place yourself.

## Doing a goal well

1. Read the whole chain before you plant. Step 5 wants jam, juice and pickles, so keep the
   jar, the juicer and the press built early.
2. Keep one stack of each requirement in a chest by the board.
3. Hand in as you go. A goal does not need to be finished in one visit.
4. Do the goal of your season before the season turns: its crops will not come back until
   next year.
5. Check the shop after each reward. A new entry is easy to miss.

## Writing a goal

1. Open **Farming Studio > Quests** and press **+ New** under **Town Goals**.
2. Give it a title, a short description and an order number. Orders must be unique and the
   list is shown in order, so number them 1, 2, 3 and so on.
3. Add the requirements: an item and a count of 1 or more, and the minimum quality.
4. Add the gold and any items as the reward.
5. Write the unlock line the board shows when it is done.
6. Set the flag on the shop entries and map objects it should unlock: `goal:` followed by
   the goal id.
7. Press **Build and Report**.

## Tuning the pace

The chain is a multi-year arc, not a season checklist. In a measured year of the sample game
the player finishes **2 of the 6 goals**, and the wall is goal 3: `mine_treasures` asks for
copper bar 4, iron bar 2, coal 4 and stone 15, while a year of farming leaves little time at
the rock face. Bars also eat coal, and coal itself comes out of the mine.

The quickest way is the **Pace** card on **Farming Studio > Rules**. **Fast year 1** halves what every building costs
and what every town goal asks for; **Standard** goes back to the written numbers. See [Game rules](rules.md#pace).

Three more Studio fields move that pace:

| Field | Where | What it changes |
| --- | --- | --- |
| Requirement counts | **Farming Studio > Town Goals**, the requirement list | Lower counts finish each goal sooner, and open the next one sooner |
| Ore drops | **Farming Studio > Mine**, the rock table of each floor | More copper and iron weight means more ore, and more bars, per trip |
| Rock count and ladder chance | the same Mine page | More rocks or a kinder ladder means more ore in a day |

Change one lever at a time and play a season before changing the next: counts and ore rates
multiply, and two generous levers at once turn the chain into a week of errands.

See [The Quests page](studio-quests.md) for the Town Goals fields and
[Fish, forage and mine floors](studio-outdoors.md) for the rock tables.

!!! tip
    Keep each requirement between 10 and 15 of a common item. A goal that asks for 30 of
    something turns into a chore, and the board stops being fun to visit.

See [The Quests page](studio-quests.md) for the fields and [Festivals](festivals.md) for the
days the town celebrates.
