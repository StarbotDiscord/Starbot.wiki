**Make sure to check out the [General Notes](https://github.com/StarbotDiscord/Starbot/wiki/General-Notes) page before using this guide**

# Installing Dependencies using Homebrew

First, we will install a package manager to help install Python 3. You can install it from [python.org](https://www.python.org/), but I've found that it throws SSL errors. Plus, using a package manager allows for easier updating of Python.

I use [Homebrew](https://brew.sh/), and that's what this tutorial will use, but you're welcome to use a different one. The command below should install Homebrew.

Homebrew will automatically pull all of macOS's headers and libraries for development use. If you don't use Homebrew, you will need to manually install the command line tools or Xcode.

```
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Next, we will install Python 3.

```
$ brew install python3
```

You can now follow [these instructions](https://github.com/StarbotDiscord/Starbot/wiki/Generic-Python-Instructions) to install the rest of the bot