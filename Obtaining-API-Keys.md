# Obtaining your API Keys

Even though this script does alot, there are alot of other webservices and networks that it needs to interact with and that is where these API or Advanced Programmer Interface Keys come in. An API is a service provided to allow users to programatically interact with the fore mentioned webservice.

While gathering your keys, make sure to copy them to a safe place where you can find them. You will need them for the script and some of these services can take a few days to approve your access. So please make sure to work through this and get all the keys you need saved some place before you start. 

This part of the installation process, especially for a new user, takes the longest and is the most frustrating. If you already have some keys for each of these, you can use those if you choose to, to make things quicker.

##### APRS.fi API Key
* First and foremost, you will need an [APRS.fi](https://aprs.fi) account. On your account page is the API key you will need. Without this, nothing else will work and there is no point to the script :).
    - NOTE: There is a limit to this API. You can use 20 callsigns to find the positions/Weather of and 10 to pull messages for. Please also make sure to keep the amount of calls to a minimum. I recommend no more often than every 10 minutes. That is 6 calls an hour at max.

##### OpenWeatherMap API Key
* Next you will need a key from [OpenWeatherMap](https://openweathermap.org/api) to pull the current weather conditions for the location of the position packet. 
* If you are not going to include current weather conditions in the position status message, you do not need this key. However, if you want to include this, you will need this key.
  - NOTE: This is a free account, but you are limited to 60 calls per minute and 1000 calls per day.

##### Twitter

If you are using Twitter, you are more than welcome to use your main account, however, I would recommend creating a seperate bot account for your APRS bot, like I did with [@n8acl_aprs](https://twitter.com/n8acl_aprs). That way anyone who wants to can follow you there and you don't have to clog up your main Twitter account.

* If you plan on using Twitter:
    - You will need to create a new app and get a consumer key, consumer secret, access token and access secret for the account you are wanting to post to. You can get those keys from the Twitter development site. Here is a walk through how: [Generate Twitter API Keys](https://www.slickremix.com/docs/how-to-get-api-keys-and-tokens-for-twitter/)

##### Telegram

If using Telegram, note that any bot you have will work. For example, if you have a bot that you already use for your home automations, you could use that bot for this as well. I created a seperate bot from my home automation bot for APRS/Ham Radio use, but I could have just as easily used my home automation bot.

* If you plan on using Telegram:
    - You will need to first either create a Telegram bot or use an existing one you own. If this is your first bot, you can use the [steps here](https://core.telegram.org/bots#6-botfather) and talk to @BotFather to create your bot. You will need the bot token for the bot you are using/creating and this can also be obtained from talking to @BotFather.
    - You will also need your chatid. This can be obtained once your bot is up and running by sending a message to your bot and using the Telegram API by going to this url: [https://api.telegram.org/bot'API-access-token'/getUpdates?offset=0](https://api.telegram.org/bot<API-access-token>/getUpdates?offset=0) replacing 'API-access-token' with your bot access token you obtained in the previous step. You will see some json and you will be able to find your ID there in the From stanza.
    - Note that Influx DB provides some examples of what to look for in the above 2 steps. You can go to their page by [clicking here](https://docs.influxdata.com/kapacitor/v1.5/event_handlers/telegram/).
    - NOTE: Telegram is required for APRS message notification to work.
* Multiple people can use the same bot keys for a club channel to share the information from each of their respective scripts. This would be the best way for clubs to share APRS data from members who want to participate.

##### Mastodon

* If you plan on using Mastodon:
    - You will need to create the bot acccount first and get it approved, if the instance you are using requires approval. This must be done first before being able to obtain API keys.
    - There are many instances out there to use with Mastodon, so you will need to find one that works for you. There is a well known instance that was setup just for bots called [botsin.space](https://botsin.space). This is where I have my APRSNotify bot, but you can choose any you like. 
    - Make sure you have the username, password and the instance URL where you have the bot at handy. You will need these for the configuration scripts. The nice thing about the Mastodon API wrapper is it will generate and store the keys programatically for you. All you need is to enter your login information when asked by the script. 
    - The username and password is NEVER stored, just the API keys.
        - NOTE: I would recommend setting up a bot instead of using your main account for this. If something goes horribly wrong and the admin of the instance bans/locks your account, you will be out a Mastodon account till it's unlocked or un banned. If something happens to the bot account, it can be blocked and you will not loose your main account.


##### Discord Webhook

* If you plan on using Discord, you either need to have and existing server, or spin a new one up for use of you and your family and friends. These steps assume you already have a server ready to go.
* The webhook is how Discord will accept data from the script.
  - Create a new text channel for the bot (I called mine #aprs).
  - Go to the settings of your server and click on integrations (right click the server icon and go to server settings and then integrations).
  - In the middle of the screen should be a button that says "Create Webhook". Click that.
  - Give it a name (I used APRS_Bot for mine) and select the new text channel you just created, or use an existing channel if you like.
  - Click the "Copy Webhook URL" button at the bottom of the window. Paste this either directly into the field in an_util, or paste this somewhere to not loose it (if you do you can come back later after creation and click the Copy button again).
* Ham Radio Server Owners: You can create an APRS channel and have either multiple webhooks (one for each person... This probably the bet option so that yuou can turn off someone's access if needed) or use the same webhook for everyone.