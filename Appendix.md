
### Here are additional notes from the project:

## Logs
The `/logs/` folder holds logs that show what's happening. If you've got Streamer running in a screen, you can use the log files to check on Streamer without entering the screen (`screen -r`). From the `/logs/` folder, type:
```
tail -f packet_parser.log
```
This will show the last 10 rows of the log file.  The `-f` means that if more rows arrive, you'll be able to see them. To exit, type ctrl-c

## Github 
Here are the commands we used
* `git lola` visually display the tree to see branches. Exit by typing `q`. Scroll up and down with the keyboard only -- mouse breaks it. 
* `HEAD ->` is where my local remote repo is pointed. 
* `origin/master` is where the repo is in the Github cloud
* `git fetch` check for changes between the local and the origin
* `git pull` download the changes between the local and the origin
* `git status` display differences (make sure to `git fetch` first)
* `git add .` adds changed files for staging
* `git commit -m "meaningful message here"` commits the staged files
* `git push` uploads my changed files from my remote to the origin

## Secrets
The secrets folder holds my unique keys. Don't publish these. 

## Gem files
They make ruby work :) and need to be in the root directory

## Old README
Put Jon's original readme here  