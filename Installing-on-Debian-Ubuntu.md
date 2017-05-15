> **These instructions only work on Debian Testing or higher at the moment. Debian Stable doesn't have Python 3.5. For Ubuntu, use 16.04 (Xenial) or higher.**

This tutorial assumes you have sudo access and basic knowledge of the terminal.

***

### Installing Dependencies

First, you're going to need to install the packages needed by Starbot and its dependencies.

`apt-get install python3 python3-pip git build-essential linux-headers-$(uname -r)`

After all of the above is installed, a second round of dependencies is required.

`pip install discord.py pluginbase psutil pyparsing pyspeedtest tqdm`

### Obtaining the code

If you want the stable release of the bot, the following command will do nicely.

`git clone https://github.com/1byte2bytes/Starbot.git -b stable`

Or, if your feeling adventurous, you could install unstable. Master is only recommended if you hate having a working database ever.

`git clone https://github.com/1byte2bytes/Starbot.git -b unstable`

### Running Starbot

Go and grab a token from the [Discord Developers page](https://discordapp.com/developers/applications/me) and paste it into a folder called token.txt in the bot's folder. Make sure the new application has a bot user attached.

After doing that, you're good to go. Run `./run.sh` and watch it load!

To get the bot to join your first server, copy the link below and replace the client ID with the one for your bot. You can find this on the bot's Discord Developers page. After it joins its first server, you can use the `!invite` command to create the invite link for you.

https://discordapp.com/oauth2/authorize?client_id=286651597423902720&scope=bot&permissions=8