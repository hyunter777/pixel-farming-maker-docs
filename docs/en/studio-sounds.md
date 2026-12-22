# The Sounds page

**Farming Studio > Sounds** holds every sound and every piece of music the game plays. It is
a full page: the list on the left is the rows of one sound set, and the detail pane is the
row you picked.

## The sound set

All audio lives in a **sound set** asset. A set has one row per sound, and each row holds:

- A list of clips, so a sound can have several variations.
- A volume for that sound.
- A pitch jitter, which makes repeated sounds slightly different.

At the top of the page sit **Sound Set**, **Create Sound Set**, **Duplicate set…**, **Reset
all to sample sounds** and **Fill empty rows**.

A project with no sound set says so, and offers to create one filled with the sample
sounds. That is the fastest way to start: every row works, and you replace the ones you
care about.

## The rows

The rows are grouped by what they are for:

| Group | Covers |
| --- | --- |
| Tools | Swings and their results: wood, stone, soil, water |
| World | Chests, sleeping, the morning card, talking |
| Farmer | Steps, picking up, eating, hurt |
| Menus | Menu moves, confirm, cancel, the bag |
| Economy | Buying, selling, gold |
| Water and mine | Fishing bites, the catch, rocks, the ladder, weapons and enemies |
| Ambience and music | The background loop and the day music |

A row with no clip is silent, which is legal: not every project wants a footstep.

## Playing and replacing

- Press **Play** on a row to hear it. **Stop** ends a long track.
- Drag an audio file onto a row to replace its clip, or use the row's **Replace sound**.
- **Clear** removes the clip and leaves the row empty.
- **Back to the sample sound** puts the sample clip back, which is the undo you want
  after an experiment.

## Volumes

A sound set carries three base volumes: effects, ambience and music. The player's settings
screen multiplies these, so a set that is mixed well still respects the master volume.

## Duplicating a set

**Duplicate set…** copies the whole set with a new name. Use it before you start replacing
clips: you keep the sample set intact and can switch between the two to compare.

**Reset sounds** clears every replacement in the current set; **Fill empty sounds** puts a
sample clip in every empty row.

## Music per map

A map can name its own background loop and its own day music, on the **Maps** page. An
empty field on the map falls back to the sound set, so the usual setup is: one ambience for
the outdoors in the set, and a different one on the cottage and the mine.

## A short checklist

1. Create or duplicate a sound set.
2. Play a few rows to hear the sample set.
3. Replace the sounds you notice most: footsteps, the tool swings, the morning card.
4. Fill any empty row you want audible.
5. Set the three volumes so talking is louder than the ambience.
6. Press **Build and Report**.

See [Settings](settings.md) for the volume sliders the player uses, and
[Art and sprites](art.md) for the pictures that go with the sounds.
