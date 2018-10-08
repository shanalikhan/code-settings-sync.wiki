> Supported since v3.2

VS Code Settings Sync supports per-os and per-host inline settings.

## Per host settings
Apply settings only if it matches with the hostName
> **hostName** must be set in **syncLocalSettings.json**. More info [here](https://github.com/shanalikhan/code-settings-sync/wiki/Setup-Guide#user-folders)

Usage:
```  
  // @sync host=Laptop
  "window.zoomLevel: 1,
```
## Per OS 
Suported OS values: `linux`, `windows`, `mac`. Usage:
```  
  // @sync os=linux
  "window.zoomLevel: 1,
```
## ENV variables
Settings will apply if the env variable exists in `process.env`. Usage:
```  
  // @sync env=ENV_VAR
  "window.zoomLevel: 1,
```

Examples:
```  
  // @sync os=linux host=Laptop
  "window.zoomLevel: 1,

  // @sync host=PC
  "window.zoomLevel: 2,

  // @sync os=linux host=Laptop env=ENV_CUSTOM
  "window.zoomLevel: 3,

  // @sync os=linux env=WORK
  "window.zoomLevel: 3,
```
