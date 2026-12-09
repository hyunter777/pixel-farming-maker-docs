# Animals and buildings

Animals turn hay into something worth more than hay. Buildings are where they live, and
the carpenter builds them.

## Getting an animal

1. Walk into the ranch shop in the village (or whichever shop lists animals).
2. Pick an animal. It arrives as a baby in a house of the right kind.
3. It becomes an adult after a few nights. Only adults make products.

| Animal | Price | House | Needs | Product | Adult in |
| --- | --- | --- | --- | --- | --- |
| Chicken | 400 g | Coop | — | Egg | 3 days |
| Duck | 1100 g | Big coop | — | Duck egg | 5 days |
| Rabbit | 3600 g | Deluxe coop | — | Rabbit wool | 6 days |
| Cow | 800 g | Barn | Milk pail | Milk | 5 days |
| Goat | 1900 g | Big barn | Milk pail | Goat milk | 5 days |
| Sheep | 2200 g | Big barn | Shears | Wool | 4 days |
| Pig | 7000 g | Deluxe barn | — | Truffle, outdoors only | 10 days |

A milk pail and a pair of shears are tools you buy; without them the milk and the wool
stay on the animal. Eggs, duck eggs and truffles drop on the floor as pickups.

## Affection

Every animal has affection from 0 to 1000, which is five hearts of 200.

| Action | Affection |
| --- | --- |
| Pet the animal | +15 |
| Feed it (hay in the trough, or grass outside) | +5 |
| Let it graze outside | +8 |
| Leave it hungry | −20 |
| Forget to pet it | −5 |

Higher affection raises the quality of the product: gold chance is affection ÷ 1000 × 30 %,
silver the same with 50 %. At 800 affection and above, a good animal may give a rarer
product instead: a large egg, large milk, a duck feather, large goat milk or a rabbit's
foot. Sheep and pigs have no second product.

An animal you sell fetches 60 % of its price.

## Hay, grass and silos

- A trough holds hay. Every morning the empty troughs of a house fill from your silos.
- A silo stores hay. Build one before you buy a second animal.
- Grass grows on the farm. Cutting it with the scythe gives hay half the time, and grass
  spreads to nearby free cells.
- Animals let outside graze within a few cells of their door and eat the grass there, which
  saves hay and adds affection. A pig outside is also the only way to get a truffle.
- Rain is fine. Animals stay outside unless you close the door.

## Buildings

| Building | Price | Holds | Notes |
| --- | --- | --- | --- |
| Coop | 800 g | 4 | Chickens and ducks |
| Big coop | 9000 g | 8 | Upgrades the coop |
| Deluxe coop | 18 000 g | 12 | Rabbits need this |
| Barn | 2000 g | 4 | Cows and goats |
| Big barn | 11 000 g | 8 | Upgrades the barn |
| Deluxe barn | 22 000 g | 12 | Pigs need this |
| Silo | 150 g | 240 hay | No interior |
| Cottage extension | 9000 g | — | Opens the cottage and adds objects |

Buildings cost gold and materials, and take one to three nights. An upgrade replaces the
building in place and keeps the animals inside, so a big coop can be ordered with a full
coop and nothing is lost.

To order one:

1. Talk to the carpenter.
2. Pick a building and a spot on the farm with room for its footprint.
3. Pay the gold and the materials.
4. Sleep the nights it needs. The building appears finished in the morning.
5. Walk into the door to meet your animals.

An upgrade is not placed: it applies to the building it names and finishes in place.

## Tuning the pace

The wool animal is a year-2 tier in the sample. The sheep costs 2200 g, but it needs a **big
barn** (`MinHouseLevel` 1), and the big barn costs 11 000 g plus 400 wood and 180 stone, so a
first year rarely reaches it. The barn it upgrades is cheap on purpose; the upgrade is the
step that waits.

The quickest way is the **Pace** card on **Farming Studio > Rules**. **Fast year 1** halves what every building costs
and what every town goal asks for; **Standard** goes back to the written numbers. See [Game rules](rules.md#pace).

| Field | Where | What it changes |
| --- | --- | --- |
| `MinHouseLevel` | **Farming Studio > Animals**, the animal row | 0 lets a basic barn hold the sheep, so the wool line starts a year earlier |
| Animal price | the same Animals page | What the animal costs at the ranch |
| Building price and materials | **Farming Studio > Buildings**, the building row | How much the big barn asks for, in gold and in wood and stone |

Check the animal and the building against each other after a change: a sheep at level 0 in a
coop is rejected, and a level that no building reaches leaves the animal unsellable.

See [The Animals and buildings page](studio-animals.md) for both field lists.

## Daily routine

1. Open each house and pet every animal.
2. Check the troughs; a house without hay loses affection overnight.
3. Use the pail and the shears on the animals that need them.
4. Collect the eggs and the truffles from the floor.
5. Let the animals graze outside on a sunny day, then bring them in for the night.
6. Take the produce to the shipping bin, or to the press and the loom first.

See [The Animals page](studio-animals.md) for the editor side and
[Items](items.md) for what the products sell for.
