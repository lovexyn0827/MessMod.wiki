# Welcome to the MessMod wiki!

![](media/MessMod.png)

MessMod is a Minecraft mod that contains many features ranging from world 
manipulation and information providing to bug fixes and so on, allowing 
you to take more control of the game, see more information, and do some 
work easier.

Just like what the name says, the Mod contains functions in many fields, therefore the mod seems to be messy, even the style of the source code is messy.

In other languages:

[简体中文](Home_zh_cn.md)

## Highlights

- More accurate hitboxes than ones on the vanilla client.
- Tool items which makes using `/tick` more convenient.
- Real-time display of entity information.
- Controlling the game at the level of the source code.
- Multifunctional accessing paths.
- 8 easy-to-use renderers (see below).
- Exporting given areas as a new save.
- Undo / Redoing changes to blocks with `Ctrl + Z` and `Ctrl + Y`.
- Chunk grid generation.
- And more...

## Requirements

- Fabric Loader 0.8.0+. 
- The fabric-carpet by gnembon. (Strongly recommended, but not necessary) 
- Minecraft 1.16.4/1.16.5/1.17.1/1.18.2
- Everything the Minecraft requires. 

## Requirements

- Fabric Loader 0.7.4+. 
- The fabric-carpet by gnembon. (Strongly recommended, but not necessary) 
- Minecraft 1.16.4 or 1.16.5. 
- Everything Minecraft 1.16.x requires. 

## Features

#### [Commands](Commands.md)

#### [Options](Options.md)

#### [Renders](Renderers.md)

#### [Accessing Path](Accessing-Path.md)

#### [Misc](Misc.md)

## Demos & Tutorials

#### [Record some information about an entity and save it](Entity-Logger-Demo.md)<font color=#FF0000>**[WIP]**</font>

#### [Test an ender pearl cannon easier](Pearl-Cannon-Testing.md)<font color=#FF0000>**[WIP]**</font>

## Notice

- The mod is still in development, some feature is not available or buggy, please tell me if you find something working not properly. 
- Dedicated servers are not supported well currently and there are many unsolved bugs related to the connection between the server and the client, so only use the mod in single-player mode or the host client of a LAN server. 
- Some commands like /explode ~ ~ ~ 2147483647 true can freeze the server, be careful.
- The mod is not intended to be used in survival saves, as it may break vanilla mechanisms or enable the players to cheat accidentally, especially when some options are modified. To ensure this, option `hideSurvivalSaves` could be enabled.

## About

Initially, I started this mod in Feb 2021 to do some researches on the motion of entities, thus the HUDs, bounding box renderer, tool items and command `/entityfield` was the earliest features of this mod. Later, more features were introduced gradually if they were needed.

After April 2022, I speeded up the development of the mod, much more features were added while many previously added ones was completely refactored. By 2023/08/20, 28 commands, 68 options (or rules) and 9 renderers had been available.