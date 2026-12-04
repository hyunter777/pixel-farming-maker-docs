# Farm life

The sample farm is a real, playable game on top of the kit's rules. Everything described here comes from the data in
`Assets/PixelFarming/Content/FarmDatabase.asset`, so changing the Studio changes this page's numbers.

![The same farm in autumn](assets/images/farm-autumn.png)

## The day clock

A day starts at **6:00** and ends at **2:00** the next morning. One in-game minute takes 0.7 real seconds, so a full
day lasts about fourteen real minutes if you never open a window.

The panel in the top-right corner shows the season and the day of the season, the time and your gold — for example
**SPRING 9**, **10:20 AM** and **1240G** — with the stamina bar along the bottom of the panel.

The hotbar runs along the bottom of the screen: twelve slots, the selected one picked out, with the item's name just
above it and the interaction prompt and the messages above that.

The clock stops while a dialogue box, a shop window, the night card or a menu is open. It only runs while you are
playing the farm.

At **2:00** you pass out. You wake at 6:00 the next morning with half your stamina and the morning card says
**YOU PASSED OUT...** and **SLEEP BEFORE 2 AM**. Sleeping in the bed yourself restores all of it.

## Stamina

Stamina is the bar at the bottom of the clock panel. It turns from green to yellow to red as it drains, and flashes
when you spend or refill it.

| Action | Stamina |
| --- | --- |
| Till a cell with the Hoe | −2 |
| Water a cell with the Watering Can | −1 |
| Harvest with the Sickle | 0 |
| Plant a seed | 0 |
| Sleep in the bed | back to full |
| Pass out | back to 50% |

When the bar cannot pay for an action the tool refuses and the toast says **Too tired. Go to bed.** Nothing changes,
and the soil stays as it was.

The numbers are the defaults in [Game rules](rules.md); you can make tilling free or a full day expensive.

## Working the field

1. Face a tillable cell and use the **Hoe**. It becomes tilled soil.
2. Select a seed in the hotbar and use it on tilled soil to plant. One seed is spent.
3. Water it with the **Watering Can**. Watering is free of charge on a crop and works on empty tilled soil too.
4. Sleep. Every crop standing on watered soil grows one day overnight; unwatered crops stand still.
5. When the crop is ripe, use the **Sickle** to harvest. The produce goes into your bag and the soil stays tilled.

A morning dries the whole farm, so watering is a daily job rather than a single setup. Harvesting a withered crop with
the Sickle clears it and gives you nothing.

If the bag cannot take a harvest, the crop is not destroyed: the toast says **Inventory full** and the field is
unchanged. The same care applies to every tool: a failed action never changes the world.

Crops can only grow in their seasons. A seed planted out of season is refused with **Out of season.**, and when the
season turns, every crop that does not match the new season withers overnight.

## Seasons

A season lasts **28 days** and a year has all four of them, so a year is 112 days. From the second year on the HUD
adds **Y2**, **Y3** and so on. A game can be set to fewer seasons in **Active Seasons**, and then the year skips the
ones that are off.

A crop with no season chips grows in every season. The sample crops are spread over the whole year: Turnip, Radish,
Cabbage, Garlic, Pea, Potato and Strawberry grow in Spring; Tomato, Corn, Melon, Chili, Blueberry, Zucchini and
Sunflower in Summer; Beet, Pumpkin, Eggplant, Grape, Cranberry, Yam and Broccoli in Autumn; Parsnip, Snow Pea, Kale,
Leek, Onion, Spinach and Brussels Sprout in Winter. Three crops keep two seasons: Carrot and Lettuce in Spring and
Autumn, Corn in Summer and Autumn.

If a season change leaves a crop mismatched, it withers in the morning and the toast counts them, for example
**2 crop(s) withered.** The morning card also adds the season line, for example **AUTUMN BEGINS - 2 WITHERED**.

## The shipping bin

Stand next to the bin; the prompt shows **[E] Ship**. Pressing **E** moves the **whole selected stack** into the bin
and the toast confirms it, for example **Shipped x5**.

The bin pays out overnight. Every item with a sell price is sold when you sleep, and the money is in the morning card
as **SHIPPED 5  +180G**. Items without a sell price, and tools, are refused with **Cannot ship this**.

## Shops

A villager who runs a shop greets you first, then the shop window opens, if the shop is open. Talking to them outside
their hours gives **Closed. Open 09:00–17:00.** instead.

Seeds come from **Mira's Seeds**, run by **Mira**, open from **9:00** to **17:00**. The counter shows the seeds that
suit the season, and finished town goals add more rows. Six villagers run a shop; see [Shops](shops.md) for all of
them.

In the window: **W** / **S** moves the highlighted row, **A** / **D** changes the amount, **E** buys and
**Escape** closes. Your gold is shown in the top-right of the panel, and the total of the current row is shown before
you confirm. The window prints its own reminder: **E BUY   < > AMOUNT   ESC CLOSE**.

A purchase that fails changes nothing and says why: **NOT ENOUGH GOLD.**, **YOUR BAG IS FULL.** or
**NOT FOR SALE TODAY.** See [Shops](shops.md) for the data behind the window.

## Villagers

Villagers follow a daily schedule. From each stop's time on they walk to that cell and stand there, facing the way the
stop says. They walk along the grid, across first and then up or down, three cells per second.

Stand next to a villager and the prompt shows **[E] Talk** (or **[E] Shop** for a shopkeeper). One line is said per day
per villager, chosen from the lines that fit the season, so the same villager says something different tomorrow.

You cannot walk through a villager: their current cell blocks you, and they walk around the cells the map marks as
blocked.

## Sleeping and the morning card

Stand next to the bed and the prompt shows **[E] Sleep**. Sleeping ends the day: the bin is sold, watered crops grow,
the farm dries, the day number goes up and the farmer is back at the start cell.

The morning card fades in over the night sky and reports the night:

- **GOOD MORNING - DAY 4**, or **YOU PASSED OUT...**;
- **SHIPPED 5  +180G**, or **NOTHING SHIPPED**;
- **3 CROPS GREW**, or **WATER CROPS TO GROW**;
- the season line, or **SLEEP BEFORE 2 AM** after passing out.

The game saves itself every night, before the card appears.

## Saving and loading

Your farm lives in one of three slots. The slot you are playing is written:

1. every time you sleep, automatically, with **SAVED** on screen;
2. when you choose **SAVE** in the pause menu;
3. when you choose **QUIT TO TITLE**, which saves before it leaves.

**F5** and **F9** also save and load the active slot, but only inside the Unity Editor: they
are development shortcuts and do nothing in a build. A player saves from the pause menu and
loads from the title screen.

See [Save slots and play time](saves.md) for the slots and
[Save data](save-data.md) for the file and its format.

## The title screen and the pause menu

![The title screen](assets/images/title.png)

When the Farm scene starts outside a Play Test, the game shows a title screen over the farm:

- **CONTINUE** loads the farm you played last, and appears only when a save exists;
- **LOAD** opens the slot picker, and appears only when a save exists;
- **NEW GAME** asks for a slot and a farm name, then starts from day 1;
- **SETTINGS** opens the settings screen;
- **QUIT** closes the game, and is hidden inside the Unity Editor and on WebGL.

**W** / **S** moves the highlight, **E** or **Space** chooses, and the footer reminds you with **E  SELECT**.

During play, **Escape** or the gamepad **Start** button opens the pause menu:

- **RESUME** returns to the farm;
- **SAVE** writes the slot and keeps the menu open, with **SAVED.** under the list, or **COULD NOT SAVE.** if the file
  could not be written;
- **SETTINGS** and **CONTROLS** open the settings screen on the matching tab;
- **QUIT TO TITLE** saves and goes back to the title screen.

The pause menu has no load row: go back to the title screen to load another farm. Volumes and
the window live in **Settings**, not in the pause menu.

The clock does not advance while a menu is open. **Escape** closes the pause menu without changing anything, and
**Escape** inside a shop or a dialogue box closes that window instead of opening the pause menu.
