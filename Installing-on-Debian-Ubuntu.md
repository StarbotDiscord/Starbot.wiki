# Notes:
1. Don't copy the `$ ` prefix for shell commands. They're used to indicate that the code is a command.
2. This tutorial assumes you have basic knowledge of the shell.
3. You should be using at least either Debian 9 (Stretch) or Ubuntu 16.04 (Xenial). Newer versions should work fine too.

4. To check what version of Debian you have, use the following command:

```
$ cat /etc/debian_version
```

5. To check what version of Ubuntu you have, use the following command:

```
$ lsb_release -a
```

***

### Installing Dependencies

First, you're going to need to install the packages needed by Starbot and its dependencies.

```
$ apt-get install python3 python3-pip git build-essential linux-headers-$(uname -r)
```

You can now follow [these instructions](https://github.com/StarbotDiscord/Starbot/wiki/Generic-Python-Instructions) to install the rest of the bot