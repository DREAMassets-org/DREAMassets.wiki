## How to install and operate Streamer

The purpose of **Streamer** is to send data from Fujitsu BLE beacon **Tags** via a **Hub** (Raspberry Pi) to the **Cloud** (Google Cloud Storage). 

### Do this first
By this point, you need to have set up the components of the DREAM Project per the instructions in `Setup componenets`.  From your laptop, SSH into your Hub (Raspberry Pi) using the command `ssh pi@sueño.local` where you've replaced `sueño` with your unique Hub name. 

## Install Raspberry Pi packages
The DREAM Assets project uses extra packages for the Raspberry Pi beyond the default packages.  First, install the default packages again to ensure they're installed correctly. (This will go very quickly, if it was successful the first time).   
```
sudo apt-get update
sudo apt-get upgrade -y
```

Get the [screen](https://www.tecmint.com/screen-command-examples-to-manage-linux-terminals/) package that allows you to run a program on the RasPi without needing to maintain the SSH connection. Screen is important because we need to let the Hub run on its own, without a continuous connection.    
```
sudo apt-get install screen -y
```


Get the [Bluez](http://www.bluez.org/) package that allows the Raspberry Pi to access its Bluetooth components. Bluez provides the commands `hcitool` and `hcidump` which are the main tools we use to interact with Bluetooth.  
```
sudo apt-get install bluez bluez-hcidump -y
```
Let's validate that your Raspberry Pi is can stream BLE advertising packets. Bluez streams packets by running two commands simultaneously: `hcitool` and `hcidump`. In terminal, open two consoles on the Pi.  In the first console, start up a BLE scanner:

```
sudo hciconfig hc0 up
sudo hcitool lescan
```
This will return a list of hexadecimal BLE hardware addresses and device names, which by default are `unknown`. Sample output:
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

While the first console continues to output BLE addresses, go to the second console and start up the data dumper:
```
sudo hcidump --raw -t
```
This command returns a spew of data coming out of the `hcidump` terminal. This is a timestamp followed by raw bytes of data in hexidecimal format:
```
2018-07-30 22:10:12.519242 > 04 3E 23 02 01 00 01 90 2D A5 6C 18 55 17 02 01 06 13 FF 4C 00 0C 0E 00 5F 36 E2 C9 5C 2D 08 B1 72 A7 09 E3 AD CB
2018-07-30 22:10:12.551027 > 04 3E 0C 02 01 04 01 90 2D A5 6C 18 55 00 CC
2018-07-30 22:10:12.607957 > 04 3E 2B 02 01 00 01 89 A5 E3 30 B4 18 1F 11 07 6C 32 44 5D C8 91 B3 A2 9C 4D 99 9C EF F8 D3 D2 0C FF 18 B4 30 E3 A5 89
2018-07-30 22:10:12.608440 > 04 3E 19 02 01 04 01 89 A5 E3 30 B4 18 0D 02 01 06 09 08 4E 65 73 74 20 43 61 6D A5
...
```
Congrats! :tada: You've validated your ability to stream BLE advertising packets.

## Pull and set up the code for DREAM 

In the root directory of your RasPi, clone the git the repository:

```
git clone https://github.com/DREAMassets-org/DREAMassets.git
```

At this point you'll have a directory called `DREAMassets/` with the contents of the github repo. The files in the `/bin/` folder are executable binaries; the binaries rely upon the files in the `/lib/` and `/secrets/` folders. Here's how the binaries work:  
* **Scanner** is a unix bash script, `tag_scanner.sh`, that runs Bluez commands `hcitool` and `hcidump`. For each BLE advertising packet Scanner outputs a JSON with a `timestamp` and `data packet`.  Scanner outputs data to Parser.  
* **Parser** is a ruby script, `packet_parser.rb`, that parses, bundles, and sends data to the cloud. Parser gets input data from Scanner.  
* **Configurator** is a ruby script, `configurator.rb` that enables you (the user) to identify a Tag ID, e.g., `D5:BB:5C:B3:0C:1C`. Configurator is a stand alone script, separate from Scanner and Parser.  



## Scanner

A small bash script can be used to sniff/scan BLE packets that match our desired packets from the Fujitsu tags.

From the root project directory, you can run

```bash
bin/tag_scanner.sh
```

