# The Farming Studio window

**Tools ▸ Pixel Farming ▸ Farming Studio** opens the editor window titled **Farming Studio**. It reads one database
asset — `Assets/PixelFarming/Content/FarmDatabase.asset` in the sample — and edits everything inside it.

![The Rules page of the Farming Studio](assets/images/studio-rules.png)

## The top bar

| Control | What it does |
| --- | --- |
| **◆ Farming Studio** | The window mark and title. |
| Database field | The active **FarmDatabase** asset. Pick another one to switch databases. |
| Status badge | **Valid**, **N problem** / **N problems**, or **No DB**. Click it to show or hide the Problems panel. |
| **Validate** | Re-runs validation and refreshes the counts and the list. |
| **+  New Crop…** | Opens the **New Crop** wizard. See [Crops](crops.md). |
| **Fast nights** toggle | Shortens the night card during a Play Test. The setting is remembered between sessions. |
| Start day picker | The day a Play Test starts on: one choice per active season, for example **Spring, day 1** or **Autumn, last day**. |
| **Start map** picker | The map a Play Test starts on. **Start map** keeps the database's own start (the cottage in the sample); any map id picks that map instead. |
| Seed field | The Play Test seed (1 by default). The same seed gives the same debris, weather and harvest rolls. Right-click it for **New random seed**. |
| **▶ Play Test** | Validates, saves the assets and starts a Play Test. See [Play Test](play-test.md). |

**▶ Play Test this crop** is not in the top bar: it sits on the crop page itself, above the growth stages preview. See
[Crops](crops.md).

## The sidebar

The sidebar groups the pages by what they describe and shows how many entries each one has.

- **CONTENT**: **Crops**, **Fertilisers**, **Items**, **Recipes**, **Shops**.
- **VILLAGE**: **NPCs**, **Dialogue**, **Heart Events**, **Quests**, **Town Goals**, **Festivals**.
- **WORLD**: **Maps**, **Trees**, **Debris**, **Objects**.
- **RANCH**: **Animals**, **Buildings**.
- **OUTDOORS**: **Fish**, **Forage**, **Mine**, **Enemies**.
- **SYSTEM**: **Rules**, **Sounds**, **Text**.

That is 24 pages in six groups. Clicking a page switches the list and the detail pane. The **Rules** and **Sounds**
pages have no list: their settings are the page.

## The list

The list pane has the page name in capitals, a search box and one row per entry.

Search matches the display name, the id and the asset name, so `carrot`, `Carrot` or `crop_carrot` all find the same
crop. Clearing the box brings everything back. An empty list says **No entries yet.**, and a search with no hits says
**No matching entries.**.

Each row shows a title and a summary line:

| Page | Summary line |
| --- | --- |
| Crops | the id, the total growing days and the produce sell price, for example `carrot · 4d · 30g` |
| Items | the id and the kind, for example `hoe · Tool` |
| Shops | the id, how many items are in stock and the opening hours, for example `general · 8 items · 09:00–17:00` |
| NPCs | the id, a **shop** mark for a shopkeeper, the number of stops and the number of lines |

The buttons under the list work on the selected entry:

- **+  New** creates an entry on the current page. On Crops it opens the wizard; on Items it creates a tool item; on
  Maps it creates a new map; on the other list pages it creates a new asset with a unique id.
- **Duplicate** copies the selected crop or item under a new id (`carrot` becomes `carrot_2`) and adds
  **Copy** to the display name.
- **Remove** takes the selected entry out of the database list. The asset file stays in the project, so you can add it
  back by dropping it into the list on the database asset.
- **Ping** flashes the selected asset in the Project window.

## The detail pane

The right side shows the selected entry. Every page has a header with the display name, the id and the asset path, and
then one or more cards.

The fields are Unity's own property fields, so **Ctrl+Z** undoes an edit and the window updates while you type. A
change reaches the running game within a fraction of a second: in Play Mode the farm rebuilds its database and redraws
the world, which makes tuning a field and watching the farm react possible in one window.

When nothing is selected the pane says **Select an entry** and offers a **+  New** button for the page.

![The NPC page](assets/images/studio-npcs.png)

## Problems

The panel at the bottom is titled **PROBLEMS** and counts what it lists, for example **PROBLEMS  (2)**. Each row is one
problem in plain words, such as `Crop 'carrot' has no produce item.` or `NPC 'mira' schedule cell (21,15) is blocked.`

With nothing to report the panel shows one green row, **No problems**. The close button (**✕**) hides the panel; the
status badge brings it back.

Validation runs when the window opens, when you press **Validate**, when the database changes and about a quarter of a
second after each edit. A **▶ Play Test** with problems in the list is refused, and the panel is highlighted so you can
see why.

## When the database is missing

If the project has no database at the expected path, the window shows **No FarmDatabaseAsset found**, the path it
looked at and a **Create FarmDatabase** button. The button creates an empty database asset at
`Assets/PixelFarming/Content/FarmDatabase.asset`. Open a database asset, or any asset that appears in one of the
Studio lists, from the Project window and the Studio opens on the matching page with that entry selected.
