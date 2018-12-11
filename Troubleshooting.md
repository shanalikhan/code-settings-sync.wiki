##  This page is for troubleshooting the Settings Sync.

You can also add your problem and how you solved it. [ public edit is allowed ]
Feel free to discuss the problems and their solutions

### Invalid Gist ID or Invalid / Expired GitHub Token

If for some reason you get one of these errors, try the following:

1. manually create a Gist in GitHub (`https://gist.github.com/<username>`)
1. copy its Gist ID (`https://gist.github.com/<username>/<GistID>`)
1. manually paste the Gist ID into VSCode settings `"sync.gist": "<GistID>"`
1. manually upload settings with either `shift + alt + u` or `>Sync : Update/Upload Settings`

You may need to reset the extension settings with `>Sync : Reset Extension Settings` before following these steps.