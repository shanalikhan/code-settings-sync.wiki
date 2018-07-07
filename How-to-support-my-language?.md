### Where are the language files?

All language file place at extension root path and name with `package.nls.<language>.json`

Now support `English (package.nls.json)` and `Chinese (package.nls.zh-cn.json)`

`package.nls.json` is the default language file if do not match your language.

### How to support my language?

1.  Find your language name in [here](https://code.visualstudio.com/docs/getstarted/locales#_available-locales). e.g `Japanese` > `ja`, `Korean` > `ko`

2.  Copy `package.nls.json` and rename with `package.nls.<your-language>.json`. e.g `package.nls.zh-cn.json`

3.  Update value of the map in your new file

4.  Restart extension and check if it is working properly

5.  Check if you follow The basic principle

6.  Thanks to your contribution

### The basic principle you should follow

1.  Language file is only one layer of nesting key-value dictionary.

2.  Value is only accepting the string. no null/number/array/object

3.  The key naming with the camel. e.g `doSomething`

4.  Translation of the same function should be placed together
