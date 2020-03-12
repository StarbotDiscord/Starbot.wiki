**Make sure to check out the [General Notes](https://github.com/StarbotDiscord/Starbot/wiki/General-Notes) page before using this guide**

# Notes:
1. Shells alternative to `bash` might not work with `virtualenv`. If you haven't knowingly changed from `bash`, you're *probably* fine. You could try running `echo $0` to check.

# Instructions:

Ensure your Python version is between 3.6 and 3.8, as these are the versions supported by the bot. If not, you will need to install a supported version.
```
python3 --version
```

Install `virtualenv` to allow Starbot to not interfere with other bot's dependencies. If you're running Corpbot on the same machine, they use different copies of Discord.py and will conflict without this.
```
$ pip3 install virtualenv
```
Test that `virtualenv` is installed.
```
$ virtualenv --version
```
Checkout Starbot from git for the latest stable copy
```
$ git clone https://github.com/StarbotDiscord/Starbot.git
```
Create the virtual environment for Starbot. This will make it have it's own copy of Python and the libraries used with it. We're using `--no-site-packages` to not include already installed Python packages. This is handy if you have Corpbot installed already.
```
$ cd Starbot
$ virtualenv env --no-site-packages
```
Activate the virtual environment using `source`, which includes all the variables and commands needed. This only affects the current shell session, any new ones won't be using this environment.
```
$ source env/bin/activate
```
Install Starbot dependencies
```
$ pip3 install discord.py pluginbase psutil pyspeedtest
```
You should grab a token for your bot [here](https://discordapp.com/developers/applications/me) by making a new application, creating a new bot user, and copying the token. An easy way to apply the token to Starbot is below.
```
$ echo MY_TOKEN_HERE > token.txt
```
You're ready to run the bot now!
```
$ ./run.sh
```
You can invite the bot to it's first server using this URL, replacing the `CLIENT_ID_HERE` with the client ID found in the bot's application page.

https://discordapp.com/oauth2/authorize?client_id=CLIENT_ID_HERE&scope=bot&permissions=8