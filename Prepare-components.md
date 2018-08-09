## Here's how to prepare the components of your DREAM project 

The **DREAM assets** project has the following components:

* Tags: [Fujitsu beacons](https://www.mouser.com/ProductDetail/Fujitsu/FWM8BLZ02A-109047?qs=sGAEpiMZZMsGelYiB%252bjhZky9uOZH0fZr11QXFG%252bVNAHuHZgXLcClmQ%3d%3d) 
* Hubs: [Raspberry Pi by Canakit](https://www.amazon.com/CanaKit-Raspberry-Ultimate-Starter-Clear/dp/B07BC567TW/)
* Cloud: [Google Cloud](https://cloud.google.com/)

You'll need to order the hardware and set it up, per the instructions below. You'll also need to decide on the following variables: 

* **Hub name**. Each Raspberry Pi has a hostname, which we refer to in the DREAM Project as the "Hub name". The RasPi's default hostname is "raspberrypi" and you need to change it something unique. We used `sueño` as our Hub name (hostname). 
* **Hub password**.  Each Raspberry Pi has a password which by default is "pi". You need to change the password to something unique.  

The DREAM project involves connecting to the internet so we strongly recommend using unique names and passwords and writing them down on paper. Definitely don't put any of your unique information on Github.  

## Laptop
This project expects that you're working from an Apple MacBook.   If you haven't done so already, you'll need to install software from the Terminal (iTerm):  
```  
brew install nmap
```  
If you want to check which packages you've already installed on your MacBook:  
```
brew list
```


## Tags 
Insert the battery and turn on the Tag. You can verify that the Tag is working by making the red LED indicator light blink.

## Hubs

### Initialize the Rasberry Pi  
This step makes the RPi functional.  

1. Build the Raspberry Pi (put the PCB in the protective case, insert SD card, connect to power). _You should see blinking red and green lights._  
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
  * **Turn off auto login enabled** so that the RasPi doesn't get hacked. For simplicity, keep the user as `pi`.
5. Select the `Interfaces` tab:
  * Click `Enable` for SSH.
6. Select the `Localisation` tab:
  * Click `Set Locale...` and choose your country.
  * Click `Set Timezone...` and choose your timezone.
  * Click `WiFi Country...` and choose your country.
7. Click `OK` to save all of your configuration changes. At this point, the Raspberry Pi will ask you to `reboot` and you should accept and reboot. 
8. When the Raspberry Pi finishes rebooting, click on the interface icon on the top-right of the screen. Select your wifi network and enter your password. Hit `OK`. 
9. Click on the blue globe icon on the top-left of the screen to launch an internet browser. Validate that you have an internet connection by viewing http://fast.com or your favorite website. 
10. Validate that you can control the RasPi from your own laptop.  
  * On your computer, open iTerm or your favorite terminal. 
  * In the terminal, type `ssh pi@sueño.local` where instead of `sueño` you put in your unique Hub name.
  * Enter the password you defined for your Hub. *You're now SSH'd into the RasPi*. 
  * Type `ls` to list all of the contents of the root directory of the Raspberry Pi.  You'll see a bunch of folders.
  * Use the mouse and keyboard connected to the Raspberry Pi to open a terminal. Type `ls`. You should see the same bunch of folders on the monitor connected to the RasPi and on your laptop screen.  
  * _Debug:_ If set the Hostname on the RasPi to a name that you've used already, then you might see `WARNING: POSSIBLE DNS SPOOFING DETECTED!`. To fix this, you'll need to navigate to your `.ssh/known_hosts` file and remove the line containing `sueño`, or whatever Hostname you're using.  
11. Whether you see the same folders determines that the validation worked or failed:
  * If the folder-viewing test worked, congrats! :tada: *You can now control the RasPi via SSH from your computer.*  Disconnect the monitor, mouse, and keyboard from the RasPi. Feel free to unplug the RasPi and move it to whatever location is most convenient for you -- just be sure to plug it back in to power. As long as it's powered on and within range of wifi, you can SSH in from your laptop.
  * If the folder-viewing test failed, there are a few steps you can take to debug. (1) Ensure that your Raspberry Pi and laptop are on the same wifi network. (2) Ensure that the wifi network allows devices to see each other -- some guest wifi networks prevent this for security purposes. 
12. The final step is updating all of the Raspberry Pi software to the latest versions.  
  * Through the terminal type: 
```
sudo apt-get update  
sudo apt-get upgrade -y
```
The `update` is like `git fetch` because it checks for differences, but doesn't actually download lots of data. The `upgrage` is like `git pull` because it downloads all of the data you need. This takes a while. :coffee: 

## Google Cloud 
1. Sign up for the free trial of Google Cloud https://cloud.google.com/ 
2. Validate your ability to store files in Google Cloud Storage by doing the quickstart tutorial:  
https://console.cloud.google.com/getting-started?tutorial=storage_quickstart  
3. In your browser, create a project in Google Cloud with the name 
```
dream-assets-project
``` 
where you'll store data. It will take a few minutes before your new project appears in the Console so be patient :coffee: (If you choose a different name, note that there might be a difference between the Project Name and the Project ID).
4. Follow [Google's instructions](https://cloud.google.com/storage/docs/authentication#service_accounts) to create **Service account credentials** in JSON format for your Raspberry Pi. (Google's page includes instructions for many types of authentication, which we don't use in the DREAM Project -- just scroll down to `Service account credentials`.) 
  * Select `Service account key` -- this means that we're putting the key on a device (our Hub) as opposed to giving the key to a human user. 
  * For the `Service account name` enter `dream-rpi-to-cloud-service`.
  * For the `Project role` select `Storage` -> `Storage Admin`. 
  * For the `Project role` select `Big Query` -> `Admin`. 
  * For the `Cloud Storage Role` select `Admin`. 
  * Click on `Furnish a new private key` and select `JSON`.
  * Click on `SAVE`. 
  
Google will automatically download a JSON file (e.g., `DREAM-assets-eeff1d550add.json`) to your laptop with the key for your Raspberry Pi that looks like this:  
```
{
  "type": "service_account",
  "project_id": "dream-assets-project",
  "private_key_id": "ee0a1d0___your_private_key_id_goes_here___26c904d",
  "private_key": "-----BEGIN PRIVATE KEY-----\nMIIEvQIB___your_ private_key_goes_here______ZlhyrAL4S0tPIutaWQ=\n-----END PRIVATE KEY-----\n",
  "client_email": "dream-rpi-to-cloud-service@dream-assets.iam.gserviceaccount.com",
  "client_id": "1122334462563",
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",
  "token_uri": "https://accounts.google.com/o/oauth2/token",
  "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
  "client_x509_cert_url": "https://www.googleapis.com/robot/v1/metadata/x509/dream-rpi-to-cloud-service%40dream-assets.iam.gserviceaccount.com"
}
```

4. Setup up Storage and BigQuery with dummy data

* Go to Storage
* Create a bucket called `dream-assets-bucket`
* Inside the bucket, create a folder called `measurements`
* Download the [dummy data file](https://github.com/DREAMassets-org/DREAMassets/blob/master/dream_dummy_data.csv) and drag it into the `measurements` folder. 
* Next enable the API for BigQuery. First [click here](https://console.cloud.google.com/flows/enableapi?apiid=bigquery) and select your project, `dream-assets-project`.  Google should respond with:
```
The API is enabled
BigQuery API has been enabled.
Next, to use the API you'll need the right credentials.
```
* Click `Go to Credentials`
* Answer `No, I'm not using them` to the question "Are you planning to use this API with App Engine or Compute Engine?"
* Click on `What credentials do I need?`
* Create a new service account. Name it something like `dream-assets-service-account`  
* Create a service account key and choose `JSON` format
* This will automatically download the credential JSON file, which you'll need to copy to the `/secrets/` directory on your Hub -- details provided in the **Streamer** section of this tutorial.  

* Navigate to BigQuery 
* In the left side toolbar under `Resources`, click on your project ID which will be on the top of the list.
_Debug_: If you don't see your project listed, double check that you've selected the project in the `Select a project` drop-down menu on the top of the screen next to `Google Cloud Platform`. 
* In the bottom right menu, click on `CREATE DATASET`.
* Name your dataset something like `dream_assets_dataset` and click on `Create dataset` and wait a few seconds. 
* In the left side toolbar under `Resources` -> `dream-assets-project` click on `dream_assets_dataset` and then click on `CREATE TABLE` in the bottom right box. 
* Under `Source data. Create table from:` select `Google Cloud Storage`. Under `Select file from GCS bucket:` enter something like `dream-assets-bucket/measurements/*.csv`. Be sure to change the file format to `CSV`. 
* Under `Destination table` enter `measurements_table`. 
* Under `Schema`, choose "Edit as text" and insert the following for the schema: 
``` 
hub_id:STRING,tag_id:STRING,temperature:FLOAT,x_accel:FLOAT,y_accel:FLOAT,z_accel:FLOAT,rssi:INTEGER,timestamp:INTEGER 
```
* Under `Advanced options` -> `Write Preference`, choose `Overwrite table`. 
* Click `Create table`. Wait a few seconds for Google to create the table. 

*  In the left side toolbar under `Resources` -> `dream-assets-project` -> `dream_assets_dataset`, click on `measurements_table`
*  Validate that your table is working with this test query: 
```
select count(*) from dream_assets_dataset.measurements_table;
```
This query returns a count of rows in the table you just built -- which should be 2 rows. 

:tada: Your Google Cloud is now all set to receive and process data. 

## Soracom
1. Setup an account with [Soracom](https://soracom.io/). 
2. Add a credit card for payment. 
3. Register your Soracom SIM card 
4. Activate the SIM.

--------------

Congrats! :tada: You've prepared all of your components. You're now ready to get your BLE [**Streamer**](https://github.com/DREAMassets-org/DREAMassets/wiki/Streamer) up and running.








