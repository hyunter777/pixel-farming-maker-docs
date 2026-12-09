# Quick start

## 1. Install

1. Install the **Input System** package (**Window ▸ Package Manager ▸ Unity Registry**) and keep the **2D Sprite** and
   **2D Tilemap Extras** packages, which come with Unity's 2D template (2D Tilemap Extras brings the 2D Tilemap Editor
   with it). The kit creates its input actions in code, so no input asset is needed.
2. Check that **Edit ▸ Project Settings ▸ Graphics** uses a URP asset with the **2D Renderer**.
3. Import the Pixel Farming RPG Maker package. Everything goes into `Assets/PixelFarming/`.

Text uses the kit's built-in pixel font, which covers upper-case **A–Z**, **0–9** and basic punctuation. For
another language, add your own font on the Studio's Text page. See [Languages and fonts](text-and-fonts.md).

## 2. Play the sample farm

1. Open `Assets/PixelFarming/Scenes/Farm.unity`.
2. Press **Play**. The title screen appears: choose **NEW GAME** (the first time there is nothing to continue).
3. Walk to the field with **W A S D** and use the Hoe with **Space**. Plant a seed, water it, sleep, and ship the
   harvest. See [Controls](controls.md) and [Farm life](farm-life.md).

## 3. Open Farming Studio

Choose **Tools ▸ Pixel Farming ▸ Farming Studio**. The window opens on the **Crops** page with the database
`Assets/PixelFarming/Content/FarmDatabase.asset` already selected.

![The Farming Studio on the Crops page](assets/images/studio-crops.png)

The badge next to the database field shows **Valid** when the content has no problems. Click it to hide or show the
**Problems** panel at the bottom. See [The Farming Studio window](studio.md).

## 4. Make a crop

1. Click **+  New Crop…** in the top bar. The **New Crop** window opens.
2. Type a **Display Name**, for example `Sunflower`. The **Id (snake_case)** becomes `sunflower`, and the preview line
   shows the three assets it will create: the crop, `seed_sunflower` and `sunflower`.
3. Set the three growth steps, the two prices and the art, then click **Create**. See [Crops](crops.md).
4. The crop appears in the list, selected, with its **Growth Stages Preview** and **Crop Definition** fields.

## 5. Play Test it

1. Click **▶ Play Test this crop** on the crop page. The Studio validates the database and saves the assets.
2. Unity asks whether to save the current scene, then opens `Assets/PixelFarming/Scenes/Farm.unity` and enters Play
   Mode. There is no title screen in a Play Test: you start on the farm, above the field, with the three tools and five
   seeds of the new crop. **▶ Play Test** in the top bar starts a plain new game instead, in the cottage unless you
   pick a **Start map**.
3. Try the crop. Press **N** to sleep through a night instantly, **F5** to save and **F9** to load: these three keys
   are Editor-only shortcuts and do nothing in a build.
4. Leave Play Mode. The scene you came from reopens and the Play Test request is cleared.

A Play Test writes to its own slot (`playtest`), so your normal farm in `slot1` keeps its progress. See
[Play Test](play-test.md).

## 6. Where to go next

1. Change the day length, stamina costs and seasons in [Game rules](rules.md).
2. Add a shopkeeper or a new villager in [Shops](shops.md) and [NPCs](npcs.md).
3. Replace the art in [Art and sprites](art.md), or drive the kit from code in [Scripting and the API](scripting.md).
