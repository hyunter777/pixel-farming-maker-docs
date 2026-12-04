# Shops

A shop is a list of items, the hours it is open and the villager who runs it. The player opens it by talking to that
villager.

## The Shops page

**Window ▸ Pixel Farming ▸ Farming Studio**, then **Shops** under **CONTENT**. A row shows the id, the number of stock
rows and the hours, for example `general · 8 items · 09:00–17:00`.

![The Shops page of the Farming Studio](assets/images/studio-shops.png)

## The Shop card

| Field | Meaning |
| --- | --- |
| **Id** | The content id. A villager's **Shop Id** points at it. |
| **Display Name** | The name shown in the shop window's title tag. |
| **Shopkeeper** | The villager who opens the shop. `(nobody)` means no one does, and the shop can never be reached. |
| **Opens** | The minute the shop opens, in **HH:MM** steps of thirty minutes. The default is 09:00. |
| **Closes** | The minute it closes. The default is 17:00. |

The header shows a **run by** badge with the keeper's name, so you can see the pairing without leaving the page.

Hours are half-open: a shop open 09:00 to 17:00 serves you at 09:00 and at 16:59, and is closed at 17:00.

## The Stock card

The card carries one reminder: **Price 0 uses the item's own buy price. No season chips = sold all year.**

Each stock row has:

- an item popup listing the seeds and any item with a **Buy Price** above 0;
- a **Price** field, and next to it the effective price — `= 10g` for a 10 gold row — or `no price` in warning colour
  when neither the row nor the item has one;
- season chips. No chip means **All year**;
- a **✕** button that removes the row.

Under the rows, a popup lists the items that are not in stock yet, with **+  Add to stock**. When everything sellable is
already listed, it says **Every seed is already in stock.** An empty shop says **Nothing for sale yet.**

A row that is out of season is not shown to the player at all: the window lists only the rows that fit the current
season.

![The shop window in play](assets/images/shop.png)

## Buying

Talk to the keeper during opening hours. The villager greets you first, and then the shop window opens.

In the window:

- **W** / **S** moves the highlighted row;
- **A** / **D** changes the amount, shown as `< 1 >`;
- **E** buys the amount of the highlighted row;
- **Escape** closes the window.

The window shows your gold in its top-right corner and the running total for the row before you buy, and it draws
the shop's name and the item names in capitals — **MIRA'S SEEDS**, **TURNIP SEEDS**. A purchase is
all-or-nothing: the checks run first, and a failed buy changes neither your gold nor your bag. The window then says why
— **NOT ENOUGH GOLD.**, **YOUR BAG IS FULL.**, **NOT FOR SALE TODAY.** or **THE SHOP IS CLOSED.**.

Outside opening hours the greeting is followed by a toast with the hours instead: **Closed. Open 09:00–17:00.**

A shopkeeper's prompt is **[E] Shop**; a villager without a shop shows **[E] Talk**. See [Farm life](farm-life.md).

## The sample shops

The sample village has seven shops. Six have a keeper; the Sun Market stall opens only on its festival day.

| Shop | Keeper | Hours | What it sells |
| --- | --- | --- | --- |
| **Mira's Seeds** (`general`) | Mira | 09:00–17:00 | Seeds for every season, four fruit saplings, fertiliser, a chest, 16 crafting and machine recipes (fences, paths, sprinklers, the preserves jar, juicer, seed maker and press), milk, eggs, wood and stone |
| **Tom's Tools** (`tool_shop`) | Tom | 09:00–17:00 | A basic axe and pickaxe, copper, iron and gold tools, two backpack upgrades, chests and decor, coal and ore |
| **Lena's Kitchen** (`kitchen`) | Lena | 10:00–20:00 | Six ready meals and 14 cooking recipes |
| **Bram's Carpentry** (`carpenter`) | Bram | 09:00–17:00 | Wood, stone and eight buildings: coops, barns, the silo and the cottage extension |
| **Hazel's Ranch** (`ranch`) | Hazel | 09:00–16:00 | Seven animals, hay, grass starter, the milk pail, shears, and the loom and oil press recipes |
| **Wren's Tackle** (`fishing`) | Wren | 09:00–17:00 | Four fishing rods and bait |
| **Sun Market** (`sun_market`) | — | 09:00–17:00 | The sun parasol, the shell lamp, and melon and sunflower seeds |

Rows that cost 0 in the shop use the item's own **Buy Price**. Seed rows carry their seasons, so the counter changes
with the calendar.

### Rows a town goal unlocks

Some rows carry a flag and stay off the counter until that goal is done. See [Community goals](community-goals.md).

| Goal | Shop | Rows it unlocks |
| --- | --- | --- |
| Spring Larder (`spring_larder`) | Mira's Seeds | Carrot, lettuce and pea seeds |
| Fisher's Pantry (`fishers_pantry`) | Wren's Tackle | Iron Fishing Rod, 2,500g |
| Ranch Basket (`ranch_basket`) | Hazel's Ranch | Oil Press Recipe, 3,000g |
| Mine Treasures (`mine_treasures`) | Tom's Tools | Gold hoe, watering can, sickle, axe and pickaxe, 6,000g each |
| Artisan Fair (`artisan_fair`) | Mira's Seeds | Melon, grape and pumpkin seeds, the festival banner (400g) and bunting (300g) |

The flag is the row's **Required Flag** field. The Studio's Stock card does not show it: set it in the Inspector on
the shop asset (**Def > Entries > Required Flag**), as `goal:` followed by the goal id. The Quests page lists each
goal's unlocks, so you can check the link there.

## Shop problems the validator reports

- a shop with an empty id;
- a **Shopkeeper** that is no longer in the database, reported as `refers to missing NPC`;
- an **Opens** time at or after the **Closes** time;
- a row whose item is no longer in the database;
- a row with no usable price: price 0 and an item whose **Buy Price** is also 0.

## A second shop

1. Click **+  New** on the Shops page. A shop is created with a free id (`shop`, `shop_2`, …).
2. Set the **Display Name**, the **Shopkeeper** and the hours.
3. Add rows with **+  Add to stock** and set a price or leave it at 0.
4. The keeper now opens this shop instead of nothing. A villager can run one shop: the NPC page's **Runs Shop** field
   is the other half of the link. See [NPCs](npcs.md).
