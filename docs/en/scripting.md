# Scripting and the API

The kit is split into layers with one rule: gameplay and rules never touch sprites, and views never decide rules. That
makes the whole simulation usable from a test, a tool or your own game code.

## The layers

| Assembly | Folder | What it holds |
| --- | --- | --- |
| `PixelFarming.Core` | `Assets/PixelFarming/Core` | Plain C#: definitions, rules, world state and the save codec. No `UnityEngine` reference, no view code. |
| `PixelFarming.Data` | `Assets/PixelFarming/Data` | The ScriptableObjects you author: crops, items, shops, NPCs, maps, objects, recipes, animals, buildings, fish, forage, mine floors, dialogue, heart events, quests, goals, festivals, fertilisers, trees, debris, sounds and the database itself. |
| `PixelFarming.Data.Editor` | `Assets/PixelFarming/Data/Editor` | The **Farming Studio** window, the **New Crop** wizard, the content builders and the Play Test launcher. Editor only. |
| `PixelFarming.Editor` | `Assets/PixelFarming/Editor` | The art importer and the sample scene builder. Editor only. |
| `PixelFarming.Presentation` | `Assets/PixelFarming/Presentation` | Two halves: `Gameplay` drives the simulation, `Views` draws it. |

`FarmDatabaseAsset.Build()` turns the authored assets into a `GameDatabase`, the plain-C# lookup the rules work on. The
`FarmDirector` component holds the world state, calls the rules and pushes the result to the views.

!!! note
    The package ships the runtime, the data assets and the Studio. It does not ship the test assemblies, so
    `Assets/PixelFarming/Tests` is not in your project and no test package is needed.

## The rules

All rules are static, deterministic and leave the state untouched when they fail. They sit in
`Core/Rules/` and are split by system: `Rules.cs` (tools, the night, world creation), `SeasonShopNpcRules.cs`
(calendar, shops, schedules), `WeatherRules.cs`, `MapRules.cs`, `FarmRulesW07.cs` (trees, fertiliser, quality),
`FarmRulesW08.cs` (crafting, machines, objects), `FarmRulesW09.cs` and `FarmRulesW09Animals.cs` (ranch),
`FarmRulesW10.cs` and `FarmRulesW10Mine.cs` (fishing, forage, mine), `FarmRulesW11Social.cs`, `FarmRulesW11Quests.cs`,
`FarmRulesW11Festival.cs` (villagers, quests, goals, festivals) and `FarmRulesW12.cs` (farm name and play time).

### `FarmRules.UseSelected`

Uses the selected hotbar item on a cell and returns what happened. In your own component, with the world, the
database and your view references:

```csharp
ActionResult result = FarmRules.UseSelected(state, db, new GridPos(12, 5));
if (result == ActionResult.Ok) worldView.RenderCell(state, db, content, new GridPos(12, 5));
else hudView.Toast(result.ToString());
```

`FarmRules.Preview(state, db, cell)` runs the same checks without changing anything, which is what the cursor uses.
`FarmRules.ShipSelected(state, db)` moves the selected stack into the bin and `FarmRules.Stage(crop, def)` tells you the
growth stage.

### `DayCycle.Sleep`

Ends the day: sells the bin, grows watered crops, dries the farm, moves to the next day and hands back a report.

```csharp
DayReport report = DayCycle.Sleep(state, db, passedOut: false);
Debug.Log(report.NewDay + " begins; earned " + report.GoldEarned + "G; "
          + report.CropsWithered + " crop(s) withered.");
```

`DayCycle.AdvanceMinutes(state, db, minutes)` moves the clock and returns true when the day reached its end.

### `ShopRules.Buy`

Buys an amount of an item from a shop, all or nothing.

```csharp
ShopResult bought = ShopRules.Buy(state, db, "general", "seed_carrot", 2);
if (bought != ShopResult.Ok) Debug.Log("Purchase refused: " + bought);
```

`ShopRules.Stock(state, db, shopId)` lists the rows on sale today, goal gates included, and
`ShopRules.IsOpen(state, db, shop, minute)` checks the hours and closes the shop when its keeper is standing at a
festival.

### `NpcRules.Talk` and the W11 rules

```csharp
string line = NpcRules.Talk(state, db, "mira");
int hearts = FarmRules.Hearts(state, db, "mira");
bool birthday = FarmRules.IsBirthday(state, db, "mira");
DialogueSession talk = FarmRules.StartDialogue(state, db, "mira");
FestivalDef today = FarmRules.FestivalToday(state, db);
```

The social, quest and festival rules are one partial class, `FarmRules`, in `Core/Rules/FarmRulesW11*.cs`:
`Hearts`, `TasteOf`, `StartDialogue`, `ActiveVariant`, `DueHeartEvent`, `DeliverQuests`, `PostBoard`, `AcceptQuest`,
`OpenGoal`, `GoalHandedIn`, `FestivalToday`, `StartFestival`, `HuntFind`, `EnterContest`, `FinishFestival`,
`IsQuestBoardCell`, `IsCommunityBoardCell` and `FlagObjectBlocks`.

### `Calendar.SeasonOf`

Turns a day number into the date the HUD shows.

```csharp
Season season = Calendar.SeasonOf(state.Day, db.Rules);
int dayOfSeason = Calendar.DayOfSeason(state.Day, db.Rules);
int year = Calendar.Year(state.Day, db.Rules);
bool plantable = Calendar.InSeason(db.Crop("pumpkin"), season);
```

### `WorldFactory.NewGame`

Builds a fresh world from the rules: day 1, start gold, start items, a full stamina bar, the default farm name.

```csharp
WorldState state = WorldFactory.NewGame(db);
state.FarmName = FarmRules.CleanFarmName("Willow Bend");
```

### `SaveCodec` and `SaveService`

`SaveCodec` turns a world into JSON text and back, never throwing on bad input.

```csharp
string json = SaveCodec.Encode(state);
LoadResult loaded = SaveCodec.Decode(json, db);
if (loaded.Ok) state = loaded.State;
else Debug.LogWarning(loaded.Error + ": " + loaded.Message);
```

`SaveService` (`Presentation/Gameplay/SaveService.cs`) is the file half. It names the three slots and the Play Test slot,
writes atomically and keeps the save before the last one as `.bak`:

```csharp
SaveService.TrySave(state, db, SaveService.Slot1, out string error);
SaveSlotInfo[] slots = SaveService.ListSlots(db);      // name, day, gold, play seconds, saved time, Corrupt, HasBackup
LoadResult again = SaveService.Load(db, SaveService.Slot2);
LoadResult older = SaveService.LoadBackup(db, SaveService.Slot2);
```

`SaveService.SlotIds` is the list the title screen uses, `SaveService.GetSlotPath(slot)` names the file and
`SaveService.Delete(slot)` removes the slot with its backup. See [Save data](save-data.md).

## Replacing visuals

Every view is an abstract `MonoBehaviour` in `Presentation/Views/ViewContracts.cs`. The gameplay side only ever calls
those members, and every reference in `FarmDirector` is optional.

| Contract | What it draws |
| --- | --- |
| `FarmWorldView` | Ground, soil and crops: `RenderAll`, `RenderCell`. |
| `PlayerView` | The farmer: `SetMotion`, `PlayUse`. |
| `CursorView` | The targeting cursor: `Show(cell, preview)`, `Hide`. |
| `HudView` | Clock, day, season, gold, stamina, hotbar, toasts and the interaction prompt. |
| `NpcView` | Villagers in the world: `SetNpc`, `RemoveNpc`. |
| `DialogueView` | The dialogue box and its choices. |
| `ShopView` | The shop window: stock, prices, amounts. |
| `DayTransitionView` | The sleep fade and the morning card. |
| `FxView` | Action effects, hearts and the shipping puff. |
| `ToolChargeView` | The cells a charged tool will hit. |
| `InventoryView` | The full bag screen; the HUD keeps the twelve-slot hotbar. |
| `ChestView` | A chest above the player's bag. |
| `CraftingView` | The crafting or cooking screen of one station. |
| `AnimalView` | The animals of the current map. |
| `CarpenterView` | The carpenter's building list. |
| `AnimalShopView` | The ranch's animal shop. |
| `AnimalInfoView` | One animal's card: hearts, age, mood, today's care, waiting product. |
| `PlacementView` | The footprint preview while a blueprint is selected. |
| `SaveSlotView` | The slot picker and the farm-name screen. |
| `SettingsView` | The settings screen: audio, controls, display, game. |
| `MenuView` | The title screen and the pause menu. |
| `SfxView` | One-shot sound effects. |
| `WeatherView` | Rain, storm, snow and wind. |
| `SkyLightView` | The day and night tint. |
| `MapTransitionView` | The fade between maps. |
| `FishingView` | The cast, the bite and the catch minigame. |
| `MineLiftView` | The mine lift. |
| `CutsceneView` | Heart event staging: fades, placed villagers, emotes. |
| `QuestBoardView` | The village quest board. |
| `QuestLogView` | The quest log. |
| `CommunityBoardView` | The community board and its goal chain. |
| `SocialView` | The villagers page and the calendar. |
| `FestivalView` | The festival screens: hunt, contest, market. |

To use your own HUD, subclass the contract and put the component on a scene object:

```csharp
using PixelFarming.Core;
using PixelFarming.Presentation;

public class MyHud : HudView
{
    public override void SetClock(int day, int minuteOfDay) { /* your label */ }
    public override void SetGold(int gold) { /* your label */ }
    public override void SetHotbar(Inventory inv, FarmDatabaseAsset content) { /* your slots */ }
    public override void Toast(string message) { /* your toast */ }
    public override void SetPrompt(string text) { /* your prompt */ }
    public override void SetStamina(int current, int max) { /* your bar */ }
    public override void SetSeason(Season season, int dayOfSeason, int year) { /* your season label */ }
}
```

Then drag it into the matching field on the `FarmDirector` of the Farm scene, replacing the view you do not want. A
missing view is skipped, so you can start with one member and grow.

`MenuView` and `SaveSlotView` are the contracts with coroutines: `ShowTitle(bool canContinue, Action<TitleChoice> done)`
and `ShowPause(Func<bool> save, Action<PauseChoice> done)` yield until the player chose, and `Pick(...)` and
`AskFarmName(...)` do the same for the slot picker and the name screen. The views own their confirmations; the volumes
belong to the settings screen.

## Input, settings and prompts

`FarmInput.Current` is the live input component. It reads rebindings, so your own screens can show the same keys the
game does instead of hard-coding them:

```csharp
if (FarmInput.Current != null && FarmInput.Current.WasPressed(FarmAction.QuestLog)) OpenQuestLog();
string key = FarmInput.Current?.Label(FarmAction.Interact) ?? "E";        // "E", "SPACE", "LB", "---"
string name = FarmInput.Current?.ActionName(FarmAction.Villagers);        // "VILLAGERS"
```

`Label(FarmAction, bool gamepad = false)` returns the short prompt for the current binding on either device, and
`WasPressed` honours the rebinding, including the **Escape** and **Start** pause fallback. Every gameplay action can be
rebound; the settings screen drives the same API.

`GameSettings.Current` holds the settings in use (master, music, effects and ambience volumes, fullscreen, window scale,
text speed, binding overrides). A view can read it for the text speed:

```csharp
float charsPerSecond = GameSettings.Current.TextSpeed switch
{
    TextSpeed.Slow => 20f, TextSpeed.Normal => 40f, TextSpeed.Fast => 80f, _ => float.MaxValue,
};
```

The settings screen applies changes live and writes the JSON when it closes.

## Adding a sound

Sounds live in a **Sound Set** asset, not in an array on a view. `SoundSetAsset` fills a fixed catalogue
(`SoundCatalog.All`, one `SoundSlot` per id) with clips; each slot holds a list of clips, a volume and a pitch jitter,
and several clips are picked at random.

1. Open **Farming Studio > Sounds** and pick the set the database uses.
2. Drop your clip on the row, or use **Replace sound**.
3. Set the row's volume and pitch jitter.
4. Press **Build and Report**.

The effect ids equal the names of the `Sfx` enum, so `Sfx.TextBlip` is the `TextBlip` row and `text_blip.wav` by default;
ambience and music ids are prefixed (`Ambience.Rain`, `Music.Festival`). Playing one is unchanged:

```csharp
SfxView.Current?.Play(Sfx.Coin);
```

The player's volumes sit above the set: **Settings > AUDIO** multiplies them. See
[The Sounds page](studio-sounds.md) and [Settings](settings.md).

## Live reload

Editing a ScriptableObject in the Studio raises `FarmDatabaseAsset.Changed`. In Play Mode the `FarmDirector` rebuilds
its `GameDatabase`, re-renders the world and re-snaps the villagers, so a field change is visible without restarting.
Call `FarmDatabaseAsset.RaiseChanged(db)` after changing content from your own editor code.

## Where to read the code

| File | Why open it |
| --- | --- |
| `Core/Defs/Definitions.cs`, `DefinitionsW11.cs` | Every definition, every rule field and its default. |
| `Core/Rules/Rules.cs` | Tool and seed results, the night, world creation and the validator entry point. |
| `Core/Rules/SeasonShopNpcRules.cs` | Calendar, shops and schedules. |
| `Core/Rules/FarmRulesW11*.cs` | Hearts, gifts, dialogue, quests, goals and festivals. |
| `Core/Save/SaveApi.cs`, `SaveSlots.cs` | The save contract and the three slots. |
| `Presentation/Gameplay/FarmDirector.cs` | The one component that ties input, rules and views together. |
| `Presentation/Gameplay/FarmInput.cs` | Rebinding and the prompt labels. |
| `Presentation/Views/ViewContracts.cs` | Every view contract, `FarmAction`, `GameSettings` and the `Sfx` list. |
