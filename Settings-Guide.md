This page details some basic settings.

> To open the command palette type <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>

## Reset Tokens
Type <kbd>> Sync: Reset Extension Settings</kbd> in the command palette. This will reset all the tokens to default, so you can change an incorrectly typed personal access token.

## Automatic Download
Automatic Download is turned **off** by default. Enabling automatic download will download the settings upon Visual Studio Code start. It requires the downloading + uploading to be set up correctly. 

To enable, type <kbd>>Sync : Advanced Options > Toggle Auto-Download On Startup</kbd> into the command palette, or use `"sync.autoDownload": true` in <kbd>settings.json</kbd>.

## Force Download
Force Download is turned **off** by default. Enabling force download will make this extension always download the settings, even if the current version is believed to be the latest. This fixes issues where the extension is not downloading the latest version of the settings.

To enable, type <kbd>>Sync : Advanced Options > Toggle Force Download</kbd> or use `"sync.forceDownload": true` in <kbd>settings.json</kbd>.

## Automatic Upload
Automatic Upload is turned **off** by default. Enabling automatic upload will cause the extension to automatically upload the settings when they change.

To enable, type <kbd>>Sync : Advanced Options > Toggle Auto-Upload on Settings Change</kbd> or use `"sync.autoUpload": true` in <kbd>settings.json</kbd>.

## Summary on Download / Upload
Summary is turned **on** by default. An enabled summary will show a list of all changes that have occurred. If summary is disabled, uploading and downloading is clean and quiet.

To disable, type <kbd>>Sync : Advanced Options > Toggle Summary Page On Upload / Download</kbd> or use `"sync.quietSync": true` in <kbd>settings.json</kbd>.

## Public Gist to Share Settings
Public Gist is turned **off** by default. Enabling public gist will allow you to share your settings with other users. You cannot change a private gist to public, it has to be recreated. 

To enable, type <kbd>>Sync : Advanced Options > Share Settings with Public GIST</kbd.

