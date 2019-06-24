### Where are the language files?

All language file place at extension root path and name with `package.nls.<language>.json`

Currently supported languages: 

- [x] English
- [x] Simplified Chinese
- [ ] Traditional Chinese
- [ ] French
- [x] German
- [ ] Italian
- [ ] Spanish
- [x] Japanese
- [ ] Korean
- [ ] Russian
- [ ] Bulgarian
- [ ] Hungarian
- [ ] Portuguese (Brazil)
- [ ] Turkish

`package.nls.json` is the default language file if do not match your language.

### How to support my language?

1. Find your language name in [here](https://code.visualstudio.com/docs/getstarted/locales#_available-locales). e.g `Japanese` > `ja`, `Korean` > `ko`

2. Pull Settings Sync Code and debug the extension

2. Copy `package.nls.json` and rename to `package.nls.<your-language>.json`.

3. Update value of the map in your new file.

4. Restart extension and check if it is working properly

5. Follow the Localization Check List

6. Open Pull Request and let me know. I will release a new version with your language support.

### Localization Check List

1. Language file is only one layer of nesting key-value dictionary.

2. Value is only accepting the string. no null/number/array/object

3. The key naming with the camel. e.g `doSomething`

4. Translation of the same function should be placed together
