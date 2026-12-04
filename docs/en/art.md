# Art and sprites

The kit ships with pixel art and sound effects included, all at **32 pixels per unit** so a tile is one world unit and
a screen of 16 px art lines up exactly.

![A villager's walking sheet](assets/images/art-npc-sheet.png)

## The pixel contract

Every texture under `Assets/PixelFarming/Art` is imported the same way:

| Setting | Value |
| --- | --- |
| Sprite mode | Single, or Multiple for a sheet |
| Pixels per unit | 32 |
| Filter mode | Point |
| Compression | Uncompressed |
| Mip maps | Off |
| Mesh type | Full Rect |
| Extrude edges | 0 |
| Alpha is transparency | On |
| Wrap mode | Clamp |

These are the settings the sample art was imported with (`Assets/PixelFarming/Editor/FarmArtImporter.cs`). In a buyer
project you set them by hand: select the texture in the Project window and fill the same fields in the Inspector.
There is no menu command for it, on purpose.

## Slicing a sheet by hand

A sheet is a **Sprite Mode: Multiple** texture. Open **Sprite Editor**, choose **Slice ▸ Grid By Cell Size**, and enter
the frame size from the tables below; then set the pivot on the slice itself.

| Sheet | Grid | Pivot |
| --- | --- | --- |
| NPC walk (`mira_walk.png`) | 32 × 32, eight frames in one row | (0.5, 0.0625) — two pixels up |
| Farmer (`farmer.png`) | 32 × 32, seven columns by four rows | (0.5, 0.0625) |
| Animal walk, small | 32 × 32, four columns by four rows | (0.5, 0.0625) |
| Animal walk, large | 64 × 48, four columns by four rows | (0.5, 0.0417) — two pixels up |
| Animal extra sheet | 32 × 32 or 64 × 48, four frames in one row | centre |
| Crop sheet | 32 × 32, four frames in one row | (0.5, 0) — bottom centre |
| Tree stages | 48 × 64, four frames in one row | (0.5, 0) |

The Studio fields take frames in order, so name the slices in reading order (`down_0`, `down_1`, …) to keep them easy to
assign.

## Sizes and pivots

| Art | Size | Pivot |
| --- | --- | --- |
| Crop growth stage (`carrot_0.png` … `carrot_3.png`) | 32 × 32 | bottom center |
| Crop four-stage sheet | 128 × 32, four 32 × 32 frames | bottom center |
| Crop withered sprite | 32 × 32 | bottom center |
| Item and seed icon | 16 × 16 | center |
| NPC walking sheet (`mira_walk.png`) | 256 × 32, eight 32 × 32 frames | 2 px above the bottom |
| NPC portrait | 48 × 48 | center |
| Farmer sheet | 224 × 128, seven columns and four rows of 32 × 32 | 2 px above the bottom |
| Shadow | 16 × 6 | center |
| Soil tile | 32 × 32 | center |
| Autotile soil strip | 512 × 32, sixteen 32 × 32 frames | center |
| Prop | the size of the sprite | bottom center |
| UI panel, slot, clock, night card | 24 × 24, 20 × 20, 64 × 24, 160 × 96 | 9-slice border from `Art/Farm/UI/ui.json` |
| Cursor | 32 × 32 | center |
| Effect strip | square frames in a row, for example 192 × 32 for six | center |

Crops stand on the cell, so their sprites hang from the bottom center. Props use the same pivot, which lets them stand
on the ground and sort by the bottom edge.

## Frame order

Order matters, because the kit reads sheets left to right and top to bottom.

- **Crop sheet**: stage 0 (seed), stage 1 (sprout), stage 2 (growing), stage 3 (ripe), four frames in one row.
- **NPC walking sheet**: Down 1, Down 2, Left 1, Left 2, Right 1, Right 2, Up 1, Up 2 — eight frames in one row. This is
  the same order as the **Walk Frames** strip on the NPC page.
- **Farmer sheet**: seven frames per row, one row per direction, rows in the order **down**, **up**, **left**, **right**.
- **Effects and soil autotiles**: square frames in one row, left to right.
- **Environment props**: the slice table is read from `Art/Environment/sprites.txt`.

## Animal art

| Art | Size | Notes |
| --- | --- | --- |
| Walk sheet, small animals (chicken, duck, rabbit) | 128 × 128 | Four rows of four **32 × 32** frames |
| Walk sheet, large animals (cow, goat, sheep, pig) | 256 × 192 | Four rows of four **64 × 48** frames |
| Baby walk sheet | the same size as the adult sheet | Same rows and frame count |
| Extra sheet (`chicken_extra.png`) | 128 × 32 small, 256 × 48 large | One row: sleep, eat, baby sleep, happy, all facing right |
| Shorn sheet (`sheared_sheep_walk.png`) | the same as the walk sheet | Optional: what the sheep looks like after shearing |
| Portrait | 48 × 48 | Centred, shown on the animal card |

Rows are **down**, **up**, **left**, **right**, four frames each, and the feet sit two pixels above the bottom of every
frame, so a large animal is wider than its cell without sinking into the ground.

A large animal's 64 × 48 frame is two cells wide and one and a half tall; that is why the cow and the pig stand out
against the fence line. Every shipped animal has a walk sheet, a baby sheet, an extra sheet and a portrait, so a new
animal needs those four plus the shorn sheet if it is sheared.

## Building art

Building art is 32 pixels per cell and always as **wide as the footprint**, with extra rows above it for the roof:

| Art | Canvas | Footprint | Roof rows above the footprint |
| --- | --- | --- | --- |
| `coop.png`, `big_coop.png`, `deluxe_coop.png` | 192 × 160 (6 × 5 cells) | 6 × 3 | 2 |
| `barn.png`, `big_barn.png`, `deluxe_barn.png` | 224 × 224 (7 × 7 cells) | 7 × 4 | 3 |
| `silo.png` | 96 × 192 (3 × 6 cells) | 3 × 3 | 3 |
| `site_6x3.png`, `site_7x4.png`, `site_3x3.png` | the same canvas as the finished building | the same | the same |
| `coop_door_open.png`, `barn_door_open.png` | the same canvas as the finished building | — | the open-door overlay |
| `icon_*.png` | 32 × 32 | — | Centred, used in the carpenter list and the blueprint item |

Exteriors and construction sites anchor on the **bottom left** of the footprint, because a building is placed by its
anchor cell, and the bottom row of the canvas is the row the player walks up to. The door column comes from the
building's **Door X** field, so the door in the picture must sit on that cell of the bottom row. The door overlay sits on
top of the finished building, so keep its canvas the same size or it will drift.

Two numbers must agree with the canvas: the building's **Width** and the art's width in cells. Height can be larger than
the footprint (the roof covers the cells behind), but a canvas narrower than the footprint is cropped, and one
that is wider covers the neighbours.

## Fish art

Fish have no sprite in the world. They are **16 × 16 item icons** in `Art/Farm/Icons16`, like every other item, and the
same icon appears in three places: the bag, a shop row, and the catch minigame, where it swims across the track.

A new fish therefore needs one item icon and nothing else. Keep the fish readable at 16 px: a strong outline and two
colours read better in the minigame than a detailed scale pattern.

## Mine art

| Art | Size | Notes |
| --- | --- | --- |
| Floor tiles (`floor_0.png` … `floor_3.png`) | 32 × 32 | Tiling ground, one cell each |
| Wall and wall top (`wall.png`, `wall_top.png`) | 32 × 32 | The dark rock face and its lit top edge |
| Ladder up and down, crystals, cart, beam | 32 × 32 | One cell each, in front of the floor |
| Cave pool edges | 32 × 32 | Six pieces: four edges and two corners |
| Lift (`lift.png`) | 32 × 64 | Two cells tall, bottom center pivot |
| Rocks (`Art/Farm/Debris`) | 32 × 32 | Bottom center pivot, standing on a floor cell |

Mine floors are 24 × 18 cells, so the wall ring leaves a room of about 22 × 16 for rocks, ladders and the lift.

## Portraits

Villager portraits and animal portraits are both **48 × 48**, centred, and both appear at one-to-one pixel size in
their cards. A portrait with a transparent margin looks smaller than its neighbours: fill the 48 × 48 square and keep
the head near the top.

## Replacing the farmer

1. Make your farmer on a **224 × 128** canvas: seven columns and four rows of **32 × 32** frames, rows in the order down,
   up, left, right.
2. Keep the feet two pixels above the bottom of each frame, so the farmer meets the ground like the shipped sheet.
3. Save it over `Assets/PixelFarming/Art/Farm/Character/farmer.png`.
4. Re-import the texture. The importer slices it into named frames and the farm art set picks them up.

The farmer's steps are played by the player view from the art set, so no scene change is needed.

## Replacing the ground and tiles

The ground is built from 32 × 32 tiles under `Art/Tiles`, made from the material tiles in `Art/Environment/mat/`
(grass, mud, gravel, flowers and their variants). Replace a tile texture with a 32 × 32 image and the scene keeps its
layout.

Walls, roofs, doors, windows, trees, bushes and props live in `Art/Environment/building/`, `props/` and `fx/`. Keep the
file names and the slice table consistent if you replace them; the scene references the tiles, not the file names, so
an existing map keeps working.

## Replacing a crop, an NPC or an item icon

- **Crops**: assign the four stage sprites on the crop, or drop a 128 × 32 sheet into the **New Crop** wizard.
- **NPCs**: assign eight 32 × 32 frames on the **Walk Frames** card, or one 256 × 32 sheet.
- **Items**: set the **Icon** on the item, or leave it empty on a crop to fall back to stage 0 for the seed and stage 3
  for the produce.
- **Animals and buildings**: assign the sheets and the portrait or the exterior on the **Animals** and **Buildings**
  pages; the importer slices them and the Studio fields are the only link the game needs.

Crop assets also carry an optional **Withered Sprite**. Without one, a withered crop shows its last stage in a dry
straw-brown tint, so withered art is optional.

## How art reaches the game

Every piece of art is referenced by a field on a data asset, so replacing it is an editor job, not a scene job:

| Art | Where it is assigned |
| --- | --- |
| Crop stages, withered sprite, icons | **Crops** page |
| Item icons | **Items** page |
| NPC walk frames and portrait | **NPCs** page |
| Animal sheets and portrait | **Animals** page |
| Building exterior, site, door and icon | **Buildings** page |
| Fish and forage icons | **Items** page (the fish and forage rows name their item) |
| Farmer, cursor, shadow, panels, slots, night card, effect frames, soil | `Assets/PixelFarming/Art/FarmArtSet.asset` |

`FarmArtSet.asset` lists the sprites the views use for the farmer and the UI. Replacing a sprite in the art set is
enough to change that piece everywhere it appears.

Drop a new file over an existing one and Unity keeps the same asset, so every field that pointed at it now shows your
art. To add a new picture instead, put it in the folder, let Unity import it, then assign it on the matching Studio
page and press **Build and Report**.

## Sound

Sound effects are part of the package too: one file per sound in `Assets/PixelFarming/Audio`, named after the sound in
snake case, so `Sfx.TextBlip` reads `Sfx/text_blip.wav`. The clips are not on a view: a **Sound Set** asset fills the
sound catalogue, and the Studio's **Sounds** page edits it — one row per sound, with a clip list, a volume and a pitch
jitter. Replace a clip on that page, or duplicate the whole set to try a different mix. See
[The Sounds page](studio-sounds.md) and [Scripting and the API](scripting.md).
