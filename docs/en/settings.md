# Settings

The settings screen has four tabs: **AUDIO**, **CONTROLS**, **DISPLAY** and **GAME**.
**Tab** moves between them and **Escape** closes the screen. Open it from the title screen,
or from **SETTINGS** or **CONTROLS** in the pause menu. **Escape** or **Start** always opens
the pause menu, whatever the bindings say, so you can never lock yourself out.

Settings are shared by every save slot. A new farm starts with the same volumes and keys as
the last one.

## AUDIO

Four bars, each in ten steps:

| Slider | Default |
| --- | --- |
| Master | 8 of 10 |
| Music | 7 of 10 |
| Sound effects | 8 of 10 |
| Ambience | 6 of 10 |

Master multiplies the other three, so pulling it down quiets everything at once. Move a bar
and the change is heard at once: the music and the ambience fade with the slider.

The game's own mix sits under these: the sound set has its own effect, ambience and music
volumes, set in the Studio. See [The Sounds page](studio-sounds.md).

## CONTROLS

Every gameplay action is listed with its keyboard key and its gamepad button.

1. Move to an action in the list.
2. **Left** and **Right** pick the column: KEYBOARD or PAD. The underline under the binding
   shows which one is selected.
3. Press **E** to start the change. The screen asks for a key, or for a pad button.
4. Press the new key or button. **Escape** cancels and keeps the old one.

If the key you press is already used, the two actions swap. That way the list can never
hold the same key twice, and you never lose a binding you did not mean to touch.

**RESET TO DEFAULTS** is the last row of the CONTROLS tab, and **E** on that row puts every
binding back. It resets the controls only, not the volumes, the window or the text speed. The
defaults are the ones in [Controls](controls.md).

## DISPLAY

| Setting | What it does |
| --- | --- |
| FULLSCREEN | Switches between windowed and fullscreen |
| WINDOW SIZE | The window as a multiple of 640 by 360, shown with its pixel size |

The game draws at 640 by 360 and scales up by whole numbers, so every pixel stays square. A
1× window is small and sharp; a 3× window fills most of a 1920-wide screen. The default is
2×.

The sizes offered stop at what your monitor fits: the screen offers 1× to 4×, but never more
than your display can hold. WINDOW SIZE is greyed out in fullscreen, and pressing it there
says **window size is for windowed mode**. Turn fullscreen off first.

## GAME

**Text speed** has four settings: Slow, Normal, Fast and Instant. A sample line types itself
out under the setting as you change it, so you can judge the speed without leaving the
screen.

Text speed also decides how fast a dialogue page finishes, and pressing the confirm button
always skips the rest of the line.

**Touch controls** has three settings: Auto, On and Off. See [Controls](controls.md#touch-screens).

## Where settings are stored

Settings are saved as JSON in the player's preferences, under `PixelFarming.Settings`. A
change takes effect at once, and the screen writes the file when you close it. Settings are
not part of a save slot, so deleting a farm does not reset your keys.

Bindings are stored as an override list rather than a full copy, which is why a new action
added by a later version still gets its default key.

## A short checklist

1. Set the master volume first, then balance the other three against it.
2. Rebind the keys you use most: use, interact, the quest log.
3. Turn fullscreen off if you want to change the window size, then set the size that fits.
4. Set the text speed to Fast if you read quickly.
5. If the controls feel wrong, press **E** on the last row of the CONTROLS tab to reset
   them; the other tabs keep their values.

See [Controls](controls.md) for the default bindings and
[Save slots and play time](saves.md) for what a slot holds.
