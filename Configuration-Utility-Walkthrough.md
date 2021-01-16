# Configuration Utility

With the move to a database versus using text files to store configuration data, I needed a way to allow the users to interact with the database to be able to make configuration changes as needed. Hence an_util was born.

### Running the Utility

To run the utility, in the directory where you have the scripts files, please run the following command:

```bash
python3 an_util.py
```

## Working in the Script

One the first run of the utility, it ran through the initial setup to set the base of the program. Every run after that will allow you access to the database.

Once the scipt is run, the following main menu will show on the screen:

```bash
################################################
# APRSNotify Configuration Utility
################################################


Main Menu
---------------------------
1: Work with Social Media API Keys
2: Update Other API Keys
3: Work with Callsign Lists
4: Change configuration settings
5: Exit Utility
Please Enter Selection:
```

To navigate through any of the menus in the program, just type in the number of the selection you want and then hit enter.

#### 1: Work with Social Media API Keys

After selecting this option you will be presented with the following menu:

```bash
################################################
# APRSNotify Configuration Utility
################################################


Social Media API Keys Configuration Menu
---------------------------
1: Twitter API Keys
2: Telegram API Keys
3: Mastodon API Keys
4: Return to Main Menu
Please Enter Selection:
```

Each menu allows you to manipulate the keys to enter new ones, based on the service. The only one that is different is Mastodon, where you are able to regenerate the keys right from the program, but only if needed.

When you select a service, it will display the current keys and present you with options on changing them. For example, here is Twitter:

```bash
################################################
# APRSNotify Configuration Utility
################################################


Twitter API Keys Configuration Menu
---------------------------


Current Keys
---------------------------
Consumer Key: Your Consumer Key here
Consumer Secret: Your Consumer Secret Here
Access Token: Your Access Token Here
Access Secret: Your Access Secret here


1: Update Consumer Key
2: Update Consumer Secret
3: Update Access Token
4: Update Access Secret
5: Return to Main Menu
Please Enter Selection: 

```

When choosing each of the update selections, the key is presented again and a prompt to paste the new key in is there as well. Paste in the new key and hit enter and it will store it in the database.

#### 2: Update other API Keys

After choosing this option, you are presented with the following menu:

```bash
################################################
# APRSNotify Configuration Utility
################################################


API Keys Configuration Menu
---------------------------


Current Keys
---------------------------
APRSFI API Key: Your APRS.fi key here
OpenWeatherMap API Key: Your OpenWeatherMap Key Here


1: Update APRS.fi Key
2: Update Openweathermap API Key
3: Return to Main Menu
Please Enter Selection:
```

As with the social media API keys, these options will also update the keys just like the Social Media Keys update the key. 


#### 3: Work with Callsign Lists

After choosing this option, you will be presented with the following menu:

```bash
################################################
# APRSNotify Configuration Utility
################################################


POS/MSG Callsign List Configuration Menu
---------------------------
POS = Position Tracking
MSG = Message Tracking
WX = Weather Station Tracking


POS Callsigns: N8ACL-9, N8ACL-5
MSG Callsigns: N8ACL-9
WX Callsigns: N8ACL


1: Add POS Callsign to list
2: Delete POS Callsign from list
3: Add MSG Callsign to list
4: Delete MSG Callsign from list
5: Add WX Callsign to list
6: Delete WX Callsign from list
7: Return to Main Menu
Please Enter Selection: 
 
```
Again, here you can add and delete from each of the lists as needed.

### 4: Change Configuration Settings

This menu works a little differently than the other menus above. When choosing this option, you are presented with the following menu:

(Yes there are options missing, but this will be explained shortly)

```bash
################################################
# APRSNotify Configuration Utility
################################################


APRSNotify Configuration Menu
---------------------------
1: Toggle Send to All Social Media (Turn On/Off) | Currently: ON
5: Toggle Units To Use (Imperial/Metric) | Currently: IMPERIAL
6: Toggle APRS Message Notification (Turn On/Off) | Currently: ON
7: Toggle Include Map Image to Telegram (Turn On/Off) | Currently: ON
8: Toggle Include Weather in Status (Turn On/Off) | Currently: ON
9: Toggle send position data (Turn On/Off) | Currently: ON
10: Toggle send Weather Data (Turn On/Off) | Currently: OFF
11: Return to Main Menu
Please Enter Selection: 
```

The options in this menu act as toggle switches. So when you enter the menu number of what you want to change and hit enter, it will toggle the option from on to off or whatever. The menu will refresh and show the new option setting.

Remember how it was pointed out that some menu items are missing? They are actually hidden. If you have "Send to all" turned on, the switches for turning on or off the individual services are hidden. If you toggle "Send to all" Off, they will appear as below:

```bash
################################################
# APRSNotify Configuration Utility
################################################


APRSNotify Configuration Menu
---------------------------
1: Toggle Send to All Social Media (Turn On/Off) | Currently: OFF
2: Toggle Send to Twitter (Turn On/Off) | Currently: OFF
3: Toggle Send to Telegram (Turn On/Off) | Currently: OFF
4: Toggle Send to Mastodon (Turn On/Off) | Currently: OFF
5: Toggle Units To Use (Imperial/Metric) | Currently: IMPERIAL
6: Toggle APRS Message Notification (Turn On/Off) | Currently: ON
7: Toggle Include Map Image to Telegram (Turn On/Off) | Currently: ON
8: Toggle Include Weather in Status (Turn On/Off) | Currently: ON
9: Toggle send position data (Turn On/Off) | Currently: ON
10: Toggle send Weather Data (Turn On/Off) | Currently: OFF
11: Return to Main Menu
Please Enter Selection: 
```

When toggling any of the individual services it, the system will check to see if you have keys already set for the services, and if they were not previously configured, ask you to configure them. By the same token, if you toggle "Send to all" from off to on, it will check to see if you have keys set for all the services and if not, ask you to configure them.

At any time, if you hit CTRL-C you can exit the program if you accidently hit the wrong option. Nothing will be stored or overwritten.