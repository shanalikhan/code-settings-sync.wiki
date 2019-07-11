## What is Custom Sync?

Settings Sync can upload/download additional files that you want to use on multiple machines, like configuration files.

## Adding a Custom File

1. Type `Sync: Advanced Options` > `Sync: Add Custom Sync File path` into the command palette
2. Enter the absolute path to the file (i.e. `/home/user/.eslintrc`)

After adding the file, custom files are synced when uploading/downloading your settings.

## Importing a Custom File

1. Type `Sync: Advanced Options` > `Sync: Import Custom Sync File to workspace` into the command palette
2. Select the file you want to download

The selected file will be downloaded into the root of the current workspace.