## Here's how to set up the components of your DREAM project 

The **DREAM assets** project has the following components:

* Tags: [Fujitsu beacons](https://www.mouser.com/ProductDetail/Fujitsu/FWM8BLZ02A-109047?qs=sGAEpiMZZMsGelYiB%252bjhZky9uOZH0fZr11QXFG%252bVNAHuHZgXLcClmQ%3d%3d) 
* Hubs: [Raspberry Pi by Canakit](https://www.amazon.com/CanaKit-Raspberry-Ultimate-Starter-Clear/dp/B07BC567TW/)
* Cloud: [Google Cloud](https://cloud.google.com/)

You'll need to order the hardware and set it up, per the instructions below. You'll also need to decide on the following variables: 

* **Hub name**. Each Raspberry Pi has a hostname, which we refer to as the "Hub name" in this DREAM project. The default hostname "raspberrypi" so you need to change it to make it unique. We recommend using names like `sueño` since it's related to "dream." 
* **Hub password**.  Each Raspberry Pi has a password which by default is "pi". You need to change the password to something unique. We recommend `pickyourownpassword`.

The DREAM project involves connecting to the internet so we strongly recommend using unique names and passwords and writing them down on paper. Definitely don't put any of your unique information on Github.  

## Tags 
Insert the battery and turn on the Tag. You can verify that the Tag is working by making the red LED indicator light blink.

## Hubs

### Initialize the Rasberry Pi  
This step makes the RPi functional.  

1. Build the Raspberry Pi (put in case, insert SD card, connect to power). _You should see blinking red and green lights._  
1. Hook up a monitor with HDMI cable.  
1. Hook up a keyboard and mouse with USB cables. 
1. Follow Canakit's instructions to install the Raspbian operating system. 
  _This is going to take a while, so grab a :coffee:_  
  
### Prepare the Rasberry Pi for remote usage
It's tedious to have to use the monitor, keyboard, and mouse to interact with the RPi. This step sets up the RPi so that you can interact via SSH from your own computer, which is much easier. You can do this by command line or GUI.

#### If you prefer the GUI
1. Click on the Raspberry button on the top left of the screen to reveal a drop-down menu.
2. Click on `Preferences`.
3. Click on `Raspberry Pi Configuration`.
4. Under the `System` tab: 
  * Click `Change Password` and put a unique **Hub password**.
  * Click `Hostname` and put a unique name, which we call the **Hub name**. Throughout this project we use `sueño` as our Hub name; your Hub name should be unique. 
5. Select the `Interfaces` tab:
  * Click `Enable` for SSH.
6. Select the `Localisation` tab:
  * Click `Set Locale...` and choose your country.
  * Click `Set Timezone...` and choose your timezone.
  * Click `WiFi Country...` and choose your country.
7. Click `OK` to save all of your configuration changes. 
  * At this point, the Raspberry Pi will ask you to `reboot` and you should accept and reboot. 
8. When the Raspberry Pi finishes rebooting, click on the interface icon on the top-right of the screen. 
  * Select your wifi network and enter your password. Hit `OK`. 
9. Click on the blue globe icon on the top-left of the screen to launch an internet browser. 
  * Validate that you have an internet connection via http://fast.com or your favorite website. 
10. Validate that you can control the RasPi from your own laptop.  
  * On your computer, open iTerm or your favorite terminal. 
  * In the terminal, type `ssh pi@sueño.local` where instead of `sueño` you put in your unique Hub name.
  * Enter the password you defined for your Hub.
  * Type `ls` to list all of the contents of the root directory of the Raspberry Pi.  You'll see a bunch of folders.
  * Go back to the Raspberry Pi, open a terminal, and type `ls`. You should see the same bunch of folders.  
11. Whether you see the same folders determines that the validation worked or failed:
  * If it worked, congrats! :tada: *The Raspberry Pi is on your local wifi network.* You can now control the RasPi via SSH from your computer.  Disconnect the monitor, mouse, and keyboard from the RasPi. Feel free to unplug the RasPi and move it to whatever location is most convenient for you -- just be sure to plug it back in to power. As long as it's powered on and within range of wifi, you can SSH in.
  * If it failed, there are a few steps you can take to debug. (1) Ensure that your Raspberry Pi and laptop are on the same wifi network. (2) Ensure that the wifi network allows devices to see each other -- gome guest wifi networks prevent this for security purposes. 
12. The final step is updating all of the Raspberry Pi software to the latest versions.  Through the terminal type: `sudo apt-get update` and then `sudo apt-get upgrade -y`. The `update` is like `git fetch` because it checks for differences, but doesn't actually download lots of data. The `upgrage` is like `git pull` because it downloads all of the data you need. This takes a while. :coffee: 
  

#### If you prefer the command line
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