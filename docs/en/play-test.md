# Play Test

**▶ Play Test** runs the farm inside the editor: it validates the content, saves the assets, opens the Farm scene and
enters Play Mode. It is the fastest way to see a crop, a shop or a rule change from the inside.

![The Play Test controls in the top bar](assets/images/play-test-start.png)

## Before you press it

These controls decide what the Play Test starts with:

| Control | What it does |
| --- | --- |
| **Fast nights** | Shortens the morning card instead of waiting for the full one. The setting is remembered. |
| Start day picker | The day a new Play Test farm starts on: **Spring, day 1**, **Autumn, last day** and so on — one pair of choices per active season. |
| **Start map** picker | The map the Play Test starts on. **Start map** (the default) uses the database's own start; picking a map id starts there instead. |
| Seed field | The world seed, 1 by default. The same seed gives the same debris, weather and harvest rolls; right-click for **New random seed**. |
| **▶ Play Test this crop** | A Play Test that also puts five seeds of the selected crop in your bag and selects them. Shown on the Crops page, not in the top bar. |

The start day picker is built from **Active Seasons** and **Days Per Season**, so a database with three seasons offers six
choices. **last day** is the last day of that season — the day before the season turns, which is the day to test
withering.

## What happens

1. The Studio validates. With problems it stops and shows **Cannot Play Test while the database has N problem(s).**
   and points you at the Problems panel, which is highlighted.
2. It checks that `Assets/PixelFarming/Scenes/Farm.unity` exists. A missing scene is reported by path.
3. It saves the assets and asks whether to save the current scene. Answering no cancels the Play Test.
4. It opens the Farm scene and enters Play Mode.
5. When you leave Play Mode, the scene you came from reopens and the Play Test request is cleared.

## What changes inside a Play Test

- **No title screen.** You start straight in the game.
- **Its own save slot**, named `playtest`. Your normal farm in `slot1` is not touched.
- **A new farm**, on the day the start day picker names, with the rules' start items.
- **Where the farmer starts** depends on the start map and the button:
    - **▶ Play Test** with **Start map**: the new game starts where a normal new game does, on the database's start map
      at its player start — inside the cottage in the sample.
    - **▶ Play Test** with a picked map: the farmer stands on that map's player start, facing down. If the map has
      tillable cells, such as the farm, the farmer is moved to just above its field instead: at the middle of the top
      tillable row, facing it, so planting can begin immediately.
    - **▶ Play Test this crop** with **Start map**: the Play Test starts on the farm, above the field as described
      above, holding the crop's seeds. A picked start map still wins over the farm.
- **The three core tools** — something that tills, something that waters and something that harvests — are added to the
  bag if they are missing.
- **Five seeds** of the chosen crop, in the selected slot.
- **N sleeps instantly**, so a growth test does not need a walk to the bed. The toast `[N] Sleep (Play Test)`
  appears on start.
- **Fast nights** shortens the morning card to about half a second when it is on.

## Finishing

Leaving Play Mode is enough: the **Play** button in the toolbar, **Ctrl+P**, or the pause menu. Inside a Play Test the
pause menu's **QUIT TO TITLE** leaves Play Mode instead of opening a title screen, which is the closest thing to quitting
a build.

The `playtest` slot keeps whatever you saved during the session. Delete it like any other save if you want a clean
slate; see [Save data](save-data.md).

## When a Play Test is refused

| Message | Fix |
| --- | --- |
| **Cannot Play Test while the database has N problem(s).** | Read the Problems panel and fix what it lists. |
| **The Farm scene is missing:** followed by the path | Restore `Assets/PixelFarming/Scenes/Farm.unity` from the package. |
| **Select or create a FarmDatabaseAsset first.** | Point the Studio's database field at your database. |
