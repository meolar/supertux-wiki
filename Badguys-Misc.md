# Miscellaneous Badguys of SuperTux


This page shall describe all enemies, old and new, that can appear in all worlds in as much detail as possible.

> ***Note:** For some badguys, we still need to settle down on proper names (e.g. *Cannon* or *Dispenser*).*


## Mr. Bomb

![](img/badguy/icons/mr_bomb.gif)

Mr. Bomb walks around like Mrs. Snowball. When hit he doesn't get squished, instead gets knocked out and his fuse starts burning.
While the fuse is burning he doesn't move, but instead can be carried around like an iceblock.

After ~5 seconds he then explodes, killing nearby badguys as well. The presence of other Mr. Bombs during explosion
may cause a chain reaction of explosions. He also explodes if he is hit by one of Tux's fireballs, but if hit by an
iceball, he freezes without exploding.

| Property       | Status |
|----------------|--------|
| Squishable     | yes    |
| Buttjumpable   | yes    |
| Burnable       | yes    |
| Freezable      | yes    |

### Comments

> Grumbel: "Time to explosion is too short, blinking
  doesn't signal time to explosion well enough, making it almost
  impossible to carry it around to do anything. Fuse doesn't actually
  burn when activated."

## Short Fuse

![](img/badguy/icons/shortfuse.gif)

Short Fuse is a small version of Mr. Bomb. Since their fuse is so short they will 'pop' immediately upon contact. They however are
non-lethal to Tux and only work to either distract him and throw him back or push him into other obstacles.

| Property       | Status |
|----------------|--------|
| Squishable     | yes    |
| Buttjumpable   | yes    |
| Burnable       | yes    |
| Freezable      | no     |


## Haywire

![](img/badguy/icons/haywire.gif)

A purple walking bomb behaving just like Mr. Bomb, happy to be around until touched without its consent. When jumped on
Haywire his fuse gets activated. This causes him to start chasing Tux at a much faster speed until he explodes.

He can't be carried around but jumping on him when the fuse is burning will cause Tux to bounce and Haywire to be stunned
for a very short moment (fraction of a second). When shot with a fireball Haywire explodes immediately.

| Property       | Status |
|----------------|--------|
| Squishable     | yes    |
| Buttjumpable   | yes    |
| Burnable       | yes    |
| Freezable      | yes    |

### Comments

> Grumbel: "Visually not distinct enough. Sound
  effects terrible. Behaviour change when jumped uppon not dangerous
  enough. See [Concept Art](images/Milestone2-sprites.png)."


Gold Bomb
========

![](img/badguy/icons/gold_bomb.gif)

The Gold Bomb has the same behavior as Mr. Bomb, but when Tux approaches, Gold Bomb will start to run away.
When it reaches a cliff or a wall, it stays still. It will also drop 10 coins when exploded.

| Property       | Status |
|----------------|--------|
| Squishable     | yes    |
| Buttjumpable   | yes    |
| Burnable       | yes    |
| Freezable      | yes    |


## Skydive

![](https://github.com/SuperTux/supertux/blob/master/data/images/creatures/skydive/skydive-0.png)

A Skydive is a bomb in the shape of a fish that is usually carried around and dropped by
*[Owl](Badguys-World-2#Owl)* but can also spawn from droppers.

They fall down to the ground once dropped and explode.

| Property       | Status |
|----------------|--------|
| Squishable     | yes    |
| Buttjumpable   | yes    |
| Burnable       | yes    |
| Freezable      | no     |


## Flame

![](https://github.com/SuperTux/supertux/blob/master/data/images/creatures/flame/flame-0.png)
![](https://github.com/SuperTux/supertux/blob/master/data/images/creatures/flame/iceflame.png)
![](https://github.com/SuperTux/supertux/blob/master/data/images/creatures/flame/ghostflame-0.png)

Flames are glowing spheres that rotate around in a circle at a set radius, hurting Tux when he gets too close. They are
usually found in castles.

Flames are mostly indestructible. However, while only the ghost flame variant is fully indestructible, the normal flame can
be destroyed with an ice ball and the ice flame variant with a fire ball. 

| Property       | Status |
|----------------|--------|
| Squishable     | no     |
| Buttjumpable   | no     |
| Burnable       | varied |
| Freezable      | varied |


## Cannon (dispenser)

![](https://github.com/SuperTux/supertux/blob/master/data/images/creatures/dispenser/cannon_middle.png)
![](https://github.com/SuperTux/supertux/blob/master/data/images/creatures/dispenser/dropper.png)

While not a badguy in its own right the cannon most commonly spawns badguys like
*[Kamikaze Snowball](https://github.com/SuperTux/supertux/wiki/Badguys-Icy#Kamikaze)* or
*[Leafshot](https://github.com/SuperTux/supertux/wiki/Badguys-Forest#Leafshot)*. The cannon can be mounted on either static
or rotatable pedestal. It is also possible for the cannon to shoot inanimate, non-badguy objects.

Despite its cannon form, there also exists a dropper and invisible variant.

| Property       | Status |
|----------------|--------|
| Squishable     | no     |
| Buttjumpable   | no     |
| Burnable       | no     |
| Freezable      | yes    |

### Comments

> Grumbel: "Overly complicated and configurable. It
  should focus on one thing and doing it well (i.e. shooting
  snowballs) instead of doing everything and than some. Might be best
  to discard the current `Dispenser` class and replace it with a Cannon
  class."


## Ispy

![Ispy](https://github.com/SuperTux/supertux/blob/master/data/images/objects/ispy/i-idle.png)

Ispy is an eye embedded  in a stone housing that works similar to a photoelectric sensor. When Tux can be seen by the eye it
will activate a mechanism, like a door closing or a trap activating.

| Property       | Status |
|----------------|--------|
| Squishable     | no     |
| Buttjumpable   | no     |
| Burnable       | no     |
| Freezable      | no     |

## Crusher

![](https://github.com/SuperTux/supertux/blob/master/data/images/creatures/crusher/krush_ice_hit.png)
![](https://github.com/SuperTux/supertux/blob/master/data/images/creatures/crusher/krush_rock_hit.png)

<details>
  <summary>Concept Art</summary>

![](images/Icecrusher-concept-art.png)
</details>

Crushers are enemies that are attached to the ceiling or walls. When Tux gets close enough, they will attempt
to crush Tux into the nearest wall or floor. After they hit a wall, they slowly move back to their previous position.
On this "return trip", Tux may safely climb on top of them and hitch a ride. When in their resting position, their eyes follow Tux.

There are two kinds of Crushers, differentiated by their size: Krush (2x2) and Krosh (4x4). Krosh can
crush through Metal Bricks, while Krush cannot.

### Size Proposal

It has been suggested that other sizes of Crushers be added in addition to Krush and Krosh: Krish (1x1), Kresh (3x3),
and Krash (5x5).

| Property       | Status |
|----------------|--------|
| Squishable     | no     |
| Buttjumpable   | no     |
| Burnable       | no     |
| Freezable      | no     |


## Stalactite

![](https://github.com/SuperTux/supertux/blob/master/data/images/creatures/stalactite/stalactite_ice.png)
![](https://github.com/SuperTux/supertux/blob/master/data/images/creatures/stalactite/stalactite_rock.png)

Stalactites are upside-down spikes found on the ceiling. When Tux gets close enough to one of them,
it will will fall down, thus hurting Tux or any enemies that are below it. Before falling, Stalactites will
shake as a visual cue that they are about to fall.  
Stalactites can be triggered by being shot with a fireball. They will also freeze any freezable enemies that
they fall on.

| Property       | Status |
|----------------|--------|
| Squishable     | no     |
| Buttjumpable   | no     |
| Burnable       | yes (if it is an ice stalactite) |
| Freezable      | no     |

## List of miscellaneous badguys as of SuperTux 0.6.2

-   Mr. Bomb
-   Shortfuse
-   Haywire
-   Gold Bomb
-   Skydive
-   Flame
-   Cannon
-   Ispy

---

See also
--------

-   [Badguys](Badguys)
-   [Bosses](Bosses)
-   [Worlds](Worlds)
