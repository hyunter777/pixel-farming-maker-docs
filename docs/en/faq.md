# FAQ and troubleshooting

## My NPC does not appear on the farm

Three causes, in order of likelihood:

1. **The schedule is empty.** A villager with no stops is reported as `has no schedule` and never stands anywhere.
2. **The stop's cell is blocked or outside the map.** The validator says `schedule cell (21,15) is blocked` — the cell
   is a wall, a fence, water or a prop. Pick a free cell.
3. **It is before their first stop.** A villager stands on the first stop's cell until that stop's time arrives, so a
   first stop at 10:00 means they are already there at 06:00, not invisible.

Open the **Problems** panel in the Farming Studio; it names the villager and the cell. See [NPCs](npcs.md).

## My crops withered overnight

A season changed and the crop does not grow in the new one. Every crop whose seasons do not include the new season
withers on that night, and the morning card says **AUTUMN BEGINS - 2 WITHERED**.

Check the crop's **Seasons** chips against **Rules ▸ Active Seasons**. A crop with no chip grows in every season, so an
empty chip row never withers. See [Crops](crops.md) and [Game rules](rules.md).

A withered crop can be cleared with the Sickle; it gives nothing.

## Play Test says the database has problems

**▶ Play Test** refuses to start while the validator finds anything, and highlights the **Problems** panel. The most
common ones:

- a crop whose **Stage Sprites** or produce item is missing;
- a shop row left at price 0 for an item that has no **Buy Price**;
- a villager scheduled onto a blocked cell;
- a **Start Items** entry naming an item that was deleted.

Fix the row the panel points at and press **▶ Play Test** again. See [Play Test](play-test.md).

## Planting a seed says "Out of season."

The crop's season chips do not include the season you are in. The message appears before anything is spent, so the seed
stays in your bag.

Either plant it in its season — the start day picker can start a Play Test on the last day of a season if you want to watch
the change — or add the season to the crop. See [Crops](crops.md).

## Harvesting is refused with "Not ripe yet"

The crop has not finished its last growing step. Remember that a crop only grows on nights when it was watered: three
watered nights for a Turnip, four for a Carrot, seven for a Pumpkin.

The **Growth Stages Preview** on the crop page shows what each stage looks like, so you can see which one is on the
field.

## "Too tired. Go to bed."

The tool costs more stamina than the bar holds. Tilling costs 2, watering 1 and harvesting 0 by default. Sleep in the
bed for a full bar, pass out for half of it, or make the tools cheaper in [Game rules](rules.md).

## "Cannot ship this"

The selected stack has no sell price, or it is a tool. Only items with a **Sell Price** above 0 can be shipped: a tool
never can, and a produce item inherits its price from the crop's **Produce Sell Price**.

Seeds can be shipped for half their buy price, which is always a loss.

## The shop window never opens

- You are talking to a villager who does not run a shop. Six of the eight run one in the sample: **Mira** (seeds and
  goods), **Tom** (tools), **Lena** (kitchen), **Bram** (carpentry), **Hazel** (ranch) and **Wren** (tackle). **Rowan**
  and **Elsie** talk but sell nothing, and the **Sun Market** stall opens only on the festival day.
- It is outside opening hours. The toast names them: **Closed. Open 09:00–17:00.**
- It is a festival day and that keeper is standing at a festival spot. Their shop is closed until the day ends.
- The shop's **Shopkeeper** is `(nobody)`, so nothing opens it.
- The row you want is out of season, or its goal flag is not set yet, so it is not listed at all.

See [Shops](shops.md).

## Where is my save file?

In `Application.persistentDataPath` inside `PixelFarming`. There are three player slots and one Play Test slot:

| File | Slot |
| --- | --- |
| `slot1.json`, `slot2.json`, `slot3.json` | The three farms the title screen lists |
| `slot1.bak`, `slot2.bak`, `slot3.bak` | The save before the last one, offered when a slot is damaged |
| `playtest.json` | A Play Test session |

The game remembers the last slot you played, so **CONTINUE** returns to that farm, and a damaged file is restored from
its `.bak`. The [Save data](save-data.md) page lists the folder for each platform.

The game saves automatically when the night ends, and on **SAVE** in the pause menu. **F5** and **F9** exist in the
Unity Editor only.

## I renamed a crop id and my save no longer loads

Item and crop ids are stored in the save. Renaming one leaves the save pointing at an id that no longer exists, and the
load fails with **Save references missing content** and the name of the id.

Rename it back, or start a new farm. Play Tests are unaffected because they write their own slot and start fresh each
time.

## My new crop's seeds are not in my bag

The **Starting Inventory** of a new farm comes from **Rules ▸ Start Items**. The New Crop wizard can add the seeds with
**Add 5 seeds to Start Items**; a crop created that way is planted in the next new game.

A **▶ Play Test this crop** always puts five seeds in your bag, whatever the rules say, which is the quickest way to try
one.

## The farmer stands in front of the crop, not on it

The farmer's sprite is anchored at the feet, and crops hang from the bottom of their cell, so a plant in the cell in
front of the farmer covers the soil rather than the farmer. If your own art sorts badly, check the sprite pivots: bottom center
for crops and props, two pixels above the bottom for the farmer and villagers. See [Art and sprites](art.md).

## The day is over too quickly

One in-game minute takes 0.7 real seconds by default, which makes a 06:00 to 02:00 day about fourteen real minutes.
Raise **Real Seconds Per Game Minute** in [Game rules](rules.md) to slow it down, or shorten the day with **Day End
Minute**.

## My gamepad does nothing

The kit needs the **Input System** package. Check that **Edit ▸ Project Settings ▸ Player ▸ Active Input Handling** is
**Input System Package (New)** or **Both**, and restart the editor if you just changed it.

If the keyboard works and the gamepad does not, check whether the pad is bound to another player in the Input System's
settings.

## I hear no sound

- **The row is empty.** Sounds live in a **Sound Set** asset, one row per sound. Open **Farming Studio > Sounds** and
  check the row has a clip; an empty row is silent on purpose.
- **A volume is down.** Open **SETTINGS > AUDIO** and check **MASTER**, **MUSIC**, **SOUND EFFECTS** and **AMBIENCE**.
  Master multiplies the other three, so a low master silences everything.
- **The set is not the one in use.** The database names the sound set; a duplicate set you edited does nothing until
  the database points at it.

See [The Sounds page](studio-sounds.md) and [Settings](settings.md).
