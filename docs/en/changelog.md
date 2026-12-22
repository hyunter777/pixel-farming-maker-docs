# Changelog

## 1.2.0

- **Mine combat**: six enemies live on the mine floors, among them a spider, a jumping slime and a crab with a shell.
  Four swords, a slingshot and a bow, seven new recipes and health next to stamina. A farmer without health wakes at
  home and loses a little gold. See [The mine](the-mine.md#enemies).
- **Combat is a switch**: turn it off on the Rules page and the mine is as safe as before.
- **Enemies page in the Studio**: strength, behaviour, drops and pictures of every enemy, the enemies of each mine floor
  and how many hits a floor takes. No code needed. See
  [The Fish, Forage, Mine and Enemies pages](studio-outdoors.md#enemies).
- **Touch controls**: a stick and buttons on the screen, and every window works by tapping. They appear with the first
  touch. See [Controls](controls.md#touch-screens).
- **Unity 6000.7**: the kit compiles there again.
- Saves from 1.0.0 and 1.1.0 load in 1.2.0.

**Updating from 1.1.0.** Back up your project first. If you changed the Farm Database, the import asks whether to put
your version back.

- **Keep mine** keeps your database, with combat off. A second dialog offers to add the new weapons, recipes and enemies:
  choose **Add them**. To play with them, press **Turn combat on** on the Enemies page, add the wooden sword to a shop and press **Fill empty rows** on the Sounds page.
- **Use the new files** takes the new database, with combat on.

## 1.1.0

- **Languages and fonts**: a new **Text** page in the Studio takes your own font and a CSV translation, so the game can
  be shown in Korean, Japanese and other left-to-right languages. See [Languages and fonts](text-and-fonts.md).
- **Shop unlocks in the Studio**: each stock row has a **Sold** field: always, or after a town goal, a quest or a heart
  event.
- **Fast year 1**: a **Pace** card on the Rules page halves building costs and town goal counts with one click.
- **New look for 25 props and buildings**, among them the coops, barns, chests, machines and the well.
- **The mine** has wall torches, timber supports, ore in the walls, cart rails, rubble and mushrooms.
- Small indoor maps show a dark backdrop outside their walls instead of green.
- **Updates keep your work**: from 1.1.0 on, importing a newer version offers to put back the content, maps, scenes, art
  and audio you changed.
- Saves from 1.0.0 load in 1.1.0.

**Updating from 1.0.0.** Back up your project first, because 1.0.0 cannot protect your changes yet.

- Crops, items and other content you **added** stay in your project. After the import a dialog offers to add them back
  to the Farm Database: choose **Add them**, then check that your shops still sell them.
- Content you **changed**, such as prices, shop stock and rules, is replaced. To keep it, untick the `Content` folder in
  the import window. Untick `Maps` and `Scenes` too if you edited those; maps you keep do not get the new mine look.

## 1.0.0

First release.

- **Farming Studio** window (**Tools ▸ Pixel Farming ▸ Farming Studio**): 22 pages in six groups (**CONTENT**,
  **VILLAGE**, **WORLD**, **RANCH**, **OUTDOORS**, **SYSTEM**), a searchable list per page, live validation with a
  **Problems** panel and one-click **▶ Play Test**.
- **New Crop** wizard: display name and automatic snake_case id, three growth steps with a running total, seed and
  produce prices, harvest yield, a 4-frame sheet or four stage sprites, optional icons, and an option to start a new
  farm with the new seeds.
- **A sample world**: the farm with its cottage, a village with shops and boards, a beach, a forest and a ten-floor
  mine, joined by portals and weather.
- **30 crops and 6 fertilisers** over four seasons of a 28-day year, with growth by watered night, quality, regrowing
  and four fruit trees.
- **199 items, 42 objects and 44 recipes**: chests, sprinklers, scarecrows, fences, paths, lamps, seven machines and a
  kitchen with eighteen dishes and buffs.
- **7 animals and 8 buildings**: affection, produce, hay and silos, upgrades and construction days.
- **Fishing, forage and a mine**: four rods, bait, 24 fish, twelve forage items, ten floors with ore, gems, a lift and
  cave water.
- **8 villagers** with birthdays, gift tastes, hearts, daily schedules and 94 dialogue trees; 24 heart events staged on
  their maps.
- **48 quests, 6 community goals and 4 festivals**: a quest board with a log, goals that unlock shops and change the
  town, hunts, a contest and a market.
- **7 shops** with opening hours, seasonal stock and goal-gated rows.
- **Weather and calendar**: four seasons, rain, storm, wind and snow, dusk and night light.
- **Three save slots** with a night save, a `.bak` copy of the previous save, farm names, play time and a load screen
  that restores a damaged slot from its backup.
- **Title and pause menus** with **CONTINUE**, **LOAD**, **NEW GAME**, **SETTINGS** and **QUIT**, and a pause menu with
  **RESUME**, **SAVE**, **SETTINGS**, **CONTROLS** and **QUIT TO TITLE**.
- **Settings** for audio, rebindable controls, display and text speed, kept between sessions.
- **Play Test**: validation, asset save, automatic scene handling, its own save slot, near-field start, guaranteed core
  tools, seeds for the chosen crop, **N** to sleep instantly and **Fast nights**.
- Pixel art and sound effects included, at 32 pixels per unit, with a sound set you can duplicate and replace.
- An art importer that keeps your own sprites on the same pixel contract, and a sound set you can duplicate.
- Unity 6000.0 LTS, URP 2D and the Input System.
