# Summary

_Build a maze of towers to protect yourself from enemy units and send units yourself also to try to pass through their maze and steal their lives, last one standing with more than 0 lives wins._

Maze Wars is a game inspired by the WarCraft/StarCraft MOD named Line Tower Wars (LTW). It's a PvP TD in it's basics.

The Game consist in a *Map* with up to 6 Players, each Player has *Line* which is where the towers can be placed to defend
from the enemy units. A Line is divided in 3 parts: a small top layer where the enemy units are summoned, a big middle area
where towers can be placed and a small bottom layer where if unit reach it will steal a live from the Line Player and give it
to the owner of the Unit.

When players summon *Units*, those appear randomly on the top area of the line immediately to the right of the Player
(the last Player sends to the first Player) and will traverse the Player line until they die or reach the end of the line.
If they reach the end of the line then the unit will go to the next Player to the right of the current Player.

Players can place *Towers* on their own lines to create a maze that the units will have to traverse making it harder
for the units to reach the end of the line before dying.

Units and Towers can be updated to unlock new abilities and become stronger.

# Core

## Design Pillars

* 2D Game
* Player vs Player (PvP)
* Build a Maze
* Send Units

## Game loops

* Join Game (Custom Lobby or Global Lobby), Play Game, Rewards
* Join Ranked Games, Play Game, Rewards + MMR
* Guilds, participate in Guild events, get rewards
* [TBD] Daily tasks

## Player motivation and progression

**NOTE**: Find a way to reward the user after a Game, Ranked games is MMR but others should also give something.

* MMR when playing Ranked
* [TBD] Unit progression on use as reward of games. Unit talents.
* [TBD] Tower progression.
* [TBD] XP to lvl up and use on a base talent tree
* [TBD] Chests that could give Runes you would use to improve specific things. Maximum X Runes could be selected to use

# Features

* Lobby
  * [Play Game](https://github.com/xescugc/maze-wars/wiki/Features-%7C-Lobby-Play-%7C-Game)
  * [WIP] Ranked Game
  * [WIP] Create/Join Custom Lobby
  * [TBD] Campaign (PvE)

* Game
  * [HUD](https://github.com/xescugc/maze-wars/wiki/Features-%7C-Game-%7C-HUD)
  * [Lives](https://github.com/xescugc/maze-wars/wiki/Features-%7C-Game-%7C-Lives)
  * [Gold and Income](https://github.com/xescugc/maze-wars/wiki/Features-%7C-Game-%7C-Gold-and-Income)
  * [Send Units](https://github.com/xescugc/maze-wars/wiki/Features-%7C-Game-%7C-Send-Units)
  * [Place Towers](https://github.com/xescugc/maze-wars/wiki/Features-%7C-Game-%7C-Place-Towers)
  * [Update Units](https://github.com/xescugc/maze-wars/wiki/Features-%7C-Game-%7C-Update-Units)
  * [Update Towers](https://github.com/xescugc/maze-wars/wiki/Features-%7C-Game-%7C-Update-Towers)
  * [Players Stats](https://github.com/xescugc/maze-wars/wiki/Features-%7C-Game-%7C-Players-Stats)
  * [TBD] Player Settings

* [TBD] Guilds
  * [TBD] [Guild Wars (PvP)](https://github.com/xescugc/maze-wars/wiki/Guilds-%7C-Guild-Wars-PvP)
  * [TBD] [Guild Bosses (PvE)](https://github.com/xescugc/maze-wars/wiki/Guilds-%7C-Guild-Bosses-PvE)

* [TBD] [Rewards](https://github.com/xescugc/maze-wars/wiki/Features-%7C-Rewards)
* [TBD] [Runes](https://github.com/xescugc/maze-wars/wiki/Features-%7C-Runes)
* [TBD] [Daily Tasks](https://github.com/xescugc/maze-wars/wiki/Features-%7C-Daily-Tasks)
* [TBD] User settings

# Content
