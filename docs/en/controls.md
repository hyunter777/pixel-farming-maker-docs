# Controls

Every action is bound on the keyboard and mouse and on a gamepad. The bindings are created in code, so they work
without an input asset in your project.

## On the farm

| Action | Keyboard and mouse | Gamepad |
| --- | --- | --- |
| Walk | **W A S D** or the **arrow keys** | **Left stick** or **D-pad** |
| Use the selected item | **Space** or **left click** | **South** button (A / Cross) |
| Interact (talk, shop, sleep, ship, boards) | **E** | **West** button (X / Square) |
| Open the bag | **Tab** or **I** | **Select** button |
| Craft | **C** | — |
| Item info | **Q** or **right click** | — |
| Quest log | **J** | — |
| Villagers and hearts | **K** | — |
| Calendar | **L** | — |
| Select a hotbar slot | **1** … **9**, **0**, **-** and **=** | — |
| Previous / next slot | **Mouse wheel** | **Left shoulder** / **Right shoulder** |
| Pause | **Escape** | **Start** |

The number keys reach the first twelve slots. The wheel and the shoulder buttons cycle through the whole bag.

**Escape** and the **Start** button always open the pause menu, whatever the bindings say. Inside a shop, a dialogue
or another window, **Escape** closes that window first.

Every gameplay action in the table can be rebound in **Settings > CONTROLS**, on the keyboard and on the pad.
See [Settings](settings.md).

## Touch screens

*New in 1.2.0.* On a phone, a tablet or a touch laptop the controls appear with the first touch.

| Control | What it does |
| --- | --- |
| Stick, bottom left | Walk |
| Large button, bottom right | Use the selected item. It shows that item |
| Hand button | Interact |
| Buttons at the top left | Bag, pause menu, and a list with crafting, quests, villagers, calendar and item info |
| Tap a tile next to the farmer | Use the selected item there |
| Tap a hotbar slot | Select it |
| Arrow button, top left | Close the open window |

Windows work by tapping. Drag a list to scroll it, and tap a key hint such as **R SORT** to do what it says. Names are
typed with the system keyboard.

**Settings > GAME > TOUCH CONTROLS** has three choices: **AUTO** shows the controls after a touch and hides them again when
you use a keyboard, mouse or gamepad; **ON** always shows them, which is handy for trying them with the mouse in the
Editor; **OFF** never does.

The game is made for landscape: set **Default Orientation** to a landscape one in **Player Settings** before you build.

## Editor-only keys

Three keys work only inside the Unity Editor, never in a build:

| Key | What it does |
| --- | --- |
| **F5** | Saves to the active slot at once |
| **F9** | Loads the active slot, replacing the farm in memory |
| **N** | Ends the day at once, and only during a Play Test |

They are development shortcuts. A player saves from the pause menu or from the night save, and loads from the
title screen; see [Save slots and play time](saves.md).

## The targeting cursor

The cursor sits on the cell in front of the farmer. Move the mouse over a neighbouring cell and the cursor locks onto
it instead, turning the farmer toward it; walking releases it again. Only cells next to the farmer can be targeted, so
you can never hoe a field you cannot reach.

The cursor tints by the result of the action before you press anything: a tool or seed that would work is shown in the
"ok" colour, and an action that would fail is shown in the other one. See [Farm life](farm-life.md) for the rules
behind those results.

Using an item has a short cooldown (a quarter of a second), so holding **Space** does not flood the field.

## Talking, shopping and the night card

While a dialogue box or a shop window is open the farm controls are paused and the window reads the devices itself.

| Action | Keyboard and mouse | Gamepad |
| --- | --- | --- |
| Confirm, buy, advance text | **E**, **Space**, **Enter** or **Numpad Enter**, or **left click** | **South** or **West** button |
| Cancel, close, skip the rest of the text | **Escape**, **Q** or **Tab**, or **right click** | **East** button (B / Circle) |
| Move up and down a list | **W** / **S** or **Up** / **Down** | **Left stick** or **D-pad** |
| Change the amount in a shop | **A** / **D** or **Left** / **Right** | **Left stick** or **D-pad** left and right |

The shop window prints its own reminder: **E BUY**, **< > AMOUNT**, **ESC CLOSE**.

The morning card after a night can be skipped with any key, a gamepad button or a left click once half a second of it
has played. With **Fast nights** on, it stays shorter; see [Play Test](play-test.md).

## The title and pause menus

| Action | Keyboard and mouse | Gamepad |
| --- | --- | --- |
| Move through the menu | **W** / **S**, **Up** / **Down**, **A** / **D**, **Left** / **Right** | **Left stick** or **D-pad** |
| Choose | **E**, **Space**, **Enter**, **left click** | **South** or **West** button |
| Back | **Escape**, **Q**, **Tab**, **right click** | **East** button |

**Escape** during normal play opens the pause menu; **Escape** inside a shop or dialogue only closes that window. See
[Farm life](farm-life.md#the-title-screen-and-the-pause-menu).

The dialogue box, the shop window and the menus use the kit's built-in 5 × 7 pixel font, so they need no font asset
and stay crisp at any scale.
