# Save data

The farm is saved as one JSON file per slot. Nothing is hidden in the scene, so a save can be inspected, copied or
deleted with a file manager.

## Where the files are

Saves live in `Application.persistentDataPath` inside a `PixelFarming` folder:

| Platform | Folder |
| --- | --- |
| Windows | `%USERPROFILE%\AppData\LocalLow\DefaultCompany\Pixel Farming RPG Maker\PixelFarming\` |
| macOS | `~/Library/Application Support/DefaultCompany/Pixel Farming RPG Maker/PixelFarming/` |
| Linux | `~/.config/unity3d/DefaultCompany/Pixel Farming RPG Maker/PixelFarming/` |

The company and product folder names come from **Player Settings**; the path above is the sample project's. The file
inside is the slot name plus `.json`:

| File | Slot | Who writes it |
| --- | --- | --- |
| `slot1.json`, `slot2.json`, `slot3.json` | `slot1` … `slot3` | the game: night save, the pause menu's **SAVE**, **QUIT TO TITLE**, a new farm |
| `slot1.bak`, `slot2.bak`, `slot3.bak` | the same slot | the previous save, copied before every write and offered when a slot is damaged |
| `playtest.json` | `playtest` | a Play Test session, same moments |
| `<slot>.json.tmp` | — | a write in progress; it is renamed over the slot when it is complete |

The title screen lists the three player slots and remembers the last one played in the editor preference
`PixelFarming.LastSlot`. A Play Test never touches the player slots, which makes it safe to experiment.

## When a save is written

1. Every night, before the morning card appears.
2. **SAVE** in the pause menu.
3. **QUIT TO TITLE** in the pause menu saves first, then returns to the title screen.
4. A **NEW GAME** from the title screen saves the fresh farm immediately.
5. **F5**, inside the Unity Editor only, saves at once. It does nothing in a build.

Writes are atomic: the game writes the whole document to `<slot>.json.tmp`, flushes it to disk and then replaces the
slot file. A crash in the middle leaves the previous save intact and a stray `.tmp` file behind.

## What is inside

The document has a format marker and a version, then the world:

```json
{
  "format": "PixelFarmingSave",
  "version": 10,
  "meta": { "farmName": "MY FARM", "day": 4, "year": 1, "season": "Spring", "dayOfSeason": 4,
            "gold": 118, "playSeconds": 615, "savedAt": "2026-01-01T09:15:00Z" },
  "farmName": "MY FARM",
  "playSeconds": 615,
  "day": 4,
  "minute": 615,
  "gold": 118,
  "totalGoldEarned": 180,
  "player": { "x": "13.5", "y": "5.5", "facing": "Down", "stamina": 74, "health": 100 },
  "inventory": { "selected": 3, "slots": [ { "item": "hoe", "count": 1 } ] },
  "soil": [
    { "x": 12, "y": 5, "tilled": true, "watered": false,
      "crop": { "id": "carrot", "plantedDay": 2, "growthDays": 2, "withered": false } }
  ],
  "talkedToday": [ "mira" ],
  "shippingBin": [ { "item": "carrot", "count": 5 } ]
}
```

| Field | Meaning |
| --- | --- |
| `format` | Always `PixelFarmingSave`. Any other value is refused as the wrong format. |
| `version` | The document version. The current one is 10. |
| `meta` | The header the slot list reads without parsing the whole file: farm name, day, year, season, day of the season, gold, play seconds and the UTC save time. |
| `farmName`, `playSeconds` | The farm name and the whole seconds of play; both survive a load. |
| `day`, `minute` | The day number and the minute of the day. A day starts at 360. |
| `gold`, `totalGoldEarned` | Gold on hand and the total earned over the save's life. |
| `player.x`, `player.y` | The farmer's position, written as text so the decimals stay exact. |
| `player.facing` | `Down`, `Left`, `Right` or `Up`. |
| `player.stamina` | Remaining stamina. A missing or out-of-range value is restored to the maximum. |
| `inventory.selected`, `inventory.slots` | The hotbar: the selected slot and one entry per slot with an item id and a count. |
| `soil` | One entry per tilled cell: its coordinates, the tilled and watered flags, and its crop, if any. |
| `soil[].crop` | The crop id, the day it was planted, how many watered nights it has grown and whether it withered. |
| `talkedToday` | Villagers already talked to today. Cleared every morning. |
| `shippingBin` | Stacks waiting for the next night's payout. |

Cells without soil are not stored, so a young farm's file is small. Cells are written sorted by row and column, so the
same farm always produces the same text and two saves can be compared with a diff tool.

## Version 1 files still load

A version 1 document — written before stamina, the talked list and withered crops existed — is migrated when it is
loaded:

- `player.stamina` is filled with the maximum;
- `talkedToday` becomes an empty list;
- every crop gains `"withered": false`.

The migration runs in memory and the file is rewritten in the current format the next time it is saved. There is no step
for a version the game does not know; such a file is refused rather than half-loaded.

## Loading and what can go wrong

**CONTINUE** loads the last slot, and **F9** (Editor only) reloads the active one. `SaveCodec.Decode` never throws; it returns a result with a state or an error:

| Error | Meaning | What the player sees |
| --- | --- | --- |
| **Corrupt** | Empty file, broken JSON, a missing field or a duplicated cell. | **Save file is corrupt** |
| **NewerVersion** | The file's `version` is higher than this build reads. | **Save is from a newer version** |
| **WrongFormat** | The format marker is missing or is another product's. | **Invalid save format** |
| **MissingContent** | The save names an item or a crop id the database no longer has. | **Save references missing content** |

The message that comes with the error names the field or the id, for example `inventory slot 4` with the item that
disappeared. A failed load at start is logged as a warning and the game starts a fresh farm instead of leaving you
stuck; a failed load keeps the farm you were playing.

Two more cases are handled without an error:

- villagers removed from the database are dropped from `talkedToday`, so a save still loads after you delete an NPC;
- a stamina value outside 0 to the maximum is replaced with the maximum.

## Backups, copies and resets

- **Back up**: copy any `slotN.json` somewhere else. It is plain text, and a `.bak` beside it is the same format.
- **Restore**: copy it back over the slot file, or use the load screen, which offers the backup of a damaged slot.
- **Share a farm**: send the file; the receiver drops it into the same folder and picks that slot.
- **Reset**: delete the slot files (and `playtest.json`). The title screen offers only **NEW GAME** again.

Do not edit a save while the game is running: a quick save overwrites the file without reading it first.
