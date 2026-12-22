![SuperTux Title Image](images/supertux_title.png)

SuperTux is a side-scrolling 2D platformer featuring Tux, the Linux mascot. Over the course of the game,
Tux will have to make his way through many different levels, worlds and climates in order to reach and
rescue his beloved Penny, who was captured by the evil Nolok.

This document should help players to understand the features of the game at a user level - How to play,
not how it works.

See the [old wiki's user manual](https://web.archive.org/web/20221128160946/http://supertux.lethargik.org/wiki/User_Manual) to see the (now outdated)
source of some of this information.

# Contents
  1. [Getting Started](#getting-started)
  2. [Gameplay](#gameplay)
  3. [Addons](#addons)

---

## Getting Started

 - Download a copy of the game [here](https://supertux.org/download.html)
 - Start it up, after installing it
 - Use the up/down arrow keys or the mouse to select **Start Game** at the main menu
 - Press <kbd>Space</kbd> or <kbd>Enter</kbd>, or left click with the mouse
 
After this, the intro cutscene should begin. Watch it, and then continue onto the section labelled
[Gameplay](#gameplay) in this document.

## Gameplay

Oh no! Nolok has captured Tux's girlfriend, Penny. It is now your responsibility to control Tux, avoid enemies, and save Penny.

In order to do this, you need to understand how to play the game. This section of the Manual should help you with that.

> [!IMPORTANT]
> It is not currently possible to save Penny, since the game is not complete!

### Worldmaps

![Worldmap Image](images/icy_island_0_6_2.png)

A worldmap (or world) is an environment, containing a collection of levels which Tux must complete.
Levels appear as dots connected by paths. Tux must go through several worlds to find and rescue Penny.

Currently, there are two [worlds](Worlds) availible in Story Mode. More worlds are being developed,
and when completed, they will be featured in later releases of the game.

Some other worldmaps which you can play (not part of Story Mode) are:

 - The Bonus Islands
 - The Halloween Island
 - The Christmas Island

To play these worldmaps, go to the main menu and select **Contrib Levels**.

There are also worldmaps availible as addons. Please see the section labeled
[Addons](#addons) below for more information.

### Controls

Control |	Default mapping |	Description
--------|-----------------|--------------------
Left    |	Cursor Left     |	Makes Tux walk left
Right   | Cursor Right    | Makes Tux walk right
Up 	    | Cursor Up       |	Enter doors or activate switches
Down    |	Cursor Down     |	Duck
Jump    | Spacebar        |	Makes Tux jump; hold down longer to jump higher
Action  |	Left Control    |	Varies; actions are explained [here](Actions)
Pocket  | Left Shift      | Triggers the Item Pocket

The <kbd>P</kbd> and <kbd>Escape</kbd> keys can be used to pause the game.

To change the controls, go to Options > Setup Keyboard.
Select the control you wish to change, and click the key you wish to assign it to.

### Levels

![Level Image](images/Screenshot_Via-Nostalgica.png)

A level is an area of a worldmap which Tux must traverse.
To "win" in a level, Tux must pass through a finish area, often marked by a set of poles.

Levels are filled with badguys, out to stop Tux's progress, and bonus blocks, which provide a way for Tux to collect coins
and powerups. They are also filled with puzzles, difficult jumps, coins to collect and other objects which Tux can interact
with.

Unfortunately, it's not as simple as just running and jumping freely through levels:

### Getting Hurt

Tux can get hurt in a number of ways:

 - Walking into badguys
 - Being crushed by moving objects
 - Being hit by thrown objects/projectiles
 - Falling into spikes or into lava
 - Falling down a pit with no bottom
 
Usually, this will cause Tux to lose a powerup. If he has a fire, ice, air or earth powerup, he will lose that powerup. If he is
only Big Tux, he will shrink. Some things will make Tux die instantly, like falling down an endless pit. Powerups won't
help you here.

**If Tux is small, hurting him will make Tux die!**
 
When Tux dies, it will cause him to return to the start of the level (unless he has reached a checkpoint, please see below)

But don't worry, Tux can find items in the levels to help him overcome these adversaries:

---

### Special Objects

Throughout a level, several special objects like trampolines, doors and switches which Tux can interact with can be found.
The most common object is the item boxes which contains valuable items, such as coins and powerups.

For more details on objects, please see [Objects](Objects).

### Powerups

Powerups can be found in bonus blocks and on the ground. If you already have an egg, hitting a bonus block containing a powerup
will give you one of four special powerups. If you are only Small Tux, hitting a bonus block with a powerup will only release an egg,
which you have to get before it rolls away. The egg will also give Tux a few special abilities. See the table below for every action
Tux can do.

| Action     | How to do it                                                                                                          | Powerup Needed | Explanation                                     |
|------------|-----------------------------------------------------------------------------------------------------------------------|----------------|-------------------------------------------------|
| Walk       | Press and hold <kbd>LEFT</kbd> or <kbd>RIGHT</kbd>                                                                    | None           | Walk around                                     |
| Run        | If walking for long enough, Tux will automatically start running                                                      | None           | Walk faster and jump a tile higher              |
| Jump       | Press the <kbd>JUMP</kbd> key. If held down, Tux will jump higher                                                     | None           | Reach higher ground or kill some enemies        |
| Swim       | Press <kbd>LEFT</kbd>, <kbd>RIGHT</kbd>, <kbd>UP</kbd> or <kbd>DOWN</kbd> while in water                              | None           | Move in bodies of water                         |
| Swimjump   | Press and hold <kbd>JUMP</kbd> while swimming                                                                         | None           | Swim faster                                     |
| Climb      | Press <kbd>UP</kbd> while near a climbable area (e.g., a ladder) and use arrow keys to move around                    | None           | Get to higher areas                             |
| Slide      | While walking, press and hold the <kbd>DOWN</kbd> key to start sliding                                                | None           | Get down hills faster                           |
| Slide Jump | While sliding, press the <kbd>JUMP</kbd> key                                                                          | None           | Get over large obstacles on hills               |
| Walljump   | Jump at a walljump-able wall, and walk in the direction of the wall. You can then jump off of it                      | None           | Get to a higher area where walls are present    |
| Duck       | Press and hold the <kbd>DOWN</kbd> key                                                                                | Egg            | Avoid obstacles from above                      |
| Crawl      | Press <kbd>LEFT</kbd> or <kbd>RIGHT</kbd> while ducking                                                               | Egg            | Move while avoiding obstacles from above        |
| Buttjump   | Hold down the <kbd>DOWN</kbd> key while in the air                                                                    | Egg            | Break through wooden crates and kill enemies    |
| Backflip   | Duck, then press <kbd>JUMP</kbd>                                                                                      | Egg            | Jump backwards a tile higher                    |
| Fireball   | Press the <kbd>ACTION</kbd> key                                                                                       | Fire Flower    | Kill enemies. Some enemies aren't harmed        |
| Iceball    | Press the <kbd>ACTION</kbd> key                                                                                       | Ice Rosette    | Freeze/kill enemies. Some enemies aren't harmed |
| Glide      | Hold down <kbd>JUMP</kbd> while in the air                                                                            | Air Flower     | Jump a longer distance                          |
| Rock-Roll  | While walking, press and hold the <kbd>DOWN</kbd> key. Tux will remain in rock mode until <kbd>DOWN</kbd> is released | Rock Shroom    | Be invincible to enemies; break through metal crates |

For more details on powerups, please see [Actions](https://github.com/SuperTux/supertux/wiki/Actions#Power-Ups-1).

### Badguys

Badguys are foes of Tux and are encountered in levels. Tux must either avoid or beat these to not get hurt. There are different
types of badguys that vary in their movement and abilities.

For more details on badguys, please see [Characters](https://github.com/SuperTux/supertux/wiki/Characters#Badguys).

---

## Addons

Addons are sets of levels provided by the community. To install and play a new addon: 

 - Select **Add-ons** on the main menu
 - Click on the addon you wish to install
 - Watch as it downloads
 - Go back to the Main Menu (by pressing Escape, or selecting Back)
 - Go into Contrib Levels
 - Go into User Levels or Community Levels (Most addons go into the latter, but older addons might go into User Levels)
 - Select the new item(s) in this list, which you wish to play

These addons are not managed by The SuperTux Team, so please do not register your issues regarding them on the SuperTux/supertux
repository. You *may* be able to get help by making an issue [here](https://github.com/SuperTux/addons/issues)

By default the game searches for new addons in the SuperTux Team's addon repo [here](https://github.com/SuperTux/addons).
If you wish to submit a new addon to the repo, please make an issue or pull request there.

If you would rather change the addon repo which the game looks for new addons in, you can start the game with the repository-url
argument specified: `supertux2 --repository-url URL`

**WARNING: THIS IS NOT RECOMMENDED BY THE SUPERTUX TEAM!**

---

Further Reading
---------------

Have fun browsing the SuperTux wiki. You can find lots of in-depth
information about most objects in the game here.

If you have paid for SuperTux, you have been ripped off. SuperTux is
available for free download at [supertux.org](https://www.supertux.org/download.html).
