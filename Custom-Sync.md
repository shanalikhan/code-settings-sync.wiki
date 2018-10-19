> This feature is provided since v3.2

You want to sync additionally VS Code related files.  
For example: linters configuration files like .eslintrc, .htmlhintrc etc.  
Those files can be installed in VS Code and can be uploaded to gist through this extension.

## Add Custom Sync File path
1. Type <kbd>>Sync : Advanced Options</kbd> > <kbd>>Sync : Add Custom Sync File path</kbd> into the command palette.  
1. Type custom sync file absolute path. ex. <kbd>/Users/tkrtmy/.eslintrc</kbd>  

The Custom Sync File path will be saved to <kbd>syncLocalSettings.json</kbd>.

![add-custom-sync-file-path](https://user-images.githubusercontent.com/4525749/46744719-abb35080-cce6-11e8-8761-ee7245776656.gif)

After registration, custom files are synced gist when execute <kbd>>Sync: Update / Upload Settings</kbd> and <kbd>> Sync: Download Settings</kbd>.  
> If you'd like to download & sync custom file in also other machine, you should decide custom file location on each machine and specify absolute path put on this option.

## Import Custom Sync File to workspace
1. Type <kbd>>Sync : Advanced Options</kbd> > <kbd>>Sync : Import Custom Sync File to workspace</kbd>  
1. Select the file you want to download from gist to the root of the workspace you are working on.

![import-custom-file-to-workspace](https://user-images.githubusercontent.com/4525749/46745582-4bbda980-cce8-11e8-9957-21d4d102c9e9.gif)

## Upload/Download custom file with extensions and files inside User Folder.
After Add Custom Sync File path procedure, You can upload to gist / can download files from gist to other machine.  
At gist, custom file has prefix for identifying. (ex. .eslint => |customized_sync|.eslint)