
### Here are additional notes from the project:

## Logs
The `/logs/` folder holds logs that show what's happening. If you've got Streamer running in a screen, you can use the log files to check on Streamer without entering the screen (`screen -r`). From the `/logs/` folder, type:
```
tail -f packet_parser.log
```
This will show the last 10 rows of the log file.  The `-f` means that if more rows arrive, you'll be able to see them. To exit, type ctrl-c

## Github 
Here are the commands we used
* `git lola` visually display the tree to see branches. Exit by typing `q`. Scroll up and down with the keyboard only -- mouse breaks it. Note that [this is special](http://blog.kfish.org/2010/04/git-lola.html).
* `HEAD ->` is where my local remote repo is pointed. 
* `origin/master` is where the repo is in the Github cloud
* `git fetch` check for changes between the local and the origin
* `git pull` download the changes between the local and the origin
* `git status` display differences (make sure to `git fetch` first)
* `git add .` adds changed files for staging
* `git commit -m "meaningful message here"` commits the staged files
* `git commit -a -m "meaningful message here"` adds AND commits the staged files
* `git push` uploads my changed files from my remote to the origin
* `git branch` see my git branches
* `git branch [new branch name]` create a new branch for my changes 
* `git checkout [branch]` switch to a branch 
* `git push -u origin [new branch name]` tell Github in the cloud about my new local branch 
* `git branch -d [new branch name` when I'm finished with my branch, I can delete it locally. Using `-d` is a safe delete -- Git checks whether I've merged my changes into the master. If not, it won't delete in case I've made a mistake. If I want to throw away a branch without merging changes, then I need to use `-D` to force the delete. 
* `git checkout -- .` to discard unstaged changes, i.e., if I change/delete a file and want to "undo" that change, this is the command to use. 
* `git clone https://github.com/DREAMassets/DREAMassets.git` to clone (copy from the internet) a repo. 


## Google Cloud
* `gsutil ls -lR gs://dream-assets-project/ | tail -n 1` is the command to count files and give the size of all files in a bucket. Start by running `gsutil ls` to see all the buckets in the project, then pick the bucket (`gs://...`) you're interested in.     
* `gcloud config set project dream-assets-project-2` is the command to switch between Google projects:   
* `gcloud --help` is the command to get help on how to use commands Google Cloud. Exit with `q`. 
*  `gcloud config configurations list` is the command to check the [default configuration](https://cloud.google.com/sdk/docs/configurations)
*  `gcloud config set project [PROJECT]` is the command to change the local CLI project. *  



## Raspberry Pi
RasPi runs Unix. By default, the Hostname is `raspberrypi`, the user login is `pi` and the password is `raspberry`. Change the password ASAP.

Useful commands:  

* `raspi-config` loads the configuration menu where I can toggle between a GUI and CLI on start.   
* I got the RasPi NOOBS setup from [here](https://www.raspberrypi.org/help/noobs-setup/2/) and the SD Card interface from [here](https://www.sdcard.org/downloads/formatter_4/eula_mac/index.html). NOOBS is more than 1GB so it takes hours to download :/ 
* I must be careful when playing with wifi networks -- I tried editing the `wpa_supplicant.conf` file directly and it broke my setup :/ I couldn't get back on wifi. The best way to add a wifi network is: 
```  
raspi-config  
```
*  Here's the file on the RasPi that controls Wifi:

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
        ssid="Wifi_network_name_here"
        psk="wifi_password_here"
        key_mgmt=WPA-PSK
}  
```  

_Debug_: Note that some WiFi networks (especially Guest networks) forbid machines on the same local network from interacting, for security reasons. 

* I can create my own local wifi hotspot with my phone. I can configure the [network name](https://support.apple.com/en-ca/HT201997) to be unique. 

## Unix 
* Use `history` to see a list of all the commands I executed
* End a command with `&` to run it in the background. _Debug note_: We found that backgrounding the Python script wasn't reliable, so we daemonized the script. 
* Use `fg` to bring a background proess to the foreground
* Use `ps -ef` to see all the processes happening. This is really important for background/daemonized processes. Since our script is in python, grep for it: `ps -ef | grep python`. 
* End a command with `> file.txt` to pump the output into a file
* End a command with `|` (pipe) to direct the output into another command
* End a command with `| grep <search term>` to filter the output of a command for only the lines containing the search term.  
* Use `sudo` to get the privelges of a superuser -- this is a safety mechanism to do powerful things like kill programs. _Debug note:_ Cassia often requires `sudo` to sign in with a password, so I find it's best to start with `sudo date` since it's innocuous and then run the sudo commands I care about. 
* Use `sudo kill -HUP <process number>` to "hang up" a program with a specific process number. If `-HUP` doesn't work stronger options are `-TERM` and `-KILL`. 
* Use `cat` to output a file to the terminal
* Use `tail` to see the last 10 lines of a file. `tail -f` streams the output and requires `ctrl-c` to stop it. 
* Use `head` to see the first 10 lines of a file. 
* Best practice is to put executable binary files in the `/bin/` folder, libraries in the `/lib/` folder, and logs in the `/logs/` folder.  
* To exit/quit try typing `ctrl-c` or `q` or `exit`. 
* Use `ctrl-a` to get the to front of a line
* To delete a line, type `ctrl-a ctrl-k`. 
* For help type `man <command name>` to see how a command works. Also, Google the command name :) 
* Use `ifconfig` to get the IP address of the machine. Often this is labeled with `inet` and has an IP address like `192.168.X.Y` or `10.4.X.Y`. 
* Use `route -n` to see the network routing table -- whichever network is at the top, is the default (priority) network. 
* Use `tcpdump` to gather all the TCP packets and store them in a `pcap` file. View the `pcap` with [Wireshark](https://www.wireshark.org/). More network testing resources [here](https://www.networkworld.com/article/2697039/unix-top-networking-commands-and-what-they-tell-you.html).
* Use `traceroute www.whatsmyip.com` to see the route a machine's packets are taking. Soracom uses AWS so if the machine is on Soracom cell, you'll see that the first hop is `amazonaws.com`. 
* Use `nmap -sn 192.168.40.0/24` to find devices on the local network. You'll first need to run `ifconfig | grep inet` to find the router address. Then you need to rip off the last octect (`1st.2nd.3rd.last`) and replace it with `.0/24`. 
* After you've run `nmap` you can use `arp -a` to get the map of IP address to MAC address. If you know the MAC address you're looking for, use `arp -a | grep [part of MAC address]`.
* Use `ping 192.168.X.Y` to validate whether my laptop is on the same local network as a RasPi/Cassia. I can use `ping sueno.local` as a shortcut, but the local router sometimes changes the mapping (from `sueno=192.168.X.*Y*` to `sueno=192.168.X.*z*`) which is why using `ifconfig` to get the IP address is the most reliable. 
* Use `ssh pi@192.168.X.Y` to shell into a machine as user `pi` (for simplicity, users are always `pi` or `cassia`). A shorthand version is `ssh pi@sueno.local` but that's less reliable. 
_Debug:_ Cassia uses port 22 so the proper command is `ssh -p 20022 cassia@192.168.X.Y` 
* Use `sudo apt-get install [command]` to get commands/programs. This is suuuper useful. 
* Use `ls` to see files in a directory
* Use `cd ~` to go back to the home directory.
* Use `cd ..` to go back to the higher directory.
* Use `.` to say "here, in this directory"
* The `/etc/` folder has important files
* Use `sudo nohup [command]` to prevent Unix from "hanging up" the command
* Use `sudo reboot` to restart the Unix machine. Jon likes `sudo shutdown -r now
`
* Use `sudo chmod +x [file]` to give full permissions to a file
* Use `hcitool` to validate that Bluetooth/BLE is working: 
```
sudo hciconfig hc0 up
sudo hcitool lescan
```
You can see the full data packets by simultaneously running `hcidump` in another terminal: 
```
sudo hcidump --raw -t
```
* Use `scp` to copy files between your laptop and a remote Unix machine. To copy _from your laptop_, navigate to the directory where the `file` resides: 
```
scp file pi@192.168.X.Y:~/folder/
```
To copy _to your laptop_, navigate to the directory where you want the `file` to go:
```
scp pi@192.168.X.Y:~/folder/file .
```  
_Debug:_ Cassia uses Port 22, so you'll need to use `scp -P 20022` instead of just `scp`. Also note `scp -P` with a uppercase P as opposed to `ssh -p 20022` with a lowercase p. 
_Debug:_ Sometimes the laptop has trouble finding the Unix machine on the network so I like to validate with a ping first: `ping 192.168.X.Y` -- if the ping doesn't work, then the `scp` won't work either. 
*  Use `tar -xvf file.tar` to extract a tar file. More info on [tar here](https://www.tecmint.com/18-tar-command-examples-in-linux/).
*  Use `date` to get the date and time 
*  Use `hostname` to get the machine's name
*  Use `sudo hostname <new name>` to change the hostname. _Debug:_ You'll also need to update the `hosts` file using `sudo pico /etc/hosts`. 
*  Unix uses lots of network terms that apply to this project: `ppp0` and `wwlan0` are Soracom cell. `wlan0` is wifi. 


## Secrets
The secrets folder holds my unique keys. Don't publish these. 

## Gem files
They make ruby work :) and need to be in the root directory

