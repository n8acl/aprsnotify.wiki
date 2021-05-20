# Configuration Utility

### Running the Utility

To run the utility, in the directory where you have the scripts files, please run the following command in the terminal or command line:

```bash
python3 an_util.py
```

You will need to then leave this window open to keep the program running while you are making changes. If you close the window, the script will stop and then you will not be able to connect to the application to make changes.

As stated on the front page of the Wiki, when you run the an_util.py, this will start a small webserver for you to connect to in order to make changes to the configurations of the script. 

I would recommend NOT exposing this web server to the outside world. It is an insecure server and only designed to be run behind a secured firewall. I would also recommend NOT leaving it running all the time for the same reason.

If you need to make changes and are not at home, I would recommend setting up a secure way to connect back into your network, preferably by a VPN, to run and make changes.

You have thusly been warned and it is now your responsibiliy to make sure you are running things securely.

## Connecting to the Utility

an_util is a Flask app. Flask is a web framework in Python that basically allows you to run a python application as a web application. Since an_util is now in Flask, you will need a web browser to work with the configuration utility now.

The webserver for an_util runs on port 5001. So if you have this running on a Raspberry Pi for example, you would use the ip address of the Pi and port 5001.

So you will need to enter the ipaddress and port number of 5001 of the server into your web browser like the following:

```bash
http://10.0.0.1:5001
```

From there, it works just like a regular website.

If you need to find the IP Address of the machine you are working on, in Linux, you can type the following command:

```bash
ifconfig
```
and it will display the IP address of your device.

To navigate through any of the menus in the program, just click on the selection you want and then hit enter.

#### 1: Main Menu

When you first connect to the utiltiy from the browser, you are presented with the following screen:

![Screen Shot 2021-05-19 at 20 20 39](https://user-images.githubusercontent.com/40501228/118900755-b80cda80-b8df-11eb-877b-0ac119514397.png)

This is the main menu. From here you can select where to go. Just click on the option you want to configure.

#### 2: Main Program Configuration Settings

After choosing this option, you are presented with the following screen:

![Screen Shot 2021-05-19 at 20 25 22](https://user-images.githubusercontent.com/40501228/118901058-5e58e000-b8e0-11eb-9082-0261e66c7132.png)



Here you can set the following options:

- Units to use - This lets you set whether to use Imperial (inches, feet, miles, Fahrenheit) or Metric (Kilomoters, meters, Celcius)
- Include Weather in Status - This allows you to choose whether or not you want to include a weather report with the packet status. Sometime you may not want to include this.
- Send Postition Data - If you are going to use this program to send position data to the networks, turn this on and send weather data off.
- Send Weather Data - If you are using this to post the weather data from a fixed weather station, turn this on and send position data off.


#### 3: Callsign Tracking List Configuration

After choosing this option, you will be presented with the following menu:

![Screen Shot 2021-05-19 at 20 29 58](https://user-images.githubusercontent.com/40501228/118901344-04a4e580-b8e1-11eb-83cb-4f2494a9fd25.png)

Here you can add and delete from each of the lists as needed. to add just select the add option or delete the delete option and then select the list you want to modify and then enter the list of callsigns you want to add, seperated by commas.

Example: "Add to POS Callsign List the following Callsigns: n8acl-9, n8acl-6, n8acl"

### 4: Configure Social Media Services

After Selecting this option, you will be presented with a menu similar to this one:

![Screen Shot 2021-05-19 at 20 31 23](https://user-images.githubusercontent.com/40501228/118901409-328a2a00-b8e1-11eb-9ae2-2fd34d4b2bef.png)

This is a very long screen, but this is where you will configure all the networks that APRSNotify will send to. All you need to do is enter the information asked for for the services you want to use and click the submit button in the box of that service. 

So for example, if you want to modify the keys for Telegram, you would select Yes, paste the tokens into the approiate fields, decide if you want to use ARPS Messge Notification and/or Map inclusion and click submit.

The options for Mastodon are a little bit different. In order to change the tokens for this service, you need to enter the information asked for in the fields and when you click submit, the program will go out and generate the correct keys for you. ONLY DO THIS IS IF YOU ABSOLUTLY NEED NEW KEYS.

### 5: Configure Various API Keys

When you select this option, you will get a screen similiar to the following:

![Screen Shot 2021-05-19 at 20 33 46](https://user-images.githubusercontent.com/40501228/118901541-8b59c280-b8e1-11eb-95e8-b99cd602ab5d.png)

Here is where you can paste your APRS.Fi API key and your OpenWeatherMap API Key. Click submit under the appropriate category to store the keys.

### Ending the program

At any time, if you hit CTRL-C in the terminal window you left open, you can exit the program.