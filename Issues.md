# Known Issues
1. If -d switch is the last switch used, the given path will not be valid if it ends in '/'
>To be fixed in 0.6.x
2. --omitcontent switch omits everything in post content when supposed to only omit text. Can circumnavigate the issues in (1) with the current buggy functionality.
>To be fixed in 0.6.x
3. Preloading deletes files with unsupported unicode format. 
>To be fixed in 0.6.x
4. Preloading a large number of directories (usually associated with -updating) consumes an immense amount of ram
>To be fixed in 0.6.2