# Quests

A quest is a small job with a reward. Two kinds exist: the ones on the village quest board,
which come and go, and story quests, which are written for a villager and move a story
along.

## The quest board

The board stands in the village at cell (12, 17). Use it to see the open jobs.

- Three quests are posted, in the order the board picked them for the day.
- You can hold five at once.
- Each quest has a number of days. Run out and it expires; a new one takes its place.
- A board quest that is active or done never comes back, and every quest returns to the
  pool after 28 days, so the board keeps filling.

The weekday matters: new quests go up on weekday 0, and the board tops itself up at night.
The three shown are chosen from the season's pool, which has ten quests per season for
eight villagers.

## The five kinds of job

| Kind | What you do | Example from the sample pool |
| --- | --- | --- |
| Deliver | Bring a number of an item to a villager | Four tomatoes to Lena |
| Harvest | Harvest a number of a crop after accepting | Six potatoes for Hazel |
| Fish | Catch a number of a fish, or any fish | Five fish for Wren |
| Mine | Break a number of rocks, or reach a floor | Ten rocks for Tom, or reach floor 5 |
| Talk | Talk to a villager | A word with Rowan |

Harvest, fish and mine quests count from the moment you accept them, so a bag full of fish
is not enough: you have to catch them after the job is taken. Deliver counts what is in the
bag, at the quality the quest asks for.

A mine quest with the item set to `floor` means "reach that floor" instead of "break that
many rocks".

## Doing a job

1. Use the quest board and choose a job.
2. Check the quest log with **J**: it names the villager, the count and the days left.
3. Collect the item, or do the work.
4. Talk to the villager to hand it in. The reward is paid at once.

## Rewards

A board job pays gold and a small extra: a seed, an ore, a recipe item. The sample pays
between 200 and 400 gold depending on the effort, plus a little friendship with the
villager who asked.

Story quests pay about three times as much, and often a recipe or a tool.

## Story quests

A story quest belongs to one villager and starts from a dialogue, not from the board. It
has its own text, its own reward and no expiry. The sample chain runs from a first small
favour to a job that opens a community goal.

Story quests show in the same log, marked as a story.

## The quest log

Open it with **J**. Each entry shows:

- The title and the villager.
- What is left: the item or the work, and the count.
- The days left, if the job expires.
- The reward.

Entries are ordered by how close they are to done.

## Writing a quest

1. Open **Farming Studio > Quests**.
2. Press **+ New** and pick the kind.
3. Fill in the villager, the item, the count and the days. Leave the item empty for "any
   fish" and set it to `floor` for a depth job.
4. Add the reward: gold, items and any effects.
5. For a board quest, set the seasons it may appear in. For a story quest, leave the board
   fields empty and start it from a dialogue effect.
6. Press **Build and Report** and read the Problems panel.

A quest with a villager who does not exist, an item that does not exist or a count of zero
is reported before the game runs.

!!! tip
    Give every season ten board quests spread over all the villagers. The board takes the
    first three it finds for the day, so a thin season posts the same job twice a week.

See [Community goals](community-goals.md) for the long jobs, and
[The Quests page](studio-quests.md) for the fields.
