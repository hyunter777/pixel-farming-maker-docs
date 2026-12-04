# NPCs

A villager is a portrait, eight walking sprites, a daily schedule and the lines they say. They can also run a shop.

## The NPCs page

**Window ▸ Pixel Farming ▸ Farming Studio**, then **NPCs** under **CONTENT**. A row shows the id, a **shop** mark for a
shopkeeper, the number of stops and the number of lines, for example `lena · 4 stops · 6 lines`.

The header shows the portrait, the display name, the id and a **shopkeeper** badge when the villager runs a shop.
Without a portrait the portrait box shows a **?**.

![A villager talking](assets/images/dialogue.png)

## The Character card

| Field | Meaning |
| --- | --- |
| **Id** | The content id, lowercase snake_case. Save files store it in the day's talked list. |
| **Display Name** | The name on the dialogue box's tag. |
| **Runs Shop** | The shop this villager opens. `(no shop)` means a plain villager. |
| **Portrait** | The 48 × 48 portrait shown in the dialogue box. |

## The Walk Frames card

The strip shows the eight walking sprites in the order the game cycles them:

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Down** frame 1 | **Down** frame 2 | **Left** frame 1 | **Left** frame 2 | **Right** frame 1 | **Right** frame 2 | **Up** frame 1 | **Up** frame 2 |

Two frames per direction, directions in the order Down, Left, Right, Up. The **Change sprites** foldout gives each slot
its own name — **Down 1**, **Down 2**, **Left 1**, **Left 2**, **Right 1**, **Right 2**, **Up 1**, **Up 2** — if you
prefer eight separate sprites to a sliced sheet. See [Art and sprites](art.md) for the sheet layout.

A missing frame shows **None** in its slot and the villager simply has no art for that step.

![The NPC page with its walk strip and schedule](assets/images/studio-npcs.png)

## The Daily Schedule card

The card explains itself: **From each time on, the NPC walks to that cell and stands there. Keep stops in time order.**

Each row is one stop:

| Control | Meaning |
| --- | --- |
| Time | From this **HH:MM** on, the stop applies. Steps of thirty minutes. |
| **X**, **Y** | The cell the villager stands on. |
| Facing | The direction they look while they stand there. |
| **✕** | **Remove this stop**. |

**+  Add stop** appends a stop two hours after the last one, or at **04:00** for the first stop of a new schedule.

The rules behind the rows:

- the stops must be in time order; a stop earlier than the one above it is highlighted, and the validator reports
  `schedule is not sorted by minute`;
- before the first stop's time, the villager already stands on the first stop's cell;
- the cell must be on the map and must not be blocked; the validator reports both problems by name;
- the villager walks to the new cell across first and then up or down, three cells per second. Their current cell
  blocks the player, and the villager cannot be talked to from farther than one cell away.

A villager with no stops at all is reported as `has no schedule`.

## The Dialogue card

One reminder: **One line is said per day, picked from the lines that fit the season.**

Each line is a multiline text field with season chips under it. No chip means **Any season**. **✕** removes the line and
**+  Add line** adds an empty one.

The line for the day is picked from the lines that match the current season, rotating by day and by the villager's
place in the database, so a villager with three spring lines says a different one on each of the first three days and
then starts again. Talking also records the villager in the day's talked list, which is saved and cleared every
morning.

A villager without lines is reported as `has no dialogue`. If the chosen line is somehow empty, the box shows **...**.

## Talking to a villager

1. Walk next to the villager. The prompt shows **[E] Talk**, or **[E] Shop** for a shopkeeper.
2. Press **E**. The dialogue box opens along the bottom of the screen with the portrait, the name on its tag and the
   line, printed in capitals and typed out letter by letter. A long line is split into pages.
3. **E** finishes the page being typed; the next **E** moves on to the following page, and the box closes after the last
   one. **Escape** moves on the same way.

A shopkeeper's greeting is followed by the shop window, if the shop is open at that minute. See [Shops](shops.md).

## The sample villagers

| Villager | Id | Stops | Shop |
| --- | --- | --- | --- |
| Lena | `lena` | 4, from 07:00 | — |
| Mira | `mira` | 2, from 06:00 | Mira's Seeds |
| Tom | `tom` | 4, from 06:00 | — |

## NPC problems the validator reports

- a villager with no schedule, or a schedule with a cell outside the map or on a blocked cell;
- stops out of time order;
- a villager with no usable dialogue line;
- a **Runs Shop** value that points at a shop that is not in the database, reported as `runs missing shop`.

## Adding a villager

1. Click **+  New** on the NPCs page. A villager is created with a free id (`villager`, `villager_2`, …) and one stop on
   a free cell near the player start.
2. Set the **Display Name**, drop in a **Portrait**, assign the **Walk Frames**.
3. Add the stops and the dialogue.
4. Press **▶ Play Test** and talk to them.
