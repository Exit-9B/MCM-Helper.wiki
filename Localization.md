To support multiple languages in your config menu, you can utilize the UI localization capabilities provided by SKSE. This section will explain how this works exactly.

# Background
The game itself stores the translated strings in `Data/Interface/Translate_LANGUAGE.txt`, where `LANGUAGE` is replaced by the current game language, i.e. `Translate_ENGLISH.txt`. This file contains lines of key/value pairs for the translated strings, separated by a tab stop. Each key has to start with the `$` sign. Example:
```
...
$Back	Back
$Backstabs	Backstabs
$Barters	Barters
...
```

Whenever the contents of a textfield in UI match a key in this file, it's replaced with the translated value.
Even without SKSE, you could add your own translations by modifying the original translates file. The problem is that this would lead to conflicts if multiple mods want to extend this file.

# Translations for Mods
That's why SKSE adds support to load translations from additional files. For each active mod in the load order, `Data/Interface/Translations/modname_LANGUAGE.txt` is checked for translations, where `modname` is replaced by the name of the mod data file (i.e. `SkyUI_ENGLISH.txt`, if the data file is `SkyUI.esp`). The translation format is the same as described above.

**Important**: The character encoding of the translation files must be UTF16 LE (aka UCS-2 LE) with BOM. Use a text editor like Sublime or Notepad++ to save with this encoding.

Be aware, however, that these translations only work, if the textfield contents match the translation key exactly. Given
```
$Hello	Hello
```
`"$Hello"` results in `"Hello"`, but `"$Hello World"` stays `"$Hello World"`.

Loading translation files from inside BSA file is possible. Languages the game supports are CZECH, ENGLISH, FRENCH, GERMAN, ITALIAN, POLISH, RUSSIAN, SPANISH and JAPANESE. Only the file that matches your current language is loaded; there is no fallback to ENGLISH as default.

For simple words or short sentences, you should follow the convention of naming the key the same as the translated string:
```
$Are you sure?	Are you sure?
```
For longer strings, rather pick a different key for practical reasons. You should always add a prefix that is unique to your mod in this case, to avoid name collisions with other mods:
```
$MYPREFIX_QUESTION1	Are you sure?\nAre you ABSOLUTELY sure you want to continue??????
```


## Example

If your mod is named `MyMod.esp`, localize your page names by adding
```
$General	General
$Advanced	Advanced
$Help	Help
```
to `Data/Interface/Translations/MyMod_ENGLISH.txt`,
```
$General	Allgemein
$Advanced	Fortgeschritten
$Help	Hilfe
```
to `Data/Interface/Translations/MyMod_GERMAN.txt` etc.

Then, in the config menu, name your pages accordingly:
```
{
  ...
  "pages": [
    {
      "pageDisplayName": "$General",
      "content": [...]
    },
    {
      "pageDisplayName": "$Advanced",
      "content": [...]
    },
    {
      "pageDisplayName": "$Help",
      "content": [...]
    }
  ]
}
```
