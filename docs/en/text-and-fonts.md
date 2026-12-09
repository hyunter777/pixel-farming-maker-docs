# Languages and fonts

*New in 1.1.0.*

The game ships in English with a built-in pixel font that covers **A–Z**, **0–9** and common signs. The **Text** page
of the Studio's **SYSTEM** group lets you add your own font and translate the text, for example into Korean or
Japanese. The kit bundles no font file: bring one whose license lets you ship it in a game.

## Add a font

1. Copy a **pixel font** (TrueType or OpenType) into your project. An ordinary font shrunk to this size looks rough,
   and Korean, Japanese and Chinese become hard to read.
2. Open **Farming Studio > Text** and press **Create Text Style**.
3. Put the font in the **Font** field.
4. If the page warns that the font is imported for smooth text, press **Set up for pixels**.
   This also finds the size the font was made for.
5. Check the preview. At any other size the letters break; the page warns you and offers the right one.

| Field | What it changes |
| --- | --- |
| **Size** | Letter size in art pixels, 5 to 16. Pixel fonts made for 8 to 10 suit the game's windows |
| **Offset Y** | Moves the font's letters down (+) or up (-) |
| **Threshold** | How solid a pixel must be to show. Lower makes thin letters bolder |
| **Replace Built In** | Also draws A–Z and 0–9 with your font. Off, your font only draws the letters the built-in one lacks |

Pick a font that has every letter of your language. A Korean or Japanese font often lacks many Chinese letters. The
page lists the letters of your translation the font does not have, and warns you above size 10, where two-line texts
touch.

## Translate the text

The translation is a CSV file saved as **UTF-8**, with the English text in the first column and yours in the second.

1. Press **Play**, open the windows and talk to the villagers you want to translate.
2. Press **Add texts seen in Play Mode** on the Text page. Every English text the game showed is added to the CSV.
3. Fill in the second column and play again.

`{0}` and `{1}` stand for a number or a name, so one row covers every amount:

```text
English,Translation
NEW GAME,새 게임
DAY {0},{0}일
```

A text without a translation stays in English. Put a text that contains a comma in double quotes.

You can also type another language straight into names, dialogue and descriptions in the Studio. With a font that has
the letters, it needs no CSV.

## Limits

- The farm name the player types stays A–Z and 0–9.
- Long translations are shortened or wrapped to fit their window. Look at each window once.
- The game uses one Text Style at a time; there is no in-game language menu.
- The text runs left to right. Arabic and Hebrew are not supported.
