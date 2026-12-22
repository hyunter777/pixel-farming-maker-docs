# Pixel Farming RPG Maker

Pixel Farming RPG Maker is a **cozy farming game kit for Unity 6**. You get a small farm you can play today and
**Farming Studio**, a no-code editor window for everything in it: crops, items, shops, villagers and the day rules.
There is no scripting step to add a crop: you describe it in the Studio, press **▶ Play Test**, and play it.

![The sample farm in spring](assets/images/farm-spring.png)

## What ships with the package

- **Farming Studio** (**Tools ▸ Pixel Farming ▸ Farming Studio**): 24 pages in six groups, live validation with a
  **Problems** panel, a **New Crop…** wizard and one-click **▶ Play Test**. See
  [The Farming Studio window](studio.md).
- **A playable sample world**: a farm with a cottage, a village with shops and boards, a beach, a forest and a mine of
  ten floors, joined by portals. See [Maps and portals](maps-and-portals.md) and [Farm life](farm-life.md).
- **30 crops and 6 fertilisers** across all four seasons of a 28-day year, with quality, regrowing and fruit trees.
  See [Crops](crops.md) and [Farming in depth](farming-depth.md).
- **211 items, 42 objects and 7 machines**: a furnace, a juicer, a preserves jar, a press, an oil press, a loom and a
  seed maker, plus a kitchen and 51 recipes. See
  [Items](items.md), [Crafting and machines](crafting-and-machines.md) and [Cooking](cooking.md).
- **7 animals and 8 buildings**, with affection, produce and upgrades. See
  [Animals and buildings](animals-and-buildings.md).
- **Fishing, forage and a mine**: 4 rods, 24 fish, bait, 10 floors of rocks and a lift. See
  [Fishing](fishing.md) and [The mine](the-mine.md).
- **8 villagers, 94 dialogue trees and 24 heart events**, with birthdays, gifts, schedules and a social screen. See
  [Villagers and dialogue](villagers-and-dialogue.md).
- **48 quests, 6 community goals and 4 festivals**, with boards, a quest log and town changes that unlock shops and
  decorations. See [Quests](quests.md), [Community goals](community-goals.md) and [Festivals](festivals.md).
- **7 shops with opening hours, seasonal stock and flag-gated rows**, run by a villager you talk to. See
  [Shops](shops.md).
- **A day cycle with limits you can tune**: a 6:00 to 2:00 day, stamina, weather, seasons and withering, shipping
  income and passing out. See [Weather and calendar](weather-and-calendar.md) and [Game rules](rules.md).
- **Three save slots with autosave**, play time, a title screen, a pause menu, settings and rebindable controls. See
  [Save slots and play time](saves.md) and [Settings](settings.md).
- **Pixel art, music and sound effects included**, at 32 pixels per unit, in a sound set you can duplicate and
  replace. See [Art and sprites](art.md) and [The Sounds page](studio-sounds.md).
- **A scriptable core** with a small, documented API and replaceable visuals. See
  [Scripting and the API](scripting.md).

## Start here

1. Follow the [quick start](quick-start.md): play the sample farm, then make a crop in the Studio.
2. Learn the keys in [Controls](controls.md) and what a day looks like in [Farm life](farm-life.md).
3. Change the content in the [Farming Studio](studio.md), starting with [Crops](crops.md).
4. Replace the art and audio, or drive the kit from your own scripts, in [Making it yours](art.md).

## Tested environment

- Unity **6000.0 LTS** (Unity 6.0; tested on 6000.0.47f1). 1.2.0 also compiles on 6000.7.
- A fresh **Universal 2D** project imports the package with no compile errors and needs no package the template does not
  already have:
  - **Universal Render Pipeline** 17.0.4 with the **2D Renderer**;
  - **Input System** 1.14.0, with **Active Input Handling** set to **Input System Package (New)** or **Both** — the 2D
    template uses **Both**. The kit creates its bindings in code, so no input asset is needed;
  - **2D Sprite** 1.0.0 and **2D Tilemap Extras** 4.1, both part of the **2D** feature set 2.0.1.
- No Project Settings changes are needed: the kit adds no tags, layers or sorting layers, and it keeps the default 2D
  physics settings.
- The kit draws its own panels and its own 5 × 7 pixel text, so **uGUI** and **TextMeshPro** are not required. You can
  still use them in the rest of your game.
- A keyboard and mouse, a gamepad or a touch screen. Every action in the sample farm works on a keyboard and by touch.

The kit has no other package or asset dependency: the scene, the art and the sounds are all in the package. A short
README at `Assets/PixelFarming/Documentation/README.md` repeats these links.
