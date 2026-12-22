# Items

Items are what the hotbar holds: tools, seeds and produce. Most of them come from a crop; tools you author
here.

## The Items page

**Tools ▸ Pixel Farming ▸ Farming Studio**, then **Items** under **CONTENT**. Each row shows the item id and its kind,
for example `hoe · Tool`.

Selecting an item shows its header with the kind badge and the **Item Definition** card.

## The Item Definition card

| Field | Meaning |
| --- | --- |
| **Def** | The item's definition. Open it for the fields below. |
| **Icon** | The 16 px sprite shown in the hotbar and in a shop row. |

Inside **Def**:

| Field | Meaning |
| --- | --- |
| **Id** | The content id, lowercase snake_case. Saves store it, so renaming breaks old saves unless the same seed or produce id is rebuilt. |
| **Display Name** | The name the HUD, the dialogue and the shop show. |
| **Kind** | **Seed**, **Produce**, **Tool** and more. **Weapon** (1.2.0) opens the weapon card with damage, range, cooldown, stamina and ammo. |
| **Sell Price** | Gold the shipping bin pays per unit. 0 means the item cannot be shipped. |
| **Buy Price** | Gold a shop charges per unit when its stock row leaves the price at 0. 0 means the shop must set a price. |
| **Max Stack** | Units per inventory slot. At least 1. |
| **Crop Id** | For a **Seed**: the crop this seed plants. |
| **Tool** | For a **Tool**: the action it performs — **None**, **Till**, **Water** or **Harvest**. |

## The three kinds

- **Seed** plants the crop named in **Crop Id**. Using it on tilled soil spends one seed and puts a stage 0 crop there.
- **Produce** is harvested food. It sells through the shipping bin and cannot be used on soil: the toast says
  **Cannot use here**.
- **Tool** performs its **Tool** action on the targeted cell. Tools cost stamina, sell for nothing and never stack.

## The sample tools

| Item | Id | Tool action | Stack | Stamina |
| --- | --- | --- | --- | --- |
| Hoe | `hoe` | Till | 1 | 2 |
| Watering Can | `watering_can` | Water | 1 | 1 |
| Sickle | `sickle` | Harvest | 1 | 0 |

The Sickle harvests a ripe crop and also clears a withered one. It never destroys a crop that is not ready: the toast
says **Not ripe yet**.

## Making an item

1. Click **+  New** on the Items page. A tool item is created with a free id, the display name from the id and a
   **Max Stack** of 1.
2. Open **Def** and set **Kind**, the prices and the **Tool** action.
3. Drop the sprite into **Icon**. Item icons in the package are 16 × 16.

**Duplicate** copies the selected item under a new id and adds **Copy** to the display name. **Remove** takes the item
out of the database list; the asset file stays in the project.

## Seeds and produce come from crops

A crop owns its seed and its produce item. Their ids, names, prices, stacks and icons are derived, and the Kit rebuilds
them whenever the crop changes. Editing one of those items is therefore temporary work: change the crop instead. See
[Crops](crops.md).

## Item problems the validator reports

- an empty, duplicated or mismatched id;
- a **Max Stack** below 1, reported as `must be at least 1`;
- a seed without a crop id, or a seed that points at a crop that is not in the database;
- a start item in the rules that is not in the database — see [Game rules](rules.md);
- a shop row without a usable price — see [Shops](shops.md).
