## This page details how to install and operate **Streamer**.

The purpose of **Streamer** is to send data from Fujitsu BLE beacon **Tags** via a **Hub** (Raspberry Pi) to the **Cloud** (Google Cloud Storage). 

#### Do this first
By this point, you need to have set up the components of the DREAM Project per the instructions in `Setup componenets`.  From your laptop, SSH into your Hub (Raspberry Pi) using the command `ssh pi@sueño.local` where you've replaced `sueño` with your unique Hub name. 

## Install Raspberry Pi packages
The DREAM Assets project uses extra packages for the Raspberry Pi beyond the default packages.  First, install the default packages again to ensure they're installed correctly. (This will go very quickly, if it was successful the first time).   
```
sudo apt-get update
sudo apt-get upgrade -y
```

Then get the Bluez package that allows the Raspberry Pi to access its Bluetooth components:

```
sudo apt-get install bluez bluez-hcidump -y
```

For remote usage we should also probably get `screen`
```
sudo apt-get install screen -y
```

Bluez provides the commands `hcitool` and `hcidump` which are the main tools we (probably) will be using to interact with Bluetooth.

To start sniffing, open 2 consoles on the Pi.  In the first console, start up a scanner

```
sudo hciconfig hc0 up
sudo hcitool lescan
```
those commands return a list of hexadecimal BLE hardware addresses and device names, which by default are `unknown`:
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
sudo hcidump --raw
```
this command returns a spew of data coming out of the `hcidump` terminal:
```
> 04 3E 23 02 01 00 01 90 2D A5 6C 18 55 17 02 01 06 13 FF 4C 00 0C 0E 00 5F 36 E2 C9 5C 2D 08 B1 72 A7 09 E3 AD CB
> 04 3E 0C 02 01 04 01 90 2D A5 6C 18 55 00 CC
> 04 3E 2B 02 01 00 01 89 A5 E3 30 B4 18 1F 11 07 6C 32 44 5D C8 91 B3 A2 9C 4D 99 9C EF F8 D3 D2 0C FF 18 B4 30 E3 A5 89
> 04 3E 19 02 01 04 01 89 A5 E3 30 B4 18 0D 02 01 06 09 08 4E 65 73 74 20 43 61 6D A5
> 04 3E 17 02 01 00 00 29 A9 63 90 85 8C 0B 02 01 06 07 FF 4C 00 10 02 0B 00 9F
> 04 3E 1A 02 01 00 00 5F F6 3C E7 56 DC 0E 02 01 1A 0A FF 4C 00 10 05 01 10 20 F6 71 9D
> 04 3E 23 02 01 00 01 01 3B F3 FD E1 4B 17 02 01 06 13 FF 4C 00 0C 0E 00 A0 1D 96 2C F6 98 2C 3B A2 97 3A EB F9 AA
> 04 3E 0C 02 01 04 01 01 3B F3 FD E1 4B 00 AA
< 01 0C 20 02 00 01
> 04 0E 04 01 0C 20 00
...
```
Congrats :tada: -- you're sniffing data from the BLE devices near your RPi.
Of course, raw data spewing into your terminal isn't especially useful, so now let's create some scripts to gather and parse the data.

## Pulling the github repo to the Raspberry Pi

First you need to setup some ssh keys so that Github will be happy with your connection.  On your Pi

```
ssh-keygen
```

It will ask for a filename/directory to save this key.  Leave it as default.
It will also ask for a passphrase.  I've been using the same as the `pi` user's password.

Once that is setup you can clone the repository like so

```
git clone https://github.com/DREAMassets/ble_sniffing.git
```

At this point you'll have a directory called `ble_sniffing` with the contents of the github repo.  Follow
the instructions below on using the scanner and parser scripts.

## Scanner

A small bash script can be used to sniff/scan BLE packets that match our desired packets from the Fujitsu tags.

From the root project directory, you can run

```bash
bin/tag_scanner.sh
```

