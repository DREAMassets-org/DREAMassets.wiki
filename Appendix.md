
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
* `git branch` see my git branches
* `git branch [new branch name]` create a new branch for my changes 
* `git checkout [branch]` switch to a branch 
* `git push -u origin [new branch name]` tell Github in the cloud about my new local branch 
* `git branch -d [new branch name` when I'm finished with my branch, I can delete it locally. Using `-d` is a safe delete -- Git checks whether I've merged my changes into the master. If not, it won't delete in case I've made a mistake. If I want to throw away a branch without merging changes, then I need to use `-D` to force the delete. 
* `git checkout -- .` to discard unstaged changes, i.e., if I change/delete a file and want to "undo" that change, this is the command to use. 

## Google Cloud
* `gsutil ls -lR gs://dream-assets-project/ | tail -n 1` is the command to count files and give the size of all files in a bucket. Start by running `gsutil ls` to see all the buckets in the project, then pick the bucket (`gs://...`) you're interested in.     
* `gcloud config set project dream-assets-project-2` is the command to switch between Google projects:   
* `gcloud --help` is the command to get help on how to use commands Google Cloud. Exit with `q`. 
*  `gcloud config configurations list` is the command to check the [default configuration](https://cloud.google.com/sdk/docs/configurations)
*  `gcloud config set project [PROJECT]` is the command to change the local CLI project 
*  



## Unix and Raspberry Pi
RasPi runs Unix. By default, the Hostname is `raspberrypi`, the user login is `pi` and the password is `raspberry`. Change the password ASAP.

Useful commands:  
* `raspi-config` loads the configuration menu where I can toggle between a GUI and CLI on start.  
* Use `history` to see a list of all the commands I executed
* Eng a command with `&` to run it in the background 
* Use `fg` to bring a background proess to the foreground
* Use `ps -ef` to see all the processes happening
* End a command with `> file.txt` to pump the output into a file
* End a command with `|` (pipe) to direct the output into another command
* End a command with `| grep <search term>` to filter the output of a command for only the lines containing the search term.  
* Use `sudo` to get the privelges of a superuser -- this is a safety mechanism to do powerful things like kill programs.
* Use `sudo kill -HUP <process number>` to kill a program with a specific process number 
* Use `cat` to output a file to the terminal
* Use `tail` and `tail -f` to see the last 10 lines of a file.
* Use `head` to see the first 10 lines of a file. 
* Best practice is to put executable binary files in the `/bin/` folder, libraries in the `/lib/` folder, and logs in the `/logs/` folder.  
* To exit try typing `ctrl-c` or `q` or `exit`. 
* To delete a line, type `ctrl-a ctrl-k`. 
* For help type `man <command name>` to see how a command works. Also, Google the command name :) 
* At one point, I was able to SSH into the RasPi from one terminal, but not another. If this happens, I can use `ifconfig` to get the IP address for the RasPi. Instead of `ssh pi@sueno.local` I can then use `ssh pi@10.4.8.171`.    
* I got the RasPi NOOBS setup from [here](https://www.raspberrypi.org/help/noobs-setup/2/) and the SD Card interface from [here](https://www.sdcard.org/downloads/formatter_4/eula_mac/index.html). NOOBS is more than 1GB so it takes hours to download :/ 
* I can control wifi networks and even use my phone as a wifi hotspot to make a bridge between my laptop and the RasPi. Here's the file on the RasPi that controls Wifi:

```
cd /etc/wpa_supplicant
sudo pico wpa_supplicant.conf 
```  
That file is:
```

ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=US

network={
        ssid="Carbon Five"
        psk="single-pasta-break"
        key_mgmt=WPA-PSK
}

```


## Secrets
The secrets folder holds my unique keys. Don't publish these. 

## Gem files
They make ruby work :) and need to be in the root directory

## Old README
Put Jon's original readme here  