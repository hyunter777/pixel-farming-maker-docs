# Save slots and play time

The game keeps three farms on disk. Each one is a slot with a name, a day and a play time,
and the title screen shows all three before you load anything.

## The three slots

| Slot | File |
| --- | --- |
| Slot 1 | `slot1.json` |
| Slot 2 | `slot2.json` |
| Slot 3 | `slot3.json` |

The files live in the game's save folder: on Windows,
`%USERPROFILE%\AppData\LocalLow\<company>\<product>\PixelFarming`. The Play Test uses its
own slot, so testing never overwrites a real farm.

Each slot also keeps the save before the last one, as `slot1.bak`. That copy is what makes
a bad save recoverable.

## What a slot card shows

The card is read from a small header at the top of the file, so the list loads fast even
with three big farms:

- The farm name.
- The season, the day of the season and the year.
- The gold.
- The play time, in hours and minutes.
- The real date and time of the save.

A slot whose file cannot be read is marked **DAMAGED SAVE** instead of crashing the
screen, and the card says whether a backup is waiting.

## The title screen

| Item | What it does |
| --- | --- |
| CONTINUE | Loads the farm you played last. It only appears when a save exists |
| LOAD | Opens the slot picker. It only appears when a save exists |
| NEW GAME | Opens the slot picker, then the name screen |
| SETTINGS | Opens the settings screen |
| QUIT | Closes the game. It is hidden inside the Unity Editor and on WebGL |

## Starting a new farm

1. Pick **NEW GAME** on the title screen.
2. Pick a slot. A used slot asks **REPLACE** before it overwrites anything.
3. Type a farm name: the keyboard takes letters, or you move around the on-screen
   letter grid with the arrows or the pad and press the south button to add a letter. The
   grid also holds **SPACE**, **DEL** and **OK**. **Enter** or **Start** is OK, **Escape**
   cancels.
4. The field shows `MY FARM` faded while it is empty, and **OK** uses that name.
5. **OK** cleans the name, saves the new farm into the slot and starts the day.

The counter above the grid shows how many characters are used, up to 16. A name of only
spaces counts as empty.

The farm name is cleaned as you type:

- It becomes upper case.
- Only `A` to `Z`, `0` to `9`, space, apostrophe, dash and exclamation mark survive.
- Runs of spaces become one space, and the ends are trimmed.
- It is at most 16 characters.
- An empty name becomes `MY FARM`.

The name is on the slot card and in the save header, so the load screen shows it before
you open the farm.

## Saving

The pause menu has five rows: **RESUME**, **SAVE**, **SETTINGS**, **CONTROLS** and **QUIT TO
TITLE**. **SAVE** writes the active slot at once and shows **SAVED**. There is no load row in
the pause menu: to load, go back to the title screen.

- The game also saves for you when the night ends, and prints **SAVED** so you know it worked.
- **F5** and **F9** exist, but only inside the Unity Editor: they save and load the active
  slot at once. They do nothing in a build, so they are not a player feature. See
  [Controls](controls.md).

A save writes a temporary file first and then swaps it in, so a crash in the middle of a
write cannot leave half a farm. The old file is kept as the backup.

## Loading and deleting

- **CONTINUE** loads the farm you played last. If that file is damaged, the backup is
  restored for you.
- **LOAD** opens the slot picker with all three cards. On a card you can **Play** it or
  **Delete** it; a delete removes the slot and its backup together, after a confirmation.
- A slot whose file cannot be read is shown as **DAMAGED SAVE**. If a backup exists the card
  says **A BACKUP COPY IS SAFE** and **E** loads the backup. Without one, the card says the
  file could not be read and offers to clear it.

## Play time

The game counts whole seconds of play and stores them in the save. The slot card prints
them as hours and minutes, so a long farm is easy to tell from a test one.

The counter stops while the pause menu is open, so a long break does not inflate it, and it
resumes from the saved number when you load.

## What is in a save

A save holds the whole world: the day, the gold, the bag, the farm's soil and crops, every
map's objects and floors, the animals, the buildings, the villagers' friendship, the quests,
the goals, the festivals already played and the player's position and stamina.

It does not hold the settings, which live beside it and are shared by every slot. See
[Settings](settings.md).

!!! warning
    Editing a save file by hand is possible but unsupported. The game checks what it reads
    and reports a problem rather than guessing, and a hand edit can lose a farm.

See [Save data](save-data.md) for the format itself, and [Settings](settings.md) for what is
not in a slot.
