![](images/Grumbel.png)

#### This is a list of issues, problems, ideas and stuff that Grumbel has about SuperTux.

---

- Why is **hitbox** in .sprite called 'hitbox', when all I want is affect the offset/hotspot of the sprite and why should I supply a width/height parameters when I don't need them? hitbox and offset should really be two seperate concepts in a .sprite file.

- Somebody should replace all that two-pixel large 'smoke/dust' with a proper dust sprite.

- If stuff kills Tux it would actually be usefull if it looks deadly, which most stuff simply doesn't (I mean you spike tiles...).

- Where is the consistency? Sometimes tiles are used for background, then they are used for the foreground or even interactive layer, its a mess.

- Water... yeah, have a pinguin and then no ability to swim, not even collision with water, how stupid is that?

*Swimming is implemented.*

- Trash, junk and other garbage and we call it 'levels'. The svn needs really some large cleanup to seperate the useless testing stuff from the useful ones and the testing from the actually playable.

*The levels have been updated.*

- Reset point uglyness, they don't look good and not even like a reset point...

*The sprite has been changed.*

- Difficulty, some of the current SuperTux levels that Ikaruga look like a game for kiddies... there really needs to be done \*A LOT\* to make SuperTux playable again. It would be nice to put a bit of fun back into SuperTux, currently its a frustrating mess.

*The levels and difficulty have been updated.*

- Where are my L/R buttons? Autoscroll is ok, but a way to manipulate it manually would be really usefull.
  
*Peek U/D/L/R is implemented.*

- The wingling coloring stinks (to much white), as does is behaviour, kamikaze dive is neither fun nor good looking

*It has been changed.*

- Forest tile repetition... if you want to go blind, looking at the forest tiles is a good way to acomplish that, somebody should either remove the repetition or redraw that mess completly.

*The forest tiles have been changed.*

- Where is the dedicated run animation? Graphical hints are always a good thing.

*Running animations have been added.*

- Animation? None found. SuperTux, the game as a whole, not just the sprite, looks horrible, all static, with no fun animations around, boring.

- Where are the tile-backgrounds? Huge bitmap graphics are soooo ugly..

- Why have doors so small and Tux so fat? Tux just doesn't fit through a door by any means.

*The sprite has been changed.*

- The bomb certainly wins a price for ugliest gamesprite ever...
  
*The sprite has been changed.*

- Is there a way to load a sprite without having a sprite file? If not, why not? Writing the same boring sprite syntax over and over again is both error prone and relativly useless.

- How do I rotate a sprite? We should have OpenGL up and running, shouldn't we?

- How about align_center, align_right, align_top_left, etc.? Instead of exact pixel positions?

- How about a GUI tool to edit .sprite files?

- Compiling SuperTux today tages \**AGES*\*, far far longer then needed, this is because for example src/badguy/badguy.hpp includes tons and tons of completly unneeded header files. The reason for this is to reduce the needed \#include directives in the badguy files itself, which is cool, but comes at a \**high*\* price, little changes in one of those include files will require a huge recompile, even so if very few files actually depend on those changes. Possible solution: Precompiled header files, should allow to both keep \#includes to a minimum and reduce compile times a lot.

Some experiments with precompiled headers and ccache (compiling badguy/ subdirectory):

`ccache:`
` real    0m10.645s,  user    0m5.932s, sys     0m1.764s`
`g  `
` real    1m40.436s, user    1m13.833s, sys     0m5.352s`
`precompiled header, gch`
` real    0m51.715s,  user    0m40.583s, sys     0m3.432s`
` real    0m4.490s,   user    0m3.860s,  sys     0m0.308s`

Flexlay is up and running again, need a bit of testing if it can actually save levels, loading at least seems to work, probably time to move ClanLib over into the flexlay repository.

![Things to avoid in leveldesign](images/Howtonotdesignlevels.jpg "Things to avoid in leveldesign")
![Some more things to avoid in leveldesign](images/Hallofshame.jpg "Some more things to avoid in leveldesign")

- Badguys must not collide or at least not like they do today (ie. stack), best seen in world1/27 where the snowballs and yeti colliding results in compltetly unpredictable and unavoidable patterns, thus killing the player far to often.

- Why do we have filenames full of spaces and other useless junk in data/levels/world1/, what is that good for, except to make working with those levels harder? Duplicate information should be avoided and those “levelnames in filenames” is really doing nothing good.

*It has been changed.*

### Enemy Criticism

-   I don't like cherrybomb, old wasn't better, but I prefer my bombsprite (mrbomb.xcf)
-   I don't like zeekling, basic design is ok, but sprite and behaviour are ugly
-   Igel should go into trashcan
-   Angrystone looks ugly
-   Dart is too small, almost invisible, needs larger sprite
-   Fluffy looks so cool, but what about behaviour?
-   Snail should go to trashcan, but might be fixable
-   New spiky behaviour might not batch with M1 levels, needs testing
-   Tumbleweed is ugly
-   I want my Homer S. Yeti
-   Darttrap really does not belong in the forest, it belongs in the castle
-   Jumpy looks more like a castle enemy, but is used all over in M1
-   Mr. Tree breaking up is a nice idea on paper, but awful in practice (too many enemies on the screen at once)
-   Poison ivy -> trash
-   Stlalactites are ugly, maybe they should be shiny and blink?
-   Dispenser is ugly and overused
-   Flame is ugly, trail and actual fire might help
-   Ghosts look mighty cool, but behaviour?
-   Kirby is cool, but probally for wasteland, not forest
-   mr_fluffy? -&gt; use fluffy instead, that seems a duppe
-   Nolok doesn't caputure the essence of the statue
-   Spidermite -&gt; trash
-   Stony -&gt; ok, but not great
-   Water Droplet, a bit ugly -&gt; behaviour?
-   Colory -&gt; kind of cool -&gt; behvaviour?
-   Flame Fish -&gt; lame, use classic fireball instead
-   Granito concept -&gt; ugly eyes
-   Kugelblitz -&gt; ugly
-   Iceblock -&gt; black ugly outline
-   Penny -&gt; animation
  *Animation has been added*
-   Skullyhop might need another leg or a better leg
  *The sprite has changed.*
-   Totem, ugly and behaviour at the moment questionable
-   Willowisp, ugly, but idea is cool, maybe make it friendly for dark areas?
-   Rockets being sqished? Never heard of that.

### Features

New Milestone 2 features that look useful:

-   Wind, which can blow Tux around
-   Switches that can be used to trigger stuff
-   Unstable platforms, that break when Tux stands on them
-   Candles, that can go on and off, what are they good for?
-   Moving platforms, Tux can stand on them and get moved around
-   Dart enemies, they attach to a wall and shoot arrows
-   Auto scroll
-   Vertical/horizontal scroll
-   Stacking, not sure if that is actually usefull
-   Lightmapping

### Bugs

-   ![Unsymetric Tux Hitbox](images/Unsymetrichitbox.png "fig:Unsymetric Tux Hitbox")
-   Boat is not heading left when sailing back to island
