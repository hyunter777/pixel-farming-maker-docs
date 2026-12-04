# Weather and calendar

A year is four seasons, each 28 days long, each week 7 days. Days count from 1 inside a
season, so Spring 1 is the first day of a new game and Winter 28 is the last day of the
year.

The calendar screen lists the season, the day, the weekday, every villager birthday and
the festivals of the season. Open it with **L**.

## The day

| Time | What happens |
| --- | --- |
| 6:00 | The day starts when the player leaves the bed |
| 18:00 | Dusk: the light turns warm |
| 21:00 | Night: lamps and windows light up |
| 2:00 | The player passes out, loses 50 % stamina and wakes at home |

One game minute lasts 0.7 seconds of real time, so a full day from 6:00 to 2:00 runs for
about 14 real minutes. Rules change both the length of a minute and the passing-out hour.

The HUD shows the clock, the day, the season, the gold and the stamina. The morning card
appears over the bed and names the day, the weather, any birthday and any festival.

## Weather

Weather is rolled in the morning from a table per season. The types are sunny, rain,
storm, windy and snow, and each season has its own weights.

| Season | Sunny | Rain | Storm | Windy | Snow |
| --- | --- | --- | --- | --- | --- |
| Spring | 60 % | 25 % | 5 % | 10 % | — |
| Summer | 75 % | 10 % | 10 % | 5 % | — |
| Autumn | 55 % | 20 % | 5 % | 20 % | — |
| Winter | 45 % | — | — | 15 % | 40 % |

What the weather does:

- **Rain and storm** water every tilled cell on every outdoor map in the morning. The
  player does not have to water that day.
- **Snow** covers the ground and falls as flakes; it does not water crops.
- **Windy** adds drifting leaves and moves the ambience.
- **Storm** adds lightning flashes and thunder.
- Weather is skipped indoors. A map marked indoor is always dry and lit.
- Fish weights can name a weather, so a rainy day may bring out a fish that never bites
  in the sun.

The weather of tomorrow is not shown. A weather rule that names a weekday or a season is
how you make a pattern, for example a storm that always comes on the last day of Summer.

## Seasons

When the last day of a season ends, the game moves to the first day of the next season.
Anything that is not ready to harvest is lost, soil dries, and the outdoor colours change.
Crops and trees name the seasons they live in, so a Summer crop planted in Autumn withers
in the morning.

The sample rules run all four seasons. A game can be set to a shorter set of seasons, in
which case the year skips the ones that are off.

## Weekdays

The weekday comes from the day number: `(day - 1) % 7`. Weekday 0 is the weekly reset.
Two rules use it:

- **Gifts** reset on weekday 0, which gives every villager two gift slots per week.
- **Board quests** are posted on weekday 0 (see [Quests](quests.md)).

## Birthdays and festivals

Every villager has a birthday: a season and a day. A gift on that day is worth eight times
its normal points, so a birthday is the fastest way to a heart.

Festivals sit on a fixed day of a season. The morning card names the festival, the shops
of the villagers who stand at the festival close for the day, and the festival spots and
decor appear on its map at its start time.

A birthday and a festival on the same day is a problem the validator reports, because the
villager is busy standing at the festival instead of at home.

## Tuning the calendar

All of these live on **Farming Studio > Rules**:

| Rule | Sample value |
| --- | --- |
| Days per season | 28 |
| Days per week | 7 |
| Day start | 360 (6:00) |
| Day end | 1560 (2:00) |
| Minutes to real seconds | 0.7 |
| Dusk | 1080 (18:00) |
| Night | 1260 (21:00) |
| Pass-out stamina loss | 50 % |

The weather table is not a rule field: it is part of each season's weights in the rules
asset. Change a weight to make a season wetter or calmer, then play a few days with the
debug overlay open, which prints the roll for each morning.

See [Playing the sample](farm-life.md) for what a normal day looks like, and
[Festivals](festivals.md) for the days that break the routine.
