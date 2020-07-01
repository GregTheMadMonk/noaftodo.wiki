> * [Home page](https://github.com/GregTheMadMonk/noaftodo/wiki)
> * **Manual**
>   * [Building/installing](#buildinginstalling)
>     * [AUR](#aur)
>     * [Building](#building)
>     * [Dependencies](#dependencies)
>     * [Build flags](#build-flags)
>   * [First launch](#first-launch)
>   * [Basic commands and default binds](#basic-commands-and-default-binds)
>   * [NOAFtodo command interpreter](#noaftodo-command-interpreter)
>   * [Configuring](#configuring)

# NOAFtodo manual
## Building/installing
### AUR
If you are an Arch/Arch derivative user, you're lucky. NOAFtodo is available in AUR as **noaftodo-git** (`yay -S noaftodo-git` is your friend. Or any AUR helper of your choice). Cool!

### Building
If not/you just want to build it yourself/maybe, even contribute, run GNU make: 
```shell
$ make   # on most systems
$ gmake  # on Solaris 11
```

`sudo make install` also should put **noaftodo** binary to **/usr/bin**.
### Dependencies

* **ncurses** (on an Arch-based system: `sudo pacman -S ncurses`, on a Debian-based system: `sudo apt install libncurses5-dev`)
* (optional) **libnotify** (`libnotify` and `libnotify-bin` on Arch and Debian based distributions respectively) and a notification daemon of your choice: provides notification support `notify-send` command used in default config

### Build flags

Specify build flags as `FLAG_NAME=1` before `make`.
* `NO_MQUEUE` - compile with a primitive replacement to message queues from mqueue.h, in case you don't have one on your system, or don't want to use it
* `NO_ROOT_CHECK` - disable checking EUID for root privileges. Can be achieved by setting **allow_root** to **true** in config, but on some platforms (like Haiku) better remove this feature at all
* `DEBUG` - just tuns on -g3 flag
## First launch
Hey, you've got this far! Time to launch NOAFtodo for the first time.

Upon first launch, if not told otherwise, NOAFtodo creates two files:
* default list **.noaftodo-list** in **$HOME**
* default config (see [noaftodo.conf.template](https://github.com/GregTheMadMonk/noaftodo/blob/master/noaftodo.conf.template)) **noaftodo.conf** in **$XDG_CONFIG_HOME** or, if it's not specified, **$HOME**

If **$HOME** and **$XDG_CONFIG_HOME** are not specified too, both files are going to be created in current directory.
## Basic commands and default binds
## NOAFtodo command interpreter
## Configuring