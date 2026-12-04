# The Dialogue and heart events page

Two pages in **Farming Studio > VILLAGE** carry the talking: **Dialogue** and **Heart
Events**. Both use the list on the left and the definition on the right.

## A dialogue

A dialogue is a tree of pages. Each page has a speaker, a line and, optionally, a few
choices.

1. Press **+ New** on the Dialogue page and give it an id and a display name.
2. Set **Who Says It, and When**: the villager, any conditions and the priority.
3. Add pages under **Conversation**. Each page needs a unique page id, a speaker and a
   line of text.
4. Point **Next** at the page that follows, or leave it at **— end**.
5. Add choices where the player should choose. Each choice has its own text, its own
   **Next** and its own conditions.
6. Press **Build and Report**.

The page shows the tree as a flow, and warns you when a page is **never reached from the
first page**. That is usually a broken Next, and it is worth fixing before you play: the
line may exist and simply never appear.

### Who says it

| Field | What it does |
| --- | --- |
| Speaker | Empty, `player`, or a villager id |
| Conditions | When the tree may start |
| Priority | Higher wins when several trees are eligible |
| Once | Play it once, then never again |

The speaker field is also what `Npc` means inside a condition: leave it empty and the
villager you are talking to is the subject.

### Conditions and effects

A condition is a kind and two numbers plus a text field. The kinds cover hearts, season,
weather, weekday, time window, item in the bag, flag set or not set, quest status, birthday,
goal done, year and gift given today.

An effect runs when a page with effects is shown. The kinds are: add friendship, set flag,
clear flag, give item, take item, add gold, start quest, complete quest, learn recipe.

!!! tip
    Flags are the cheapest way to write a story. Set `met_lena` in the first tree, then
    check `met_lena` in every later one. A flag needs no other asset.

## A heart event

A heart event is a short scene that plays once, on a map, at a cell, with enough hearts.

| Field | What it does |
| --- | --- |
| Id and title | The name in the list |
| Villager | Whose event it is |
| Hearts | The hearts needed, from 1 to the maximum |
| Map and trigger cell | Where the player must stand |
| Window | Earliest and latest minute. It must end after it starts |
| Player end cell | Where the player stands when the scene ends |
| Steps | The scene: fade, place, move, say, emote, wait, fade in |
| Note | A note for you; the player never sees it |

The scene runs as a list, top to bottom:

- **Fade** out and in, in milliseconds.
- **Place** a villager on a cell of the same map.
- **Move** a villager to another cell.
- **Say** a line, either plain text or a whole dialogue tree.
- **Emote** a heart, a question mark, a sweat drop and so on.
- **Wait** in milliseconds.

The player is moved to the trigger cell, the scene plays, and then the player is put on the
end cell. Both cells must be in bounds.

## Adding a heart event

1. Write the dialogue tree it uses first. A scene with many lines is easier as a tree.
2. Press **+ New** on the Heart Events page.
3. Pick the villager, the hearts, the map, the cell and the window.
4. Add the steps: two fades around the scene, the places, the moves and the lines.
5. Set the player end cell, one step away from the trigger.
6. Press **Build and Report**; a step that names a dialogue that does not exist is reported.

## Testing dialogue

1. Open **Play Test**.
2. Walk to the villager and talk. The first eligible tree should start.
3. Use the debug keys to set hearts and flags, then talk again.
4. Walk over the trigger cell of a heart event and watch the scene.

See [Villagers and dialogue](villagers-and-dialogue.md) for the player side and
[The Quests page](studio-quests.md) for the quests a dialogue can start.
