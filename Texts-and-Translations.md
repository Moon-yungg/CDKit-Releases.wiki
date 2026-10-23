# Texts and translations

Every text of the game – item names, dialogue, menus, tutorials – is stored in **string files**, one set per language
(15 game languages, 39 files each).

![A string file with a second language beside it](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/strings.png)

## Changing texts

1. **Ctrl+5** (**Story**) > **String files**. The files are grouped by language; your language comes first, favourites
   on top.
2. Double-click a file, e.g. `item`. It opens as a tab with the columns **Category**, **Key** and **Text**.
3. **Compare with** another language: a second text column appears beside it (here: German).
4. **Search** finds keys and texts in both languages – type a word you saw in the game.
5. Click a row; edit the text in the box below and save it with **Save text** (**Ctrl+Enter**). It is written into your
   project at once; **Ctrl+Z** in the tab undoes it, **Ctrl+Y** redoes it, and the **History** tab lists every change.

More in the tab's toolbar:

- **Add** a new entry – use a key the game actually asks for, otherwise the text is never shown. (New entries can change
  their key and category; the game's own entries cannot.)
- **Replace all** – in every text of the file, with or without *Match case*.
- **Import TSV** / **Export TSV** – work on texts in a spreadsheet: columns `category`, `key`, `text`. Export takes the
  selected rows (**Ctrl/Shift+click**) or, without a selection, what the search shows. Import changes known keys and adds
  new ones – all or nothing; a wrong row is named with the reason.

## Translating a mod

- Each language is its own file. In a string file tab you change one language at a time.
- In the [quest designer](Quest-Designer#translations-文a), the item editor and the letter editor it is easier: **文A**
  shows a text in all languages side by side, and *All languages* / *Use the current language's values for every
  language* writes one text into every language.
- A text that exists only in one language shows **nothing** for players with another game language – fill in every
  language, or copy your text into all of them.

## Which language do I see?

The editor's own language (menus, buttons) is set in **Settings > Appearance > User interface**. Game texts (item names,
quests …) follow it where the game has that language, so you see your mod the way players of that language will.

## Translating displayed text

**Translation > Enable translation** adds an optional, display-only translation for eligible filenames and text values.
Choose Google Translate or Bing Translator and a target language. Before the first request to each service, CDKit asks
to send the text to be translated to its named domain; an approval is remembered for that service. The Wiki and update
checks each ask before contacting GitHub. You can revoke any of these approvals in **Settings > External access**.
These features change only what the editor displays; they do not write into game or project files.
