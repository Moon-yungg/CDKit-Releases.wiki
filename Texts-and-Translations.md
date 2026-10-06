# Texts and translations

Every text of the game – item names, dialogue, menus, tutorials – is stored in text tables, one set per language.

## Changing texts

1. Open **Texts** in the workspace bar (**Ctrl+8**).
2. The list shows the text tables grouped by language; your language comes first.
3. Double-click a table. It opens with the columns **Category**, **Key** and **Text**.
4. Use **Filter keys and texts...** to find what you want to change, e.g. a word from the game.
5. Double-click a text and change it.
6. **Save to project** (**Ctrl+S**).

![A text table](https://raw.githubusercontent.com/wiki/Moon-yungg/CDKit-Releases/images/text-table.png)

**Add entry** adds a new text. Use a key the game actually asks for, otherwise the text is never shown.

## Translating a mod

- Each language is a separate table. To change a text in German and French, change it in both tables.
- In the [Quest designer](Quest-Designer#translations-%E6%96%87a) and the item editor this is easier: the **文A** button
  or the *every language* option edits all languages at once.
- If a text exists only in one language, players with another game language see nothing there – fill in every
  language, or copy your text into all of them.

## Which language do I see?

The texts of the game are shown in the game's language. The language of the **editor** itself (menus, buttons) is set
under **Appearance > Language**.
