## How to install and operate Streamer

The purpose of **Streamer** is to send data from Fujitsu BLE beacon **Tags** via a **Hub** (Raspberry Pi) to the **Cloud** (Google Cloud Storage). 

### Do this first
By this point, you need to have set up the components of the DREAM Project per the instructions in `Prepare componenets`.  From your laptop, SSH into your Hub (Raspberry Pi) using the command `ssh pi@sueño.local` where you've replaced `sueño` with your unique Hub name. 

## Install Raspberry Pi packages
The DREAM Assets project uses extra packages for the Raspberry Pi, in addition to the default upgrade.  First, re-install the default packages again to ensure they're installed correctly. (This will go very quickly, if it was successful the first time).   Disable Wolfram since it's ridiculously slow to load (less than 100kb/sec) and not used in this project. 
```
sudo apt-get update  
sudo apt-mark hold wolfram-engine
sudo apt-get upgrade -y
```

Get the [screen](https://www.tecmint.com/screen-command-examples-to-manage-linux-terminals/) package that allows you to run a program on the RasPi without needing to maintain the SSH connection. Screen is important because we need to let the Hub run on its own, without a continuous connection.    
```
sudo apt-get install screen -y
```

Get the `tcpdump` app for debugging
```
sudo apt-get install tcpdump -y
```

Install C libraries since the ruby libraries are counting on these C libraries being present.
```
sudo apt-get install libncurses5-dev libncursesw5-dev ruby-dev -y
```

Get the Ruby gem bundler that allows you to run Ruby on RasPi.
```
sudo gem install bundler
```

Get glib2.0, Google Cloud Storage, Google BigQuery, BLE, and daemon libraries for Python: 
```
sudo apt-get install libglib2.0-dev -y
```
```
sudo pip install google-cloud-storage google-cloud-bigquery
```
```
sudo pip install bluepy
```
```
sudo pip install python-daemon
```

Get the latest `network-manager` software which we'll use for the cellular connection:   
```  
sudo apt-get install network-manager -y
```  
_Debug:_ Note that this script restarts the network service, so it might hang and kick you off the network. We found this happens around the `Processing triggers for systemd (232-25+deb9u4) ...` command which generates the error `packet_write_wait: Connection to fe80::e7ce:b075:8c67:5311%en0 port 22: Broken pipe`.  
If the script looks like it stalls and you hit the `Enter` key and nothing happens, then you should power cycle the RasPi. When you run that command again, the RasPi should respond that `network-manager` is up to date and not install anything.  

Get the [Bluez](http://www.bluez.org/) package that allows the Raspberry Pi to access its Bluetooth components. Bluez provides the commands `hcitool` and `hcidump` which are the main tools we use to interact with Bluetooth.  
```
sudo apt-get install bluez bluez-hcidump -y
```

In the root directory of your RasPi, clone the git the repository:

```
cd ~
git clone https://github.com/DREAMassets-org/DREAMassets.git
```


Go into the `DREAMassets/` directory and install the ruby gems: 
```
cd ~/DREAMassets
bundle install 
```
_Debug_: If you're having trouble installing or updating git, do a `sudo reboot` -- you're probably experiencing a network error due to `network-manager`. 

### Congrats! :tada: You've installed all the libraries and packages for the DREAM project
At this point you can start running commands. You'll have a directory called `DREAMassets/` with the contents of the github repo. The files in the `/bin/` folder are executable binaries, which rely upon the files in the `/lib/` and `/secrets/` folders. Here's how the binaries work:  
* **Scanner** is a unix bash script, `tag_scanner.sh`, that runs Bluez commands `hcitool` and `hcidump`. For each BLE advertising packet Scanner outputs a JSON with a `timestamp` and `data packet`.  
* **Collector** is a python script, `dream_collector.py`, that gathers, parses, and bundles data packets from Tags. It then sends full bundles to Google Cloud. 
* **Configurator** is a ruby script, `configurator.rb` that enables you (the user) to identify a Tag ID, e.g., `D5:BB:5C:B3:0C:1C`.  

#### Validate that the Scanner works
Validate that your Raspberry Pi can stream BLE advertising packets. Bluez streams packets by running two commands simultaneously: `hcitool` and `hcidump`. In terminal, open two consoles on the Pi.  In the first console, start up a BLE scanner:

```
sudo hciconfig hc0 up
sudo hcitool lescan
```
This listens for nearby BLE devices and returns a list of hexadecimal BLE hardware addresses and device names. By default the device names are `unknown`. You can `ctrl-c` to stop the streaming so that you can read the output.  Sample output:
```
D5:BB:5C:B3:0C:1C (unknown)
7C:64:56:36:1F:D9 (unknown)
7C:64:56:36:1F:D9 [TV] Samsung 6 Series (55)
4C:0C:F7:63:33:CB (unknown)
8C:85:90:63:A9:29 (unknown)
18:B4:30:E3:A5:89 Nest Cam
DC:56:E7:3C:F6:5F (unknown)
...
```
Restart `hcitool` so that it continues to output BLE addresses. SSH into a second console and start up the data dumper:
```
sudo hcidump --raw -t
```
The `hcidump` command spews out the advertising data packets for the BLE devices seen by `hcitool`. The output of `hcidump` is a timestamp followed by raw bytes of data in hexidecimal format:  
```
2018-07-30 22:10:12.519242 > 04 3E 23 02 01 00 01 90 2D A5 6C 18 55 17 02 01 06 13 FF 4C 00 0C 0E 00 5F 36 E2 C9 5C 2D 08 B1 72 A7 09 E3 AD CB
2018-07-30 22:10:12.551027 > 04 3E 0C 02 01 04 01 90 2D A5 6C 18 55 00 CC
2018-07-30 22:10:12.607957 > 04 3E 2B 02 01 00 01 89 A5 E3 30 B4 18 1F 11 07 6C 32 44 5D C8 91 B3 A2 9C 4D 99 9C EF F8 D3 D2 0C FF 18 B4 30 E3 A5 89
2018-07-30 22:10:12.608440 > 04 3E 19 02 01 04 01 89 A5 E3 30 B4 18 0D 02 01 06 09 08 4E 65 73 74 20 43 61 6D A5
...
```
Congrats! You've validated your ability to stream BLE advertising packets on your Raspberry Pi. Again, You can `ctrl-c` to stop the output.


Now you can run the Scanner script for the DREAM project
```
./bin/tag_scanner.sh
``` 
You'll see output like this:   
```   
{ "timestamp": "2018-07-30 22:43:55.958067", "packet_data": "043E21020103011C0CB35CBBD51502010411FF59000100030003002F00A6FF28F84C01B2" }
{ "timestamp": "2018-07-30 22:43:56.279120", "packet_data": "043E2102010301B062E97746D41502010411FF5900010003000300F304980010000EF8BF" }
{ "timestamp": "2018-07-30 22:43:57.253110", "packet_data": "043E210201030171BF99DC8CF71502010411FF5900010003000300A9021B0082000708BD" }
{ "timestamp": "2018-07-30 22:43:57.378878", "packet_data": "043E2102010301DFCE793166C41502010411FF5900010003000300B4025B0028003808BE" }
{ "timestamp": "2018-07-30 22:43:57.493134", "packet_data": "043E2102010301780CD4FB91F91502010411FF590001000300030020043AF9DDFF82FCB8" }
```  

The `tag_scanner` outputs more slowly than `hcidump` because `hcidump` outputs _every_ BLE packet whereas `tag_scanner` _only_ outputs packets from Tags.  Again, use `ctrl-c` to stop the scanner.  

_Debug_: If there's no output, then one issue might be that you don't have any Tags turned on and located near to the Hub.  

_Debug_: If the output sputters out slowly, you might need to turn off duplicate suppression for `hcitool` using the `--duplicates` command. 

### Enter your unique personal variables 
You'll need to enter your unique personal variables into `DREAMassets/secrets/credentials.json` on your RasPi to send your data to your personal Google Cloud account. To get you started, we've included `example` files for you to edit. 

**Create a bucket and folder in your Google Cloud Storage account:** 
 
1. You should have already setup your Google Cloud project, per [the instructions](https://github.com/DREAMassets-org/DREAMassets/wiki/Prepare-components#cloud) in Prepare components. Locate the `.JSON` file you created with you `Service account key` since you'll need it soon.   
2. In the browser on your laptop, open your [Google Cloud Storage Console](https://console.cloud.google.com/storage/browser/) and select the project you created, `dream-assets-project`. 
3. Click `CREATE BUCKET`. Name your bucket `dream-assets-bucket` and select `Regional` as your storage class. Then click `CREATE`. 
4. Click on your `dream-assets-bucket` and then `Create folder`. Name your new folder `measurements`, which is also called the `measurements` directory.  

**Put your account details in your Raspberry Pi**  

1. In a terminal on your MacBook, navigate to where you have your Google key JSON. The name will be something like `dream-assets-aabb7788ee5f.json`. Copy that JSON file to the `DREAMassets/secrets/` folder on your RasPi -- be sure to change `sueno` to your `hostname`:  
```  
scp dream-assets-aabb7788ee5f.json pi@sueno.local:~/DREAMassets/secrets
```  

2. SSH into your RasPi and navigate to the `DREAMassets/secrets/` folder. Make a copy of the example environment file and update it with your unique details:
```
cp environment.example.py environment.py
pico environment.py
```

which opens a screen like this: 

```  
SECRETS = {
    'GOOGLE_PROJECT_ID': 'my-google-project-id',
    'GOOGLE_BUCKET': 'my-google-bucket',
    'GOOGLE_DIRECTORY': 'measurements',
    'GOOGLE_BQ_DATASET': 'dream_assets_dataset',
    'GOOGLE_BQ_TABLE': 'measurements_table',
    'GOOGLE_CREDENTIALS_JSON_FILE': './secrets/my-google-credentials.json'
}
```

Use `ctrl-x` to exit Pico and save your changes. 

3. Navigate back to the `DREAMassets/` directory to run the Collector. Start with a quick 15-second test with a bundle size of 10 data packets and print measurements to the console as they are collected (`-v`) : 

```
cd ~/DREAMassets
sudo bin/dream_collector.py -b 150 -v
```
_Debug_: If the bundle size is too small (less than 100?), then the system fails during the initial 10second scan.

You should get output like: 

```
{"z_acc": 0.1865234375, "temperature": 71.00226435438944, "timestamp": 1533687870.394777, "hub_id": "sueno", "rssi": -82, "y_acc": -0.97314453125, "x_acc": -0.0380859375, "tag_id": "d5bb5cb30c1c"}
{"z_acc": 1.04736328125, "temperature": 72.73287806631323, "timestamp": 1533687870.445626, "hub_id": "sueno", "rssi": -65, "y_acc": 0.0107421875, "x_acc": 0.02587890625, "tag_id": "f991fbd40c78"}
{"z_acc": -1.00390625, "temperature": 73.3528798634199, "timestamp": 1533687870.615783, "hub_id": "sueno", "rssi": -63, "y_acc": 0.02490234375, "x_acc": 0.06591796875, "tag_id": "e24b5296f2b3"}
{"z_acc": 1.04345703125, "temperature": 72.68974750651451, "timestamp": 1533687870.652996, "hub_id": "sueno", "rssi": -87, "y_acc": 0.02197265625, "x_acc": 0.0390625, "tag_id": "e1756f50ebe2"}
```

4. On your laptop, go to the Google Cloud Storage Console, navigate to your `dream-assets-bucket` and open the `measurements` folder. Hit `REFRESH BUCKET`. Within about 1 minute you should see data files begin to populate.  

6. In your Google Console, click on a .csv file and open the file, which should look like this:

```
sueño,D0D7CA18963F,72.71,0.28027,0.99658,0.00781,-61,1532998245
sueño,E294B4AF9313,76.38,0.01758,0.01318,1.06738,-71,1532998245
sueño,D5BB5CB30C1C,70.48,-0.04248,-0.97852,0.16357,-69,1532998246
sueño,D44677E962B0,74.99,0.05225,0.01074,1.03857,-60,1532998246
```
The .csv doesn't include headers so if you're trying to interpret the data, here are the headers:  

```
Hub ID, Tag ID, Temperature (F), X-acceleration (g), Y-acceleration (g), Z-acceleration (g), RSSI, Time (Epoch) 
```


:tada: Congrats! You've built the Collector! Now let's get the Streamer set up to operate for a while.  

We originally had this run in steady-state mode using `screen`, but we changed it to a background process since that's best for Cassia. 

#### Run the dream collector in the background using `&` 
1. Verify that you aren't already running the dream catcher
```
ps -ef | grep python
```

2. Run the dream catcher with a bundle size of 2000 data packets `-b 2000` in the backgroud `&` and include verbose output `-v` to validate that it launched correctly.
```
cd ~/DREAMassets
sudo ./bin/dream_collector.py -b 2000 -v &
```
3. Close the terminal window and then SSH in again to validate the process is running
```
ps -ef | grep python
```

4. After a while, check the log file to validate that the Hub is sending data to the Cloud. The `f` makes the tail of the file stream continuously.
```
tail -f ~/DREAMassets/logs/dream_assets.log
```
Use `ctrl-c` to exit `tail`. 

5. Turn off the dream collector completely. First get the process number
```
ps -ef | grep python
```
and then use kill hangup to end the process: 
```
sudo kill -HUP <process number>
```

#### Run the dream collector in the background using `screen` 
1. Verify that no screens are already open
```
screen -ls
```

2. Launch a screen
```
screen
```

3. Navigate to the `DREAMassets` directory and launch the dream collector
```
cd ~/DREAMassets
sudo bin/dream_collector.py -b 2000 -v
```

4. Disconnect from the screen 
```
ctrl-d ctrl-a
```

5. Reconnect to the screen, as needed
```
screen -r
```

6. Shut down the screen
```
exit
```

-------

## Soracom setup

Now that you've got Streamer working, you can add Soracom to send data via cellular conection instead of wifi.  


1. Setup an APN (Access Point Name) for the SORACOM SIM to connect to the SORACOM mobile network

```
sudo nmcli con add type gsm ifname "*" con-name soracom apn soracom.io user sora password sora
```
This should give you a response like `Connection 'soracom' (3cbecb73-2f6c-48f9-819a-3e233408d4a0) successfully added.`

2. Put your Soracom SIM card in the USB dongle and plug it into your Hub.  You should have already registered the SIM card with Soracom when you completed **Prepare components** in the DREAM project.  

4. Restart your Hub. 
```
sudo reboot
```

5. Wait for the USB light to flash green and then `SSH` back into the Pi.
6. Wait for the light on the SORACOM to go blue and then run the command:
```
ifconfig
```  
You know that Soracom is working when you see `ppp0` in your `ifconfig` output:

```
$ ifconfig
eth0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether b8:27:eb:66:1e:ca  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1  (Local Loopback)
        RX packets 4  bytes 156 (156.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 4  bytes 156 (156.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

ppp0: flags=4305<UP,POINTOPOINT,RUNNING,NOARP,MULTICAST>  mtu 1500
        inet 10.146.106.124  netmask 255.255.255.255  destination 0.0.0.0
        ppp  txqueuelen 3  (Point-to-Point Protocol)
        RX packets 254  bytes 58898 (57.5 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 264  bytes 33553 (32.7 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

wlan0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.4.8.68  netmask 255.255.0.0  broadcast 10.4.255.255
        inet6 fe80::e0f6:75a0:5734:b6aa  prefixlen 64  scopeid 0x20<link>
        ether ba:0e:ee:34:f8:e6  txqueuelen 1000  (Ethernet)
        RX packets 5527  bytes 357676 (349.2 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 4437  bytes 847429 (827.5 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```
Your Hub now has two connections to the internet, both wifi and Soracom celluar. You need to make cell (`ppp0`) the default option.

_Debug_: If you have trouble SSH'ing into your Hub using `ssh pi@sueno.local` you can use the LAN IP address -- in the example above that's `inet 10.4.8.68`. So you could `ssh pi@10.4.8.68`.  There's a mapping from `sueno.local` to `10.4.8.68` that sometimes breaks, so by going direct to IP address, you can work around the problem.  

6. Run the following commands to grab and execute Soracom's helper script. This will make Soracom cell the default internet connection on your Hub. 

```
cd ~/DREAMassets
# Copy the ppp_route_metric script from the repo to the system startup directory
sudo cp soracom/90.set_ppp_route_metric /etc/NetworkManager/dispatcher.d/
# Make it executable
sudo chmod +x /etc/NetworkManager/dispatcher.d/90.set_ppp_route_metric
# run it
sudo /etc/NetworkManager/dispatcher.d/90.set_ppp_route_metric ppp0 up
```

7. Reboot your Hub. When it restarts, cell will be the default.
```  
sudo reboot
```

8. SSH back into your Hub. Your regular command `ssh pi@sueño.local` will still work because the Hub is both on cell and wifi.    
_Debug_: If this doesn't work, use the IP address -- detailed previously. 

9. Validate that Soracom cell is the default internet connection by checking that the `ppp0` is listed first in your routing table. Run the command: 
```
route -n
```

Which will return results like: 
```
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
0.0.0.0         0.0.0.0         0.0.0.0         U     700    0        0 ppp0
10.4.0.0        0.0.0.0         255.255.0.0     U     303    0        0 wlan0
```


At this point you should be on the network via SORACOM.  You can also check using `traceroute fast.com` or your favorite website.  The first hop for SORACOM will be to `amazonaws` since that's who Soracom is routing through (at least as of Aug 2018).  Notice the high latency... more proof that you're on a cell network.

```
traceroute www.whatsmyip.com

traceroute to www.whatsmyip.com (104.25.36.116), 30 hops max, 60 byte packets
 1  ec2-54-93-0-44.eu-central-1.compute.amazonaws.com (54.93.0.44)  858.717 ms  898.895 ms ec2-54-93-0-42.eu-central-1.compute.amazonaws.com (54.93.0.42)  838.623 ms
 2  100.66.0.214 (100.66.0.214)  918.328 ms 100.66.0.218 (100.66.0.218)  958.384 ms 100.66.0.210 (100.66.0.210)  1028.293 ms
 3  100.66.0.107 (100.66.0.107)  1058.564 ms 100.66.0.41 (100.66.0.41)

 ...
```

Congrats :tada: You're now sending data via cell connection. Now you can get the dream collector working again, per the instructions above. 


-------

## Cassia setup

Now that you've got Streamer working on RasPi with Soracom, you can get it running on a Cassia. 

The following is basically a transcription of the Cassia  [Deployment Instructions](https://www.cassianetworks.com/download/docs/Cassia-3rd_Party_App_Deployment_Instructions_20180703.pdf) and [wiki](https://github.com/CassiaNetworks/iot-platform/wiki).  

* Be careful to keep Cassia plugged in via Ethernet cable since it needs an internet connection for all the `apt-get`s. Until you're done building the Cassia, you must have an internet connection.
* Once the Cassia is up and running, you'll need to get on its wifi (`dream-sueno`) to launch the dream collector.  

* It's important to recognize that you're working with both the Cassia router and the Ubuntu container _inside_ the router. Three sets of logins:  
  * Cassia's wifi:
  * Cassia's router:
  * Cassia's ubuntu container: 

### Instructions using an Ethernet cable setup (with an internet connection)

1. Plug in your Cassia router to a network connection using an ethernet cable. The Cassia needs to get both internet _and_ power from the ethernet cable. 
 
2. On your laptop, connect to Cassia's wifi network.  It's named `cassia-XXYYZZ` where the `XXYYZZ` is the last 3 bytes of it's mac address. The password for the Cassia wifi is the same as the network name, `cassia-XXYYZZ`.

_Debug:_ When in doubt, hit the `Factory reset` button on the Cassia -- it's a hidden button in a small hole near the Ethernet cable port.

_Debug:_ If you can't connect via wifi, you can also try the terminal. First get your IP
```
ifconfig 
```
Look for an IP under `wlan0` or `en0`. Something like `inet 10.4.9.52`. Use the first 3 octets to scan for devices on the network and then get the related MAC addresses:
```
nmap -sn 10.4.9.0/24 
arp -a | grep cc
```
The Cassia's MAC address is written on the bottom of the router, so just search for that address and you'll get the Cassia's IP. It looks like all Cassia MAC addresses start with `cc:` so we're grepping for that to simplify.

3. Open iTerm and determine the IP that Cassia assigned to your laptop. 
```
ifconfig | grep 192
```
This should return an address `192.168.40.200`.   

_Debug_: It looks like Cassia starts their network IP with `192` so this is a shortcut. If it doesn't work, just use `ifconfig` alone without the `grep`.   

4. Find the IP of the router using `nmap` (or by other IP scanner software that can connect MAC addresses with IP addresses on a local network). Run nmap using your the first 3 octets from your ip with a `0` for the last octet to scan all IP's from 1-255.
```
nmap -sn 192.168.<update with your value>.0/24
nmap -sn 192.168.40.0/24
```

You'll see another host on the network that is not your IP.  Try connecting to that via a browser: e.g. http://192.168.40.1 

5. In your browser, Cassia will ask for your old password (`admin`) and prompt you to define a new password.
```
admin
<your new password>
<your new password>
```
_Debug_: If Cassia asks you to login instead of changing your password, you should run a factory reset on the router by pressing the `RESET` button on the bottom of the Cassia router. After you do that, repeat these instructions and you'll now be asked to define a new password.

6. In your browser, Cassia will now ask you to login.
```
username = admin
password = <new password that you just defined>
```

When you get the initial setup screen (it forces you to change your password - the initial password is 'admin') update the password for the Cassia web interface. 

7. Now that you're logged into the Cassia via the web browser, Configure the Cassia. 
  * Go to the `Basic` tab 
  * Change the SSID to `dream-sueno` (or `dream-` followed by whatever you're naming the Hub). Change the `Password` to your project password. Click `Apply`.  
  * Wait for a minute while the SSID resets and get on the new wifi network with the SSID you just defined (e.g., `dream-sueno`). 
  * ???Change the `USB Dongle Type` to `Huawei MS2131`.
  * Go to the `Other` tab. 
  * Go to the `timezone` section and notice that the `Current Time` shows the year as `1970` -- this is a problem. Select `Pacific time` from the drop down, click `Auto` and then `Apply`. Refresh the webpage and you should now have the correct year and time in your timezone. Cassia sets the system time using network `ntp` systems.

_Debug_: If the time doesn't set, you might not have connection to the internet. One way to check this is by issuing `ping fast.com` once you've SSH'd into the Cassia router. I had a problem where there ethernet cable wasn't fully plugged in.   

8. On your laptop, open iTerm and SSH into the Cassia using the IP of the Cassia router you previously identified (something like `192.168.40.1`), a custom ssh port (20022), and the password `cassia`.     
```
ssh -p 20022 cassia@192.168.40.1
cassia@192.168.40.1's password: cassia
```

9. Get ready to edit files. As a sanity check, get the time and date:
```
date
```
now use `sudo` to satisfy Cassia's requirement to enter your password
```
sudo date
```
Now you're ready to get pico:
```
sudo apt-get install nano
```
When you're asked for a password, again use `cassia`. 
```
sudo apt-get install pico
```

10. For simplicity and security, change the password of the `cassia` user on Ubuntu. Note that this default password (`cassia`) is different from the default password (`admin`) for the Cassia router because Ubunto is running on a container inside the Cassia router. 
```
passwd
```
which should look like this:
```
cassia@ubuntu:~$ passwd
Changing password for cassia.
(current) UNIX password: cassia
Enter new UNIX password: <your new password>
Retype new UNIX password: <your new password> 
passwd: password updated successfully
```


## Remove everything about hostname -- we're just using the environment.py file

10. Update the Cassia's `hostname` to something unique (`sueno`) -- we refer to this in the DREAM project as the `Hub ID`. This is especially important because we send Hub ID / hostname to Google Cloud to track which Hubs are operating.  You can keep the `username` as `cassia`. 
```
sudo hostname sueno
```

11. Update your `/etc/hosts` file to reflect this new hostname:
```
sudo pico /etc/hosts
```
This will open the `hosts` file which contains a line like this:
```
127.0.1.1   ubuntu 
```
You need to add your new host name
```
127.0.1.1   ubuntu sueno
```

12. Start updating your Ubuntu on Cassia:
```
sudo apt-get update
sudo apt-get upgrade -y
```
_Debug:_ Run `update` and `upgrade` one more time to double-check that all packages were installed properly. 

Install git on your Cassia: 
```
sudo apt-get install git-core -y
```

Get glib2.0, Google Cloud Storage, Google BigQuery and BLE libraries for Python: 
```
sudo apt-get install libglib2.0-dev -y
```
```
sudo pip install google-cloud-storage google-cloud-bigquery
```
```
sudo pip install bluepy
```
_Debug:_ If Cassia gives an error about the version of PIP ignore it -- don't try to update PIP. 

Get the latest `network-manager` software which we'll use for the cellular connection:   
```  
sudo apt-get install network-manager -y
```  
_Debug:_ Note that this script restarts the network service, so it might hang and kick you off the network. We found this happens around the `Processing triggers for systemd (232-25+deb9u4) ...` command which generates the error `packet_write_wait: Connection to fe80::e7ce:b075:8c67:5311%en0 port 22: Broken pipe`.  
If the script looks like it stalls and you hit the `Enter` key and nothing happens, then you should power cycle the RasPi. When you run that command again, the RasPi should respond that `network-manager` is up to date and not install anything.  

Get the [Bluez](http://www.bluez.org/) package that allows the Raspberry Pi to access its Bluetooth components.  
```
sudo apt-get install bluez -y
```

Get `traceroute` for debugging
```
sudo apt-get install traceroute
```  

```
sudo pip install python-daemon
```

In the root directory of your Cassia, clone the git the repository:
```
cd ~
git clone https://github.com/DREAMassets-org/DREAMassets.git
```
 
:tada: Congrats! You've downloaded all the necessary files from the web.

In a Terminal on your MacBook, navigate to the directory where you stored the JSON with your Google Key (something like `dream-assets-aabb7788ee5f.json`). Copy the JSON to the `DREAMassets/secrets/` folder on your Cassia:  
```  
scp -P 20022 dream-assets-aabb7788ee5f.json cassia@192.168.40.1:~/DREAMassets/secrets
```  
_Debug:_ Note that this is similar to copying a RasPi with minor changes: You need to use `Port 22` which is the `-P 20022` command. You need to use Cassia's IP address (something like `192.168.40.1`). 

2. SSH into your Cassia and navigate to the `DREAMassets/secrets/` folder. Make a copy of the example environment file and update it with your unique details:
```
cp environment.example.py environment.py
pico environment.py
```

which opens a screen like this: 

```  
SECRETS = {
    'GOOGLE_PROJECT_ID': 'my-google-project-id',
    'GOOGLE_BUCKET': 'my-google-bucket',
    'GOOGLE_DIRECTORY': 'measurements',
    'GOOGLE_BQ_DATASET': 'dream_assets_dataset',
    'GOOGLE_BQ_TABLE': 'measurements_table',
    'GOOGLE_CREDENTIALS_JSON_FILE': './secrets/dream-assets-aabb7788ee5f.json'
}
```

Use `ctrl-x` to exit Pico and save your changes. 

3. Navigate back to the `DREAMassets/` directory to run the Collector. Start with a quick 15-second test with a bundle size of 10 data packets and print measurements to the console as they are collected (`-v`) : 

```
cd ~/DREAMassets
sudo bin/dream_collector.py  -b 10 -v
```
_Debug_: We used to include the term `-t 15` to timeout after 15 seconds but that made it difficult to debug. Instead, we're just using `ctrl-c` to stop the program and it works much better. 

You should get output like: 

```
{"z_acc": 0.1865234375, "temperature": 71.00226435438944, "timestamp": 1533687870.394777, "hub_id": "sueno", "rssi": -82, "y_acc": -0.97314453125, "x_acc": -0.0380859375, "tag_id": "d5bb5cb30c1c"}
{"z_acc": 1.04736328125, "temperature": 72.73287806631323, "timestamp": 1533687870.445626, "hub_id": "sueno", "rssi": -65, "y_acc": 0.0107421875, "x_acc": 0.02587890625, "tag_id": "f991fbd40c78"}
{"z_acc": -1.00390625, "temperature": 73.3528798634199, "timestamp": 1533687870.615783, "hub_id": "sueno", "rssi": -63, "y_acc": 0.02490234375, "x_acc": 0.06591796875, "tag_id": "e24b5296f2b3"}
{"z_acc": 1.04345703125, "temperature": 72.68974750651451, "timestamp": 1533687870.652996, "hub_id": "sueno", "rssi": -87, "y_acc": 0.02197265625, "x_acc": 0.0390625, "tag_id": "e1756f50ebe2"}
```

4. On your laptop, go to the Google Cloud Storage Console, navigate to your `dream-assets-bucket` and open the `measurements` folder. Hit `REFRESH BUCKET`. Within about 1 minute you should see data files begin to populate.  

6. In your Google Console, click on a .csv file and open the file, which should look like this:

```
sueño,D0D7CA18963F,72.71,0.28027,0.99658,0.00781,-61,1532998245
sueño,E294B4AF9313,76.38,0.01758,0.01318,1.06738,-71,1532998245
sueño,D5BB5CB30C1C,70.48,-0.04248,-0.97852,0.16357,-69,1532998246
sueño,D44677E962B0,74.99,0.05225,0.01074,1.03857,-60,1532998246
```
The .csv doesn't include headers so if you're trying to interpret the data, here are the headers:  

```
Hub ID, Tag ID, Temperature (F), X-acceleration (g), Y-acceleration (g), Z-acceleration (g), RSSI, Time (Epoch) 
```


:tada: Congrats! You've built the Collector! Now let's get the Streamer set up to operate for a while using Soracom cellular connectivity. 

* On cassia browser website http://192.168.40.1/#/basic add USB dongle info:
```
 apn soracom.io 
 user sora 
 password sora
```
* Restart Ubuntu container unsing cassia browser website http://192.168.40.1/#/container
* Click `Stop` wait a little while then click `Run`. 

----

## Note to self -- addition things to add to Cassia

* For Soracom I must tell Cassia that it's a Huawei MS2131 USB stick with [APN info](https://dev.soracom.io/en/start/begin_soracom/#apn) and set `Connection Priority` to `3G/4G`.  Per Jon's diagram -- from Ubuntu's perspective the only internet is `eth0` the "ethernet cable" because it's a container. But Cassia's browser terminal is choosing to "connect" Ubuntu's `eth0` to ethernet, wifi, or cell -- whatever we choose.
* Ubuntus is VERY PARTICULAR about how we launch and exit `dream_collector.py`
  * I must use `sudo`
  * Ubuntu often asks me to enter the `sudo` password if I haven't logged in for a while. As a work around, start by checking the date since it's innocuous so Ubunto can ask me for my pw without consequences:
```  
  sudo date  
```
  * I need to carefully run `dream_collector.py` in the background with `nohup`:  
```
sudo nohup ./bin/dream_collector.py -b 10 & 
exit 
```
  * Once it's up and running DO NOT JUST CLOSE THE TERMINAL WINDOW
  * I need to exit -- it might have me exit twice just in case since I'm leaving a process running 
  ```
  exit
  exit
  ```
  * Note that we had lots of problems with launching `dream_collector.py` multiple times. One issue was that Mike tried launching it in the background (`sudo dream_collector.py -b100 &`) which prevented me from seeing that Ubuntu wanted my password. So then when we tried running it again, we launched the program twice! 
  *  Never use `&` with Cassia
  *  When I switch Cassia to Soracom, I can still SSH into the Cassia as long as it's connected via Ethernet cable to the local network. I need to re-run `nmap` and then `arp -a` to get Cassia's new IP address. 
  *  `route -n` works with RasPi only. It fails with Cassia since we're communicating with an Ubuntu container that only ever sees `eth0`.  In Cassia's dashboard, we determine what goes into `eth0`: `wired` (ethernet cable), `wireless`, or `3G/4G` (USB cell).
  *  with cassia, the first thing to do is always `sudo date` 
  *  Add _debug_ note for the error `Failed to execute mgmt cmd 'le on'` since it's happened a few times.