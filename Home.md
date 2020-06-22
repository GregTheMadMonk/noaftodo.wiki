Welcome to the NOAFtodo wiki!
> * **Home page**
>   * [Project roadmap](#project-roadmap)
>     * [Future roadmap](#future-roadmap)
>       * [1.3.6](#136)
>       * [1.4.0](#140)
>       * [1.4.1](#141)
>       * [1.4.x](#14x)
>       * [1.5.0](#150)
>     * [Past roadmap](#past-roadmap)
>       * [1.3.5](#135)

# Project roadmap
## Future roadmap
Future roadmap is a very approximate view on the upcoming features and is always a subject to change. **X.Y.0** milestones, though, are pretty solid, as their role is to change something in config in one commit.
### 1.3.6
- [x] Allow multi-line commands in config
- [x] Make some cvars ignored by workspace (`show_*` interfere with `filter`)
- [x] Allow to put more than one command in aliases
- [x] Free **noaftodo_daemon.cpp** and **noaftodo.cpp** from cvars
- [ ] Proper work on animation (basically, improve or rework multistr_c)
### 1.4.0
- [ ] Rewrite command parser
- [ ] Make `setmeta` actually set meta, for what it does now create `addmeta` command
- [ ] Replace all setter commands with cvar operations: `:set`, `:toggle` (will completely get rid of `:g`, `:list`, `:vtoggle`, `:lrename`, some others maybe)
- [ ] Better cvar naming
- [ ] Get rid of as many hardcoded bindings as possible
### 1.4.1
- [ ] Add command return values
### 1.4.x
- [ ] Custom "upcoming" notification times
- [ ] "Sort by" in normal and listview modes
### 1.5.0
- [ ] Arithmetic operations in command line
- [ ] Conditionals
## Past roadmap
### 1.3.5
- [x] Disabled starting as root by default
- [x] Added "multistr" variables
- [x] Added basic user interface animation functionality
- [x] Replaced all (or as many as possible) cvars in **noaftodo_cui.h** with actual variables and wrappers