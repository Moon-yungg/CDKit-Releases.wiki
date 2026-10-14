# Automatic translation

The **Translation** menu adds an optional display translation for file names (including model, prefab and game level
names), table names and text values. It starts off, and never changes files or project data.

1. Open **Translation** in the menu bar and choose **Enable translation**.
2. Choose **Google Translate** or **Bing Translate**. Before the first uncached request, CDKit asks permission to send
   text to that service. Google and Bing permissions are separate, are remembered in CDKit settings, and can be revoked
   under **Settings → External access**.
3. The target follows the interface language by default. Choose another target in **Target language** if you prefer.

CDKit shows both languages by default, with the translation first. **Display order** switches which comes first, and
**Show both languages** toggles the original text. File names keep their extension and show the original name in
parentheses; underscores and hyphens in the name sent for translation are treated as spaces.

Only visible entries are translated, with up to eight requests at once. A spinner appears while a translation loads;
failed translations have a retry button. Language detection skips text that appears to already match the target. Short
text that cannot be identified is skipped by default; **Try when the language is uncertain** in the Translation menu or
Translation lets CDKit send it for automatic detection instead. Numeric values and localization tables (such as `i18n`, `localstringinfo` and
`stringinfo`) are never translated.

Translations are cached by file name, table name and content in CDKit's app data. Choose **Clear translation cache**
from the **Translation** menu to remove them.
