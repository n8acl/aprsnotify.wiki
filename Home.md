Welcome to APRSNotify - a python based bot script designed to send parsed APRS packet data to Various Social Networks.

This Wiki is designed as a user guide for the end users of the software.

### Quick Navigation

About APRSNotify
Installation/Setup
Obtaining API Keys
Configuration Utility Guide

### Supported Social Networks
- Twitter
- Telegram
- Mastodon

### Notes about Version 4.0
There are a few changes in Version 4.0 that you should be aware of.

First, we have moved away from text files to store configuration data in and are now using an SQLite3 database. This will help with data integrity problems and make updates easier.

Next, the interactive bot for Telegram has been removed. This was done for 2 reasons:
1. With the move to the new database, it will require alot of work to update.
2. I realized that the Interactive part of the bot is really a project to itself and am going to develop it more at a later time. It just didn't fit with this project.

I also added the ability to parse Weather Station data to the script. This will put any Weather data on the Social Media sites.

I have added the ability to post to a bot account on Mastodon. Mastodon is a decentralized social media platform, very similiar to Twitter, but without the ads and oversight and censorship of Twitter.

### Contact Me
If you have questions, please feel free to reach out to me. You can reach me in one of the following ways:

- Twitter: @n8acl
- Telegram: @ravendos
- Mastodon: @n8acl@mastodon.radio
- E-mail: n8acl@protonmail.com

If you reach out to me and have an error, please include what error you are getting and what you were doing. I may also ask you to send me certain files to look at. Otherwise just reach out to me :).
