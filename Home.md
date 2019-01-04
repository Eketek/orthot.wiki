#  Orthot 

## Overview
Orthot is a 3-dimensional puzzle game.  Each puzzle within orthot is a self-contained challenge in which the goal is to travel from an entry point to an exit point.  Each puzzle is an arrangement in 3 dimensions of objects which a controllable player-avatar interacts with and which interact with each other.  Puzzles can vary greatly in complexity:  Possibilities ranges from simple and straightforward or maze-like levels to extremely complex challenges which make use of [hidden] internal game mechanics.  

## Game Concepts
### Time
In-game time progresses in fixed intervals called "ticks".  Generally, each tick is set to take 1/5th of a second (other intervals may be set on individual puzzles).  All movement which takes place within a tick occurs simultaneously (moving objects do not "take turns" based on object-type, position, or order-of-creation, though there is unavoidable bias involved when movement triggers additional movement within a tick).
  
### Space
All of puzzle-space is laid out in a voxel-like manner.  All positions are discrete (whole-integer without subdivisions or fractional positions) and may be visualized as cubes.  Objects occupy exactly one space (or "cube") 

### Movement
All movement takes place in exactly one tick and moves an object from its current position to a neighboring position.  

### Blocks
Generally, interactive objects are cube-shaped objects with various properties.  The main distinction which each type of block has is how it reacts when pushed.  Walls are completely immobile.  "Pushblocks" move one space forward if the space is open.  Crates are lightweight (entire rows of them can be pushed) and a bit rough (the entire column will move if the crate at its base moves).  Ice-blocks are slippery and will retain momentum when pushed.  There *might* even be a certain sort of block *might* be somewhat dangerous, on account of excessive weight...

### Attachments
Some blocks may have additional objects attached to one or more sides.  Ladders allow you to climb up onto the block.  Buttons trigger other puzzle mechanics when pressed (such as opening or closing other paths).  Portals allow instantaneous travel to other areas (see below)

### Gravity
Unsupported objects fall, just as in real life.  

### Creatures
Creatures have volition and will move on their own.  Creatures are quite dangerous and will defeat any Players which get too close.  

### Items
Items are objects which may be picked up and carried around.  Some items alter puzzle mechanics (such as swim-trunks which allow Player to swim and dive in water instead of drowning).  Some items may be manually activated for specific effects.  Some items are automatically activated (such as keys upon encountering locks).  Items *occasionally* are more dangerous than creatures.

### Portals
Portals are topological features which allow instantaneous travel.  Space which is adjacent to a portal is treated as adjacent to the destination of the portal.  Most portals are simple two-way links.  Some portals are one-way links.  Some portals are groups of portals which all link to each other (based partly on which portals in the group are obstructed and partly on a hidden internal ordering).  

## Technical Details

## History