# Crops

A crop is one asset that describes a plant, its seed and its produce. You edit the plant; the kit builds the two items
from it.

## The Crops page

**Window ▸ Pixel Farming ▸ Farming Studio**, then **Crops** under **CONTENT**. The list shows every crop with its id,
its total growing days and its produce price, for example `carrot · 4d · 30g`.

Selecting a crop shows the **Growth Stages Preview**, the **Crop Definition** fields and the **Seasons** chips. The
**▶ Play Test this crop** button appears on the crop page; it starts a Play Test holding that crop's seeds.

![The New Crop wizard](assets/images/crop-wizard.png)

## Every crop field

| Field | Meaning |
| --- | --- |
| **Id** | The content id, lowercase snake_case. The seed item is `seed_` + Id and the produce item is Id. |
| **Display Name** | The name shown in the dialogue, the shop and the item names. |
| **Growth** | Three day counts: **Seed → Sprout**, **Sprout → Growing** and **Growing → Ripe**, each measured in watered nights. The header sums them: **Ripe after 4 watered days**. |
| **Harvest Yield** | How many produce items one harvest gives. At least 1 for a harvestable crop. |
| **Seed Buy Price** | What a shop charges for one seed by default, and the base of the seed's own sell price (half of it). |
| **Produce Sell Price** | Gold the shipping bin pays for one produce item. |
| **Stage Sprites** | Four sprites, one per growth stage: seed, sprout, growing, ripe. |
| **Seed Icon** | The 16 px icon for the seed item. Empty falls back to stage 0. |
| **Produce Icon** | The 16 px icon for the produce item. Empty falls back to stage 3. |
| **Seasons chips** | **Spring**, **Summer**, **Autumn**, **Winter**. No chip means the crop grows in every season; the row says **Grows in every season**. |

The Seasons card also warns: **Out-of-season crops can't be planted and wither when the season changes.**

A crop has four growth stages and three growing steps, by design. The last step is the one that makes it ripe, so the
three numbers always describe the whole life of the plant.

## Growing days

![The four growth stages of a crop](assets/images/art-crop-stages.png)

Each number is a count of nights the crop must spend on **watered** soil to reach the next stage. A zero-length step is
not allowed: the validator asks for at least one day per step.

The steps are added up, so `1 1 2` is four watered nights from planting to ripe. A day without watering does nothing at
all; the count only moves when the soil was watered that day.

Ripe means the last stage. Only then does the Sickle take produce from it.

## The seed and the produce item

The kit builds both items from the crop, so you never author them by hand:

| | Seed | Produce |
| --- | --- | --- |
| Id | `seed_` + crop id, for example `seed_carrot` | the crop id, for example `carrot` |
| Display name | the crop's display name + **Seeds** | the crop's display name |
| Kind | Seed | Produce |
| Buy price | **Seed Buy Price** | 0 |
| Sell price | half of **Seed Buy Price**, rounded down | **Produce Sell Price** |
| Stack | 99 | 99 |

Because a seed's sell price is half its buy price, buying seeds and shipping them back is a loss. The produce is what
earns.

Editing the crop changes both items. Do not edit those items on the Items page; change the crop instead.

## The New Crop wizard

**+  New Crop…** in the top bar opens the **New Crop** window. It creates the crop and registers it in the database.
The window opens with **New Crop** and the line **Create a crop with its seed and produce items, ready for Play
Test.**

1. **Identity**. Type a **Display Name**; the **Id (snake_case)** fills in from it (`Sunflower` becomes `sunflower`,
   or the next free id when that one is taken). You can type your own id. Until you type a name the line under the id
   reads **Enter a name to fill in the IDs.**; after that it previews what will be created:
   **Asset: Content/Crops/sunflower.asset  ·  Seed: seed_sunflower  ·  Produce: sunflower**.
2. **Growth & Economy**. Set **Seed → Sprout (days)**, **Sprout → Growing (days)** and **Growing → Ripe (days)**. The
   line under them reads **Total watered nights to harvest: 3**. Then set **Seed Buy Price** (10), **Produce Sell
   Price** (25) and **Harvest Yield** (1).
3. **Art**. Choose the **Sprite Source**:
   - **SpriteSheet** takes a **4-Frame Sheet** texture, or **Browse PNG…** for a file outside the project. It is
     imported at **32 PPU, Point, Uncompressed, FullRect, Multiple** and sliced into four square frames with a
     bottom-center pivot; external PNGs are copied into `Content/Crops/Art/` first.
   - **FourSprites** shows four slots: **Stage 0 (Seed)**, **Stage 1 (Sprout)**, **Stage 2 (Growing)** and
     **Stage 3 (Ripe)**.
   - **Seed Icon (optional)** and **Produce Icon (optional)** override the fallback icons.
4. **Starting Inventory**. **Add 5 seeds to Start Items** adds the new seeds to the rules, so a new game starts with
   them.
5. Click **▶ Create & Play Test** to create and start a Play Test at once, **Create** to only create, or **Cancel**.

The wizard refuses a duplicate id (**A crop with id 'carrot' already exists.**) and asks for a sheet when the
SpriteSheet mode has none. You can still create a crop without art and assign the sprites later.

**New Crop** also creates the crop's machine goods. For every machine recipe whose output uses `{in}` and whose input
category matches the crop's category, it adds the missing item to the database: `juice_<id>` and `pickles_<id>` for a
vegetable (the wizard's default category), `jam_<id>` and `juice_<id>` for a fruit. The database stays valid and
**▶ Play Test** works straight away. See [Recipes](studio-recipes.md) for `{in}`.

## The sample crops

The sample database has 30 crops. **Watered days** is the sum of the three growth steps. **Regrows** is the number of
watered days a regrowing crop takes to ripen again after a harvest; **—** means the crop is gone once picked. **Seed** is
the seed buy price and **Produce** the produce sell price, in gold; **× 2** or **× 3** is the harvest yield when one
harvest gives more than one.

| Crop | Id | Watered days | Regrows | Seasons | Category | Seed | Produce |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Radish | `radish` | 3 | — | Spring | Vegetable | 12 | 21 |
| Turnip | `turnip` | 3 | — | Spring | Vegetable | 10 | 18 |
| Carrot | `carrot` | 4 | — | Spring, Autumn | Vegetable | 15 | 30 |
| Garlic | `garlic` | 4 | — | Spring | Vegetable | 20 | 40 |
| Lettuce | `lettuce` | 4 | — | Spring, Autumn | Vegetable | 18 | 35 |
| Pea | `pea` | 6 | every 3 days | Spring | Vegetable | 30 | 20 |
| Potato | `potato` | 6 | — | Spring | Vegetable | 25 | 60 |
| Strawberry | `strawberry` | 7 | every 4 days | Spring | Fruit | 40 | 30 |
| Cabbage | `cabbage` | 8 | — | Spring | Vegetable | 35 | 90 |
| Zucchini | `zucchini` | 5 | — | Summer | Vegetable | 30 | 55 |
| Chili Pepper | `chili` | 6 | every 3 days | Summer | Vegetable | 40 | 25 |
| Sunflower | `sunflower` | 8 | — | Summer, Autumn | Flower | 40 | 85 |
| Tomato | `tomato` | 8 | every 4 days | Summer | Vegetable | 50 | 35 |
| Blueberry | `blueberry` | 10 | every 4 days | Summer | Fruit | 80 | 22 × 3 |
| Corn | `corn` | 11 | every 4 days | Summer, Autumn | Vegetable | 60 | 30 |
| Melon | `melon` | 12 | — | Summer | Fruit | 80 | 250 |
| Beet | `beet` | 3 | — | Autumn | Vegetable | 22 | 37 |
| Eggplant | `eggplant` | 6 | every 4 days | Autumn | Vegetable | 30 | 69 |
| Broccoli | `broccoli` | 7 | — | Autumn | Vegetable | 35 | 75 |
| Pumpkin | `pumpkin` | 7 | — | Autumn | Vegetable | 40 | 136 |
| Cranberry | `cranberry` | 8 | every 4 days | Autumn | Fruit | 90 | 40 × 2 |
| Yam | `yam` | 8 | — | Autumn | Vegetable | 45 | 110 |
| Grape | `grape` | 9 | every 3 days | Autumn | Fruit | 60 | 30 |
| Parsnip | `parsnip` | 4 | — | Winter | Vegetable | 18 | 38 |
| Spinach | `spinach` | 4 | — | Winter | Vegetable | 15 | 30 |
| Kale | `kale` | 5 | — | Winter | Vegetable | 25 | 55 |
| Onion | `onion` | 6 | — | Winter | Vegetable | 22 | 50 |
| Snow Pea | `snow_pea` | 6 | every 3 days | Winter | Vegetable | 30 | 20 |
| Leek | `leek` | 7 | — | Winter | Vegetable | 35 | 80 |
| Brussels Sprout | `brussels_sprout` | 8 | every 4 days | Winter | Vegetable | 55 | 30 |

Seeds are sold by **Mira's Seeds**; see [Shops](shops.md).

## Crop problems the validator reports

- an empty, duplicated or mismatched id;
- a **StageDays** list that is not exactly three entries, or an entry below 1;
- a seed or produce item that is missing from the database;
- a seasonal crop that shares no season with **Active Seasons**, reported as `never grows in the active seasons`.

Fixing the crop is enough: the seed and produce items follow it. The Problems panel names the crop in every message.

Crops can also be created with **Assets ▸ Create ▸ Pixel Farming ▸ Crop**, which makes an empty crop asset you can drop
into the database yourself. The wizard does the same work with the items and the id already filled in.
