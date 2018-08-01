
## How to install and operate Configurator
The purpose of Configurator is to allow you to verify the `Tag ID` of your Fujitsu BLE beacon Tags that are nearby to your Raspberry Pi. 

### Do this first
By this point, you need to have set up the components of the DREAM Project per the instructions in `Prepare componenets`. You also need to have gotten **Streamer** working, since the **Configurator** relies on some components from **Streamer**. From your laptop, SSH into your Hub (Raspberry Pi) using the command `ssh pi@sueño.local` where you've replaced `sueño` with your unique Hub name.  


### Setup Mode

1. From the `/DREAMassets/` folder on your Hub, run the command:
```
./bin/configurator.rb setup -s 10
```
For the next 10 seconds, the Hub will scan for nearby Tags.

2. Now place the Tags you're trying to identify as close as possible to the Hub. If the Tags touch the Hub, that's great. Again, run the command:
```
./bin/configurator.rb setup -s 10
```


Sample Output:
```
pi@sueno:~/DREAMassets $ ./bin/configurator.rb setup -s 10
Scanning for ~10 seconds...done
(#)  Tag ID               RSSI   Δ RSSI Previously Run 49 secs ago
(1)  FDD5 7779 1B47          -32    -38
(2)  E24B 5296 F2B3          -32    -47
(3)  F814 D580 FA46          -37    -25
(4)  D0D7 CA18 963F          -38      1
(5)  F991 FBD4 0C78          -63      4
(6)  C466 3179 CEDF          -71    -12
(7)  EDA9 5A3F 8FE0          -71      5
(8)  D5BB 5CB3 0C1C          -73      2
(9)  F78C DC99 BF71          -74      4
```
3. In setup mode, the configurator lists nearby Tags by signal strength (RSSI), with the strongest signal at the top. In the example above, I placed three tags on Top of `sueño`, my Hub. I know that tags #1, #2, and #3 are the tags I just placed because their signal strength is high and they show a large change in signal strength (`Δ RSSI`) from the previous measurement.  The Configurator says that it's measuring change from the last time I ran `setup` which it lists as `49 seconds ago`. 

_In case you're curious what's happening under the hood, `configurator.rb` uses `bin/tag_scanner.sh` to listen for Tags and report back the Tag IDs and RSSIs._  


### Identify Mode  
You've now finished `setup` so you know how many Tags the Hub hears and you 

1.  
To run it:
```
bin/configurator.rb identify -n 3
```

where `n` represents the number of tags you are looking for.  The configurator will pick the closest 5 tags (from the last run
of setup and sorted by RSSI) and look for only those.

This interactive application will show the activity of each tag that it's watching.  Idle shows a `.`.  When a tag is flipped
you'll see a `|`.

e.g.

For one tag that has one flip, you might see this:

```
EDA9 5A3F 8FE0	.................|......
```

Additional data is reported periodically (about every 2 or 3 seconds).  When you are finished flipping tags, hit `Ctrl+C` and you'll
get a report of the tags and that were flipped in the order they were flipped.


Sample Output:
```
bin/configurator.rb identify -n 5
Thanks for playing.

F991 FBD4 0C78	.........................
E24B 5296 F2B3	............|.............
EDA9 5A3F 8FE0	.................|......
F814 D580 FA46	....................|....
FDD5 7779 1B47	......................|..

Here are the tags you flipped.
(1) E24B 5296 F2B3
(2) EDA9 5A3F 8FE0
(3) F814 D580 FA46
(4) FDD5 7779 1B47
```

You can see from above the first one that was flipped was `E24B`, second was `EDA9` etc.  And `F991` had no flips so it does not show up in the report.

