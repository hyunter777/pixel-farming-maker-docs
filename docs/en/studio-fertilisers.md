# The Fertilisers page

**Farming Studio > Fertilisers** holds the bags the player spreads on tilled soil. Each bag
changes one number about the crop planted on that soil.

## The fields

| Field | What it does |
| --- | --- |
| Id | The name other content uses |
| Display name | The name on the bag |
| Quality bonus | Percentage points added to the silver and gold chance |
| Growth speed percent | Percentage taken off the days a crop needs |
| Keep water percent | Chance the soil is still watered the next morning |
| Price | What a shop charges for one bag |

A bag usually sets one field and leaves the others at zero. A bag that sets two is a
stronger bag: the sample keeps them separate so each one has a clear job.

## The six bags in the sample

| Bag | Quality | Growth | Keep water | Price |
| --- | --- | --- | --- | --- |
| Basic fertiliser | +10 % | — | — | 20 g |
| Quality fertiliser | +25 % | — | — | 60 g |
| Speed-gro mix | — | +10 % | — | 25 g |
| Growth mix | — | +25 % | — | 60 g |
| Water keeper | — | — | 33 % | 20 g |
| Water keeper plus | — | — | 66 % | 45 g |

## How a bag reaches the ground

A fertiliser is an **item** of kind Fertiliser that names the bag in its `FertiliserId`
field. The player holds the item and uses it on soil.

That is why a new bag needs two things: a def on this page and an item on the Items page.
A bag with no item can never be used, and the validator reports it.

## Adding a bag

1. Decide what the bag should change. One field is enough.
2. Press **+ New** on the Fertilisers page and fill the id and the display name.
3. Set the one percentage.
4. Set the price.
5. Add an item of kind Fertiliser on **Items** that names this id.
6. Add the item to a shop, so the player can buy it.
7. Press **Build and Report**.

!!! tip
    Growth speed is applied to the whole growth time, rounded up. A 25 % bag on an 8-day
    crop saves two days; the same bag on a 4-day crop saves one. Watch the numbers before
    you price a strong bag at 20 g.

## Where the numbers show up

- **Quality bonus** feeds the harvest roll, together with the Quality buff.
- **Growth speed** shortens the stage days of the crop.
- **Keep water** is rolled at the end of the day, per cell.

None of the three affects a crop that is not planted yet, so a bag spread on empty soil
keeps its effect until a seed goes in.

See [Farming in depth](farming-depth.md) for what the player sees, and
[Crops](crops.md) for the crop side.
