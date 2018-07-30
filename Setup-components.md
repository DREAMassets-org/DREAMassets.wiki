## Here's how to set up the components of your DREAM project 

The **DREAM assets** project has the following components:
* Tags: [Fujitsu beacons](https://www.mouser.com/ProductDetail/Fujitsu/FWM8BLZ02A-109047?qs=sGAEpiMZZMsGelYiB%252bjhZky9uOZH0fZr11QXFG%252bVNAHuHZgXLcClmQ%3d%3d) 
* Hubs: [Raspberry Pi by Canakit](https://www.amazon.com/CanaKit-Raspberry-Ultimate-Starter-Clear/dp/B07BC567TW/)
* Cloud: [Google Cloud](https://cloud.google.com/)

You'll need to order the hardware and set it up as follows.

## Tags 
Insert the battery and turn on the Tag. You can verify that the Tag is working by making the red LED indicator light blink.

## Hubs

### Initialize the Rasberry Pi:  
This step makes the RPi functional.  
1. Build the Raspberry Pi (put in case, insert SD card)  
1. Hook up a monitor with HDMI cable.  
1. Hook up a keyboard and mouse with USB cables. 
1. Follow Canakit's instructions to install the Raspbian operating system. 
  _This is going to take a while, so grab a :coffee: or whatnot_  
  
### Prepare the Rasberry Pi for remote usage
It's tedious to use the monitor, keyboard, and mouse to interact with the RPi. This sets up the RPi so that you can interact via SSH from your own computer, which is much easier. 

1. run `raspi-config` to hook the Pi up to the wireless network
1. run `raspi-config` to change the hostname to something unique that is not `raspberryPi`
1. run `raspi-config` to set the timezone and WiFi country for the machine (under Localisation Options)
1. update the password for the Pi account

At this point you should be able to disconnect the Pi from everything except power and it should be accessible.
Make sure you are on the **same wireless network** as it will only be availble within that subnet.

1. SSH into the RPi from your laptop's terminal so you no longer need to use a separate monitor:
`ssh pi@raspberryPi.local` where `raspberryPi` is replaced by your unique hostname.
*if this doesn't work, verify that both your laptop and RPi are on the same network.*
1. Disconnect your RPi from the monitor, keyboard and mouse and put it in whatever location is most convenient for you.


## Cloud 
Sign up for Google's free trial and try a few tutorials for data storage to get a feel for Google Cloud.  