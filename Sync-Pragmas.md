Settings Sync supports per-os and per-host inline settings and keybindings. Keywords: **"@sync", "@sync-ignore", "os", "host", "env"**.

## Per host settings or keybindings
Apply settings or keybindings only if it matches with the hostName
> **hostName** must be set in **syncLocalSettings.json**. More info [here](https://github.com/shanalikhan/code-settings-sync/wiki/Setup-Guide#user-folders)

Usage for `settings.json`:
```  
  // @sync host=Laptop
  "window.zoomLevel": 1
```
Usage for `keybindings.json`:
```  
  // @sync host=Laptop
  {
    "key": "alt+q",
    "command": "workbench.action.closeActiveEditor",
    "when": "editorTextFocus"
  }
```
## Per OS settings or keybindings
> Suported OS values: `linux`, `windows`, `mac`.

Usage for `settings.json`:
```  
  // @sync os=linux
  "window.zoomLevel": 1
```
Usage for `keybindings.json`:
```  
  // @sync os=linux
  {
    "key": "alt+q",
    "command": "workbench.action.closeActiveEditor",
    "when": "editorTextFocus"
  }
```
## ENV variables for settings or keybindings
Settings or keybindings will apply if the env variable is defined in `process.env`. See more at [node process](https://nodejs.org/api/process.html#process_process_env). For instance, you could call a VS Code with an environment variable `WORK_ENV=1 code`.

Usage for `settings.json`:
```  
  // @sync env=ENV_VAR
  "window.zoomLevel": 1
```
Usage for `keybindings.json`:
```  
  // @sync env=ENV_VAR
  {
    "key": "alt+q",
    "command": "workbench.action.closeActiveEditor",
    "when": "editorTextFocus"
  }
```

## Ignore settings or keybindings
You can disable upload/download of specific settings or keybindings using **@sync-ignore**:

Usage for `settings.json`:
```
  // @sync-ignore
  "window.zoomLevel": 1 
```
Usage for `keybindings.json`:
```  
  // @sync-ignore
  {
    "key": "alt+q",
    "command": "workbench.action.closeActiveEditor",
    "when": "editorTextFocus"
  }
```
Examples for `settings.json`:
```  
  // @sync os=linux host=Laptop
  "window.zoomLevel": 1,

  // @sync host=PC
  "window.zoomLevel": 2,

  // @sync os=linux host=Laptop env=ENV_CUSTOM
  "window.zoomLevel": 3,

  // @sync os=linux env=WORK
  "window.zoomLevel": 3,

  // @sync-ignore
  "editor.renderIndentGuides": false
```
Examples for `keybindings.json`:
```  
  // @sync os=linux host=Laptop
  {
    "key": "alt+1",
    "command": "workbench.action.closeActiveEditor",
    "when": "editorTextFocus"
  }

  // @sync host=PC
  {
    "key": "alt+2",
    "command": "workbench.action.closeActiveEditor",
    "when": "editorTextFocus"
  }

  // @sync os=linux host=Laptop env=ENV_CUSTOM
  {
    "key": "alt+3",
    "command": "workbench.action.closeActiveEditor",
    "when": "editorTextFocus"
  }

  // @sync os=linux env=WORK
  {
    "key": "alt+4",
    "command": "workbench.action.closeActiveEditor",
    "when": "editorTextFocus"
  }

  // @sync-ignore
  {
    "key": "alt+5",
    "command": "workbench.action.closeActiveEditor",
    "when": "editorTextFocus"
  }
```

## How it works?
Before uploading your **settings.json or keybindings.json** all the settings with inline pragmas are uncommented. Then, when your settings or keybindings are synchronized, all the settings or keybindings values with pragmas that don't match with your machine (OS, hostName or ENV variables) will be commented. Therefore VS Code won't apply them.