> * [Home page](https://github.com/GregTheMadMonk/noaftodo/wiki)
> * **Manual**
>   * [Building/installing](#buildinginstalling)
>     * [AUR](#aur)
>     * [Building](#building)
>     * [Dependencies](#dependencies)
>     * [Build flags](#build-flags)
>   * [First launch, basics](#first-launch-basics)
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
## First launch, basics
Hey, you've got this far! Time to launch NOAFtodo for the first time.

Upon first launch, if not told otherwise, NOAFtodo creates two files:
* default list **.noaftodo-list** in **$HOME**
* default config (see [noaftodo.conf.template](https://github.com/GregTheMadMonk/noaftodo/blob/master/noaftodo.conf.template)) **noaftodo.conf** in **$XDG_CONFIG_HOME** or, if it's not specified, **$HOME**

If **$HOME** and **$XDG_CONFIG_HOME** are not specified too, both files are going to be created in current directory.

You are greeted with an almost empty terminal window: only title and status bars. Status bar displays something like
```
Welcome to NOAFtodo! | NORMAL | All lists | UVCFN_
```
First one is just a welcome message.
Some commands can put their output there too.

The second field displays current mode. There are 5 modes:
* **NORMAL** - default mode - view list and navigate through it
* **LISTVIEW** - activated by default with **L** (capital 'L', Shift+L) -  NOAFtodo supports assigning tasks to multiple lists (called **"tags"** internally). In this mode you can view and switch between them as in a regular list
* **DETAILS** - activated by default with **ENTER** - displays selected entry information in a box. It looks pretty. Scroll text with left and right arrow keys (yeah, very intuitive, I know).
* **COMMAND** - activated by default with **:** - command mode, where magic happens. Basically the same thing as in most terminal applications when you press **:**
* **HELP** - activated by default with **?** - remember DETAILS box? I copy-pasted it and made it show help message. Same message could be seen by running `noaftodo -h`. Scrolling with left/right arrow keys, as in DETAILS

Then goes the list (see LISTVIEW descriptsion) number and name. By default, program shows entries from all lists, that's why it says what it says.

Finally, the filters. Besides tags, entries can displayed/hidden based on 5 attributes:
* **U** (default switch key -, yes, you've guessed it, **U**) - entries that don't fall into any of the following categories
* **V** (default switch key - **V**) - completed entries
* **C** (default switch key - **C**) - upcoming entries (the ones that have 24 hours or less left until their due)
* **F** (... **F**) - failed entries (due now or in the past)
* **N** (... **N**) - "nodue" entries. Don't have a due, therefore, can't be upcoming or failed

The last attribute (**0**, default switch key - **(** = Shift+0) shows/hides from LISTVIEW lists that don't have visible entries.

The attributes that are filtered-out are shown with **_** (as you can see, by default all entries are shown, but empty lists or list that don't have visible entries are filtered out).

You can also filter tasks (and lists in LISTVIEW) by their names/descriptions using regular expressions. Default key for this is **/**. If regex filter is not empty, it will be displayed in filter section. For example,
```
NORMAL | All lists | UVCFN_ [e abc] [l def]
```
On a non-empty list, status will also by default show the selected entry ID, last entry ID, and percentage of entries that are cpmpleted:
```
NORMAL | All lists | UVCFN_ | 0/10 | 10%
```
means that you are seeing entries that match **abc** pattern and lists that match **def** pattern.
## Basic commands and default binds
It's time to add your first entry. Press **A**. You will be moved to command mode: status bar will disappear, replaced by a command prompt:
```
:a 
```
`:a` is a command for adding entries. Its syntax:
```
:a <due> <title> <description>[ <id>]
```
`<id>` is optional, it is used to replace existing entries instead of adding new ones.
`<title>` and `<description>` are self-explanatory. If fields contain spaces or semicolons, you should put them in quotes or put a **\** before every space or semicolon.
`<due>` is where it gets interesting.
## NOAFtodo command interpreter
## Configuring